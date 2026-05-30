# 01 — Dokumentacja automatyzacji

> ⚠️ **Zastrzeżenie:** opisy poniżej powstały z obserwacji zachowania, nie z eksportu YAML.
> Przed każdą zmianą sprawdź realny kod: **Settings → Automations & Scenes → (automatyzacja) →
> menu ⋮ → Edit in YAML**. Pola oznaczone 🔲 wymagają potwierdzenia w realnym kodzie.

Każda automatyzacja opisana w tym samym schemacie:
**Co robi · Encje · Progi/parametry · Co może pójść źle · Jak testować · Jak bezpiecznie zmienić czas.**

---

## A1. `automation.wanas_zarzadzanie_okapem` — „WANAS: Okap"

### Co robi
Zarządza pracą okapu kuchennego zintegrowanego z rekuperatorem WANAS. Spina logikę między
trybem wybranym przez użytkownika (`input_select.okap_tryb`), skryptami biegów a fizycznym
sterowaniem przez Shelly i przełącznik trybu rekuperatora.

🔲 **DO UZUPEŁNIENIA:** dokładny trigger — czy reaguje na zmianę `input_select.okap_tryb`,
na styk fizyczny (`binary_sensor.shelly_okap_wejscie_0/1`), czy na oba.

### Encje
| Rola | Encja |
|------|-------|
| Wybór trybu (wejście) | `input_select.okap_tryb` (Wyłączony / Bieg I / Bieg II) |
| Akcja: Bieg I | `script.okap_bieg_i` |
| Akcja: Bieg II | `script.okap_bieg_ii` |
| Akcja: Wyłącz | `script.okap_wylacz` |
| Przełącznik trybu rekuperatora | `switch.rekuperator_okap` (alias `switch.wanas_tryb_okap`) |
| Klapa okapu | `cover.shelly_okap` (Okap-Kuchnia) |
| Pomiar mocy | `sensor.shelly_okap_moc` (W) |
| Pomiar energii | `sensor.shelly_okap_energia` (kWh) |
| Styki wejściowe | `binary_sensor.shelly_okap_wejscie_0`, `_wejscie_1`, `binary_sensor.rekuperator_okap_wejscie_0` |
| Zabezpieczenia | `binary_sensor.shelly_okap_przegrzanie`, `_przeciazenie_mocowe`, `_przeciazenie_pradowe`, `_przepiecie` |

### Progi / parametry
🔲 **DO UZUPEŁNIENIA:** progi mocy dla biegów, ewentualne opóźnienia. Z obserwacji:
moc okapu w spoczynku ≈ 0 W, energia kumulatywna ≈ 0.003 kWh.

### Co może pójść źle
- **Klapa `cover.shelly_okap` zostaje `open`, choć tryb = Wyłączony** — rozjazd stanu logicznego
  i fizycznego. Sprawdź, czy skrypt `okap_wylacz` faktycznie zamyka klapę.
- **Zabezpieczenie Shelly aktywne** (`przegrzanie`/`przeciążenie`/`przepięcie` = `on`) — okap
  może nie reagować, dopóki nie ustanie alarm. To są stany krytyczne (P0 na dashboardzie).
- **`switch.shelly2pmg4_98a3167b3980_output_0/1` = unavailable** — jeśli to jest fizyczne
  wyjście powiązane z okapem, automatyzacja może „myśleć", że steruje, a nic się nie dzieje.
  🔲 DO WERYFIKACJI: czy ten Shelly 2PM gen4 należy do toru okapu.

### Jak testować
1. Dashboard → widok **Kuchnia** → zmień tryb przez kafel/skrypt: „Bieg I", potem „Bieg II", „Wyłącz".
2. Po każdej zmianie obserwuj `sensor.shelly_okap_moc` — moc powinna rosnąć dla wyższych biegów.
3. Sprawdź `cover.shelly_okap` — czy stan klapy zgadza się z trybem.
4. Developer Tools → States — porównaj `input_select.okap_tryb` z faktycznym stanem Shelly.
5. Developer Tools → Traces (dla tej automatyzacji) — zobacz, którą gałąź wykonała.

