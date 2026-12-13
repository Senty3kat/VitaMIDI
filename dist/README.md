# Готовые файлы VitaMIDI / VitaMIDI ready files

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

Файлы собраны GitHub Actions, запуск `49129966581`, коммит `c0b69d5`. Релиз не создаётся.

| Файл | Размер, байт | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi_usbfix.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi_usbfix.skprx) | 9302 | `03B47DBB53457ACB7A97F506B5628B8E0D1C052E4A024A7886C50BE2E7D49154` |
| [VitaMIDI-Combo-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.3.vpk) | 82029 | `5083545240BA31450ACF5AB9EFAB7490304A3D1489820BBB01A8BE0D7D28ACDB` |

`vitamidi_usbfix.skprx` — новая версия хоста: USB возвращается системе при уходе в сон и при закрытии приложения. Скопируйте его в `ur0:tai/vitamidi.skprx` (перезаписав старый файл) и перезагрузите Vita.

## Что куда ставить

- `psvita_usb_audio_midi.skprx` — режим «Vita → компьютер». В `ur0:tai/`, строка под `*KERNEL`.
- `vitamidi_usbfix.skprx` — режим «MIDI-клавиатура → Vita», USB-хост. В `ur0:tai/` под именем `vitamidi.skprx`, строка под `*KERNEL`.
- `VitaMIDI-Combo-v0.3.vpk` — приложение на основе рабочего VitaMIDI Controller, ставится через VitaShell.

---

<a id="english"></a>

## English

Files were built by GitHub Actions, run `49129966581`, commit `c0b69d5`. No release is created.

| File | Size, bytes | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi_usbfix.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi_usbfix.skprx) | 9302 | `03B47DBB53457ACB7A97F506B5628B8E0D1C052E4A024A7886C50BE2E7D49154` |
| [VitaMIDI-Combo-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.3.vpk) | 82029 | `5083545240BA31450ACF5AB9EFAB7490304A3D1489820BBB01A8BE0D7D28ACDB` |

`vitamidi_usbfix.skprx` is the new host build: USB is given back on suspend and on process exit. Copy it to `ur0:tai/vitamidi.skprx` (overwriting the old file) and reboot the Vita.

## Where to put them

- `psvita_usb_audio_midi.skprx` — Vita → computer mode. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `vitamidi_usbfix.skprx` — MIDI keyboard → Vita mode. Copy it to `ur0:tai/` as `vitamidi.skprx` and add the line under `*KERNEL`.
- `VitaMIDI-Combo-v0.3.vpk` — app based on the working VitaMIDI Controller, install it with VitaShell.
