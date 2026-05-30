# Dokumentacja techniczna — Dom (Home Assistant)

> Dokumentacja dla mnie za pół roku. Praktyczna, nie akademicka.
> Cel: szybko przypomnieć sobie jak to działa i co zrobić, gdy się psuje.

**Status środowiska (na dzień pisania):**
- Home Assistant OS **17.3**
- Home Assistant Core **2026.4.1**
- HA uruchomione jako **maszyna wirtualna (VM)**
- ~200 encji w inwentaryzacji, ~21 w stanie `unavailable`/`unknown`

---

## Spis treści

| Plik | Co zawiera |
|------|-----------|
| [01-automatyzacje.md](01-automatyzacje.md) | Co robi każda automatyzacja, encje, progi, ryzyka, testowanie, zmiana czasu |
| [02-mapa-encji.md](02-mapa-encji.md) | Pełna mapa encji pogrupowana wg obszaru |
| [03-knx-adresy.md](03-knx-adresy.md) | Czujniki temperatur KNX, mapowanie nazw, **adresy GA do uzupełnienia** |
| [04-czujki-ruchu.md](04-czujki-ruchu.md) | Logika detekcji Dahua → MQTT → ComfortClick |
| [05-procedury-awaryjne.md](05-procedury-awaryjne.md) | Restart HA, brokera, integracji; backup/restore |
| [06-troubleshooting.md](06-troubleshooting.md) | „Co zrobić, gdy nie działa: światło / MQTT / WANAS / kamera" |

---

## WAŻNE — czego ta dokumentacja NIE zawiera (i dlaczego)

Ta dokumentacja powstała z **inwentaryzacji encji i opisu działania**, a NIE z eksportu plików
`automations.yaml` / `knx.yaml` / `configuration.yaml`. W kilku miejscach są więc **luki do
uzupełnienia**, oznaczone jako:

> 🔲 **DO UZUPEŁNIENIA:** ...

Najważniejsze luki:
1. **Adresy grupowe KNX (`a/b/c`)** — nie ma ich w `entity_id`. Trzeba je wyciągnąć z projektu
   ETS lub z pliku `knx.yaml`. **Nie zgadywać.** Patrz [03-knx-adresy.md](03-knx-adresy.md).
2. **Dokładne triggery, warunki i opóźnienia automatyzacji** — opisane są na podstawie zachowania,
   nie kodu. Przed zmianą zawsze sprawdź realny YAML w HA (Settings → Automations → edycja →
   „Edit in YAML"). Patrz [01-automatyzacje.md](01-automatyzacje.md).

---

## Środowisko: Home Assistant + Docker

### Czym to jest

HA działa jako **Home Assistant OS w VM**. To znaczy:
- To NIE jest „Home Assistant Container" (czyli HA w gołym Dockerze).
- Zarządzanie idzie przez **Supervisor** (Settings → System → ...).
- Dodatki (add-ony) działają jako kontenery Docker zarządzane przez Supervisora — ale nie
  zarządza się nimi ręcznie przez `docker` ani `docker compose`. Robi to Supervisor.

### Dodatki (add-ony) w użyciu

Na podstawie encji `update.*` widać następujące dodatki:

| Dodatek | Encja aktualizacji | Rola |
|---------|--------------------|----|
| Mosquitto broker | `update.mosquitto_broker_update` | Broker MQTT (`core-mosquitto`) |
| File editor | `update.file_editor_update` | Edycja plików YAML z przeglądarki |
| Terminal & SSH | `update.terminal_ssh_update` | Dostęp do powłoki |
| HACS | `update.hacs_update` | Sklep z customowymi komponentami (na razie nieużywany w dashboardzie) |

Aktualizacje rdzenia:
- `update.home_assistant_core_update`
- `update.home_assistant_operating_system_update`
- `update.home_assistant_supervisor_update`

### Gdzie szukać plików konfiguracji

Katalog konfiguracji HA (`/config` z punktu widzenia add-onów File editor / SSH):

```
/config/
├── configuration.yaml      # główna konfiguracja
├── automations.yaml        # automatyzacje (jeśli trzymane w UI -> i tak tu lądują)
├── scripts.yaml            # skrypty (okap_bieg_i, itp.)
├── scenes.yaml
├── knx.yaml                # 🔲 DO SPRAWDZENIA: czy KNX jest konfigurowany tu, czy przez UI
├── dashboards/
│   └── dom-2-0.yaml        # dashboard "Dom 2.0" (jeśli wgrany wariantem B)
└── .storage/               # UI-managed: lovelace, helpers, encje (NIE edytować ręcznie)
```

> ⚠️ Jeśli dashboard „Dom 2.0" został wgrany przez **Raw configuration editor** (wariant A),
> to NIE leży w `dashboards/dom-2-0.yaml`, tylko w `.storage/`. Kopia robocza YAML-a jest
> w repo Git: `dashboards/dom-2-0.yaml`.

### Docker — usługi zewnętrzne (poza HA)

Jeśli kiedyś dojdą usługi w „prawdziwym" Dockerze (np. most ComfortClick, Uptime Kuma jako
osobny kontener), tutaj jest miejsce na ich opis. **Na dziś nic takiego nie jest udokumentowane
jako działające w osobnym Dockerze** — Mosquitto działa jako add-on HA.

🔲 **DO UZUPEŁNIENIA, jeśli dojdą kontenery:** host, `docker-compose.yml`, porty, wolumeny,
zależności sieciowe (czy broker MQTT jest współdzielony z HA).

Szablon na przyszłość:

```yaml
# docker-compose.yml (SZABLON - uzupełnić, gdy pojawią się usługi)
services:
  # przyklad: most ComfortClick <-> MQTT
  # comfortclick-bridge:
  #   image: ...
  #   restart: unless-stopped
  #   environment:
  #     MQTT_HOST: <ip-hosta-HA>
  #     MQTT_PORT: 1883
  #     MQTT_TOPIC: comfortclick/droga/human
  #   networks: [...]
```

---

## Jak korzystać z tej dokumentacji przy awarii

1. Coś nie działa → [06-troubleshooting.md](06-troubleshooting.md) (ścieżka per objaw).
2. Nie pomogło → [05-procedury-awaryjne.md](05-procedury-awaryjne.md) (restarty, restore).
3. Trzeba zrozumieć logikę → [01-automatyzacje.md](01-automatyzacje.md) + [04-czujki-ruchu.md](04-czujki-ruchu.md).
4. Nie wiesz, która encja → [02-mapa-encji.md](02-mapa-encji.md).
