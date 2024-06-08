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
| 0x38000 - 0x3C027 | Drums          | Drum set definitions (128 bytes LUT + 1164 bytes each)  |
| 0x3C028 - 0x3FFFF | LUTs           | Lookup tables (LUTs) and other unknown data        |


### Instrument definitions

| Index | Length | EmuSC | Description |
| ------| ------ | ----- | ----------- |
| 0     | 12     | ✔️    | Instrument name in ASCII. Padded with space.             |
| 12    | 20     | ❎    | Instrument parameters common between partials.           |
| 32    | 4 + 88 | ❎    | Instrument partial 1                                     |
| 124   | 4 + 88 | ❎    | Instrument partial 2 (not used for all instruments)      |


#### Instrument parameters (20 bytes)

| Index | Inst. index | Length | EmuSC | Description |
| ----- | ----------- | ------ | ----- | ----------- |
|  0    | 12          | 1      | ❌    | Unknown     |
|  1    | 13          | 1      | ❌    | Unknown     |
|  2    | 14          | 1      | ❌    | Unknown     |
|  3    | 15          | 1      | ✔️    | LFO 1 Rate. Range: 0 - 127. Rom value * 0.1 = Hz   |
|  4    | 16          | 1      | ✔️    | LFO 1 Delay. Range: 0 -127. See graph. |
|  5    | 17          | 1      | ✔️    | LFO 1 Fade. Range 0-127. See graph     |
|  6    | 18          | 1      | ❌    | Unknown     |
|  7    | 19          | 1      | ❌    | Unknown     |
|  8    | 20          | 2      | ❌    | Unknown. Most likely a 2 byte value           |
| 10    | 22          | 4      | ❌    | Unknown. Seems not to be used (always = 0xff)  |
| 14    | 26          | 2      | ❌    | Unknown. Most likely a 2 byte value           |
| 16    | 28          | 4      | ❌    | Unknown. Seems not to be used (always = 0x00)  |

Note that values in 8 - 13 and 14 - 19 seems to be linked.


#### Instrument partial definition (2 * (4 + 88) bytes)

