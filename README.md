# Carl 99 Voice ROM

Carl 99 Voice ROM is a speech voice for the TI-99/4A family, created from Carl's own recordings. The 32 KiB ROM contains a dictionary for TI-compatible LPC speech synthesis.

The ROM has been tested in TI99Sim with Extended BASIC. [Download v0.1.5](carl-99-voice-v0.1.5.bin).

## Voice comparison

https://github.com/user-attachments/assets/c996da0f-e0e1-4d0b-886f-94faaabe7c0d

## Whisper results

Whisper base.en scored the same 373 isolated dictionary entries shared by the stock TI ROM and Carl in TI99Sim. Recognized entries include exact matches and CMUdict homophones.

| Voice | Exact | Homophones | Recognized |
| --- | ---: | ---: | ---: |
| Stock TI | 174 | 21 | 195/373 (52.3%) |
| Carl v0.1.5 | 340 | 29 | 369/373 (98.9%) |

On the same 80 Extended BASIC phrases, Whisper transcribed **47/80** exactly for stock TI and **64/80** for Carl v0.1.5.

## License

Released under the [MIT License](LICENSE).
