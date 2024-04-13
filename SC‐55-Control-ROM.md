Some names and expressions seems to have changed over time with the different generations of the Sound Canvas line. All documentation used in EmuSC uses names and expressions from the SC-88Pro documentation.

## Memory Layout

This is the memory layout of the SC-55 Control ROM v. 1.20. Total size of ROM is 262144 bytes.

| Address           | Short name     | Description |
| ----------------- | -------------- | ----------- |
| 0x00000 - 0x08893 | -              | Initialization code, LCD menu definitions ++       |
| 0x08894 - 0x0F366 | MIDI files     | 2 demo songs stored as MIDI files                  |
| 0x0F367 - 0x0FFFF | Version        | ROM version and date as ASCII, rest is unused      |
| 0x10000 - 0x1BCFF | Instrument 1/2 | Instrument definitions (216 bytes each)            |
| 0x1BD00 - 0x1DEBF | Partials 1/2   | Partial definitions (60 bytes each)                |
| 0x1DEC0 - 0x1FFFF | Samples 1/2    | Sample definitions (16 bytes each)                 |
| 0x20000 - 0x2BCFF | Instrument 2/2 | Instrument definitions (216 bytes each)            |
| 0x2BD00 - 0x2DEBF | Partials 2/2   | Partial definitions (60 bytes each)                |
| 0x2DEC0 - 0x2FFFF | Samples 2/2    | Sample definitions (16 bytes each)                 |
| 0x30000 - 0x30BFF | Variations     | Variation definitions, 128x128 GS instrument table |
| 0x30C00 - 0x3807F | -              | Unknown, mostly unused                             |
| 0x38080 - 0x3C027 | Drums          | Drum set definitions (1164 bytes each)             |
| 0x3C028 - 0x3FFFF | LUTs           | Lookup tables (LUTs) and other unknown data        |


### Instrument definitions

| Index | Length | EmuSC | Description |
| ------| ------ | ----- | ----------- |
| 0x00  | 12     | ✔️    | Instrument name in ASCII. Padded with space.             |
| 0x00  | 20     | ❎    | Instrument parameters common between partials.           |
| 0x20  | 88     | ❎    | Instrument partial 1                                     |
| 0x78  | 88     | ❎    | Instrument partial 2 (not used for all instruments)      |


#### Instrument parameters (20 bytes)

| Index | Length | EmuSC | Description |
| ----- | ------ | ----- | ----------- |
|  0    | 1      | ❌    | Unknown     |
|  1    | 1      | ❌    | Unknown     |
|  2    | 1      | ❌    | Unknown     |
|  3    | 1      | ✔️    | LFO 1 Rate. Range: 0 - 127. Rom value * 0.1 = Hz   |
|  4    | 1      | ✔️    | LFO 1 Delay. Range: 0 -127. See graph. |
|  5    | 1      | ✔️    | LFO 1 Fade. Range 0-127. See graph     |
|  6    | 1      | ❌    | Unknown     |
|  7    | 1      | ❌    | Unknown     |
|  8    | 2      | ❌    | Unknown. Most likely a 2 byte value           |
| 10    | 4      | ❌    | Unknown. Seems not to be used (always = 0xff)  |
| 14    | 2      | ❌    | Unknown. Most likely a 2 byte value           |
| 16    | 4      | ❌    | Unknown. Seems not to be used (always = 0x00)  |

Note that values in 8 - 13 and 14 - 19 seems to be linked.


#### Instrument partial definition (88 bytes)

