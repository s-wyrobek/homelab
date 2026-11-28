# Runbook: przenumerowanie LAN 192.168.1.0/24 → 192.168.167.0/24

**Cel:** sieć domowa ma mieć mało popularny adres. Dziś przy połączeniu przez NetBird z
cudzej sieci, która też jest `192.168.1.0/24` (hotel, znajomi, większość routerów), lokalna
trasa wygrywa z trasą NetBird i homelab jest nieosiągalny.

> **Status: wykonane 28.11.2026.** Wszystko działa na `192.168.167.0/24`, a `terraform plan` pokazuje
> „No changes”. Poniżej plan; różnice względem wykonania:
> - Router przepięty jako **pierwszy**, bo lab był wtedy wyłączony. Rezerwacje DHCP trzeba
>   najpierw usunąć, potem zmienić podsieć, a na końcu dodać je z nowymi adresami.
> - Fizyczne hosty, Pi i VM k3s są na **DHCP z rezerwacjami** (MAC→IP), więc zmiana dotyczyła tylko rezerwacji.
>   LXC mają statyczne IP (`pct set`); Proxmox ma statyczny adres w `/etc/network/interfaces`.
> - Vault miał nieaktualny `api_addr`/`cluster_addr` (`192.168.1.160`), teraz `192.168.167.106`.
> - Zabbix: interfejs `homelab-proxmox` miał nieaktualne `192.168.1.100` (poprawione w DB).
> - Certyfikat UI Proxmoxa (IP SAN `.1.100`) wygenerowany ponownie przez `pvecm updatecerts --force`.
> - Pi samo przeszło na nowe IP po wygaśnięciu dzierżawy DHCP, zanim AdGuard miał nowe `bind_hosts`,
>   więc DNS przez kilka minut nie działał. Następnym razem: najpierw konfiguracja AdGuarda, potem zmiana IP.
> - Kopie zmienionych plików: `*.pre-167` (Proxmox: `/root/`, LXC: obok plików lub `/root/`, Pi: `/opt/AdGuardHome/`).

**Strategia:** big-bang w oknie serwisowym. Część hosta w adresie się nie zmienia
(`.22/.23/.24/.1xx=VMID/.252/.253`), zmienia się tylko trzeci oktet: `1` → `167`.

| Host                | Stary          | Nowy             |
|---------------------|----------------|------------------|
| Router (brama)      | 192.168.1.1    | 192.168.167.1    |
| Ninkear             | 192.168.1.22   | 192.168.167.22   |
| T490                | 192.168.1.23   | 192.168.167.23   |
| debian-01 (k3s)     | 192.168.1.24   | 192.168.167.24   |
| LXC 102–108         | 192.168.1.1xx  | 192.168.167.1xx  |
| Proxmox             | 192.168.1.252  | 192.168.167.252  |
| Pi bastion          | 192.168.1.253  | 192.168.167.253  |
| Pula DHCP           | .200–.250      | .200–.250        |

Dlaczego `192.168.167.0/24`: nie koliduje z k3s (10.42/16, 10.43/16), Dockerem
(172.17–31.x), NetBird (100.64/10) ani z typowymi sieciami domowymi czy hotelowymi.
Pod przyszłe VLAN-y można wziąć sąsiednie podsieci (.168, .169).

---

## Faza 0 — przygotowanie (dzień przed)

- [ ] **Dostęp fizyczny**: monitor i klawiatura do Proxmoxa, karta SD lub dostęp do Pi.
      Pi to core sieci (DNS + NetBird), więc bez konsoli nie zaczynamy.
- [ ] **Naprawić SSH do `bastion` i `debian-k3s`.** Dziś klucz `id_ed25519` jest odrzucany.
      Bez tego w oknie zostaje tylko konsola.
- [ ] **Klucze unseal do Vaulta** (3 z 5) pod ręką. Vault po restarcie będzie zapieczętowany.
- [ ] **Backupy:**
  - `vzdump` wszystkich LXC i VM 100 (na Proxmoxie: `vzdump --all --mode snapshot`)
  - snapshot Vaulta: `vault operator raft snapshot save vault-pre-renumber.snap`
  - `AdGuardHome.yaml` z Pi
  - eksport konfiguracji routera 5G CPE
- [ ] **Skrócić lease DHCP** na routerze do ~1 h, żeby klienci Wi-Fi szybko przeszli na nową sieć.
- [ ] **Sprawdzić, czy cert `*.home` z Vault PKI ma IP SAN:**
      `openssl s_client -connect 192.168.1.103:443 -servername dash.home </dev/null 2>/dev/null | openssl x509 -noout -ext subjectAltName`
      Jeśli są tam adresy `192.168.1.x`, po migracji trzeba wystawić cert ponownie
      (`scripts/renew-nginx-cert.sh`).
