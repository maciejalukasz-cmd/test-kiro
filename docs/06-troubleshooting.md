# 06 — Co zrobić, gdy nie działa: światło / MQTT / WANAS / kamera

> Ścieżki diagnostyczne krok po kroku, per objaw. Każda kończy się „jeśli nadal nie działa →"
> z odesłaniem do [05-procedury-awaryjne.md](05-procedury-awaryjne.md).
>
> **Zasada nadrzędna:** najpierw ustal CZY problem jest w HA, czy w urządzeniu. Developer Tools →
> States to Twój pierwszy przystanek prawie zawsze.

---

## 🔦 NIE DZIAŁA ŚWIATŁO

Dotyczy świateł Dahua (`light.hdw3849_*`). Świateł KNX brak w inwentaryzacji — jeśli dojdą,
analogicznie przez integrację KNX.

### Krok 1 — czy encja w ogóle istnieje i jaki ma stan
- Developer Tools → States → wpisz nazwę światła (np. `light.hdw3849_droga_security_light`).
- **`unavailable`** → problem z połączeniem do kamery/urządzenia → przejdź do Kroku 3.
- **`off` mimo że klikasz `on`** → przejdź do Kroku 2.
- Brak encji na liście → integracja Dahua nie wstała → Reload integracji (P5).

### Krok 2 — sterowanie ręczne (omija dashboard i automatyzacje)
- Developer Tools → Actions → `light.turn_on` → target: encja światła → **Perform**.
- Zadziałało? → problem był w dashboardzie/automatyzacji, nie w urządzeniu.
- Nie zadziałało, encja wraca do `off`? → urządzenie odrzuca komendę → Krok 3.

### Krok 3 — warstwa urządzenia
- Czy kamera, do której należy światło, jest dostępna? Sprawdź `camera.hdw3849_droga_main`.
- Jeśli kamera też `unavailable` → to nie problem światła, tylko całej kamery → sekcja KAMERA niżej.
- Pingnij kamerę z sieci / wejdź w jej web UI. Jeśli web UI nie odpowiada → problem sieciowy/zasilanie.

### Krok 4 — światła garażowe
- `light.hdw2849_garaz_illuminator` / `_infrared` są **`unavailable`** (kamera garażowa offline).
- To stan znany — nie naprawisz software'owo, dopóki kamera garażowa nie wróci.

> Jeśli nadal nie działa → Reload integracji Dahua (P5) → restart kamery z jej web UI → na końcu
> sprawdź zasilanie/PoE switch kamery.

---

## 📡 NIE DZIAŁA MQTT

Dotyczy toru `comfortclick/droga/human` i ogólnie brokera `core-mosquitto`.

### Krok 1 — czy broker żyje
- Settings → Add-ons → **Mosquitto broker** → zakładka **Info**: czy status = **Started**?
- Zakładka **Log**: szukaj błędów. Zdrowy start to linia typu `mosquitto version ... running`.
- Jeśli zatrzymany → **Start**. Jeśli się nie uruchamia → czytaj log (najczęściej błąd w
  konfiguracji użytkowników/haseł add-onu).

### Krok 2 — czy HA jest połączony z brokerem
- Settings → Devices & Services → **MQTT** → czy nie ma „retrying / failed setup"?
- ⋮ → **Reload**. Jeśli to nie pomaga → restart add-onu (P4), potem znów Reload.

### Krok 3 — podsłuch tematu (test żywy)
- Developer Tools → (jeśli integracja MQTT dodana) zakładka **MQTT** → **Listen to a topic**:
  ```
  comfortclick/droga/human
  ```
- W drugiej karcie: Developer Tools → Actions → `mqtt.publish`:
  ```yaml
  action: mqtt.publish
  data:
    topic: comfortclick/droga/human
    payload: "ON"
  ```
- Widzisz `ON` na podsłuchu? → broker i HA działają. Problem jest wyżej (automatyzacja A2 lub
  kamera). → sekcja KAMERA / patrz A2 w [01-automatyzacje.md](01-automatyzacje.md).
- Nie widzisz? → broker nie przekazuje → Krok 1 + restart brokera (P4).

### Krok 4 — automatyzacja nie publikuje
- Settings → Automations → `automation.droga_dahua_human_motion_do_comfortclick_mqtt`:
  - Czy włączona (toggle on)?
  - ⋮ → **Run** (test ręczny) → sprawdź podsłuch.
  - ⋮ → **Traces** → która gałąź się wykonała, czy nie utknęła na warunku.
- Czy źródło `binary_sensor.hdw3849_droga_smart_motion_human` w ogóle zmienia stan? Jeśli stoi
  w `off` mimo ruchu → problem detekcji kamery (sekcja KAMERA), nie MQTT.

### Krok 5 — ComfortClick nic nie odbiera
- To **stan oczekiwany**: ComfortClick NIE jest jeszcze podłączony. Brak odbioru po stronie
  ComfortClick nie jest błędem MQTT. Tor HA→broker możesz potwierdzić Krokiem 3.

> Jeśli nadal nie działa → restart Mosquitto (P4) → Reload integracji MQTT → sprawdź, czy
> add-on nie stracił konfiguracji loginu/hasła po aktualizacji.

---

## 🍳 NIE DZIAŁA WANAS / OKAP

Dotyczy okapu sterowanego przez `automation.wanas_zarzadzanie_okapem`, skrypty i Shelly.

### Krok 1 — czy jest alarm Shelly (priorytet!)
- Developer Tools → States → sprawdź:
  ```
  binary_sensor.shelly_okap_przegrzanie
  binary_sensor.shelly_okap_przeciazenie_mocowe
  binary_sensor.shelly_okap_przeciazenie_pradowe
  binary_sensor.shelly_okap_przepiecie
  ```