| Index | Length | Default | EmuSC | Description |
| ----- | ------ | ------- | ----- | ----------- |
|   0   | 1      | 0x00    | ❌    | Unknown     |
|   1   | 1      | 0x00    | ❌    | Unknown     |
|   2   | 1      | 0x00    | ❌    | Unknown     |
|   3   | 1      | 0x00    | ❌    | Unknown     |
|   4   | 1      | 0xff    | N/A   | Unused      |
|   5   | 1      | 0x40    | ❎ Missing RND | Panpot      |
|   6   | 1      | 0x40    | ✔️    | Coarse pitch     |
|   7   | 1      | 0x40    | ✔️    | Fine pitch       |
|   8   | 1      | 0x00    | ❌    | Random pitch?    |
|   9   | 1      | 0x40    | ✔️    | Pitch Key Follow |
|   0   | 1      | 0x00    | ✔️    | Pitch LFO Depth  |
|  11   | 1      | 0x00    | ❌    | Unknown          |
|  12   | 1      | 0x00    | ❌    | Pitch multiplier |
|  13   | 1      | 0x00    | N/A   | Unused           |
|  14   | 1      | 0x00    | ❌    | Pitch Envelope Level P0    |
|  15   | 1      | 0x00    | ❌    | Pitch Envelope Level P1    |
|  16   | 1      | 0x00    | ❌    | Pitch Envelope Level P2    |
|  17   | 1      | 0x00    | ❌    | Pitch Envelope Level P3    |
|  18   | 1      | 0x00    | ❌    | Pitch Envelope Level P4    |
|  19   | 1      | 0x00    | ❎    | Pitch Envelope Duration P1. Same as for TVA? |
|  20   | 1      | 0x00    | ❎    | Pitch Envelope Duration P2. Same as for TVA? |
|  21   | 1      | 0x00    | ❎    | Pitch Envelope Duration P3. Same as for TVA? |
|  22   | 1      | 0x00    | ❎    | Pitch Envelope Duration P4. Same as for TVA? |
|  23   | 1      | 0x00    | ❎    | Pitch Envelope Duration P5. Same as for TVA? |
|  24   | 1      | 0x00    | N/A   | Unused          |
|  25   | 1      | 0x00    | N/A   | Unused          |
|  26   | 1      | 0x00    | N/A   | Unused          |
|  27   | 1      | 0x00    | N/A   | Unused          |
|  28   | 1      | 0x40    | ❌    | Unknown         |
|  29   | 1      | 0x40    | ❌    | Unknown         |
|  30   | 1      | 0x40    | ❌    | Pitch over time disable? |
|  31   | 1      | 0x40    | ❌    | Unknown         |
|  32   | 1      | 0x00    | ❌    | Bend pitch      |
|  33   | 1      | 0x00    | ❎    | TVF base filter |
|  34   | 1      | 0x00    | ❎    | TVF resonance? |
|  35   | 1      | 0x03    | ❌    | Low velocity clearer |
|  36   | 1      | 0x00    | ❌    | Flags?          |
|  37   | 1      | 0x40    | ❌    | Makes certain keys softer  |
|  38   | 1      | 0x00    | ❎    | TVF LFO Depth (Growl)      |
|  39   | 1      | 0x00    | ❌    | Nibbelized data?           |
|  40   | 1      | 0x00    | ❌    | TVF Envelope Level initial |
|  41   | 1      | 0x40    | ❌    | TVF Envelope Level P1    |
|  42   | 1      | 0x40    | ❌    | TVF Envelope Level P2    |
|  43   | 1      | 0x40    | ❌    | TVF Envelope Level P3    |
|  44   | 1      | 0x40    | ❌    | TVF Envelope Level P4    |
|  45   | 1      | 0x40    | ❌    | TVF Envelope Level P5    |
|  46   | 1      | 0x00    | ❎    | TVF Envelope Duration P1. Same as for TVA? |
|  47   | 1      | 0x00    | ❎    | TVF Envelope Duration P2. Same as for TVA? |
|  48   | 1      | 0x00    | ❎    | TVF Envelope Duration P3. Same as for TVA? |
|  49   | 1      | 0x00    | ❎    | TVF Envelope Duration P4. Same as for TVA? |
|  50   | 1      | 0x00    | ❎    | TVF Envelope Duration P5. Same as for TVA? |
|  51   | 1      | 0x40    | N/A   | Unused           |
|  52   | 1      | 0x00    | ❌    | Space voice?     |
|  53   | 1      | 0x00    | ❌    | Fr Horn 1?       |
|  54   | 1      | 0x00    | N/A   | Unused           |
|  55   | 1      | 0x40    | ❌    | Unknown          |
|  56   | 1      | 0x40    | ❌    | Unknown          |
|  57   | 1      | 0x40    | ❌    | Velocity offset? |
|  58   | 1      | 0x40    | ❌    | Unknown          |
|  59   | 1      | 0x40    | ❌    | Unknown          |
|  60   | 1      | 0x00    | ❌    | Breath noise?    |
|  61   | 1      | 0x00    | N/A   | Unused           |
|  62   | 1      | 0x00    | ❌    | Pressure sensitivity (A) |
|  63   | 1      | 0x7F    | N/A   | Unused           |
|  64   | 1      | 0x7F    | N/A   | Unused           |
|  65   | 1      | 0x00    | ❌    | Partial volume?  |
|  66   | 1      | 0x00    | ❌    | Unknown flags?   |
|  67   | 1      | 0x40    | ❌    | Unknown          |
|  68   | 1      | 0x00    | ✔️    | TVA LFO Depth    |
|  69   | 1      | 0x00    | ❌    | Unknown          |
|  70   | 1      | 0x7F    | ✔️    | TVA Envelope Level P1 |
|  71   | 1      | 0x7F    | ✔️    | TVA Envelope Level P2 |
|  72   | 1      | 0x7F    | ✔️    | TVA Envelope Level P3 |
|  73   | 1      | 0x7F    | ✔️    | TVA Envelope Level P4 |
|  74   | 1      | 0x00    | ✔️    | TVA Envelope Duration P1. Uses LUT, but we currently using a function to convert to seconds|
|  75   | 1      | 0x00    | ✔️    | TVA Envelope Duration P2. Uses LUT, but we currently using a function to convert to seconds|
|  76   | 1      | 0x00    | ✔️    | TVA Envelope Duration P3. Uses LUT, but we currently using a function to convert to seconds|
|  77   | 1      | 0x00    | ✔️    | TVA Envelope Duration P4. Uses LUT, but we currently using a function to convert to seconds|
|  78   | 1      | 0x00    | ✔️    | TVA Envelope Duration P5. Uses LUT, but we currently using a function to convert to seconds|
|  79   | 1      | 0x00    | ❌    | Note high?  |
|  80   | 1      | 0x00    | ❌    | Note low?   |
|  81   | 1      | 0x00    | ❌    | Unknown     |
|  82   | 1      | 0x00    | ❌    | Unknown     |
|  83   | 1      | 0x40    | ❌    | TVA key follow P1-P3?   |
|  84   | 1      | 0x40    | ❌    | TVA key follow Release? |
|  85   | 1      | 0x40    | ❌    | Unknown     |
|  86   | 1      | 0x40    | ❌    | Unknown     |
|  87   | 1      | 0x00    | N/A   | Unused      |

