# Muncie, Indiana Amateur Radio Codeplug

A ready-to-load [CHIRP](https://chirpmyradio.com/) codeplug covering amateur repeaters in and around
Muncie / Delaware County, Indiana — plus nearby Anderson, Marion, Yorktown, Gaston, and a set of
statewide Indiana linked-system machines and the seven NOAA weather channels.

41 channels, VHF (2 m) and UHF (70 cm), all analog FM.

## Files

| File | Description |
|------|-------------|
| [`chirp/muncie-codeplug.csv`](chirp/muncie-codeplug.csv) | CHIRP generic CSV — import into any CHIRP-supported radio |
| [`munciecodeplug.xlsx`](munciecodeplug.xlsx) | Original spreadsheet the CSV was generated from |

## Loading it into your radio

1. Install [CHIRP](https://chirpmyradio.com/projects/chirp/wiki/Download) (the current `chirp-next` build).
2. Connect your radio and **Radio → Download From Radio**. Save that image first — it is your backup.
3. **File → Open** `chirp/muncie-codeplug.csv`.
4. Select the rows you want, copy, and paste them into your downloaded radio image tab.
5. **Radio → Upload To Radio**.

Always download and save your radio's original image before uploading anything. Do not upload the CSV
directly to the radio — paste the channels into a real image for your model so the radio-specific
settings are preserved.

### Notes on compatibility

- **Names are 7 characters.** Many handhelds (Baofeng UV-5R and friends) cap channel names at 6–7
  characters, which is why entries read `ANDERSO` and `YORKTOW`. Lengthen them if your radio allows.
- **Power is set to 4.0W** on repeater channels and **1.0W** on the weather channels. Radios with
  different power steps will snap these to the nearest supported level.
- **Weather channels are receive-only in practice.** They are listed as simplex; set them to RX-only
  or add them to your radio's skip list if you want to avoid transmitting on 162 MHz. Transmitting
  there is not legal for amateur licensees.
- **Channel 11 is intentionally absent** — the numbering jumps from 10 to 12.

## Channel list

`Dup` is the repeater offset direction. Under `Tone/DCS`, a single value followed by *(TX)* means a
transmit-only tone (no receive squelch); two values are transmit / receive.

| # | Name | Freq (MHz) | Dup | Offset | Tone Mode | Tone/DCS |
|--:|------|-----------:|:---:|-------:|:---------:|----------|
| 0 | MUNCIE | 145.49 | - | 0.6 | TSQL | 127.3 / 127.3 |
| 1 | TEACHER | 146.73 | - | 0.6 | Tone | 127.3 (TX) |
| 2 | K9NZF | 146.85 | - | 0.6 | TSQL | 127.3 / 127.3 |
| 3 | GASTON | 444.95 | + | 5 | TSQL | 127.3 / 127.3 |
| 4 | K9NZF | 444.10 | + | 5 | TSQL | 127.3 / 127.3 |
| 5 | K9NZF | 441.90 | + | 5 | TSQL | 127.3 / 127.3 |
| 6 | K9NZF | 443.45 | + | 5 | TSQL | 127.3 / 127.3 |
| 7 | TEACHER | 444.375 | + | 5 | TSQL | 127.3 / 127.3 |
| 8 | YORKTOW | 441.70 | + | 5 | TSQL | 127.3 / 127.3 |
| 9 | YORKTOW | 442.725 | + | 5 | — | — |
| 10 | K9VND | 146.655 | - | 0.6 | TSQL | 141.3 / 141.3 |
| 12 | WX 1 | 162.400 | — | — | — | — |
| 13 | WX 2 | 162.425 | — | — | — | — |
| 14 | WX 3 | 162.450 | — | — | — | — |
| 15 | WX 4 | 162.475 | — | — | — | — |
| 16 | WX 5 | 162.500 | — | — | — | — |
| 17 | WX 6 | 162.525 | — | — | — | — |
| 18 | WX 7 | 162.550 | — | — | — | — |
| 19 | ANDERSO | 145.39 | - | 0.6 | TSQL | 151.4 / 151.4 |
| 20 | ANDERSO | 147.09 | + | 0.6 | TSQL | 110.9 / 110.9 |
| 21 | ANDERSO | 443.35 | + | 5 | TSQL | 110.9 / 110.9 |
| 22 | ANDERSO | 444.675 | + | 5 | — | — |
| 23 | SCRAPPE | 442.275 | + | 5 | TSQL | 151.4 / 151.4 |
| 24 | SCRAPPE | 147.15 | + | 0.6 | TSQL | 151.4 / 151.4 |
| 25 | MARION | 146.79 | - | 0.6 | TSQL | 141.3 / 141.3 |
| 26 | MARION | 147.195 | + | 0.6 | Tone | 141.3 (TX) |
| 27 | MARION | 443.825 | + | 5 | Tone | 141.3 (TX) |
| 28 | NE9T | 145.21 | - | 0.6 | Tone | 100.0 (TX) |
| 29 | INDIANA | 442.375 | + | 5 | — | — |
| 30 | INDIANA | 442.65 | + | 5 | Tone | 77.0 (TX) |
| 31 | INDIANA | 443.00 | + | 5 | Tone | 100.0 (TX) |
| 32 | INDIANA | 443.425 | + | 5 | DTCS | D043 |
| 33 | INDIANA | 444.00 | + | 5 | TSQL | 100.0 / 100.0 |
| 34 | INDIANA | 444.325 | + | 5 | TSQL | 136.5 / 136.5 |
| 35 | INDIANA | 443.25 | + | 5 | Tone | 100.0 (TX) |
| 36 | INDIANA | 146.70 | - | 0.6 | TSQL | 88.5 / 88.5 |
| 37 | INDIANA | 147.12 | + | 0.6 | Tone | 88.5 (TX) |
| 38 | INDIANA | 443.85 | + | 5 | TSQL | 88.5 / 88.5 |
| 39 | INDIANA | 147.315 | + | 0.6 | TSQL | 94.8 / 94.8 |
| 40 | INDIANA | 147.21 | + | 0.6 | Tone | 88.5 (TX) |
| 41 | INDIANA | 443.325 | + | 5 | TSQL | 156.7 / 156.7 |

## Corrections welcome

Repeaters move, change tones, and go silent. If something here is wrong or a machine is missing,
open an issue or send a pull request with the corrected row. Please cite where the information came
from — the trustee, the club, or a current [RepeaterBook](https://www.repeaterbook.com/) listing.

## Disclaimer

Provided as-is with no guarantee of accuracy. Verify frequencies, offsets, and tones against the
repeater owner's or coordinating body's current published information before transmitting. You are
responsible for operating within the privileges of your license.

## License

Channel data is released under [CC0 1.0](LICENSE) — public domain. Use it however you like.
