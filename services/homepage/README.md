# Homepage

Dashboard labu. Działa jako kontener Docker na **LXC 108 `Dash-Homepage`**
(`192.168.167.108:3000`, SSH alias `dash-homepage`), katalog `~/homepage`.

Dostęp: **https://dash.home** (AdGuard → Nginx LXC 103 → `192.168.167.108:3000`).

## Pliki

| Plik | Na serwerze |
|------|-------------|
| `docker-compose.yml` | `~/homepage/docker-compose.yml` |
| `config/*.yaml` | `~/homepage/config/` |
| `.env.example` | wzór dla `~/homepage/.env` (prawdziwy `.env` nigdy nie trafia do gita) |

Hasła i tokeny w `config/services.yaml` są wyłącznie referencjami
`{{HOMEPAGE_VAR_*}}` — wartości siedzą w `.env` na serwerze.

## Wdrożenie zmian

```bash
scp config/*.yaml dash-homepage:homepage/config/
```

Homepage przeładowuje konfigurację sam, restart kontenera nie jest potrzebny.

## Legacy

Stary `homepage-values.yaml` (Helm, k3s) został usunięty z repo 28.11.2026, bo zawierał
jawne dane logowania. Dane z tego pliku są w historii gita i należy je uznać za
skompromitowane.