> [!NOTE]
> Default value of e.g. 0x40 means that the ROM value is a number ranging from -64 - +63 and value 0x40 (decimal 64) = 0.


### Partial definitions (60 bytes)

> [!IMPORTANT]
> Not to be confused with _Instrument partials_. Should probably rename Partial to something else (Tone?) to avoid confusion.

| Index | Length | EmuSC | Description |
| ----- | ------ | ----- | ----------- |
|  0    | 12     | ✔️    | Partial name in ASCII. Padded with space.   |
|  12   | 16     | ✔️    | 16 multi-sample split points. Each value is note value |
|  12   | 32     | ✔️    | 16 sample references (2 byte) |

The split points dictates which sample to use for different notes (pitch levels)


### Sample definitions (16 bytes)

| Index | Length | EmuSC | Description |
| ----- | ------ | ----- | ----------- |
|  0    | 1      | ✔️    | Coarse volume       |
|  1    | 3      | ✔️    | Address in PCM ROMs |
|  4    | 2      | ❌    | Unknown (related to looped samples |
|  6    | 2      | ✔️    | Sample length       |
|  8    | 2      | ✔️    | Loop length         |
| 10    | 1      | ✔️    | Loop mode           |
| 11    | 1      | ✔️    | Original key number |
| 12    | 2      | ✔️    | Fine Pitch          |
| 14    | 2      | ✔️    | Fine Volume         |


### Variations definitions (3072 bytes)

| Index | Length | EmuSC | Description |
| ----- | ------ | ----- | ----------- |
|    0  | 256    | ✔️    | 128 capital instruments (GM instruments). 2 byte instrument reference.  |
|    1  | 256    | ✔️    | 128 instrument GS variations (many are not used). 2 byte instrument reference. |
|   ..  | 256    | ✔️    | 128 instrument GS variations (many are not used). 2 byte instrument reference. |
|  127  | 256    | ✔️    | 128 instrument MT-32 variations. 2 byte instrument reference.            |


### Drum set definitions (1164 bytes)

| Index | Length | EmuSC | Description |
| ----- | ------ | ----- | ----------- |
|    0  | 256    | ✔️    | 16 bit instrument reference |
|  256  | 128    | ✔️    | Volume       |
|  384  | 128    | ✔️    | Key          |
|  512  | 128    | ✔️    | Assign Group |
|  640  | 128    | ✔️    | Panpot       |
|  768  | 128    | ❎    | Reverb       |
|  896  | 128    | ❎    | Chorus       |
| 1024  | 128    | ✔️    | Flags        |
| 1152  |  12    | ✔️    | Drum kit name in ASCII |

In the Drum set definitions all parameters, except the name, are in packs of 128 values; corresponding to the MIDI key number.

> [!NOTE]
> Note that the SC-55 actually have 13 valid drum sets even though only 9 are available. The remaining drum sets are _AC.STANDARD_, _AC.ELEC._, _AC.BRUSH_ and _AC.TR-808_. Why these drum sets have been hidden from users are unknown.


### Lookup tables (LUTs)

| Address | Length | EmuSC | Description |
| ------- | ------ | ----- | ----------- |
| 0x3D1E8 | 128    | ❌    | Unknown      |
| 0x3D268 | 128    | ❌    | Unknown      |
| 0x3D2E8 | 128    | ❌    | Unknown      |
| 0x3D368 | 128    | ❌    | Envelope time values -> seconds |
| 0x3D3E8 | 128    | ❌    | Unknown      |
| 0x3D468 | 128    | ❌    | Unknown      |
| 0x3D4E8 | 128    | ❌    | Unknown      |
| 0x3D568 | 128    | ❌    | Unknown      |
| 0x3D5E8 | 128    | ❌    | Unknown      |
| 0x3D668 | 128    | ❌    | Unknown      |
| 0x3D6E8 | 128    | ❌    | Unknown      |
| 0x3D768 | 128    | ❌    | Unknown      |
| 0x3D7E8 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3D868 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3D8E8 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3D968 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3D9E8 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DA68 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DAE8 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DB68 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DBE8 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DC68 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DCE8 | 130    | ❌    | Unknown 10 * 13 byte table |
| 0x3DE78 | 128    | ❌    | Unknown      |
| 0x3DEF8 | 128    | ❌    | Unknown      |
| 0x3E078 | 128    | ❌    | Unknown      |
| 0x3E0F8 | 128    | ❌    | Unknown      |
| 0x3E278 | 128    | ❌    | Unknown      |
| 0x3E2F8 | 128    | ❌    | Unknown      |
| 0x3E478 | 128    | ❌    | Unknown      |
| 0x3E4F8 | 256    | ❌    | Unknown      |
| 0x3E5F8 | 256    | ❌    | Unknown      |
| 0x3E6F8 | 256    | ❌    | Unknown      |
| 0x3E7F8 | 256    | ❌    | Unknown      |
| 0x3E8F8 | 256    | ❌    | Unknown      |
| 0x3E9F8 | 256    | ❌    | Unknown      |
| 0x3EDF8 | 256    | ❌    | Unknown      |
| 0x3EEF8 | 256    | ❌    | Unknown      |
| 0x3EFF8 | 256    | ❌    | Unknown      |
| 0x3F0F8 | 256    | ❌    | Unknown      |
| 0x3F1F8 | 256    | ❌    | Unknown      |
| 0x3F2F8 | 256    | ❌    | Unknown      |
| 0x3F3F8 | 256    | ❌    | Unknown      |

> [!NOTE]
> Lookup tables are not used as we have not been able to understand how to use them properly. For calculating the envelope times we can see that the function matches the values in the LUT at address 0x3D368, but the table has only 1 byte values (0-127) giving too imprecise vales to be used for calculating time. There has to be another table to increase the precision somehow.

<img src="images/Plot_LUTs_1.png" width="800">

Plot showing tables from 0x3D1E8 to 0x3D768.

<img src="images/Plot_LUTs_2.png">

Plot showing tables from 0x3DEF8 to 0x3DE78.

<img src="images/Plot_LUTs_3.png">

Plot showing tables from 0x3E4F8 to 0x3F3F8.