- Którykolwiek `on` → **to jest przyczyna**. Okap może być zablokowany przez zabezpieczenie.
  Usuń przyczynę fizyczną (przegrzanie/przeciążenie) zanim cokolwiek przełączysz.

### Krok 2 — stan logiczny vs fizyczny
- `input_select.okap_tryb` — co pokazuje (Wyłączony / Bieg I / Bieg II)?
- `sensor.shelly_okap_moc` — czy moc rośnie, gdy ustawiasz wyższy bieg?
- `cover.shelly_okap` — czy klapa jest `open`/`closed` zgodnie z trybem?
- Rozjazd (tryb = Bieg II, ale moc = 0 W) → skrypt nie dotarł do Shelly → Krok 3.

### Krok 3 — test skryptów ręcznie
- Developer Tools → Actions → uruchom kolejno:
  - `script.okap_bieg_i` → sprawdź `sensor.shelly_okap_moc`
  - `script.okap_bieg_ii` → moc powinna być wyższa
  - `script.okap_wylacz` → moc → 0, klapa się zamyka
- Skrypt działa ręcznie, ale nie z automatyzacji? → problem w `automation.wanas_zarzadzanie_okapem`
  (Traces, patrz A1 w [01-automatyzacje.md](01-automatyzacje.md)).

### Krok 4 — warstwa Shelly / rekuperator
- `switch.rekuperator_okap` (alias `switch.wanas_tryb_okap`) — czy reaguje?
- `switch.shelly2pmg4_98a3167b3980_output_0/1` = **unavailable** — jeśli to wyjście należy do
  toru okapu, to może być przyczyna „martwego" sterowania. 🔲 Zweryfikuj przynależność tego Shelly.
- Restart Shelly: w web UI urządzenia lub (jeśli wróci do stanu znanego)
  `button.shelly_okap_uruchom_ponownie` — teraz `unknown`, więc raczej przez web UI Shelly.

### Krok 5 — automatyzacja WANAS
- Settings → Automations → `automation.wanas_zarzadzanie_okapem` → włączona?
- ⋮ → Traces → na czym się zatrzymuje.
- Reload Automations (P2) jeśli ostatnio edytowana.

> Jeśli nadal nie działa → Reload integracji Shelly (P5) → restart Shelly z web UI → sprawdź
> zasilanie i połączenie sieciowe Shelly okapu.

---

## 📷 NIE DZIAŁA KAMERA

Dotyczy kamer Dahua HDW3849 (Droga, Podwórko). Garaż HDW2849 jest trwale `unavailable`.

### Krok 1 — stan encji kamery
- Developer Tools → States → `camera.hdw3849_droga_main` (lub podwórko).
- `idle` → kamera działa, problem może być tylko w wyświetlaniu (Krok 4).
- `unavailable` → brak połączenia → Krok 2.

### Krok 2 — sieć / urządzenie
- Wejdź w web UI kamery (adres IP kamery w przeglądarce). Odpowiada?
  - Nie → problem zasilania (PoE) lub sieci, nie HA. Sprawdź switch/PoE.
  - Tak → kamera żyje, problem w integracji HA → Krok 3.

### Krok 3 — Reload integracji
- Settings → Devices & Services → **Dahua** (lub odpowiednia integracja kamer) → ⋮ → **Reload**.
- Nie pomaga → Disable → Enable.

### Krok 4 — obraz nie ładuje się na dashboardzie (ale encja `idle`)
- **Najczęstsza pułapka tego systemu:** karty MUSZĄ mieć `camera_view: live`.
  `snapshot` / `camera_proxy` wcześniej powodował problemy.
- Sprawdź w YAML karty, czy jest `camera_view: live`.
- Spróbuj strumienia podrzędnego (`_sub` / `_sub_2`) — lżejszy, czasem działa gdy `_main` muli.

### Krok 5 — detekcje nie reagują (kamera widać, ale brak `human`/`vehicle`)
- Czy `switch.hdw3849_droga_smart_motion_detection` = `on`? Jeśli `off` → włącz.
- Sprawdź `binary_sensor.hdw3849_droga_video_blind` / `_video_loss` — czy obiektyw nie zasłonięty.
- Czułość AI ustawia się w **web UI kamery Dahua**, nie w HA.

### Krok 6 — kamera garażowa
- `camera.hdw2849_garaz_*` = `unavailable` — znany, trwały stan.
- Pamiętaj o **pułapce garażu**: `binary_sensor.hdw2849_garaz_*` są zamrożone w `on`
  (patrz [04-czujki-ruchu.md](04-czujki-ruchu.md)). Nie używaj ich w alertach.

> Jeśli nadal nie działa → Reload integracji kamer (P5) → restart kamery (web UI / PoE) →
> sprawdź switch PoE i okablowanie. Kamera to najczęściej problem warstwy fizycznej, nie HA.

---

## Uniwersalna checklista (zanim zawołasz pomoc samego siebie za pół roku)

```
[ ] Developer Tools → States: jaki REALNY stan ma encja?
[ ] Czy to unavailable (urządzenie/sieć) czy zły stan logiczny (HA)?
[ ] Test ręczny przez Developer Tools → Actions (omija dashboard i automatyzacje)
[ ] Traces automatyzacji: która gałąź, gdzie utyka
[ ] Reload integracji zanim zrestartujesz całe HA
[ ] Backup PRZED jakąkolwiek zmianą w configu
[ ] Web UI urządzenia (Shelly/Dahua/Mosquitto log) gdy HA pokazuje unavailable
```