- [ ] **Audyt hostów.** Uruchomić na każdym hoście, gdy lab działa, i dopisać brakujące pliki do Fazy 2:
  ```bash
  sudo grep -rIl -E '192\.168\.1\.[0-9]' /etc /opt /srv /root /var/lib/rancher/k3s/server/manifests 2>/dev/null
  ```
- [ ] Zmergować ten branch dopiero **po** udanej migracji (repo opisuje stan docelowy).

---

## Faza 1 — Ninkear w obu sieciach (start okna)

Ninkear dostaje tymczasowy drugi adres w tym samym segmencie L2. Dzięki temu widzi hosty
zarówno przed, jak i po zmianie IP:

```bash
IF=$(ip route show default | awk '{print $5; exit}')
sudo ip addr add 192.168.167.22/24 dev "$IF"
```

---

## Faza 2 — hosty (kolejność ma znaczenie)

### 2.1 NetBird (dashboard) — najpierw, póki wszystko działa
- [ ] Network Route: **dodać** `192.168.167.0/24` przez Pi, Masquerade ON. Starą trasę usunąć w Fazie 4.
- [ ] Nameserver Group `home`: dodać `192.168.167.253` (starą usunąć w Fazie 4).

### 2.2 LXC (z Proxmoxa, jeszcze po starym IP)
```bash
ssh proxmox
for id in 102 103 105 106 107 108; do
  pct config $id | grep ^net0     # zapisać stary wpis (hwaddr, bridge!)
done
# dla każdego id — zachować hwaddr i bridge z wpisu powyżej:
pct set <id> -net0 name=eth0,bridge=vmbr0,hwaddr=<MAC>,ip=192.168.167.<id>/24,gw=192.168.167.1
```
Przed restartem każdego kontenera trzeba poprawić konfigurację usług w środku:

| LXC | Co zmienić |
|-----|------------|
| 103 Nginx | upstreamy w `/etc/nginx/sites-available/*` (`sed -i 's/192\.168\.1\./192.168.167./g'`), `nginx -t` |
| 102 Nextcloud | `.env`: `NEXTCLOUD_TRUSTED_DOMAINS`, `TRUSTED_PROXIES`; `occ config:system:get trusted_domains` / `trusted_proxies` / `overwrite.cli.url` |
| 105 Zabbix | interfejsy hostów w UI (Data collection → Hosts), `Server=`/`ServerActive=` w `zabbix_agent2.conf` na **każdym** hoście z agentem |
| 106 Vault | `api_addr` i `cluster_addr` w `/etc/vault.d/vault.hcl`, `vault read pki/config/urls` (issuing/CRL URL z IP?) — **ryzyko Raft, patrz niżej** |
| 107 Floci | zwykle nic, endpoint używa `localhost`/env |
| 108 Homepage | `services.yaml`, `proxmox.yaml`, `.env` (repo → wgrać) |

Potem: `for id in 102 103 105 106 107 108; do pct reboot $id; done`

**Vault + Raft (single-node):** jeśli `cluster_addr` zawiera IP, po zmianie adresu Raft może
nie wybrać lidera, bo w konfiguracji klastra zostaje stary adres peera. Wtedy:
```bash
systemctl stop vault
cat > /opt/vault/data/raft/peers.json <<EOF
[{"id":"$(cat /opt/vault/data/node-id)","address":"192.168.167.106:8201","non_voter":false}]
EOF
chown vault:vault /opt/vault/data/raft/peers.json
systemctl start vault   # + unseal 3 z 5
```
(ścieżki sprawdzić względem `storage "raft" { path = ... }`; na przyszłość lepiej użyć
nazwy DNS w `cluster_addr`).

### 2.3 debian-01 (VM 100, k3s)
- [ ] `/etc/network/interfaces` (lub netplan): address `192.168.167.24/24`, gateway `192.168.167.1`, dns `192.168.167.253`
- [ ] `/etc/rancher/k3s/config.yaml` (lub `ExecStart` w unit): `node-ip`, `tls-san`, `advertise-address`, jeśli są ustawione
- [ ] `/etc/hosts`
- [ ] restart sieci → `systemctl restart k3s` → `sk get nodes -o wide` (INTERNAL-IP = .167.24)
- [ ] Traefik/klipper-lb podchwyci nowy IP noda; Prometheus: scrape targets z IP (ServiceMonitor/additionalScrapeConfigs)
- [ ] `~/.kube/config` na Ninkear: `server:` na nowy IP lub nazwę

