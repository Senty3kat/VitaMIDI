# Готовые файлы VitaMIDI / VitaMIDI ready files

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

Файлы собраны GitHub Actions, запуск `49119404720`, коммит `af95bed`. Релиз не создаётся.

| Файл | Размер, байт | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Combo-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.2.vpk) | 81697 | `BCCFE7FA2DCC63DC108B50124029BB9E6D49A0CA336D89F41135A914C816D35D` |
| [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) | 77137 | `6D71CA902B9A4446A69490C59F2EEDA9E6097AAAE76899BAEB7EB99666B1DDA5` |
| [VitaMIDI-Smoke-v0.4.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Smoke-v0.4.vpk) | 76193 | `97A4F212A454664131E3D75FA9FF3ADC3DE71BBDEF66213D2FCF7AB68C5B7F72` |

**VitaMIDI Combo v0.2** сделан на основе рабочего VitaMIDI Controller. Он умеет оба режима: Vita → компьютер и MIDI-клавиатура → Vita. При запуске ничего не подключает автоматически.

## Управление

- `SELECT + SQUARE` — переключить режим;
- `X` — подключить или отключить выбранный режим;
- остальные кнопки остались от Controller: L/R октава, Triangle sustain, SELECT канал, Circle синтезатор, Square отчёт, START выход.

Режим «клавиатура → Vita» требует внешнего питания 5 В на VBUS.

---

<a id="english"></a>

## English

Files were built by GitHub Actions, run `49119404720`, commit `af95bed`. No release is created.

| File | Size, bytes | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Combo-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Combo-v0.2.vpk) | 81697 | `BCCFE7FA2DCC63DC108B50124029BB9E6D49A0CA336D89F41135A914C816D35D` |
| [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) | 77137 | `6D71CA902B9A4446A69490C59F2EEDA9E6097AAAE76899BAEB7EB99666B1DDA5` |
| [VitaMIDI-Smoke-v0.4.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Smoke-v0.4.vpk) | 76193 | `97A4F212A454664131E3D75FA9FF3ADC3DE71BBDEF66213D2FCF7AB68C5B7F72` |

**VitaMIDI Combo v0.2** is based on the working VitaMIDI Controller. It supports both modes: Vita → computer and MIDI keyboard → Vita. It does not connect anything automatically at startup.

## Controls

- `SELECT + SQUARE` — switch mode;
- `X` — connect or disconnect the selected mode;
- other controls are inherited from Controller: L/R octave, Triangle sustain, SELECT channel, Circle synth, Square report, START exit.

The keyboard → Vita mode needs external 5 V power on VBUS.
