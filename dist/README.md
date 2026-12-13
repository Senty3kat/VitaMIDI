# Готовые файлы VitaMIDI / VitaMIDI ready files

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

В папке только нужные файлы: два kernel-плагина и приложение VitaMIDI Combo. Релиз не создаётся.

| Файл | Размер, байт | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Combo-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.3.vpk) | 82029 | `5083545240BA31450ACF5AB9EFAB7490304A3D1489820BBB01A8BE0D7D28ACDB` |

Combo v0.3 логирует все входящие MIDI-события, показывает PITCH и CC и применяет питч и мод к звуку.

## Что куда ставить

- `psvita_usb_audio_midi.skprx` — режим «Vita → компьютер». В `ur0:tai/`, строка под `*KERNEL`.
- `vitamidi.skprx` — режим «MIDI-клавиатура → Vita», USB-хост. В `ur0:tai/`, строка под `*KERNEL`.
- `VitaMIDI-Combo-v0.3.vpk` — приложение на основе рабочего VitaMIDI Controller, ставится через VitaShell.

`SELECT + SQUARE` переключает режим, `X` подключает его. Для хоста нужна внешняя подача 5 В на VBUS.

---

<a id="english"></a>

## English

Only the needed files are here: two kernel plugins and the VitaMIDI Combo app. No release is created.

| File | Size, bytes | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Combo-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.3.vpk) | 82029 | `5083545240BA31450ACF5AB9EFAB7490304A3D1489820BBB01A8BE0D7D28ACDB` |

Combo v0.3 logs all incoming MIDI events, shows PITCH and CC, and applies pitch and mod to the sound.

## Where to put them

- `psvita_usb_audio_midi.skprx` — Vita → computer mode. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `vitamidi.skprx` — MIDI keyboard → Vita mode, USB host. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `VitaMIDI-Combo-v0.3.vpk` — app based on the working VitaMIDI Controller, install it with VitaShell.

`SELECT + SQUARE` switches the mode, `X` connects it. The host mode needs external 5 V power on VBUS.
