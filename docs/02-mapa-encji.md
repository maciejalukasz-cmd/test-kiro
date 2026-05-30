# 02 — Mapa encji Home Assistant

> Pełna mapa encji pogrupowana wg obszaru systemu. Wartości przykładowe pochodzą z momentu
> inwentaryzacji — traktuj je jako rząd wielkości, nie aktualny odczyt.
>
> Legenda statusu: ✅ działa · ⚠️ problematyczne · 💀 `unavailable`/`unknown` (nie używać w głównych widokach)

---

## 1. Pogoda i warunki

| Encja | Przyjazna nazwa | Status | Uwagi |
|-------|-----------------|--------|-------|
| `weather.forecast_pogoda` | Forecast Pogoda | ✅ | Główne źródło pogody na dashboardzie |
| `weather.forecast_dom` | Forecast Dom | ✅ | Alternatywa do porównania A/B |
| `sensor.czujka_tuya_temperatura` | Temp. salon (~22.4°C) | ✅ | Czujka Tuya |
| `sensor.czujka_tuya_wilgotnosc` | Wilg. salon (~53%) | ✅ | Czujka Tuya |
| `sensor.czujka_tuya_bateria` | Bateria czujki Tuya (100%) | ✅ | |
| `sensor.nibe_..._current_outdoor_temperature_bt1` | Temp. zewnętrzna (~10.3°C) | ✅ | Faktyczny pomiar przy domu (z NIBE) |
| `sensor.sonoff_temperatura` | Temp. sypialnia | 💀 | unavailable — nie używać |
| `sensor.sonoff_wilgotnosc` | Wilg. sypialnia | 💀 | unavailable — nie używać |
| `sensor.sonoff_bateria` | Bateria Sonoff | 💀 | unavailable |

> Temperatury KNX (18 czujników pokojowych) — patrz osobny plik [03-knx-adresy.md](03-knx-adresy.md).

---

## 2. Kuchnia / okap / WANAS / Shelly

| Encja | Przyjazna nazwa | Status | Uwagi |
|-------|-----------------|--------|-------|
| `automation.wanas_zarzadzanie_okapem` | WANAS: Okap | ✅ | Patrz [01-automatyzacje.md](01-automatyzacje.md) A1 |
| `input_select.okap_tryb` | Tryb okapu | ✅ | Wyłączony / Bieg I / Bieg II |
| `script.okap_bieg_i` | Okap Bieg I | ✅ | |
| `script.okap_bieg_ii` | Okap Bieg II | ✅ | |
| `script.okap_wylacz` | Okap Wyłącz | ✅ | |
| `sensor.shelly_okap_moc` | Moc okapu (W) | ✅ | ~0 W w spoczynku |
| `sensor.shelly_okap_energia` | Energia okapu (kWh) | ✅ | ~0.003 kWh |
| `switch.rekuperator_okap` | Tryb okap (rekuperator) | ✅ | alias `switch.wanas_tryb_okap` |
| `cover.shelly_okap` | Klapa okapu (Okap-Kuchnia) | ✅ | open/closed |
| `binary_sensor.shelly_okap_wejscie_0` | Wejście styk 0 | ✅ | Diagnostyka — do Diag |
| `binary_sensor.shelly_okap_wejscie_1` | Wejście styk 1 | ✅ | Diagnostyka — do Diag |
| `binary_sensor.rekuperator_okap_wejscie_0` | Wejście rekuperatora 0 | ✅ | Diagnostyka — do Diag |
| `binary_sensor.shelly_okap_przegrzanie` | Przegrzanie | ✅ | **Alarm P0 gdy on** |
| `binary_sensor.shelly_okap_przeciazenie_mocowe` | Przeciążenie mocowe | ✅ | **Alarm P0 gdy on** |
| `binary_sensor.shelly_okap_przeciazenie_pradowe` | Przeciążenie prądowe | ✅ | **Alarm P0 gdy on** |
| `binary_sensor.shelly_okap_przepiecie` | Przepięcie | ✅ | **Alarm P0 gdy on** |
| `update.shelly_okap_firmware` | Firmware Shelly okap | ✅ | off (brak update) |
| `update.rekuperator_okap_firmware` | Firmware rekuperator | ✅ | off |
| `button.shelly_okap_uruchom_ponownie` | Restart Shelly okap | 💀 | unknown |
| `button.rekuperator_okap_uruchom_ponownie` | Restart rekuperator | 💀 | unknown |
| `switch.shelly2pmg4_98a3167b3980_output_0` | Shelly 2PM g4 wyjście 0 | 💀 | unavailable |
| `switch.shelly2pmg4_98a3167b3980_output_1` | Shelly 2PM g4 wyjście 1 | 💀 | unavailable |

---

## 3. Kamery / Dahua / detekcje