### Jak bezpiecznie zmienić czas/parametry działania
- **Najpierw zrób backup** (Settings → System → Backups → Create backup).
- Zmiany rób w **trybie YAML automatyzacji**, nie klikając na ślepo w UI.
- Jeśli automatyzacja ma opóźnienia (`delay`) — zmieniaj je pojedynczo, po jednej wartości,
  i po każdej zmianie odpalaj test ręczny (przycisk „Run" w automatyzacji) + sprawdź Trace.
- Nie zmieniaj jednocześnie progów mocy i opóźnień — nie będziesz wiedział, co zadziałało.

---

## A2. `automation.droga_dahua_human_motion_do_comfortclick_mqtt` — kamera Droga → MQTT

### Co robi
Po wykryciu **człowieka** przez kamerę Dahua „Droga" publikuje wiadomość MQTT do brokera, którą
docelowo ma odbierać system ComfortClick. To pomost między detekcją wideo a automatyką budynkową.

**Tor sygnału:**
```
binary_sensor.hdw3849_droga_smart_motion_human  (on)
        │
        ▼
automation.droga_dahua_human_motion_do_comfortclick_mqtt
        │  publish
        ▼
MQTT topic:  comfortclick/droga/human
payload:     ON   (po wykryciu człowieka)
             OFF  (po ~2 min braku detekcji)
        │
        ▼
broker core-mosquitto  ──►  ComfortClick (🔲 jeszcze NIE podłączony)
```

### Encje / zasoby
| Rola | Wartość |
|------|---------|
| Wyzwalacz | `binary_sensor.hdw3849_droga_smart_motion_human` |
| Broker | `core-mosquitto` (add-on Mosquitto) |
| Topic | `comfortclick/droga/human` |
| Payload ON | `ON` (przy detekcji człowieka) |
| Payload OFF | `OFF` (po ~2 min braku detekcji) |

### Progi / parametry
- **Opóźnienie wyłączenia: ~2 minuty** braku detekcji → publikuje `OFF`.
  🔲 DO UZUPEŁNIENIA: czy to `delay`, `for:` na triggerze, czy `wait_for_trigger` z timeoutem.
- Brak retain/QoS w opisie — 🔲 DO SPRAWDZENIA w akcji `mqtt.publish` (czy `retain: true`).

### Co może pójść źle
- **ComfortClick nic nie odbiera** — bo NIE jest jeszcze podłączony. To stan oczekiwany, nie błąd.
- **Broker niedostępny** → `mqtt.publish` cicho nie zadziała. Automatyzacja może nie zgłosić błędu.
- **Zafałszowana detekcja** — kamera może wystrzelić `human` na cień/zwierzę. Wtedy lecą fałszywe `ON`.
- **Brak `OFF`** jeśli automatyzacja zostanie przerwana w trakcie odliczania 2 min (np. restart HA
  podczas odliczania) → topic zostaje w `ON`. Przy `retain: true` to się „zaklei".

### Jak testować
1. **Test publikacji ręcznej:** Developer Tools → Actions → `mqtt.publish`:
   ```yaml
   action: mqtt.publish
   data:
     topic: comfortclick/droga/human
     payload: "ON"
   ```
2. **Podsłuch tematu:** Settings → Add-ons → Mosquitto → (lub Developer Tools → MQTT, jeśli
   integracja MQTT dodana) → **Listen to a topic:** `comfortclick/droga/human`.
3. **Test pełnego toru:** stań w polu widzenia kamery Droga, obserwuj
   `binary_sensor.hdw3849_droga_smart_motion_human` → po chwili na podsłuchu powinno przyjść `ON`,
   a po ~2 min od zejścia z kadru — `OFF`.
4. Sprawdź Trace automatyzacji, żeby zobaczyć, czy gałąź `OFF` faktycznie się wykonała.

### Jak bezpiecznie zmienić czas (2 min → inny)
- To opóźnienie steruje „histerezą" sygnału do ComfortClick. Za krótkie = miganie ON/OFF,
  za długie = ComfortClick „widzi" człowieka długo po jego odejściu.
- Zmień **tylko jedną wartość** opóźnienia, zapisz, przetestuj scenariuszem z pkt 3.
- Rekomendacja: zmieniaj skokowo (np. 2 → 3 min), nie 2 → 10.
- Jeśli używasz `retain: true`, po zmianie wyczyść stary retainowany komunikat (publikacja
  pustego payloadu z retain), żeby nie zostać ze „starym" ON.

---

## A3. `automation.uptime_kuma_webhook` — (USUWANA / DO USUNIĘCIA)

### Status
Ta automatyzacja oraz powiązane helpery (`input_boolean.uptime_alert_aktywny`,
`input_text.uptime_ostatni_alert`) zostały **usunięte z dashboardu „Dom 2.0"** (PR #2).
Sama automatyzacja i helpery **powinny zostać usunięte także z HA** (Settings → Automations,
Settings → Helpers), bo inaczej zostaną jako encje-sieroty.

### Znany problem (powód usunięcia)
`input_boolean.uptime_alert_aktywny` potrafił zostawać `on` na stałe, a
`input_text.uptime_ostatni_alert` pokazywał „Nieznany monitor - status: unknown" — co sugeruje,
że webhook z Uptime Kuma przychodził bez payloadu, który automatyzacja umiała sparsować, więc
alert zapalał się „awaryjnie" i nie był nigdy resetowany (brak gałęzi obsługującej `status: up`).

### Jeśli wrócisz do Uptime Kuma w przyszłości
- Upewnij się, że Uptime Kuma wysyła webhook także przy **powrocie** monitora (`status: up`),
  nie tylko przy awarii.
- Automatyzacja musi mieć gałąź resetującą `input_boolean` → `off`.
- Rozważ auto-reset po czasie (np. brak nowego webhooka przez X min → `off`) jako bezpiecznik.
