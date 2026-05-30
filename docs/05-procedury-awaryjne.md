# 05 — Procedury awaryjne

> Ogólne procedury naprawcze. Dla konkretnego objawu („nie działa światło/MQTT/WANAS/kamera")
> patrz [06-troubleshooting.md](06-troubleshooting.md). Tutaj są „twarde" operacje: restarty,
> backup, restore.

---

## Złota zasada kolejności

Idź od **najmniej inwazyjnego** do najbardziej:

```
1. Reload encji/integracji  (nic nie gubisz, sekundy)
2. Restart pojedynczego add-onu / integracji  (lokalne)
3. Restart HA Core  (cały HA na ~1 min)
4. Restart Supervisora  (zarządzanie add-onami)
5. Reboot Host / VM  (ostateczność)
6. Restore z backupu  (gdy konfiguracja rozjechana)
```

Nigdy nie zaczynaj od reboota hosta, jeśli wystarczy reload integracji.

---

## P1. Backup PRZED każdą zmianą

**Zawsze przed grzebaniem w automatyzacjach / configu:**

1. Settings → System → **Backups** → **Create backup**.
2. Nazwij sensownie, np. `przed-zmiana-okap-2026-05`.
3. Poczekaj na zakończenie (zobacz `sensor.backup_backup_manager_state` → wróci do `idle`).

> 🔲 Uwaga: `sensor.backup_last_successful_automatic_backup` jest `unknown` — to znaczy, że
> **automatyczne backupy mogą nie działać**. Nie polegaj na nich. Rób backup ręcznie przed zmianą.
> Naprawa automatycznych backupów: Settings → System → Backups → skonfiguruj harmonogram + lokalizację.

---

## P2. Reload bez restartu (najpierw to)

Wiele rzeczy da się przeładować bez restartu całego HA:

- **Automatyzacje:** Developer Tools → YAML → **Reload Automations**.
- **Skrypty:** Developer Tools → YAML → **Reload Scripts**.
- **Helpery (input_*)**: Developer Tools → YAML → **Reload Input ...**.
- **KNX:** Developer Tools → YAML → **Reload KNX** (jeśli dostępne) lub przez integrację.
- **Cała konfiguracja YAML (sprawdzenie):** Developer Tools → YAML → **Check Configuration**
  (rób ZAWSZE przed restartem, wyłapie błędy składni).

---

## P3. Restart HA Core

Gdy reload nie pomógł, a problem jest w samym HA (nie w urządzeniu):

1. **Check Configuration** najpierw (Developer Tools → YAML). Jeśli są błędy — NIE restartuj,
   napraw błędy, inaczej HA może nie wstać.
2. Settings → System → ⋮ (prawy góra) → **Restart Home Assistant** → **Restart Core**.
3. Czeka ~30–60 s. Dashboard się rozłączy i wróci.

---

## P4. Restart brokera MQTT (Mosquitto)

Gdy MQTT „nie chodzi" (patrz też [06-troubleshooting.md](06-troubleshooting.md)):

1. Settings → Add-ons → **Mosquitto broker**.
2. Zakładka **Info** → **Restart**.
3. Sprawdź zakładkę **Log** — czy broker wstał bez błędów (szukaj `mosquitto version ... starting`).
4. Po restarcie brokera zrestartuj też integrację MQTT w HA, jeśli klienci się nie podłączyli:
   Settings → Devices & Services → MQTT → ⋮ → **Reload**.

---

## P5. Restart pojedynczej integracji

Gdy psuje się jedno urządzenie/grupa (np. wszystkie kamery Dahua albo NIBE):

1. Settings → Devices & Services.
2. Znajdź integrację (np. „Dahua", „Nibe", „KNX", „Shelly").
3. ⋮ → **Reload**. Jeśli nie pomaga → ⋮ → **Disable**, poczekaj, **Enable**.

> To resetuje połączenie bez ruszania reszty HA. Bezpieczniejsze niż restart Core.

---

## P6. Restart Supervisora

Gdy add-ony się dziwnie zachowują, nie da się ich zatrzymać/uruchomić:

1. Settings → System → ⋮ → **Restart Home Assistant** → **Restart Supervisor**.
2. To NIE restartuje hosta — tylko warstwę zarządzania add-onami.

---

## P7. Reboot hosta / VM (ostateczność)

Gdy nic powyżej nie działa, HA nie odpowiada, add-ony wiszą:

1. Settings → System → ⋮ → **Restart Home Assistant** → **Reboot System** (reboot całego HAOS).
2. Jeśli interfejs w ogóle nie odpowiada — reboot z poziomu **hypervisora VM** (panel maszyny
   wirtualnej: zatrzymaj/uruchom VM). To jak wyciągnięcie wtyczki — używaj tylko gdy musisz.
3. Po starcie sprawdź, czy wszystkie integracje wstały (Settings → Devices & Services — brak
   czerwonych „retrying").

---

## P8. Restore z backupu

Gdy zmiana popsuła konfigurację nie do odkręcenia ręcznie:

1. Settings → System → **Backups**.
2. Wybierz backup sprzed zmiany (stąd ważne nazewnictwo z P1).
3. **Restore** → wybierz pełny lub częściowy (np. tylko automatyzacje).
4. HA zrestartuje się i wróci do stanu z backupu.

> Częściowy restore (tylko `automations.yaml`/`scripts.yaml`) jest bezpieczniejszy niż pełny,
> jeśli problem dotyczy tylko automatyzacji — nie cofniesz przy okazji innych zmian.

---

## P9. Aktualizacje — bezpieczna kolejność

Gdy `update.home_assistant_core_update` = on (jak teraz):

1. **Backup najpierw** (P1).
2. Przeczytaj release notes (link w karcie update) — szukaj „breaking changes".
3. Aktualizuj w kolejności: **Core → OS → Supervisor**, nie wszystko naraz.
4. Add-ony (Mosquitto, HACS, itp.) aktualizuj osobno, po sprawdzeniu, że Core wstał.
5. Po każdej aktualizacji: Developer Tools → Check Configuration + przejrzyj dashboard.

---

## Szybka ściąga (telefon o 23:00)

| Objaw | Pierwszy ruch |
|-------|---------------|
| Jedna automatyzacja głupieje | Reload Automations (P2) |
| Jedno urządzenie znikło | Reload integracji (P5) |
| MQTT milczy | Restart Mosquitto (P4) |
| Cały HA muli | Restart Core (P3) |
| Add-ony wiszą | Restart Supervisor (P6) |
| HA nie odpowiada wcale | Reboot VM (P7) |
| Po zmianie wszystko się sypie | Restore z backupu (P8) |