### Kamery — strumienie live (✅)
| Encja | Uwagi |
|-------|-------|
| `camera.hdw3849_droga_main` | HDW3849 Droga — strumień główny |
| `camera.hdw3849_droga_sub` | strumień podrzędny |
| `camera.hdw3849_droga_sub_2` | strumień podrzędny 2 |
| `camera.hdw3849_podworko_main` | HDW3849 Podwórko — strumień główny |
| `camera.hdw3849_podworko_sub` | strumień podrzędny |
| `camera.hdw3849_podworko_sub_2` | strumień podrzędny 2 |

> Karty kamer MUSZĄ używać `camera_view: live` — `snapshot`/`camera_proxy` powodował problemy.

### Kamery garażowe (💀 unavailable — NIE używać)
| Encja |
|-------|
| `camera.hdw2849_garaz_main`, `camera.hdw2849_garaz_sub` |
| `light.hdw2849_garaz_illuminator`, `light.hdw2849_garaz_infrared` |
| `switch.hdw2849_garaz_motion_detection`, `switch.hdw2849_garaz_smart_motion_detection` |

### Detekcje — Droga / Podwórko (✅)
Każda kamera ma komplet: `smart_motion_human`, `smart_motion_vehicle`, `motion_alarm`,
`cross_region_detection`, `cross_line_alarm`, `alarm_local`, `video_blind`, `video_loss`.

Prefiksy: `binary_sensor.hdw3849_droga_*` oraz `binary_sensor.hdw3849_podworko_*`.

### Detekcje garaż (⚠️ ZAMROŻONE w `on`)
| Encja | Problem |
|-------|---------|
| `binary_sensor.hdw2849_garaz_motion_alarm` | `on`, ale kamera unavailable — **fałszywy alarm** |
| `binary_sensor.hdw2849_garaz_smart_motion_human` | `on`, ale kamera unavailable — **fałszywy alarm** |

> Nie używać w alertach — dałyby fałszywe P0. Patrz [04-czujki-ruchu.md](04-czujki-ruchu.md).

### Światła i przełączniki Dahua (✅)
| Encja | Funkcja |
|-------|---------|
| `light.hdw3849_droga_illuminator` | Doświetlacz IR Droga |
| `light.hdw3849_droga_security_light` | Światło ostrzegawcze Droga |
| `light.hdw3849_podworko_illuminator` | Doświetlacz IR Podwórko |
| `light.hdw3849_podworko_security_light` | Światło ostrzegawcze Podwórko |
| `switch.hdw3849_droga_motion_detection` | Detekcja ruchu Droga (on) |
| `switch.hdw3849_droga_smart_motion_detection` | Smart detekcja Droga (on) |
| `switch.hdw3849_droga_siren` | Syrena Droga (off) |
| `switch.hdw3849_podworko_motion_detection` | Detekcja ruchu Podwórko (on) |
| `switch.hdw3849_podworko_smart_motion_detection` | Smart detekcja Podwórko (on) |
| `switch.hdw3849_podworko_siren` | Syrena Podwórko (off) |

---

## 4. MQTT / ComfortClick

| Zasób | Wartość |
|-------|---------|
| Broker | `core-mosquitto` (add-on) |
| Topic testowy | `comfortclick/droga/human` |
| Payload | `ON` / `OFF` |
| Automatyzacja-most | `automation.droga_dahua_human_motion_do_comfortclick_mqtt` |
| Status ComfortClick | 🔲 jeszcze NIE podłączony |

> Brak osobnych encji MQTT w HA — komunikacja idzie bezpośrednio przez broker. Szczegóły:
> [04-czujki-ruchu.md](04-czujki-ruchu.md).

---

## 5. NIBE / pompa ciepła

> Pełny obraz na dashboardzie w widoku **NIBE**. Prefiks: `..._nibe_s1156_13_em_3x400v_...`

### Status / krytyczne
| Encja | Nazwa | Uwagi |
|-------|-------|-------|
| `binary_sensor.nibe_..._alarm` | Alarm | **P0 gdy on** |
| `binary_sensor.nibe_..._lacznosc` | Łączność | **P0 gdy off** |
| `binary_sensor.nibe_..._pump_heating_medium_gp1` | Pompa GP1 (status) | on |
| `binary_sensor.nibe_..._pump_brine_gp2` | Pompa GP2 (status) | off |

### Temperatury
| Encja | Nazwa | Wartość |
|-------|-------|---------|
| `sensor.nibe_..._current_outdoor_temperature_bt1` | Temp. zewn. BT1 | ~10.3°C |
| `sensor.nibe_..._average_temperature_bt1` | Średnia BT1 | ~14.3°C |
| `sensor.nibe_..._hot_water_temperature` | CWU | ~48.0°C |
| `sensor.nibe_..._hot_water_charging_bt6` | CWU ładowanie BT6 | ~48.4°C |
| `sensor.nibe_..._brine_in_bt10` | Brine in BT10 | ~15.1°C |
| `sensor.nibe_..._brine_out_bt11` | Brine out BT11 | ~13.8°C |
| `sensor.nibe_..._supply_line_bt2` | Supply BT2 | ~22.0°C |
| `sensor.nibe_..._return_line_bt3` | Return BT3 | ~22.0°C |

