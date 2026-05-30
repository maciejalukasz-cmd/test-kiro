# 03 — KNX: czujniki temperatur i adresy grupowe

> ⚠️ **NAJWAŻNIEJSZE OSTRZEŻENIE TEGO PLIKU**
>
> Kolumna **„Adres grupowy KNX (GA)"** jest **PUSTA i do uzupełnienia**. Adresów GA (format
> `a/b/c`, np. `3/2/15`) **NIE da się odczytać z `entity_id`**. Trzeba je wyciągnąć z:
> - projektu **ETS** (plik `.knxproj`), albo
> - pliku `knx.yaml` w `/config`, albo
> - integracji KNX w UI (Settings → Devices & Services → KNX).
>
> **Nie wpisuj zgadywanych adresów.** Wysłanie telegramu na zły GA może przełączyć nie to
> urządzenie, co trzeba.

---

## Schemat nazewnictwa (HIPOTEZA — do potwierdzenia)

`entity_id` mają sufiks typu `_1_02`, `_0_10`. **Hipoteza** (nie fakt):

```
sensor.temperatura_<pomieszczenie>_<piętro>_<nr_pomieszczenia>
                                    └─ 1 = piętro,  0 = parter (prawdopodobnie)
```

To tylko domysł na podstawie podziału, który sam podałeś (piętro vs parter). **Nie jest to
adres KNX.** `sensor.temperatura_jadalnia` w ogóle nie ma sufiksu — co tę hipotezę osłabia.
Potraktuj sufiks jako etykietę pomocniczą, nie jako GA.

---

## PIĘTRO — czujniki temperatury

| entity_id | Przyjazna nazwa | Adres grupowy KNX (GA) |
|-----------|-----------------|------------------------|
| `sensor.temperatura_pokoj_2_1_02` | Sypialnia rodziców | 🔲 do uzupełnienia |
| `sensor.temperatura_pokoj_3_1_03` | Pokój Tomka | 🔲 do uzupełnienia |
| `sensor.temperatura_pokoj_1_1_06` | Pokój po lewej | 🔲 do uzupełnienia |
| `sensor.temperatura_pokoj_4_1_07` | Pokój po prawej | 🔲 do uzupełnienia |
| `sensor.temperatura_pralnia_1_05` | Korytarz góra | 🔲 do uzupełnienia |
| `sensor.temperatura_lazienka_pietro_1_08` | Łazienka góra | 🔲 do uzupełnienia |

> Uwaga: `..._pralnia_1_05` ma przyjazną nazwę „Korytarz góra" — entity_id mówi „pralnia".
> To rozbieżność do zapamiętania (encja nazwana po dawnej funkcji pomieszczenia).

## PARTER — czujniki temperatury

| entity_id | Przyjazna nazwa | Adres grupowy KNX (GA) |
|-----------|-----------------|------------------------|
| `sensor.temperatura_wiatrolap_0_01` | Wiatrołap | 🔲 do uzupełnienia |
| `sensor.temperatura_gabinet_0_03` | Gabinet | 🔲 do uzupełnienia |
| `sensor.temperatura_goscinny_0_05` | Pokój gościnny | 🔲 do uzupełnienia |
| `sensor.temperatura_lazienka_0_06` | Łazienka gościnna | 🔲 do uzupełnienia |
| `sensor.temperatura_salon_d_0_07` | Salon D | 🔲 do uzupełnienia |
| `sensor.temperatura_salon_e_0_07` | Salon E | 🔲 do uzupełnienia |
| `sensor.temperatura_kuchnia_0_10` | Kuchnia brudna | 🔲 do uzupełnienia |
| `sensor.temperatura_lazienka_0_12` | Łazienka robocza | 🔲 do uzupełnienia |
| `sensor.temperatura_pomieszczenie_techniczne_0_13` | Pomieszczenie techniczne | 🔲 do uzupełnienia |
| `sensor.temperatura_garaz_0_16` | Garaż | 🔲 do uzupełnienia |
| `sensor.temperatura_kotlownia_gosp_0_17` | Kotłownia / gospodarcze | 🔲 do uzupełnienia |
| `sensor.temperatura_jadalnia` | Łącznik | 🔲 do uzupełnienia |

### Uwagi do parteru
- **Salon D i Salon E** mają ten sam sufiks `_0_07` → najprawdopodobniej **dwa czujniki w jednym
  pomieszczeniu (Salon)**, nie dwa osobne pokoje. Na dashboardzie warto je grupować.
- `sensor.temperatura_jadalnia` → przyjazna nazwa „Łącznik". entity_id mówi „jadalnia". Kolejna
  rozbieżność nazwa-vs-entity_id.
- „Kuchnia brudna" (`_kuchnia_0_10`) to inne pomieszczenie niż kuchnia z okapem/mediami w innych
  częściach systemu — nie pomylić przy automatyzacjach.

---

## Jak uzupełnić adresy GA (instrukcja)

### Wariant 1 — KNX konfigurowany przez `knx.yaml`
1. SSH / File editor → otwórz `/config/knx.yaml` (lub plik dołączany przez `knx: !include ...`).
2. Znajdź sekcję `sensor:` z `type: temperature`.
3. Dla każdej pozycji odczytaj `state_address` lub `group_address` — to jest GA. Wpisz do tabeli.

Przykład wpisu KNX YAML (poglądowy):
```yaml
knx:
  sensor:
    - name: "temperatura_salon_d_0_07"
      type: temperature
      state_address: "3/2/7"   # <-- TO jest adres GA do tabeli
```

### Wariant 2 — KNX przez UI (integracja w Devices & Services)
1. Settings → Devices & Services → **KNX** → Configure / Entities.
2. Wejdź w encję, odczytaj skonfigurowany Group Address.

### Wariant 3 — z projektu ETS (źródło prawdy)
1. Otwórz `.knxproj` w ETS.
2. Group Addresses → znajdź gałąź temperatur.
3. Przepisz GA dla każdego pomieszczenia. To jest najbardziej wiarygodne źródło.

---

## Po uzupełnieniu — weryfikacja

Dla 2–3 losowych czujników:
1. Developer Tools → States → znajdź `sensor.temperatura_...` → zapamiętaj wartość.
2. W ETS (Group Monitor) lub przez `knx.telegram` w HA sprawdź, czy telegram z danego GA
   niesie tę samą wartość.
3. Jeśli się zgadza — adres poprawny. Jeśli nie — masz przesunięcie w mapowaniu.
