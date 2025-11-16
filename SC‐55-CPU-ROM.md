## Memory Layout

This is the memory layout of the SC-55 CPU ROM v. 1.20. Total size of ROM is 32767 bytes.

| Address         | Short name  | Description |
| --------------- | ----------- | ----------- |
| 0x0000 - 0x6769 | CPU code    | CPU instructions for all audio generation |
| 0x676a - 0x7FFF | LUTs        | Lookup tables (LUTs)                      |


### Lookup tables (LUTs)
There is about 39 lookup tables in the CPU ROM, but a few have also been placed at the end of the [Control ROM](SC‐55-Control-ROM#lookup-tables-luts).

| Address | Bytes | Unit | EmuSC | Description |
| ------- | ----- | ---- | ----- | ----------- |
| 0x676a  | 48    | 16   | N/A   | Memory addresses to 24 note ring buffer |
| 0x679a  | 21    | 8    | ✔️    | Envelope Time Key Follow #1 (fixme: new description) |
| 0x67af  | 11    | 8    | ❌    | Unknown |
| 0x67ba  | 12    | 8    | ❌    | Unknown |
| 0x67c6  | 512   | 16   | ✔️    | Envelope Time Key Follow #2 (FIXME)|
| 0x69c6  | 129   | 8    | ✔️    | TVA Bias Level |
| 0x676a  | 128   | 8    | ❌    | Unknown |
| 0x676a  | 24    | 16   |       | Envelope Phase Index |
| 0x6ae0  | 24    | 16   | N/A   | TVA Envelope Change Phase (memory location for CPU instr.) |
| 0x6af8  | 14    | 16   | N/A   | TVA Envelope Update Phase (memory location for CPU instr.) |
| 0x6b06  | 9     | 8    | ❌    | Unknown  |
| 0x6b0f  | 128   | 8    | ✔️    | TVA Volume Index |
| 0x6b8f  | 256   | 8    |       | TVA Volume |
| 0x6c8f  | 129   | 8    | ✔️    | Panpot |
| 0x6d10  | 512   | 8    | ✔️    | TVA Envelope Exponential Decay |
| 0x6f12  | 256   | 16   | ✔️    | Envelope Times |
| 0x7012  | 256   | 16   | ✔️    | LFO Rate |
| 0x7112  | 256   | 16   | ✔️    | LFO Delay & Fade |
| 0x7212  | 256   | 16   | ✔️    | LFO TVF Depth |
| 0x7312  | 256   | 16   | ✔️    | LFO Pitch Depth |
| 0x7412  | 128   | 8    | ✔️    | Sine |
| 0x7492  | 18    | 8    | ❌    | Unknown |
| 0x74a4  | 32    | 16   |       | Part settings (index = Roland ID) |
| 0x74c4  | 14    | 16   | N/A   | Waveform (index = waveform from Partial def.)(memory location for CPU instr.) |
| 0x74d2  | 42    | 16   | ✔️    | TVF Cutoff Frequency Key Follow (index = ROM) |
| 0x74fc  | 22    | 16   | ✔️    | TVF Cutoff Velocity Sensitivity |
| 0x7512  | 256   | 16   | ✔️    | TVF Envelope Depth |
| 0x7612  | 256   | 16   | ✔️    | TVF Cutoff Frequency |
| 0x7714  | 256   | 8    | ✔️    | TVF Resonance From Frequency (FIXME) |
| 0x7816  | 128   | 8    | ✔️    | TVF Resonance |
| 0x7896  | 48    | 16   |       | TVF Envelope Phase |
| 0x78c6  | 22    |      | ❌    | Unknown  (related to partial def. #30) |
| 0x78dc  | 22    | 16   | ❌    | Unknown  (related to partial def. #30, range -10 .. 0 .. 10) |
| 0x78f2  | 256   | 16   |       | Pitch Envelope Depth |
| 0x79f2  | 64    | 8    |       | TVF Envelope (just 2x multiplication) |
| 0x7a32  | 256   | 8    | ❌    | Unknown |
| 0x7b32  | 72    |      |       | TVA Envelope Phase memory address |
| 0x7b7a  | 512   | 16   | ❌    | Fine Pitch Correction |
| 0x7d7a  | 94    | 16   | ❌    | Coarse Pitch Correction |

## Credits
All details have been found and documented by [skjelten](https://github.com/skjelten) as part of the EmuSC project.