### Moc / energia / pompy
| Encja | Nazwa | Wartość |
|-------|-------|---------|
| `sensor.nibe_..._current_compressor_frequency` | Częstotliwość sprężarki | ~0.0 Hz |
| `sensor.nibe_..._instantaneous_used_power` | Moc chwilowa | ~24 W |
| `sensor.nibe_..._system_power_consumption` | Pobór systemu | ~0.1 kW |
| `sensor.nibe_..._energy_log_current_power_consumption` | Log poboru | ~0.01 kW |
| `sensor.nibe_..._tot_consumption` | Zużycie łączne | ~4383 kWh |
| `sensor.nibe_..._tot_production` | Produkcja łączna | ~27147 kWh |
| `sensor.nibe_..._heating_medium_pump_speed_gp1` | Prędkość GP1 | ~30% |
| `sensor.nibe_..._brine_pump_speed_gp2` | Prędkość GP2 | ~0% |

### Sterowanie (⚠️ używać ostrożnie)
| Encja | Nazwa |
|-------|-------|
| `switch.nibe_..._more_hot_water` | Więcej CWU |
| `switch.nibe_..._quick_water_heating` | Szybkie grzanie CWU |
| `switch.nibe_..._smart_control` | Smart control |
| `update.nibe_..._firmware` | Firmware NIBE |

---

## 6. Monitoring / system

| Encja | Nazwa | Status |
|-------|-------|--------|
| `automation.uptime_kuma_webhook` | Uptime webhook | ⚠️ DO USUNIĘCIA (patrz A3) |
| `input_boolean.uptime_alert_aktywny` | Uptime alert aktywny | ⚠️ DO USUNIĘCIA |
| `input_text.uptime_ostatni_alert` | Uptime ostatni alert | ⚠️ DO USUNIĘCIA |
| `sensor.backup_backup_manager_state` | Stan backup managera | ✅ idle |
| `sensor.backup_last_attempted_automatic_backup` | Ostatni próbny backup | 💀 unknown |
| `sensor.backup_last_successful_automatic_backup` | Ostatni udany backup | 💀 unknown |
| `sensor.backup_next_scheduled_automatic_backup` | Następny backup | 💀 unknown |
| `update.home_assistant_core_update` | HA Core update | ✅ on (dostępna) |
| `update.home_assistant_operating_system_update` | HA OS update | ✅ off |
| `update.home_assistant_supervisor_update` | Supervisor update | ✅ off |
| `update.mosquitto_broker_update` | Mosquitto update | ✅ off |
| `update.hacs_update` | HACS update | ✅ off |
| `update.file_editor_update` | File editor update | ✅ off |
| `update.terminal_ssh_update` | Terminal & SSH update | ✅ off |

---

## 7. Media

| Encja | Nazwa | Status |
|-------|-------|--------|
| `media_player.kuchnia` | Kuchnia | ✅ playing |
| `media_player.wiim_ultra` | WiiM Ultra | ✅ off |
| `media_player.tcl_smart_tv` | TCL Smart TV | 💀 unavailable — nie używać |

---

## 8. Baterie (niskie priorytety — do widoku technicznego)

| Encja | Nazwa | Wartość |
|-------|-------|---------|
| `sensor.czujka_tuya_bateria` | Bateria czujki Tuya | 100% |
| `sensor.s23u_battery_level` | Bateria S23U | 37% |
| `sensor.tablet_huawei_battery_level` | Bateria tabletu Huawei | 100% |

---

## 9. Encje martwe / problematyczne — zbiorczo (💀)

Nie używać w głównych widokach. Trafiają wyłącznie do widoku **Diag**.

```
button.czujka_tuya_zidentyfikuj            unknown
button.rekuperator_okap_uruchom_ponownie   unknown
button.shelly_okap_uruchom_ponownie        unknown
button.sonoff_zidentyfikuj                 unavailable
camera.hdw2849_garaz_main                   unavailable
camera.hdw2849_garaz_sub                    unavailable
light.hdw2849_garaz_illuminator             unavailable
light.hdw2849_garaz_infrared                unavailable
media_player.tcl_smart_tv                   unavailable
sensor.backup_last_attempted_automatic_backup    unknown
sensor.backup_last_successful_automatic_backup   unknown
sensor.backup_next_scheduled_automatic_backup    unknown
sensor.sonoff_bateria                       unavailable
sensor.sonoff_temperatura                   unavailable
sensor.sonoff_wilgotnosc                    unavailable
switch.hdw2849_garaz_motion_detection       unavailable
switch.hdw2849_garaz_smart_motion_detection unavailable
switch.shelly2pmg4_98a3167b3980_output_0    unavailable
switch.shelly2pmg4_98a3167b3980_output_1    unavailable
update.czujka_tuya_firmware                 unknown
update.sonoff_firmware                      unavailable
```

> Zasada: Diag to **poczekalnia, nie cmentarz**. Po naprawie encja wraca do właściwego widoku.
