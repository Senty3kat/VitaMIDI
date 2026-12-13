# Готовые файлы VitaMIDI / VitaMIDI ready files

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

Файлы собраны GitHub Actions, запуск `49116042873`, коммит `465d432`. Релиз не создаётся — файлы лежат прямо в репозитории.

| Файл | Размер, байт | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Test-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.2.vpk) | 77091 | `6C17D6C72BF7529F232BE3AA0037EB5D69737B58C13F60E26309700916B86209` |
| [VitaMIDI-Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.1.vpk) | 76392 | `46B82490F93B57BF967B89162F8FC260AD992FA40194BD5AE159FB05CD794426` |

`vitamidi.skprx` — API v2 с отправкой MIDI через `vitamidiWrite()`. Тест v0.2 умеет эхо-отправку по L1 и тестовую посылку по R1. Старый тест v0.1 оставлен для отката.

## Что куда ставить

- `psvita_usb_audio_midi.skprx` — режим «Vita → компьютер». В `ur0:tai/`, строка под `*KERNEL`.
- `vitamidi.skprx` — режим «MIDI-клавиатура → Vita», USB-хост. В `ur0:tai/`, строка под `*KERNEL`.
- `VitaMIDI-Test-v0.2.vpk` — проверка приёма и отправки, ставится через VitaShell.

Это разные режимы: одновременно включать оба плагина в `config.txt` не нужно.

---

<a id="english"></a>

## English

Files were built by GitHub Actions, run `49116042873`, commit `465d432`. No release is created — the files live directly in the repository.

| File | Size, bytes | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 9231 | `2ACFC019300AA67F277F118A6AFD76D9137BEFEDF5AA0B8ADACAAAB521362D9C` |
| [VitaMIDI-Test-v0.2.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.2.vpk) | 77091 | `6C17D6C72BF7529F232BE3AA0037EB5D69737B58C13F60E26309700916B86209` |
| [VitaMIDI-Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.1.vpk) | 76392 | `46B82490F93B57BF967B89162F8FC260AD992FA40194BD5AE159FB05CD794426` |

`vitamidi.skprx` is API v2 with MIDI sending through `vitamidiWrite()`. Test v0.2 can echo received events with L1 and send a test burst with R1. The old v0.1 test is kept as a fallback.

## Where to put them

- `psvita_usb_audio_midi.skprx` — Vita → computer mode. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `vitamidi.skprx` — MIDI keyboard → Vita mode, USB host. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `VitaMIDI-Test-v0.2.vpk` — receive and send test, install it with VitaShell.

These are different modes: do not enable both plugins in `config.txt` at the same time.
