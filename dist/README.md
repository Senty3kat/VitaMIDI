# Готовые файлы VitaMIDI / VitaMIDI ready files

[Русский](#русский) · [English](#english)

<a id="русский"></a>

## Русский

Файлы собраны GitHub Actions, запуск `39068694292`, коммит `cdbb3a47c4d6fbeef73d3710aa2630f299786ea3`.
Релиз не создаётся — файлы лежат прямо в репозитории и доступны по этим ссылкам.

| Файл | Размер, байт | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 8583 | `FFF3812004F491644D5003836FD865C8B2A5F0B8EDC2FAD41725C6E3F4BCA53F` |
| [VitaMIDI-Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.1.vpk) | 76392 | `46B82490F93B57BF967B89162F8FC260AD992FA40194BD5AE159FB05CD794426` |

## Что куда ставить

- `psvita_usb_audio_midi.skprx` — режим «Vita → компьютер». В `ur0:tai/`, строка под `*KERNEL`.
- `vitamidi.skprx` — режим «MIDI-клавиатура → Vita», USB-хост. В `ur0:tai/`, строка под `*KERNEL`.
- `VitaMIDI-Test-v0.1.vpk` — проверка клавиатуры, ставится через VitaShell.

Это разные режимы: одновременно включать оба плагина в `config.txt` не нужно.

---

<a id="english"></a>

## English

The files were built by GitHub Actions, run `39068694292`, commit `cdbb3a47c4d6fbeef73d3710aa2630f299786ea3`.
No release is created — the files live directly in the repository and are available through these links.

| File | Size, bytes | SHA256 |
|---|---:|---|
| [psvita_usb_audio_midi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/psvita_usb_audio_midi.skprx) | 20898 | `FDCA830DC1B1848EA3ABABC8F025A369DD1CA8D397159BB6F39A1137D10E790B` |
| [vitamidi.skprx](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/vitamidi.skprx) | 8583 | `FFF3812004F491644D5003836FD865C8B2A5F0B8EDC2FAD41725C6E3F4BCA53F` |
| [VitaMIDI-Test-v0.1.vpk](https://github.com/Senty3kat/VitaMIDI/raw/main/dist/VitaMIDI-Test-v0.1.vpk) | 76392 | `46B82490F93B57BF967B89162F8FC260AD992FA40194BD5AE159FB05CD794426` |

## Where to put them

- `psvita_usb_audio_midi.skprx` — Vita → computer mode. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `vitamidi.skprx` — MIDI keyboard → Vita mode, USB host. Put it in `ur0:tai/` and add a line under `*KERNEL`.
- `VitaMIDI-Test-v0.1.vpk` — keyboard test, install it with VitaShell.

These are different modes: do not enable both plugins in `config.txt` at the same time.