| Index | Inst. index | Length | Default | EmuSC | Description |
| ----- | ----------- | ------ | ------- | ----- | ----------- |
|   -   |   32 / 124  | 2      | 0x0040  |       |             |
|   -   |   34 / 126  | 2      | 0x0000  | ✔️    | Partial #   |
|   0   |   36 / 128  | 1      | 0x00    | ❌    | Unknown     |
|   1   |   37 / 129  | 1      | 0x00    | ❌    | Unknown     |
|   2   |   38 / 130  | 1      | 0x00    | ❌    | Unknown     |
|   3   |   39 / 131  | 1      | 0x00    | ❌    | Unknown     |
|   4   |   40 / 132  | 1      | 0xff    | N/A   | Unused      |
|   5   |   41 / 133  | 1      | 0x40    | ❎ Missing RND | Panpot      |
|   6   |   42 / 134  | 1      | 0x40    | ✔️    | Coarse pitch     |
|   7   |   43 / 135  | 1      | 0x40    | ✔️    | Fine pitch       |
|   8   |   44 / 136  | 1      | 0x00    | ❌    | Random pitch?    |
|   9   |   45 / 137  | 1      | 0x40    | ✔️    | Pitch Key Follow |
|   0   |   46 / 138  | 1      | 0x00    | ✔️    | Pitch LFO Depth  |
|  11   |   47 / 139  | 1      | 0x00    | ❌    | Unknown          |
|  12   |   48 / 140  | 1      | 0x00    | ✔️    | Pitch multiplier. Coefficient to be multiplied to output from pitch envelope |
|  13   |   49 / 141  | 1      | 0x00    | N/A   | Unused           |
|  14   |   50 / 142  | 1      | 0x00    | ✔️    | Pitch Envelope Level P0. Value * pitch multiplier * 0.3 = pitch change in cents. |
|  15   |   51 / 143  | 1      | 0x00    | ✔️    | Pitch Envelope Level P1. Value * pitch multiplier * 0.3 = pitch change in cents. |
|  16   |   52 / 144  | 1      | 0x00    | ✔️    | Pitch Envelope Level P2. Value * pitch multiplier * 0.3 = pitch change in cents. |
|  17   |   53 / 145  | 1      | 0x00    | ✔️    | Pitch Envelope Level P3. Value * pitch multiplier * 0.3 = pitch change in cents. |
|  18   |   54 / 146  | 1      | 0x00    | ✔️    | Pitch Envelope Level P4. Value * pitch multiplier * 0.3 = pitch change in cents. |
|  19   |   55 / 147  | 1      | 0x00    | ✔️    | Pitch Envelope Duration P1. Same as for TVA. |
|  20   |   56 / 148  | 1      | 0x00    | ✔️    | Pitch Envelope Duration P2. Same as for TVA. |
|  21   |   57 / 149  | 1      | 0x00    | ✔️    | Pitch Envelope Duration P3. Same as for TVA. |
|  22   |   58 / 150  | 1      | 0x00    | ✔️    | Pitch Envelope Duration P4. Same as for TVA. |
|  23   |   59 / 151  | 1      | 0x00    | ✔️    | Pitch Envelope Duration P5. Same as for TVA. |
|  24   |   60 / 152  | 1      | 0x00    | N/A   | Unused          |
|  25   |   61 / 153  | 1      | 0x00    | N/A   | Unused          |
|  26   |   62 / 154  | 1      | 0x00    | N/A   | Unused          |
|  27   |   63 / 155  | 1      | 0x00    | N/A   | Unused          |
|  28   |   64 / 156  | 1      | 0x40    | ❌    | Unknown         |
|  29   |   65 / 157  | 1      | 0x40    | ❌    | Unknown         |
|  30   |   66 / 158  | 1      | 0x40    | ❌    | Pitch over time disable? |
|  31   |   67 / 159  | 1      | 0x40    | ❌    | Unknown         |
|  32   |   68 / 160  | 1      | 0x00    | ❌    | Bend pitch      |
|  33   |   69 / 161  | 1      | 0x00    | ❎    | TVF base filter |
|  34   |   70 / 162  | 1      | 0x00    | ❎    | TVF resonance? |
|  35   |   71 / 163  | 1      | 0x03    | ❌    | Low velocity clearer. If 0 then Level Key Follow work as described in 73 / 165. If != 0, then Level Key Follow is disabled. |
|  36   |   72 / 164  | 1      | 0x00    | ❌    | Flags?          |
|  37   |   73 / 165  | 1      | 0x40    | ❌    | Level Key Follow. Affects keys above C4. Positive number increases volume, negative decreases volume.  |
|  38   |   74 / 166  | 1      | 0x00    | ❎    | TVF LFO Depth (Growl)      |
|  39   |   75 / 167  | 1      | 0x00    | ❌    | Nibbelized data?           |
|  40   |   76 / 168  | 1      | 0x00    | ❎    | TVF Envelope Level initial. Factor of the effect of envelope values. |
|  41   |   77 / 169  | 1      | 0x40    | ❎    | TVF Envelope Level P1. Relative change to filter cutoff value.       |
|  42   |   78 / 170  | 1      | 0x40    | ❎    | TVF Envelope Level P2. Relative change to filter cutoff value.       |
|  43   |   79 / 171  | 1      | 0x40    | ❎    | TVF Envelope Level P3. Relative change to filter cutoff value.       |
|  44   |   80 / 172  | 1      | 0x40    | ❎    | TVF Envelope Level P4. Relative change to filter cutoff value.       |
|  45   |   81 / 173  | 1      | 0x40    | ❎    | TVF Envelope Level P5. Relative change to filter cutoff value.       |
|  46   |   82 / 174  | 1      | 0x00    | ✔️    | TVF Envelope Duration P1. Same as for TVA. |
|  47   |   83 / 175  | 1      | 0x00    | ✔️    | TVF Envelope Duration P2. Same as for TVA. |
|  48   |   84 / 176  | 1      | 0x00    | ✔️    | TVF Envelope Duration P3. Same as for TVA. |
|  49   |   85 / 177  | 1      | 0x00    | ✔️    | TVF Envelope Duration P4. Same as for TVA. |
|  50   |   86 / 178  | 1      | 0x00    | ✔️    | TVF Envelope Duration P5. Same as for TVA. |
|  51   |   87 / 179  | 1      | 0x40    | N/A   | Unused           |
|  52   |   88 / 180  | 1      | 0x00    | ❌    | Space voice?     |
|  53   |   89 / 181  | 1      | 0x00    | ❌    | Fr Horn 1?       |
|  54   |   90 / 182  | 1      | 0x00    | N/A   | Unused           |
|  55   |   91 / 183  | 1      | 0x40    | ❌    | Unknown          |
|  56   |   92 / 184  | 1      | 0x40    | ❌    | Unknown          |
|  57   |   93 / 185  | 1      | 0x40    | ❌    | Velocity offset? |
|  58   |   94 / 186  | 1      | 0x40    | ❌    | Unknown          |
|  59   |   95 / 187  | 1      | 0x40    | ❌    | Unknown          |
|  60   |   96 / 188  | 1      | 0x00    | ❌    | Breath noise?    |
|  61   |   97 / 189  | 1      | 0x00    | N/A   | Unused           |
|  62   |   98 / 190  | 1      | 0x00    | ❌    | Pressure sensitivity (A) |
|  63   |   99 / 191  | 1      | 0x7F    | N/A   | Unused           |
|  64   |  100 / 192  | 1      | 0x7F    | N/A   | Unused           |
|  65   |  101 / 193  | 1      | 0x00    | ✔️    | Partial volume. 0x7F = no attenuation, 0 = muted  |
|  66   |  102 / 194  | 1      | 0x00    | ❌    | Unknown flags?   |
|  67   |  103 / 195  | 1      | 0x40    | ❌    | Level Key follow. Seems to start at C3(?) and increase with frequency |
|  68   |  104 / 196  | 1      | 0x00    | ✔️    | TVA LFO Depth    |
|  69   |  105 / 197  | 1      | 0x00    | ❌    | Unknown          |
|  70   |  106 / 198  | 1      | 0x7F    | ✔️    | TVA Envelope Level P1 |
|  71   |  107 / 199  | 1      | 0x7F    | ✔️    | TVA Envelope Level P2 |
|  72   |  108 / 200  | 1      | 0x7F    | ✔️    | TVA Envelope Level P3 |
|  73   |  109 / 201  | 1      | 0x7F    | ✔️    | TVA Envelope Level P4 |
|  74   |  110 / 202  | 1      | 0x00    | ✔️    | TVA Envelope Duration P1. Uses [LUT](https://github.com/skjelten/emusc/wiki/SC%E2%80%9055-Control-ROM#lookup-tables-luts) internally, but EmuSC is currently using a function to convert to seconds |
|  75   |  111 / 203  | 1      | 0x00    | ✔️    | TVA Envelope Duration P2. See P1 above. |
|  76   |  112 / 204  | 1      | 0x00    | ✔️    | TVA Envelope Duration P3. See P1 above. |
|  77   |  113 / 205  | 1      | 0x00    | ✔️    | TVA Envelope Duration P4. See P1 above. |
|  78   |  114 / 206  | 1      | 0x00    | ✔️    | TVA Envelope Duration P5. See P1 above. |
|  79   |  115 / 207  | 1      | 0x00    | ❌    | Note high?  |
|  80   |  116 / 208  | 1      | 0x00    | ❌    | Note low?   |
|  81   |  117 / 209  | 1      | 0x00    | ❌    | Unknown     |
|  82   |  118 / 210  | 1      | 0x00    | ❌    | Unknown     |
|  83   |  119 / 211  | 1      | 0x40    | ❌    | TVA key follow P1-P3?   |
|  84   |  120 / 212  | 1      | 0x40    | ❌    | TVA key follow Release? |
|  85   |  121 / 213  | 1      | 0x40    | ❌    | Unknown     |
|  86   |  122 / 214  | 1      | 0x40    | ❌    | Unknown     |
|  87   |  123 / 215  | 1      | 0x00    | N/A   | Unused      |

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
|  4    | 2      | ❌    | Unknown (related to looped samples) |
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


### Drum set LUT (128 bytes)

This is a lookup table used to map drum set index with drum set definitions (see below).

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

## Credits
Most of the memory structure used in the original SC-55 was reverse-engineered and documented by [Kitrinx](https://github.com/Kitrinx) as part of the [SC55_Soundfont](https://github.com/Kitrinx/SC55_Soundfont) project. SysEx messages and some other parts where found and documented by [shingo45endo](https://github.com/shingo45endo). The remaining details have been found and documented by [skjelten](https://github.com/skjelten) as part of the EmuSC project.