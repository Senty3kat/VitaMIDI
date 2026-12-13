# Готовые файлы VitaMIDI / VitaMIDI ready files

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

Файлы собраны GitHub Actions, запуск `49118579412`, коммит `97926cf`. Релиз не создаётся.

| Файл | Размер, байт | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Smoke-v0.4.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Smoke-v0.4.vpk) | 76193 | `97A4F212A454664131E3D75FA9FF3ADC3DE71BBDEF66213D2FCF7AB68C5B7F72` |
| [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) | 77137 | `6D71CA902B9A4446A69490C59F2EEDA9E6097AAAE76899BAEB7EB99666B1DDA5` |
| [VitaMIDI-Test-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.2.vpk) | 77091 | `6C17D6C72BF7529F232BE3AA0037EB5D69737B58C13F60E26309700916B86209` |
| [VitaMIDI-Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.1.vpk) | 76392 | `46B82490F93B57BF967B89162F8FC260AD992FA40194BD5AE159FB05CD794426` |

Если `VitaMIDI Test` падает при запуске, попробуй `VitaMIDI-Smoke-v0.4.vpk`: это старый код теста без отправки и без автоматического включения хоста. Он нужен только чтобы понять, где сбой.

## Что куда ставить

- `psvita_usb_audio_midi.skprx` — режим «Vita → компьютер». В `ur0:tai/`, строка под `*KERNEL`.
- `vitamidi.skprx` — режим «MIDI-клавиатура → Vita», USB-хост. В `ur0:tai/`, строка под `*KERNEL`.
- `VitaMIDI-Test-v0.3.vpk` — рабочий тест приёма и отправки.

---

<a id="english"></a>

## English

Files were built by GitHub Actions, run `49118579412`, commit `97926cf`. No release is created.

| File | Size, bytes | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Smoke-v0.4.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Smoke-v0.4.vpk) | 76193 | `97A4F212A454664131E3D75FA9FF3ADC3DE71BBDEF66213D2FCF7AB68C5B7F72` |
| [VitaMIDI-Test-v0.3.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.3.vpk) | 77137 | `6D71CA902B9A4446A69490C59F2EEDA9E6097AAAE76899BAEB7EB99666B1DDA5` |
| [VitaMIDI-Test-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.2.vpk) | 77091 | `6C17D6C72BF7529F232BE3AA0037EB5D69737B58C13F60E26309700916B86209` |
| [VitaMIDI-Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.1.vpk) | 76392 | `46B82490F93B57BF967B89162F8FC260AD992FA40194BD5AE159FB05CD794426` |

If `VitaMIDI Test` crashes at launch, try `VitaMIDI-Smoke-v0.4.vpk`: it is the old test code with no sending and no automatic host start. It is only a diagnostic build.

## Where to put them

- `psvita_usb_audio_midi.skprx` — Vita → computer mode. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `vitamidi.skprx` — MIDI keyboard → Vita mode, USB host. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `VitaMIDI-Test-v0.3.vpk` — the main receive and send test.
