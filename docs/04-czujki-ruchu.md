# 04 — Logika czujek ruchu (Dahua → HA → MQTT → ComfortClick)

> Dotyczy kamer Dahua HDW3849 (Droga, Podwórko). Kamery garażowe HDW2849 są `unavailable`
> i opisane osobno na końcu (sekcja „Pułapka garażu").

---

## Rodzaje detekcji per kamera

Każda działająca kamera (Droga, Podwórko) udostępnia komplet `binary_sensor`:

| Sufiks encji | Co wykrywa | Priorytet w alertach |
|--------------|-----------|----------------------|
| `_smart_motion_human` | Człowiek (AI) | **Wysoki** — używany do MQTT |
| `_smart_motion_vehicle` | Pojazd (AI) | Wysoki |
| `_motion_alarm` | Ruch ogólny (piksele) | Średni — dużo fałszywek |
| `_cross_line_alarm` | Przekroczenie linii | Średni |
| `_cross_region_detection` | Wejście w strefę | Średni |
| `_alarm_local` | Alarm lokalny kamery | Niski / diagnostyka |
| `_video_blind` | Zasłonięcie obiektywu | Diagnostyka |
| `_video_loss` | Utrata sygnału wideo | Diagnostyka |

Pełne entity_id: `binary_sensor.hdw3849_droga_<sufiks>` oraz `binary_sensor.hdw3849_podworko_<sufiks>`.

### Dlaczego `smart_motion_human` a nie `motion_alarm`
`motion_alarm` reaguje na każdą zmianę pikseli (cień, deszcz, owad na obiektywie, zmiana światła).
`smart_motion_human` używa klasyfikacji AI kamery i jest znacznie odporniejszy na fałszywki.
Dlatego **to on steruje torem do ComfortClick**, nie `motion_alarm`.

---

## Tor sygnału: detekcja człowieka → ComfortClick

```
┌─────────────────────────────────────┐
│ Kamera Dahua "Droga"                 │
│ wykrywa człowieka (AI)               │
└───────────────┬─────────────────────┘
                │
                ▼
binary_sensor.hdw3849_droga_smart_motion_human  =  on
                │
                ▼
┌─────────────────────────────────────────────────────┐
│ automation.droga_dahua_human_motion_do_comfortclick_ │
│ mqtt                                                  │
│   - on  → publikuje payload "ON"                      │
│   - po ~2 min braku detekcji → publikuje "OFF"        │
└───────────────┬─────────────────────────────────────┘
                │  mqtt.publish
                ▼
   topic: comfortclick/droga/human
                │
                ▼
        broker core-mosquitto
                │
                ▼
   ComfortClick  🔲 (jeszcze NIE podłączony)
```

### Parametry toru
| Parametr | Wartość | Uwaga |
|----------|---------|-------|
| Źródło | `binary_sensor.hdw3849_droga_smart_motion_human` | tylko kamera Droga |
| Topic | `comfortclick/droga/human` | |
| Payload aktywacji | `ON` | przy wykryciu człowieka |
| Payload dezaktywacji | `OFF` | po ~2 min ciszy |
| Histereza | ~2 min | 🔲 potwierdzić w YAML (delay vs for) |
| Broker | `core-mosquitto` | add-on |

> Szczegóły automatyzacji i sposób zmiany czasu 2 min — patrz [01-automatyzacje.md](01-automatyzacje.md) (A2).

---

## Przełączniki sterujące detekcją

Detekcję można włączać/wyłączać per kamera:

| Encja | Funkcja | Stan teraz |
|-------|---------|-----------|
| `switch.hdw3849_droga_motion_detection` | Detekcja ruchu (Droga) | on |
| `switch.hdw3849_droga_smart_motion_detection` | Smart detekcja AI (Droga) | on |
| `switch.hdw3849_podworko_motion_detection` | Detekcja ruchu (Podwórko) | on |
| `switch.hdw3849_podworko_smart_motion_detection` | Smart detekcja AI (Podwórko) | on |

> ⚠️ Jeśli wyłączysz `smart_motion_detection` na Drodze, **tor do ComfortClick przestanie
> działać** — `binary_sensor.hdw3849_droga_smart_motion_human` nie będzie się zmieniał.

## Reakcje na detekcję (światła / syrena)

| Encja | Funkcja |
|-------|---------|
| `light.hdw3849_droga_security_light` | Światło ostrzegawcze Droga |
| `light.hdw3849_droga_illuminator` | Doświetlacz IR Droga (zwykle auto-noc) |
| `switch.hdw3849_droga_siren` | Syrena Droga |
| `light.hdw3849_podworko_security_light` | Światło ostrzegawcze Podwórko |
| `light.hdw3849_podworko_illuminator` | Doświetlacz IR Podwórko |
| `switch.hdw3849_podworko_siren` | Syrena Podwórko |

🔲 **DO UZUPEŁNIENIA:** czy istnieje automatyzacja zapalająca `security_light` lub odpalająca
syrenę po detekcji. W inwentaryzacji widoczna jest tylko automatyzacja MQTT (A2). Jeśli światło/
syrena reagują automatycznie — dopisz tu nazwę automatyzacji.

---

## Jak testować detekcję

1. **Stan żywy:** Developer Tools → States → wpisz `smart_motion_human` → obserwuj zmianę
   `off`→`on` gdy wejdziesz w kadr.
2. **Tor MQTT:** podsłuchaj `comfortclick/droga/human` (patrz [06-troubleshooting.md](06-troubleshooting.md),
   sekcja MQTT) — sprawdź `ON` po wejściu i `OFF` po ~2 min.
3. **Trace:** Settings → Automations → A2 → Traces — czy gałąź ON i OFF się wykonały.
4. **Fałszywki:** jeśli `ON` lecą bez powodu — sprawdź ustawienia czułości AI w samej kamerze
   (interfejs web kamery Dahua), nie w HA.

---

## Pułapka garażu (⚠️ ważne)

Kamery garażowe są `unavailable`, ALE ich `binary_sensor` detekcji **zostały zamrożone w `on`**:

```
camera.hdw2849_garaz_main                    unavailable
camera.hdw2849_garaz_sub                     unavailable
binary_sensor.hdw2849_garaz_motion_alarm         on   ← ZAMROŻONE, nieprawdziwe
binary_sensor.hdw2849_garaz_smart_motion_human   on   ← ZAMROŻONE, nieprawdziwe
```

### Dlaczego to groźne
Encja, która straciła połączenie w stanie `on`, **nie przejdzie na `off`** — bo nie ma jak.
Jeśli użyjesz jej w alercie lub automatyzacji, dostaniesz **wieczny fałszywy alarm „człowiek w garażu"**.

### Zasada
- **Nie używać** `binary_sensor.hdw2849_garaz_*` w żadnym alercie ani automatyzacji, dopóki
  kamera garażowa nie wróci do stanu dostępnego.
- Te encje siedzą tylko w widoku **Diag** dashboardu, opisane jako „zamrożone w on".
- Po przywróceniu kamery garażowej: zweryfikuj, że detekcje znów zmieniają stan, **zanim**
  wpiszesz je do alertów.
