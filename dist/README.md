# Готовые файлы VitaMIDI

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
