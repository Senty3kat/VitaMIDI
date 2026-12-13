# VitaMIDI

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

MIDI для PS Vita в обе стороны:

- **Vita → компьютер:** Vita как USB-MIDI клавиатура для Ableton и других DAW (приложение **VitaMIDI Controller**).
- **MIDI-клавиатура → Vita:** kernel-плагин `vitamidi.skprx` делает Vita USB-хостом для
  class-compliant MIDI-клавиатур, например M-VAVE SMK-25 (приложение **VitaMIDI Test**).

> Экспериментальный kernel-код. Ставь на свой риск. Если Vita не загружается —
> держи **L** при включении (плагины не грузятся), убери строку из `config.txt`.

## Готовые файлы для скачивания

Готовые плагины и тестовое приложение лежат в папке [`dist/`](dist/) — скачивать Actions не нужно:

- [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) — Vita как MIDI-устройство для компьютера;
- [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) — USB-хост для MIDI-клавиатуры;
- [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) — проверка клавиатуры на Vita.

Размеры и контрольные суммы — в [dist/README.md](dist/README.md).

## VitaMIDI Combo

[VitaMIDI-Combo-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.2.vpk) — приложение на основе рабочего VitaMIDI Controller. Оно умеет оба режима: Vita как MIDI-клавиатура для компьютера и MIDI-клавиатура как хост для Vita. `SELECT + SQUARE` переключает режим, `X` подключает его.

## Режим 1: Vita → Ableton (Vita как MIDI-клавиатура)