### 2.4 Proxmox host (ostatni z rzeczy za Proxmoxem)
```bash
cp /etc/network/interfaces /etc/network/interfaces.pre-167
cp /etc/hosts /etc/hosts.pre-167
sed -i 's/192\.168\.1\.252/192.168.167.252/; s/192\.168\.1\.1$/192.168.167.1/' /etc/network/interfaces
# /etc/hosts: przy okazji zamknąć stary TODO (wciąż jest tam 192.168.1.100 Proxmox.pve)
sed -i 's/^192\.168\.1\.100\s\+Proxmox\.pve.*/192.168.167.252 Proxmox.pve Proxmox/' /etc/hosts
grep -n 192.168 /etc/network/interfaces /etc/hosts /etc/pve/storage.cfg
ifreload -a
```
Dalej już `ssh root@192.168.167.252` (Ninkear ma adres w .167).
Sprawdzić: `pvecm status` nie dotyczy (single node), `systemctl status pve-cluster pveproxy`,
UI na `https://192.168.167.252:8006`.

### 2.5 Pi bastion (AdGuard + NetBird)
- [ ] Statyczny IP: Raspberry Pi OS Bookworm używa NetworkManagera:
      `nmcli con mod "<con>" ipv4.addresses 192.168.167.253/24 ipv4.gateway 192.168.167.1 ipv4.dns 127.0.0.1`
      (starsze wersje: `/etc/dhcpcd.conf`)
- [ ] `AdGuardHome.yaml`: `bind_hosts: [127.0.0.1, 192.168.167.253]` oraz wszystkie rewrites
      (`sed -i 's/192\.168\.1\./192.168.167./g'`, przedtem kopia). Przy okazji:
      `homepage.home → 192.168.167.103` (Nginx → LXC 108) i dodać `nextcloud.home`.
- [ ] `nmcli con up "<con>"` → `systemctl restart AdGuardHome` → `netbird status -d` (trasa .167 aktywna)

### 2.6 Router 5G CPE
- [ ] LAN IP `192.168.167.1`, maska `/24`
- [ ] DHCP: pula `.200–.250`, DNS = `192.168.167.253` (jedyny)
- [ ] Reservations (jeśli były): Ninkear .22, T490 .23, VM .24, Pi .253, Proxmox .252
- [ ] Zapisz → restart. Klienci Wi-Fi odnowią lease (albo wyłączyć i włączyć Wi-Fi).

---

## Faza 3 — klienci

- [ ] **Ninkear:** `sudo ip addr del 192.168.167.22/24 dev "$IF"`, potem reconnect
      (statyczny `.22` w NM lub reservation). `resolvectl status` → DNS `192.168.167.253`.
- [ ] **`~/.ssh/config`:** `HostName` wszystkich aliasów `192.168.1.x` → `192.168.167.x`.
      Do tego `ssh-keygen -R` dla starych IP, bo inaczej pojawią się ostrzeżenia `known_hosts`.
- [ ] `/etc/hosts` na Ninkear (jeśli są wpisy), `~/.zshrc` (`AWS_ENDPOINT_URL`), systemd-resolved drop-in z `workstation/setup.sh`
- [ ] T490: statyczny IP lub DHCP reservation
- [ ] Telefon: Wi-Fi → nowy lease; NetBird z LTE → `dysk.home`, `proxmox.home`

---

## Faza 4 — weryfikacja i sprzątanie

```bash
for ip in 1 22 24 102 103 105 106 107 108 252 253; do
  ping -c1 -W1 192.168.167.$ip >/dev/null && echo "OK  .$ip" || echo "FAIL .$ip"
done
for n in proxmox dns dysk nginx vault zabbix grafana prometheus n8n homepage floci; do
  printf '%-12s %s\n' $n "$(dig +short @192.168.167.253 $n.home)"
done
curl -sk -o /dev/null -w '%{http_code}\n' https://dysk.home
vault status   # Sealed=false, HA/Raft leader
```

- [ ] Test z **obcej sieci 192.168.1.0/24** (hotspot z telefonu albo router znajomych) + NetBird → wszystko działa ← **cel całej operacji**
- [ ] NetBird: usunąć starą trasę `192.168.1.0/24` i stary nameserver
- [ ] Terraform: `terraform plan` w `infrastructure/terraform/proxmox` powinien pokazać
      **tylko** in-place update `ip_config`, a najlepiej brak zmian. Jeśli plan chce
      *replace* kontenera, **nie robić apply**: wtedy `terraform apply -refresh-only`.
- [ ] Ansible: `ansible all -m ping`
- [ ] Zabbix: wszystkie hosty zielone; Homepage: widgety Proxmox/Prometheus działają
- [ ] Przywrócić normalny czas lease DHCP
- [ ] Zmergować branch, zaktualizować `CLAUDE.md`

---

## Rollback

Każdy edytowany plik ma kopię `*.pre-167`. Kolejność odwrotna:
router na `192.168.1.1` → Pi (`nmcli`, `AdGuardHome.yaml` z kopii) → Proxmox
(`interfaces.pre-167`, `ifreload -a`) → `pct set` ze starymi wpisami `net0` → VM.
Trasa NetBird `192.168.1.0/24` zostaje do końca Fazy 4, więc dostęp zdalny ze starą
adresacją działa do ostatniego kroku.