Vita подключается к компьютеру обычным USB-кабелем и видна как MIDI-устройство
**PS Vita USB** — без драйверов, на Windows, macOS и Linux. Плагин —
`psvita_usb_audio_midi.skprx` из [DS-8](https://github.com/intermynd-instruments/psvita-usb-audio-midi),
расширенный в VitaMIDI: в оригинале он передаёт только клок, здесь — ноты, CC,
pitch bend и остальные канальные сообщения в обе стороны
(подробности — `third_party/psvita-usb-audio-midi/VITAMIDI_CHANGES.md`). DS-8 с ним тоже работает.

#Если тест падает на старте, установи [VitaMIDI-Smoke-v0.4.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Smoke-v0.4.vpk) и напиши, запускается ли он.

## Установка

1. Скачай [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) из папки `dist/` (или артефакт из Actions).
2. `psvita_usb_audio_midi.skprx` положи в `ur0:tai/` и добавь под `*KERNEL` в `ur0:tai/config.txt`:
   ```
   ur0:tai/psvita_usb_audio_midi.skprx
   ```
   Если раньше стоял оригинальный плагин DS-8 с тем же именем — просто замени файл.
3. Перезагрузи Vita, установи `vitamidi_controller.vpk`.
4. В VitaShell выключи USB-режим. Плагины `vitastick` и `udcd_uvc` должны быть выключены.

### Ableton

1. Запусти **VitaMIDI Controller**, подключи кабель. Наверху должно загореться
   `CONNECTED to computer`.
2. Ableton → **Preferences → Link, Tempo & MIDI**. В списке портов у **PS Vita USB**:
   - вход (**In**): включи **Track** (и **Remote**, если хочешь назначать ручки через MIDI Map);
   - выход (**Out**): включи **Track**, если хочешь, чтобы ноты из Ableton светились на Vita.
3. Создай MIDI-дорожку с инструментом, включи мониторинг или запись — играй на экране Vita.

### Управление контроллером

| Что | Действие |
| --- | --- |
| Сенсорный экран | клавиши, до 6 пальцев; сила — по высоте нажатия (ниже — громче); палец можно вести по клавишам |
| L / R | октава вниз / вверх |
| Левый стик ←→ | pitch bend |
| Правый стик ↑ | модуляция (CC1) |
| Задняя панель | CC74 (влево-вправо), CC71 (вверх-вниз) — удобно назначить на фильтр |
| Треугольник | sustain (CC64), пока держишь |
| SELECT | MIDI-канал 1–16 |
| Круг | звук на самой Vita вкл/выкл |
| X | переподключить USB |
| Квадрат | отчёт в `ux0:data/vitamidi/controller_report.txt` |

Оранжевые клавиши — сыгранные на Vita, голубые — пришедшие из Ableton.

## Режим 2: MIDI-клавиатура → Vita (USB-хост)

### Что нужно

- Vita 1000 (мультиконнектор) с HENkaku/Ensō и taiHEN. PS TV тоже должен работать
  (у него USB-порты хостовые), Vita 2000 пока не проверялась.
- Стандартный USB-кабель Vita.
- **Питание 5 В на линию VBUS.** В режиме хоста Vita питание в кабель не подаёт.
  Варианты: Y-кабель, переходник USB-A мама–мама с подачей 5 В от зарядки,
  USB-хаб с внешним блоком питания, или питание внутри клавиатуры на её USB-разъём.
  Схема Y-кабеля: <https://github.com/isage/vita-usb-ether#hardware>

```
                 + 5 В от зарядки
                 |
  кабель Vita  VBUS ----+---- VBUS  клавиатура
               D-   ---------- D-
               D+   ---------- D+
               GND  ----+---- GND
                 |
                 - земля зарядки
```

### Установка

1. Скачай [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) из папки `dist/` (или артефакт из Actions).
2. `vitamidi.skprx` скопируй в `ur0:tai/`.
3. В `ur0:tai/config.txt` под строку `*KERNEL` добавь:
   ```
   ur0:tai/vitamidi.skprx
   ```
4. Перезагрузи Vita.
5. Установи [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) через VitaShell.

Плагин ничего не делает, пока его не попросит приложение: обычный USB
(VitaShell USB, Content Manager) работает как раньше.

### Проверка

Запусти **VitaMIDI Test**. На экране 5 шагов — зелёный квадрат значит «есть»:

1. **Plugin loaded** — плагин установлен.
2. **USB host mode** — порт переключён в режим хоста (приложение делает это само,
   X — вкл/выкл). Пока хост включён, Vita не видна компьютеру по кабелю.
3. **Device on the bus** — Vita увидела хоть какое-то USB-устройство. Если тут
   пусто — нет питания на VBUS или плохой контакт.
4. **MIDI keyboard attached** — устройство распознано как MIDI и открыто.
5. **Notes arriving** — ноты идут. Нажатые клавиши светятся оранжевым и звучат
   треугольной волной; `lat` — сколько микросекунд прошло от прихода пакета до звука.

**Квадрат** сохраняет отчёт в `ux0:data/vitamidi/report.txt` — пришли его, если
что-то не работает.

Хост теперь не включается автоматически: при запуске на экране будет `host OFF`, режим хоста включается кнопкой **X** уже внутри программы.

Для проверки отправки нажми **L1** — принятые события будут уходить обратно в клавиатуру. Кнопка **R1** отправляет фиксированную посылку: Note On, CC7, Pitch Bend, Program Change, Note Off и MIDI Clock. В отчёте и на экране видны счётчики `tx`, а также `ep_out` — ненулевой адрес означает, что у клавиатуры есть канал для приёма данных.

## Для приложений

API — `include/vitamidi.h`. Приложение линкует `libVitaMidi_stub_weak.a`
(получается при сборке) и работает без плагина, если его нет:

```c
#include "vitamidi.h"

if (vitamidiGetVersion() == VITAMIDI_API_VERSION) {
    vitamidiStart();                      /* включить хост */
    VitaMidiEvent ev[64];
    int n = vitamidiRead(ev, 64, 0);      /* забрать события, не ждать */
    /* ev[i].data[0] = 0x90 нота вкл, 0x80 выкл; data[1] нота; data[2] сила */
    VitaMidiEvent out[2];                 /* 2 стандартных MIDI-сообщения */
    /* заполнить out[0], out[1]: data[0] = статус, data[1..2] = данные */
    vitamidiWrite(out, 2);
    vitamidiStop();                       /* перед выходом */
}
```

Если приложение закрылось или упало, плагин сам выключает хост.

## Как это устроено

- Режим хоста на мультиконнекторе — `ksceUsbServMacSelect(2, 0)`, как в
  [ViXEn](https://github.com/isage/vixen) и [vita-usb-ether](https://github.com/isage/vita-usb-ether).
- Плагин регистрирует USB-драйвер (`SceUsbd`) для интерфейсов Audio / MIDIStreaming
  (класс 1, подкласс 3), читает bulk-конечную точку и разбирает 4-байтовые пакеты
  USB-MIDI 1.0 в очередь на 512 событий.
- Системный драйвер `usb_charge` снимается при первом включении хоста (как в ViXEn),
  иначе он перехватывает часть устройств.

## Сборка

Собирается в GitHub Actions (контейнер `vitasdk/vitasdk`). Локально:

```sh
cmake -S . -B build && cmake --build build
make -C tests          # тесты разбора USB-MIDI на компьютере
```

## Лицензия

MIT. Идеи и приёмы работы с USB-хостом — из ViXEn и vita-usb-ether (isage, MIT).

---

<a id="english"></a>

## English

MIDI for PS Vita in both directions:

- **Vita → computer:** the Vita acts as a USB-MIDI keyboard for Ableton and other DAWs (**VitaMIDI Controller** app).
- **MIDI keyboard → Vita:** the `vitamidi.skprx` kernel plugin turns the Vita into a USB host for
  class-compliant MIDI keyboards such as the M-VAVE SMK-25 (**VitaMIDI Test** app).

> Experimental kernel code. Use it at your own risk. If the Vita fails to boot,
> hold **L** while powering on (plugins are skipped) and remove the line from `config.txt`.

## Ready-to-download files

Ready plugins and the test app are in the [`dist/`](dist/) folder — you do not need to download Actions:

- [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) — the Vita as a MIDI device for a computer;
- [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) — USB host for a MIDI keyboard;
- [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) — keyboard test on the Vita.

Sizes and checksums are in [dist/README.md](dist/README.md).

## VitaMIDI Combo

[VitaMIDI-Combo-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.2.vpk) is based on the working VitaMIDI Controller. It supports both modes: the Vita as a MIDI keyboard for a computer, and a MIDI keyboard as a USB host for the Vita. `SELECT + SQUARE` switches the mode, `X` connects it.

## Mode 1: Vita → Ableton (Vita as a MIDI keyboard)

Connect the Vita to a computer with a regular USB cable. It appears as the
**PS Vita USB** MIDI device with no driver on Windows, macOS and Linux. The plugin is
`psvita_usb_audio_midi.skprx` from [DS-8](https://github.com/intermynd-instruments/psvita-usb-audio-midi),
extended in VitaMIDI: the original sends only clock, this version sends notes, CC,
pitch bend and other channel messages in both directions
(see `third_party/psvita-usb-audio-midi/VITAMIDI_CHANGES.md`). DS-8 also works with it.

#If the test crashes at launch, install [VitaMIDI-Smoke-v0.4.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Smoke-v0.4.vpk) and tell me whether it starts.

## Installation

1. Download [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) from `dist/` (or an Actions artifact).
2. Put `psvita_usb_audio_midi.skprx` in `ur0:tai/` and add this line under `*KERNEL` in `ur0:tai/config.txt`:
   ```
   ur0:tai/psvita_usb_audio_midi.skprx
   ```
   If the original DS-8 plugin with the same name was installed, just replace the file.
3. Reboot the Vita, install `vitamidi_controller.vpk`.
4. Turn off USB mode in VitaShell. The `vitastick` and `udcd_uvc` plugins must be disabled.

### Ableton

1. Launch **VitaMIDI Controller** and connect the cable. The top line should read
   `CONNECTED to computer`.
2. Ableton → **Preferences → Link, Tempo & MIDI**. For **PS Vita USB** in the port list:
   - input (**In**): enable **Track** (and **Remote** if you want to assign controls with MIDI Map);
   - output (**Out**): enable **Track** if you want notes from Ableton to light up on the Vita.
3. Create a MIDI track with an instrument, enable monitoring or recording, and play on the Vita screen.

### Controller controls

| Control | Action |
| --- | --- |
| Touchscreen | keys, up to 6 fingers; velocity depends on touch height (lower is louder); you can slide across keys |
| L / R | octave down / up |
| Left stick ←→ | pitch bend |
| Right stick ↑ | modulation (CC1) |
| Rear touchpad | CC74 (left-right), CC71 (up-down) — handy for a filter |
| Triangle | sustain (CC64) while held |
| SELECT | MIDI channel 1–16 |
| Circle | sound on the Vita on/off |
| X | reconnect USB |
| Square | report to `ux0:data/vitamidi/controller_report.txt` |

Orange keys are played on the Vita, blue keys came from Ableton.

## Mode 2: MIDI keyboard → Vita (USB host)

### What you need

- Vita 1000 (multi-connector) with HENkaku/Ensō and taiHEN. PS TV should also work
  (its USB ports are host ports); Vita 2000 has not been tested yet.
- Standard Vita USB cable.
- **5 V on the VBUS line.** In host mode the Vita does not power the bus.
  Options: a Y-cable, a USB-A female-to-female adapter with 5 V from a charger,
  a powered USB hub, or power inside the keyboard on its USB port.
  Y-cable diagram: <https://github.com/isage/vita-usb-ether#hardware>

```
                  + 5 V from charger
                  |
  Vita cable   VBUS ----+---- VBUS  keyboard
                D-   ---------- D-
                D+   ---------- D+
                GND  ----+---- GND
                  |
                  - charger ground
```

### Installation

1. Download [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) from `dist/` (or an Actions artifact).
2. Copy `vitamidi.skprx` to `ur0:tai/`.
3. Add this line under `*KERNEL` in `ur0:tai/config.txt`:
   ```
   ur0:tai/vitamidi.skprx
   ```
4. Reboot the Vita.
5. Install [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) with VitaShell.

The plugin does nothing until an app requests it: regular USB
(VitaShell USB, Content Manager) works as before.

### Test

Launch **VitaMIDI Test**. There are 5 steps on screen; a green square means "yes":

1. **Plugin loaded** — the plugin is installed.
2. **USB host mode** — the port has switched to host mode (the app does this itself,
   X toggles it). While the host is on, the Vita is not visible to a computer over USB.
3. **Device on the bus** — the Vita saw at least one USB device. If this is empty,
   there is no power on VBUS or the contact is poor.
4. **MIDI keyboard attached** — the device was recognized as MIDI and opened.
5. **Notes arriving** — notes are coming in. Pressed keys light up orange and play
   a triangle wave; `lat` is the number of microseconds from packet arrival to sound.

**Square** saves a report to `ux0:data/vitamidi/report.txt` — send it if something
does not work.

The host is no longer enabled automatically: startup shows `host OFF`, and the host mode is enabled with **X** inside the app.

To test sending, press **L1**: received events are echoed back to the keyboard. **R1** sends a fixed burst: Note On, CC7, Pitch Bend, Program Change, Note Off and MIDI Clock. The report and the screen show `tx` counters and `ep_out`; a nonzero `ep_out` means the keyboard has an endpoint for receiving data.

## For applications

The API is `include/vitamidi.h`. An app links `libVitaMidi_stub_weak.a`
(produced by the build) and works without the plugin if it is not installed:

```c
#include "vitamidi.h"

if (vitamidiGetVersion() == VITAMIDI_API_VERSION) {
    vitamidiStart();                      /* enable host mode */
    VitaMidiEvent ev[64];
    int n = vitamidiRead(ev, 64, 0);      /* fetch events, do not wait */
    /* ev[i].data[0] = 0x90 note on, 0x80 note off; data[1] note; data[2] velocity */
    VitaMidiEvent out[2];                 /* two standard MIDI messages */
    /* fill out[0], out[1]: data[0] = status, data[1..2] = data */
    vitamidiWrite(out, 2);
    vitamidiStop();                       /* before exit */
}
```

If the app closes or crashes, the plugin turns the host off itself.

## How it works

- Host mode on the multi-connector uses `ksceUsbServMacSelect(2, 0)`, as in
  [ViXEn](https://github.com/isage/vixen) and [vita-usb-ether](https://github.com/isage/vita-usb-ether).
- The plugin registers a USB driver (`SceUsbd`) for Audio / MIDIStreaming interfaces
  (class 1, subclass 3), reads the bulk endpoint and parses 4-byte USB-MIDI 1.0
  packets into a 512-event queue.
- The system `usb_charge` driver is unloaded when the host is first enabled (as in ViXEn),
  otherwise it intercepts some devices.

## Building

Built in GitHub Actions (container `vitasdk/vitasdk`). Locally:

```sh
cmake -S . -B build && cmake --build build
make -C tests          # USB-MIDI parsing tests on the computer
```

## License

MIT. USB host ideas and techniques come from ViXEn and vita-usb-ether (isage, MIT).
