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
| 0x30C00 - 0x37FFF | -              | Unknown, mostly unused                             |
| 0x38000 - 0x3C027 | Drums          | Drum set definitions (128 bytes LUT + 1164 bytes each)  |
| 0x3CA00 - 0x3D147 | Init           | Initial values of system / patch common and blocks |
| 0x3D148 - 0x3D167 | GS version     | GS version string                                  |
| 0x3D1E8 - 0x3FFFF | LUTs           | Lookup tables (LUTs)                               |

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
|  0    | 12          | 1      | ✔️    | **Volume Attenuation** <br/>Range: 1 - 127 <br/>Defines volume attenuation on instrument level. The range has the same attenuation level function as all other volume attenuations, see e.g. partial volume attenuation and drum volume attenuation. A good approximation of the function is $0.1 \cdot 2 ^ {value \over 36.7111} - 0.1$. The function is very likely defined in one of the LUTs below. |
|  1    | 13          | 1      | ❌    | Unknown     |
|  2    | 14          | 1      | ✔️    | **LFO1 Waveform** <a name="LFO1-Waveform"></a><br/>Range: 0 - 127<br/>Specifies the waveform and phase shift used by LFO1:<br/> &nbsp; Low nibble: LFO Waveform<br/> &nbsp; &nbsp; 0x0 => Sine<br/> &nbsp; &nbsp; 0x1 => Square<br/> &nbsp; &nbsp; 0x2 => Sawtooth<br/> &nbsp; &nbsp; 0x3 => Triangle<br/> &nbsp; &nbsp; 0x8 => Sample & Hold (random sample)<br/> &nbsp; &nbsp; 0x9 => Random (sample & glide)<br/> &nbsp; &nbsp; 0xa => Random (sample & glide)<br/> &nbsp; High nibble: LFO Phase Shift<br/> &nbsp; &nbsp; 0x0 => 0&deg;<br/> &nbsp; &nbsp; 0x4 => 90&deg;<br/> &nbsp; &nbsp; 0x8 => 180&deg;<br/> &nbsp; &nbsp; 0xc => 270&deg;<br/>Phase value is added to the initial accumulated rate variable to achieve phase shift. Waveform '0xa' is the same random waveform as '0x9', but remains in the CPU instructions in the CPU ROM indicates that this waveform was supposed to have steeper step size.|
|  3    | 15          | 1      | ✔️    | **LFO1 Rate** <a name="LFO1-Rate"></a><br/>Range: 0 - 127 <br/>The modulation rate of the LFO1. Function is defined in lookup table "[LFO Rate](SC‐55-CPU-ROM#LFORateLUT)" in the CPU ROM. |
|  4    | 16          | 1      | ✔️    | **LFO1 Delay** <a name="LFO1-Delay"></a><br/>Range: 0 -127 <br/>A non-linear function of time from note on and until the _LFO1 Fade_ starts. Time function is defined in lookup table "[LFO Delay & Fade](SC‐55-CPU-ROM#LFODelayFadeLUT)" in the CPU ROM. |
|  5    | 17          | 1      | ✔️    | **LFO1 Fade** <a name="LFO1-Fade"></a><br/>Range: 0 - 127 <br/>A non-linear function of time from _LFO1 Delay_ is finished and until the LFO1 has reached maximum amplitude. Time function is shared with _LFO1 Delay_ as defined in lookup table "[LFO Delay & Fade](SC‐55-CPU-ROM#LFODelayFadeLUT)" in the CPU ROM. |
|  6    | 18          | 1      | ✔️    | **Partials In Use** <br/>Range: 0 - 3 <br/>The two first bits indicate which of the partials that are being used:<br/> &nbsp; 0 => No partials used (no audio)<br/> &nbsp; 1 => Only 1st. partial is used<br/> &nbsp; 2 => Only 2nd. partial is used<br/> &nbsp; 3 => Both partials are used |
|  7    | 19          | 1      | ✔️    | **Pitch Correction Curve** <br/>Range: 0 - 2 <br/>Defines which pitch correction curve lookup table to be used (if any). Pitch correction curve lookup tables uses MIDI key as index and output - 0x8000 is pitch correction in decicents. <br/> &nbsp; 0 => No pitch correction<br/> &nbsp; 1 => Pitch correction curve 1 <br/> &nbsp; 2 => Pitch correction curve 2 |
|  8    | 20          | 2      | ❌    | Unknown. Most likely a 2 byte value           |
| 10    | 22          | 4      | N/A   | _Unused_    |
| 14    | 26          | 2      | ❌    | Unknown. Most likely a 2 byte value           |
| 16    | 28          | 4      | N/A   | _Unused_    |

Note that values in 8 - 13 and 14 - 19 seems to be linked.


#### Instrument partial definition (2 * (4 + 88) bytes)

| Index | Inst. index | Length | Default | EmuSC | Description |
| ----- | ----------- | ------ | ------- | ----- | ----------- |
|   0   |   32 / 124  | 2      | 0x0040  |       |             |
|   2   |   34 / 126  | 2      | 0x0000  | ✔️    | Partial #   |
|   4   |   36 / 128  | 1      | 0x00    | ✔️    | **LFO2 Waveform**<br/>Range: 0 - 127<br/>See description of [LFO1 Waveform](#LFO1-Waveform) above. |
|   5   |   37 / 129  | 1      | 0x00    | ✔️    | **LFO2 Rate**<br/>Range: 0 - 127<br/>See description of [LFO1 Rate](#LFO1-Rate) above. |
|   6   |   38 / 130  | 1      | 0x00    | ✔️    | **LFO2 Delay**<br/>Range: 0 - 127<br/>See description of [LFO1 Delay](#LFO1-Delay) above. |
|   7   |   39 / 131  | 1      | 0x00    | ✔️    | **LFO2 Fade**<br/>Range: 0 - 127<br/>See description of [LFO1 Fade](#LFO1-Fade) above. |
|   8   |   40 / 132  | 1      | 0xff    | N/A   | _Unused_      |
|   9   |   41 / 133  | 1      | 0x40    | ✔️    | **Panpot** <br/>Range: -64 - +63 <br/>Pan, or stereo, position of the partial:<br/> &nbsp; -64 => all left<br/> &nbsp; 0 => centered<br/> &nbsp; +63 => all right<br/>Note that this value is added to the panpot from part settings while the sum is limited to the same range. Exception to this logic is when panpot from part settings is -64 (random / RND), which overrides any partial panpot value and makes new random panpot values for each note. |
|  10   |   42 / 134  | 1      | 0x40    | ✔️    | **Coarse pitch** <br/>Range: -64 - +63<br/>Partial pitch correction in semitones.   |
|  11   |   43 / 135  | 1      | 0x40    | ✔️    | **Fine pitch** <br/>Range: -64 - +63<br/>Partial pitch correction in cents.  |
|  12   |   44 / 136  | 1      | 0x00    | ❎    | **Random Pitch Depth**<br/>Range: 0 - 100<br/>Random pitch that is calculated at the _note on_ event and constant for the duration of the note. 0 indicates no random pitch adjustment. Exact function is difficult to measure precisely, but is most likely linear ±x cent. A value of 100 seems to create pitch variation between -1 and +1 semitone (100 cents). Values larger than 100 (up to 0xff) seems to calculate larger pitch variations, but are always capped at ±1 semitone. This is quite different than most Roland synths that have a scale from 0 to 1200 cents for this parameter.    |
|  13   |   45 / 137  | 1      | 0x4a    | ✔️    | **Pitch Key Follow** <br/>Range: -10 - 0 <br/>A value of 0 gives a natural pitch adjustment with changing note frequencies, while the more negative the pitch key follow the less will the partial pitch scale / follow note frequencies. With a value of -10 there is no change in partial pitch between different keys. |
|  14   |   46 / 138  | 1      | 0x00    | ✔️    | **LFO1 Pitch Depth**<br/>Range: 0 - 127<br/>Specifies how much the LFO1 will affect pitch. Function described by lookup table "LFO TVP Depth" in CPU ROM. Table in cents. |
|  15   |   47 / 139  | 1      | 0x00    | ✔️    | **LFO2 Pitch Depth**<br/>Range: 0 - 127<br/>Specifies how much the LFO2 will affect pitch. See description of _LFO1 Pitch Depth_ above. |
|  16   |   48 / 140  | 1      | 0x00    | ✔️    | **Pitch Envelope Depth**<br/>Range: 0 - 127<br/>Coefficient to be multiplied to output from pitch envelopes (see e.g. _Pitch Envelope Level P0_). |
|  17   |   49 / 141  | 1      | 0x00    | N/A   | **Pitch Randomization**<br/> Sets the level of pitch randomization for the current Pitch Phase Levels and pitch calculations in the Pitch Envelope. _Note that this feature is never used in production ROMs._ |
|  18   |   50 / 142  | 1      | 0x40    | ✔️    | **Pitch Envelope Level L0**<br/>Range: -63 - +63<br/>Initial value for pitch envelope. Pitch level transitions to _Pitch Envelope Level L1_ during the time of _Pitch Envelope Time T1_. Pitch envelope values are calculated as: Envelope value * _Pitch Envelope Depth_ * 0.3 => pitch change in cents. |
|  19   |   51 / 143  | 1      | 0x40    | ✔️    | **Pitch Envelope Level L1**<br/>Range: -63 - +63<br/>Pitch envelope value at end of T1. See _Pitch Envelope Level L0 for more details.|
|  20   |   52 / 144  | 1      | 0x40    | ✔️    | **Pitch Envelope Level L2**<br/>Range: -63 - +63<br/>Pitch envelope value at end of T2. See _Pitch Envelope Level L0 for more details.|
|  21   |   53 / 145  | 1      | 0x40    | ✔️    | **Pitch Envelope Level L3**<br/>Range: -63 - +63<br/>Pitch envelope value at end of T3. See _Pitch Envelope Level L0 for more details.|
|  22   |   54 / 146  | 1      | 0x40    | ✔️    | **Pitch Envelope Level L5**<br/>Range: -63 - +63<br/>Pitch envelope value at end of T5 (Release). See _Pitch Envelope Level L0 for more details.|
|  23   |   55 / 147  | 1      | 0x00    | ✔️    | **Pitch Envelope Time T1** <a name="pitch-envelope-duration-p1"></a><br/>Range: 0 - 127<br/> Duration for pitch envelope transition from initial value, L0, to L1 (phase Attack1). All phase time durations, including those for TVF and TVA envelopes, are found by using the "Envelope Time" lookup table found in the CPU ROM. |
|  24   |   56 / 148  | 1      | 0x00    | ✔️    | **Pitch Envelope Time T2**<br/>Range: 0 - 127<br/>Duration for pitch envelope phase T2 (Attack2). See _Pitch Envelope Time T1_ for more information. |
|  25   |   57 / 149  | 1      | 0x00    | ✔️    | **Pitch Envelope Time T3**<br/>Range: 0 - 127<br/>Duration for pitch envelope phase T3 (Decay1). See _Pitch Envelope Time T1_ for more information. |
|  26   |   58 / 150  | 1      | 0x00    | ✔️    | **Pitch Envelope Time T4**<br/>Range: 0 - 127<br/>Duration for pitch envelope phase T4 (Decay2). See _Pitch Envelope Time T1_ for more information. |
|  27   |   59 / 151  | 1      | 0x00    | ✔️    | **Pitch Envelope Time T5**<br/>Range: 0 - 127<br/>Duration for pitch envelope phase T5 (Release). See _Pitch Envelope Time T1_ for more information. |
|  28   |   60 / 152  | 1      | 0x00    | N/A   | _Unused_          |
|  29   |   61 / 153  | 1      | 0x00    | N/A   | _Unused_          |
|  30   |   62 / 154  | 1      | 0x00    | N/A   | _Unused_          |
|  31   |   63 / 155  | 1      | 0x00    | N/A   | _Unused_          |
|  32   |   64 / 156  | 1      | 0x40    | ✔️    | **Pitch Envelope Time Key Follow T1-T4** <a name="pitch-envelope-time-key-follow-t1-t4"></a><br/>Range: -20 - +20<br/>Defines how much the pitch envelope duration for attack and decays phases (T1 - T4) are adjusted based on key position. Positive values makes notes with key < 64 have shorter envelope duration, while keys > 64 have longer duration. Negative values have the inverted effect. The time adjustment is found by using the "Time Key Follow Div" and "Time Key Follow" lookup tables in the CPU ROM.   |
|  33   |   65 / 157  | 1      | 0x40    | ✔️    | **Pitch Envelope Time Key Follow T5**<br/>Range: -20 - +20<br/>Same effect as _Pitch Envelope Time Key Follow T1-T4_ above, but for the release phase. |
|  34   |   66 / 158  | 1      | 0x40    | ✔️    | **Pitch Envelope Velocity Sensitivity**<br/>Range: -10 - +10<br/>This parameter's absolute value is a factor for reducing the amplitudes (flattening) of the pitch envelope: $y = \|p\| \cdot 2.4 \cdot (127 - velocity)$ cents. Negative parameter values also inverts the pitch envelope. Note that velocity is raw key velocity and not converted from any velocity curve. |
|  35   |   67 / 159  | 1      | 0x40    | ❌    | Unknown    <br/>Range: -10 - +10<br/>    |
|  36   |   68 / 160  | 1      | 0x00    | ✔️    | **TVF Cutoff Velocity Curve**<br/>Range: 0 - 9<br/>Selects velocity curve for the cutoff frequency. Uses a list of 10 consecutive lookup tables in the PROGROM, with key velocity as index, to get the cutoff parameter. Note that the first lookup table (0) is a linear 1:1 curve. |
|  37   |   69 / 161  | 1      | 0x00    | ✔️    | **TVF Base Filter Cutoff Frequency**<br/>Range: 0 - 127<br/>The cutoff frequency of the 2nd. order base filter used for TVF. This is applied independently of the filter envelope. Frequencies are defined in lookup table "TVF Cutoff Freq" in CPU ROM. ROM index is the sum of MIDI keys and output is in Hz. |
|  38   |   70 / 162  | 1      | 0x00    | ❎    | **TVF Resonance**<br/>Range: 0 - 127<br/>The resonance (Q) of the low-pass filter. The exact function translating values into Q-values is not known and WIP. |
|  39   |   71 / 163  | 1      | 0x03    | ✔️    | **TVF Filter Type**<br/>Range: -3 - 0<br/>Controls the characteristics of the TVF filter:<br/> &nbsp; -3 => Low pass filter<br/> &nbsp; -2 => High pass filter<br/> &nbsp; -1 => _Unused_<br/> &nbsp; 0 => No filter used |
|  40   |   72 / 164  | 1      | 0x00    | ✔️    | **TVF Cutoff Frequency Key Follow Direction**<br/>Range: 0 - 3<br/>Specifies how the _TVF Cutoff Frequency Key Follow_ is applied:<br/> &nbsp; 0 => Key Follow is applied to all keys with (center key = 60)<br/> &nbsp; 1 => Key Follow is applied only to keys > C4<br/> &nbsp; 2 => Key Follow is applied only to keys > C7<br/> &nbsp; 3 => Key Follow is applied only to keys < C7 |
|  41   |   73 / 165  | 1      | 0x40    | ✔️    | **TVF Cutoff Frequency Key Follow**<br/>Range: -20 - +20<br/>Changes to TVF cutoff filter frequency based on note value. The change per key equals parameter value / 10. The range for keys being affected is specified by _TVF Cutoff Frequency Key Follow Direction_ above. |
|  42   |   74 / 166  | 1      | 0x00    | ✔️    | **LFO1 TVF Depth**<br/>Range: 1 - 127<br/> Specifies how much the LFO1 will affect the cutoff filter frequency. Function described by lookup table "LFO TVF Depth" in CPU ROM. Table in cents.  |
|  43   |   75 / 167  | 1      | 0x00    | ✔️    | **LFO2 TVF Depth**<br/>Range: 1 - 127<br/> Specifies how much the LFO2 will affect the cutoff filter frequency. See description of _LFO1 TVF Depth_ above.    |
|  44   |   76 / 168  | 1      | 0x00    | ❎    | **TVF Envelope Depth**<br/>Range: 1 - 127<br/>Factor of the effect of envelope values. |
|  45   |   77 / 169  | 1      | 0x40    | ❎    | **TVF Envelope Level L1**<br/>Range: -63 - 63<br/> Relative change to filter cutoff value.       |
|  46   |   78 / 170  | 1      | 0x40    | ❎    | **TVF Envelope Level L2**<br/>Range: -63 - 63<br/> Relative change to filter cutoff value.       |
|  47   |   79 / 171  | 1      | 0x40    | ❎    | **TVF Envelope Level L3**<br/>Range: -63 - 63<br/> Relative change to filter cutoff value.       |
|  48   |   80 / 172  | 1      | 0x40    | ❎    | **TVF Envelope Level L4**<br/>Range: -63 - 63<br/> Relative change to filter cutoff value.       |
|  49   |   81 / 173  | 1      | 0x40    | ❎    | **TVF Envelope Level L5**<br/>Range: -63 - 63<br/> Relative change to filter cutoff value.       |
|  50   |   82 / 174  | 1      | 0x00    | ✔️    | **TVF Envelope Time T1**<br/>Range: 1 - 127<br/> Time for envelope to change from L0 (always 0 or 0x40 in ROM) to L1. See description from TVA envelope. |
|  51   |   83 / 175  | 1      | 0x00    | ✔️    | **TVF Envelope Time T2**<br/>Range: 1 - 127<br/> Same as for TVA. |
|  52   |   84 / 176  | 1      | 0x00    | ✔️    | **TVF Envelope Time T3**<br/>Range: 1 - 127<br/> Same as for TVA. |
|  53   |   85 / 177  | 1      | 0x00    | ✔️    | **TVF Envelope Time T4**<br/>Range: 1 - 127<br/> Same as for TVA. |
|  54   |   86 / 178  | 1      | 0x00    | ✔️    | **TVF Envelope Time T5**<br/>Range: 1 - 127<br/> Same as for TVA. |
|  55   |   87 / 179  | 1      | 0x40    | N/A   | _Unused_           |
|  56   |   88 / 180  | 1      | 0x00    | ❌    | Space voice? <br/>Range: 0 - +10<br/>    |
|  57   |   89 / 181  | 1      | 0x00    | ✔️    | **TVF Envelope Time Key Follow T1-T4 Mapping**<br/>Range: 0 - 3<br/> Specifies which lookup table to use for mapping MIDI keys for the _TVF Envelope Time Key Follow T1-T4_ calculation below. Note that there is only one mapping defined in the SC-55 v1.20 PROGROM, all values other than 0 will basically point to a value that disables the _TVF Envelope Time Key Follow T1-T4_ feature. |
|  58   |   90 / 182  | 1      | 0x00    | ✔️    | **TVF Envelope Time Key Follow T5 Mapping**<br/>Range: 0 - 3<br/> Specifies which lookup table to use for mapping MIDI keys for the _TVF Envelope Time Key Follow T5_ calculation below. See comments on _TVF Envelope Time Key Follow T1-T4_ above. Note also that this feature is never used on the SC-55 v1.20 PROGROM. |
|  59   |   91 / 183  | 1      | 0x40    | ✔️    | **TVF Envelope Time Key Follow T1-T4**<br/>Range: -20 - +20<br/>Defines how much the TVF envelope duration for attack and decays phases (T1 - T4) are adjusted based on key position. See [Pitch Envelope Time Key Follow T1-T4](#pitch-envelope-time-key-follow-t1-t4) for more information. |
|  60   |   92 / 184  | 1      | 0x40    | ✔️    | **TVF Envelope Time Key Follow T5**<br/>Range: -20 - +20<br/>Same as _TVF Envelope Time Key Follow T1-T4_ above, but for the release phase. |
|  61   |   93 / 185  | 1      | 0x40    | ✔️    | **TVF Cutoff Velocity Sensitivity**<br/>Range: -10 - +10<br/>Changes TVF cutoff frequency based on key velocity. Stronger effect the lower the key velocity is, and no effect when velocity = 127.  Function is WIP |
|  62   |   94 / 186  | 1      | 0x40    | ✔️    | **TVF Envelope Time Velocity Sensitivity T1-T2**<br/>Range: -10 - +10<br/>Increases or decreases the TVF envelope attack times based on key velocity. The lower the velocity is, the stronger the effect is. Uses the TimeKeyFollowDiv lookup table for calculating change in time (see Envelope class for exact calculations). <br/> &nbsp; 1 - 10 => Exponential increase in time with reduced velocity<br/> &nbsp; 0 => No effect<br/> &nbsp; -1 - -10 => Linear reduction in time with reduced velocity |
|  63   |   95 / 187  | 1      | 0x40    | ✔️    | **TVF Envelope Time Velocity Sensitivity T3-T5**<br/>Range: -10 - +10<br/>Same as _TVF Envelope Time Velocity Sensitivity T1-T2_ above, but for the decay phases and release phase of the TVF envelope.   |
|  64   |   96 / 188  | 1      | 0x00    | ✔️    | **TVA Level Velocity Curve**  <br/>Range: 0 - 9<br/> Selects velocity curve for volume attenuation. Uses a list of 10 consecutive lookup tables in the PROGROM, with key velocity as index, to get the attenuation level. Note that the first lookup table (0) is a linear 1:1 curve. |
|  65   |   97 / 189  | 1      | 0x00    | N/A   | _Unused_           |
|  66   |   98 / 190  | 1      | 0x00    | ❌    | Pressure sensitivity (A) <br/>Range: 0 - +100?<br/> |
|  67   |   99 / 191  | 1      | 0x7F    | N/A   | _Unused_          |
|  68   |  100 / 192  | 1      | 0x7F    | N/A   | _Unused_           |
|  69   |  101 / 193  | 1      | 0x00    | ✔️    | **TVA Level** <br/>Range: 1 - 127 <br/>Defines volume attenuation for this partial. The range has the same attenuation level function as all other volume attenuations, see _Volume Attenuation_ in _Instrument Parameters_ for more information. |
|  70   |  102 / 194  | 1      | 0x00    | ✔️    | **TVA Bias Point** <br/>Range: 0 - 2<br/>TVA bias on the Sound Canvas is somewhat simpler than on later models. This parameter sets the key position where volume starts to change:<br/> &nbsp; 0 => Bias centered around key #64<br/> &nbsp; 1 => Bias starts on key #85 (bias only on keys >= #85)<br/> &nbsp; 2 => Static Bias equal for all keys |
|  71   |  103 / 195  | 1      | 0x40    | ✔️    | **TVA Bias Level** <br/>Range: -20 - +20<br/>The rate of change in TVA volume following the distance from _TVA Bias Point_. A value of 0 makes no effect and basically turns the TVA bias feature off. The TVABias lookup table is used for calculating the volume effect.  |
|  72   |  104 / 196  | 1      | 0x00    | ✔️    | **LFO1 TVA Depth** <br/>Range: 0 - 127, 128 - 255 <br/>Specifies how much the LFO1 will affect volume level.<br/> &nbsp; 7 LSB => Amount of modulation. <br/> &nbsp; 1 MSB => LFO value to be inverted if true.<br/> |
|  73   |  105 / 197  | 1      | 0x00    | ✔️    | **LFO2 TVA Depth** <br/>Range: 0 - 127, 128 - 255<br/> Specifies how much the LFO2 will affect level. For details, see _LFO1 TVA Depth_ above.   |
|  74   |  106 / 198  | 1      | 0x00    | ✔️    | **TVA Envelope Level L1** <br/> Range: 0 - 127 <br/> Volume level for T1, 1st attack phase. |
|  75   |  107 / 199  | 1      | 0x00    | ✔️    | **TVA Envelope Level L2** <br/> Range: 0 - 127 <br/> Volume level for T2, the 2nd attack phase. |
|  76   |  108 / 200  | 1      | 0x00    | ✔️    | **TVA Envelope Level L3** <br/> Range: 0 - 127 <br/> Volume level for T3, 1st decay phase. |
|  77   |  109 / 201  | 1      | 0x00    | ✔️    | **TVA Envelope Level L4** <br/> Range: 0 - 127 <br/> Volume level for T4, 2nd decay phase. If this is non-zero, there will be a sustained tone at this level after P4 is complete and until key release. |
|  78   |  110 / 202  | 1      | 0x00    | ✔️    | **TVA Envelope Time T1** <br/> Range: 0 - 255 <br/> Time duration for 1st attack phase. The MSB specify the transition curve <br/> &nbsp; 0 => Exponential curve <br/> &nbsp; 1 => Linear curve <br/> Remaining 7 bit describes the time; see [Pitch Envelope Duration P1](#pitch-envelope-duration-p1) for more information. Note that TVA Envelope Level L0 is always 0. |
|  79   |  111 / 203  | 1      | 0x00    | ✔️    | **TVA Envelope Time T2** <br/> Range: 0 - 255 <br/> Time duration for 2nd attack phase.  See P1 above. |
|  80   |  112 / 204  | 1      | 0x00    | ✔️    | **TVA Envelope Time T3** <br/> Range: 0 - 255 <br/> Time duration for 1st decay phase.  See T1 above. |
|  81   |  113 / 205  | 1      | 0x00    | ✔️    | **TVA Envelope Time T4** <br/> Range: 0 - 255 <br/> Time duration for 2nd decay phase.  See T1 above. |
|  82   |  114 / 206  | 1      | 0x00    | ✔️    | **TVA Envelope Time T5** <br/> Range: 0 - 255 <br/> Time duration for release phase. Note that TVA Envelope Level L5 is always 0. See T1 above. |
|  83   |  115 / 207  | 1      | 0x00    | ❌    | Note high? <br/> Range: 0 - 127 <br/> |
|  84   |  116 / 208  | 1      | 0x00    | ❌    | Note low? <br/> Range: 0 - 127 <br/>  |
|  85   |  117 / 209  | 1      | 0x00    | ✔️    | **TVA Envelope Time Key Presets T1-T4**<br/>Range: 0 - 2<br/> &nbsp; 0 => Standard key follow found by using lookuptable<br/> &nbsp; 1 => TVA envelope times are inverted by using another lookup table<br/> &nbsp; 2 => TVA envelope times are adjusted as with Preset = 1, but with key number fixed at 127 |
|  86   |  118 / 210  | 1      | 0x00    | ✔️    | **TVA Envelope Time Key Presets T5**<br/>Range: 0 - 2<br/>Same as effect as _TVA Envelope Time Presets T1-T4_ above, but for the release phase. |
|  87   |  119 / 211  | 1      | 0x40    | ✔️    | **TVA Envelope Time Key Follow T1-T4**<br/>Range: -20 - +20<br/>Defines how much the TVA envelope duration for attack and decays phases (T1 - T4) are adjusted based on key position. See [Pitch Envelope Time Key Follow T1-T4](#pitch-envelope-time-key-follow-t1-t4) for more information. |
|  88   |  120 / 212  | 1      | 0x40    | ✔️    | **TVA Envelope Time Key Follow T5**<br/>Range: -20 - +20<br/>Same effect as _TVA Envelope Time Key Follow T1-T4_ above, but for the release phase.|
|  89   |  121 / 213  | 1      | 0x40    | ✔️    | **TVA Envelope Time Velocity Sensitivity T1-T2**<br/>Range: -10 - +10<br/>Increases or decreases the TVA envelope attack times based on key velocity. The lower the velocity is, the stronger the effect is. Uses the TimeKeyFollowDiv lookup table for calculating change in time (see Envelope class for exact calculations). <br/> &nbsp; 1 - 10 => Exponential increase in time with reduced velocity<br/> &nbsp; 0 => No effect<br/> &nbsp; -1 - -10 => Linear reduction in time with reduced velocity |
|  90   |  122 / 214  | 1      | 0x40    | ✔️    | **TVA Envelope Time Velocity Sensitivity T3-T5**<br/>Range: -10 - +10<br/>Same effect as _TVA Envelope Time Velocity Sensitivity T1-T2_ above, but for the decay phases and the release phase. |
|  91   |  123 / 215  | 1      | 0x00    | N/A   | Unused      |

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


### Initial values

| Address           | Name                   | Description |
| -------           | ----                   | ----------- |
| 0x3CA00 - 0x3CA47 |Initial values (Common) | Initial values of System Common and Patch Common |
| 0x3CA48 - 0x3D147 |Initial values (Blocks) | Initial values of each block / part (112 bytes each) |

Initial values of the internal state. The SC-55 stores its internal state at 0x8000-0x905F in its RAM. This area is sent and received by bulk dump transmission and reception.

Below is a table showing the content of the initial values stored in ROM together with RAM address and SysEx bulk dump addresses. 

| ROM Addr. | RAM Addr. | Bulk Dump Addr. | Length | Category | Description |
| ------- | ------ | -------- | --- | ------------- | -- |
| 0x3CA00 | 0x8000 | 48 00 00 |   2 | System        | Master Tune |
| 0x3CA02 | 0x8002 | 48 00 04 |   1 | System        | Master Volume |
| 0x3CA03 | 0x8003 | 48 00 06 |   1 | System        | LGC Controller Number |
| 0x3CA04 | 0x8004 | 48 00 08 |   1 | System        | Unknown |
| 0x3CA05 | 0x8005 | 48 00 0A |   1 | System        | Master Key Shift |
| 0x3CA06 | 0x8006 | 48 00 0C |   1 | System        | Master Pan |
| 0x3CA07 | 0x8007 | 48 00 0E |   1 | System        | Unknown |
| 0x3CA08 | 0x8008 | 48 00 10 |  16 | Patch Common  | Patch Name |
| 0x3CA18 | 0x8018 | 48 00 30 |  16 | Patch Common  | Voice Reserve |
| 0x3CA28 | 0x8028 | 48 00 50 |   1 | Patch Common  | Assigner Separate Wall |
| 0x3CA29 | 0x8029 | 48 00 52 |   1 | Patch Common  | Unknown |
| 0x3CA2A | 0x802A | 48 00 54 |   1 | Patch Common  | Reverb Macro |
| 0x3CA2B | 0x802B | 48 00 56 |   1 | Patch Common  | Reverb Character |
| 0x3CA2C | 0x802C | 48 00 58 |   1 | Patch Common  | Reverb Pre-LPF |
| 0x3CA2D | 0x802D | 48 00 5A |   1 | Patch Common  | Reverb Level |
| 0x3CA2E | 0x802E | 48 00 5C |   1 | Patch Common  | Reverb Time |
| 0x3CA2F | 0x802F | 48 00 5E |   1 | Patch Common  | Reverb Delay Feedback |
| 0x3CA30 | 0x8030 | 48 00 60 |   1 | Patch Common  | Reverb Send Level to Chorus |
| 0x3CA31 | 0x8031 | 48 00 62 |   1 | Patch Common  | Reverb Pre-Delay Time |
| 0x3CA32 | 0x8032 | 48 00 64 |   1 | Patch Common  | Chorus Macro |
| 0x3CA33 | 0x8033 | 48 00 66 |   1 | Patch Common  | Chorus Pre-LPF |
| 0x3CA34 | 0x8034 | 48 00 68 |   1 | Patch Common  | Chorus Level |
| 0x3CA35 | 0x8035 | 48 00 6A |   1 | Patch Common  | Chorus Feedback |
| 0x3CA36 | 0x8036 | 48 00 6C |   1 | Patch Common  | Chorus Delay |
| 0x3CA37 | 0x8037 | 48 00 6E |   1 | Patch Common  | Chorus Rate |
| 0x3CA38 | 0x8038 | 48 00 70 |   1 | Patch Common  | Chorus Depth |
| 0x3CA39 | 0x8039 | 48 00 72 |   1 | Patch Common  | Chorus Send Level to Reverb |
| 0x3CA3A | 0x803A | 48 00 74 |   1 | Patch Common  | Chorus Send Level to Delay |
| 0x3CA3B | 0x803B | 48 00 76 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Macro) |
| 0x3CA3C | 0x803C | 48 00 78 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Pre-LPF) |
| 0x3CA3D | 0x803D | 48 00 7A |   1 | Patch Common  | Unknown (SC-88 or later: Delay Time Center) |
| 0x3CA3E | 0x803E | 48 00 7C |   1 | Patch Common  | Unknown (SC-88 or later: Delay Time Ratio Left) |
| 0x3CA3F | 0x803F | 48 00 7E |   1 | Patch Common  | Unknown (SC-88 or later: Delay Time Ratio Right) |
| 0x3CA40 | 0x8040 | 48 01 00 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Level Center) |
| 0x3CA41 | 0x8041 | 48 01 02 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Level Left) |
| 0x3CA42 | 0x8042 | 48 01 04 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Level Right) |
| 0x3CA43 | 0x8043 | 48 01 06 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Level) |
| 0x3CA44 | 0x8044 | 48 01 08 |   1 | Patch Common  | Unknown (SC-88 or later: Delay Feedback) |
| 0x3CA45 | 0x8045 | 48 01 0A |   1 | Patch Common  | Unknown (SC-88 or later: Delay Send Level to Reverb) |
| 0x3CA46 | 0x8046 | 48 01 0C |   1 | Patch Common  | Unknown |
| 0x3CA47 | 0x8047 | 48 01 0E |   1 | Patch Common  | Unknown |
| 0x3CA48 | 0x8048 | 48 01 10 |   1 | Patch Part 10 | Bank Select |
| 0x3CA49 | 0x8049 | 48 01 12 |   1 | Patch Part 10 | Program Change |
| 0x3CA4A | 0x804A | 48 01 14 |   1 | Patch Part 10 | Rx. NRPN/PB/CAf/PC/PAf/Note/Soft |
| 0x3CA4B | 0x804B | 48 01 16 |   1 | Patch Part 10 | Rx. Sos/Por/Hold/Exp/Pan/Vol/Mod/RPN |
| 0x3CA4C | 0x804C | 48 01 18 |   1 | Patch Part 10 | Rx. Channel |
| 0x3CA4D | 0x804D | 48 01 1A |   1 | Patch Part 10 | Mono/Poly, Assign, Rhythm |
| 0x3CA4E | 0x804E | 48 01 1C |   1 | Patch Part 10 | Pitch Key Shift |
| 0x3CA4F | 0x804F | 48 01 1E |   1 | Patch Part 10 | Pitch Offset Fine |
| 0x3CA50 | 0x8050 | 48 01 20 |   1 | Patch Part 10 | Part Level |
| 0x3CA51 | 0x8051 | 48 01 22 |   1 | Patch Part 10 | Part Panpot |
| 0x3CA52 | 0x8052 | 48 01 24 |   1 | Patch Part 10 | Velocity Sense Depth |
| 0x3CA53 | 0x8053 | 48 01 26 |   1 | Patch Part 10 | Velocity Sense Offset |
| 0x3CA54 | 0x8054 | 48 01 28 |   1 | Patch Part 10 | Keyboard Range Low |
| 0x3CA55 | 0x8055 | 48 01 2A |   1 | Patch Part 10 | Keyboard Range High |
| 0x3CA56 | 0x8056 | 48 01 2C |   1 | Patch Part 10 | Chorus Send Level |
| 0x3CA57 | 0x8057 | 48 01 2E |   1 | Patch Part 10 | Reverb Send Level |
| 0x3CA58 | 0x8058 | 48 01 30 |   1 | Patch Part 10 | Tone Modify 1 (Vibrato Rate) |
| 0x3CA59 | 0x8059 | 48 01 32 |   1 | Patch Part 10 | Tone Modify 2 (Vibrato Depth) |
| 0x3CA5A | 0x805A | 48 01 34 |   1 | Patch Part 10 | Tone Modify 3 (TVF Cutoff Freq) |
| 0x3CA5B | 0x805B | 48 01 36 |   1 | Patch Part 10 | Tone Modify 4 (TVF Resonance) |
| 0x3CA5C | 0x805C | 48 01 38 |   1 | Patch Part 10 | Tone Modify 5 (TVF & TVA Env. Attack) |
| 0x3CA5D | 0x805D | 48 01 3A |   1 | Patch Part 10 | Tone Modify 6 (TVF & TVA Env. Decay) |
| 0x3CA5E | 0x805E | 48 01 3C |   1 | Patch Part 10 | Tone Modify 7 (TVF & TVA Env. Release) |
| 0x3CA5F | 0x805F | 48 01 3E |   1 | Patch Part 10 | Tone Modify 8 (Vibrato Delay) |
| 0x3CA60 | 0x8060 | 48 01 40 |   1 | Patch Part 10 | Unknown (SC-55mkII or later: Rx. Bank Select MSB/LSB, Tone Remain) |
| 0x3CA61 | 0x8061 | 48 01 42 |   1 | Patch Part 10 | Unknown (SC-88 or later: Delay Send Level) |
| 0x3CA62 | 0x8062 | 48 01 44 |   1 | Patch Part 10 | Scale Tuning C |
| 0x3CA63 | 0x8063 | 48 01 46 |   1 | Patch Part 10 | Scale Tuning C# |
| 0x3CA64 | 0x8064 | 48 01 48 |   1 | Patch Part 10 | Scale Tuning D |
| 0x3CA65 | 0x8065 | 48 01 4A |   1 | Patch Part 10 | Scale Tuning D# |
| 0x3CA66 | 0x8066 | 48 01 4C |   1 | Patch Part 10 | Scale Tuning E |
| 0x3CA67 | 0x8067 | 48 01 4E |   1 | Patch Part 10 | Scale Tuning F |
| 0x3CA68 | 0x8068 | 48 01 50 |   1 | Patch Part 10 | Scale Tuning F# |
| 0x3CA69 | 0x8069 | 48 01 52 |   1 | Patch Part 10 | Scale Tuning G |
| 0x3CA6A | 0x806A | 48 01 54 |   1 | Patch Part 10 | Scale Tuning G# |
| 0x3CA6B | 0x806B | 48 01 56 |   1 | Patch Part 10 | Scale Tuning A |
| 0x3CA6C | 0x806C | 48 01 58 |   1 | Patch Part 10 | Scale Tuning A# |
| 0x3CA6D | 0x806D | 48 01 5A |   1 | Patch Part 10 | Scale Tuning B |
| 0x3CA6E | 0x806E | 48 01 5C |   1 | Patch Part 10 | CC1 Controller Number |
| 0x3CA6F | 0x806F | 48 01 5E |   1 | Patch Part 10 | CC2 Controller Number |
| 0x3CA70 | 0x8070 | 48 01 60 |   1 | Patch Part 10 | Mod. Pitch Control |
| 0x3CA71 | 0x8071 | 48 01 62 |   1 | Patch Part 10 | Mod. TVF Cutoff Control |
| 0x3CA72 | 0x8072 | 48 01 64 |   1 | Patch Part 10 | Mod. Amplitude Control |
| 0x3CA73 | 0x8073 | 48 01 66 |   1 | Patch Part 10 | Unknown |
| 0x3CA74 | 0x8074 | 48 01 68 |   1 | Patch Part 10 | Mod. LFO1 Rate Control |
| 0x3CA75 | 0x8075 | 48 01 6A |   1 | Patch Part 10 | Mod. LFO1 Pitch Depth |
| 0x3CA76 | 0x8076 | 48 01 6C |   1 | Patch Part 10 | Mod. LFO1 TVF Depth |
| 0x3CA77 | 0x8077 | 48 01 6E |   1 | Patch Part 10 | Mod. LFO1 TVA Depth |
| 0x3CA78 | 0x8078 | 48 01 70 |   1 | Patch Part 10 | Mod. LFO2 Rate Control |
| 0x3CA79 | 0x8079 | 48 01 72 |   1 | Patch Part 10 | Mod. LFO2 Pitch Depth |
| 0x3CA7A | 0x807A | 48 01 74 |   1 | Patch Part 10 | Mod. LFO2 TVF Depth |
| 0x3CA7B | 0x807B | 48 01 76 |   1 | Patch Part 10 | Mod. LFO2 TVA Depth |
| 0x3CA7C | 0x807C | 48 01 78 |   1 | Patch Part 10 | Bend Pitch Control |
| 0x3CA7D | 0x807D | 48 01 7A |   1 | Patch Part 10 | Bend TVF Cutoff Control |
| 0x3CA7E | 0x807E | 48 01 7C |   1 | Patch Part 10 | Bend Amplitude Control |
| 0x3CA7F | 0x807F | 48 01 7E |   1 | Patch Part 10 | Unknown |
| 0x3CA80 | 0x8080 | 48 02 00 |   1 | Patch Part 10 | Bend LFO1 Rate Control |
| 0x3CA81 | 0x8081 | 48 02 02 |   1 | Patch Part 10 | Bend LFO1 Pitch Depth |
| 0x3CA82 | 0x8082 | 48 02 04 |   1 | Patch Part 10 | Bend LFO1 TVF Depth |
| 0x3CA83 | 0x8083 | 48 02 06 |   1 | Patch Part 10 | Bend LFO1 TVA Depth |
| 0x3CA84 | 0x8084 | 48 02 08 |   1 | Patch Part 10 | Bend LFO2 Rate Control |
| 0x3CA85 | 0x8085 | 48 02 0A |   1 | Patch Part 10 | Bend LFO2 Pitch Depth |
| 0x3CA86 | 0x8086 | 48 02 0C |   1 | Patch Part 10 | Bend LFO2 TVF Depth |
| 0x3CA87 | 0x8087 | 48 02 0E |   1 | Patch Part 10 | Bend LFO2 TVA Depth |
| 0x3CA88 | 0x8088 | 48 02 10 |   1 | Patch Part 10 | CAf Pitch Control |
| 0x3CA89 | 0x8089 | 48 02 12 |   1 | Patch Part 10 | CAf TVF Cutoff Control |
| 0x3CA8A | 0x808A | 48 02 14 |   1 | Patch Part 10 | CAf Amplitude Control |
| 0x3CA8B | 0x808B | 48 02 16 |   1 | Patch Part 10 | Unknown |
| 0x3CA8C | 0x808C | 48 02 18 |   1 | Patch Part 10 | CAf LFO1 Rate Control |
| 0x3CA8D | 0x808D | 48 02 1A |   1 | Patch Part 10 | CAf LFO1 Pitch Depth |
| 0x3CA8E | 0x808E | 48 02 1C |   1 | Patch Part 10 | CAf LFO1 TVF Depth |
| 0x3CA8F | 0x808F | 48 02 1E |   1 | Patch Part 10 | CAf LFO1 TVA Depth |
| 0x3CA90 | 0x8090 | 48 02 20 |   1 | Patch Part 10 | CAf LFO2 Rate Control |
| 0x3CA91 | 0x8091 | 48 02 22 |   1 | Patch Part 10 | CAf LFO2 Pitch Depth |
| 0x3CA92 | 0x8092 | 48 02 24 |   1 | Patch Part 10 | CAf LFO2 TVF Depth |
| 0x3CA93 | 0x8093 | 48 02 26 |   1 | Patch Part 10 | CAf LFO2 TVA Depth |
| 0x3CA94 | 0x8094 | 48 02 28 |   1 | Patch Part 10 | PAf Pitch Control |
| 0x3CA95 | 0x8095 | 48 02 2A |   1 | Patch Part 10 | PAf TVF Cutoff Control |
| 0x3CA96 | 0x8096 | 48 02 2C |   1 | Patch Part 10 | PAf Amplitude Control |
| 0x3CA97 | 0x8097 | 48 02 2E |   1 | Patch Part 10 | Unknown |
| 0x3CA98 | 0x8098 | 48 02 30 |   1 | Patch Part 10 | PAf LFO1 Rate Control |
| 0x3CA99 | 0x8099 | 48 02 32 |   1 | Patch Part 10 | PAf LFO1 Pitch Depth |
| 0x3CA9A | 0x809A | 48 02 34 |   1 | Patch Part 10 | PAf LFO1 TVF Depth |
| 0x3CA9B | 0x809B | 48 02 36 |   1 | Patch Part 10 | PAf LFO1 TVA Depth |
| 0x3CA9C | 0x809C | 48 02 38 |   1 | Patch Part 10 | PAf LFO2 Rate Control |
| 0x3CA9D | 0x809D | 48 02 3A |   1 | Patch Part 10 | PAf LFO2 Pitch Depth |
| 0x3CA9E | 0x809E | 48 02 3C |   1 | Patch Part 10 | PAf LFO2 TVF Depth |
| 0x3CA9F | 0x809F | 48 02 3E |   1 | Patch Part 10 | PAf LFO2 TVA Depth |
| 0x3CAA0 | 0x80A0 | 48 02 40 |   1 | Patch Part 10 | CC1 Pitch Control |
| 0x3CAA1 | 0x80A1 | 48 02 42 |   1 | Patch Part 10 | CC1 TVF Cutoff Control |
| 0x3CAA2 | 0x80A2 | 48 02 44 |   1 | Patch Part 10 | CC1 Amplitude Control |
| 0x3CAA3 | 0x80A3 | 48 02 46 |   1 | Patch Part 10 | Unknown |
| 0x3CAA4 | 0x80A4 | 48 02 48 |   1 | Patch Part 10 | CC1 LFO1 Rate Control |
| 0x3CAA5 | 0x80A5 | 48 02 4A |   1 | Patch Part 10 | CC1 LFO1 Pitch Depth |
| 0x3CAA6 | 0x80A6 | 48 02 4C |   1 | Patch Part 10 | CC1 LFO1 TVF Depth |
| 0x3CAA7 | 0x80A7 | 48 02 4E |   1 | Patch Part 10 | CC1 LFO1 TVA Depth |
| 0x3CAA8 | 0x80A8 | 48 02 50 |   1 | Patch Part 10 | CC1 LFO2 Rate Control |
| 0x3CAA9 | 0x80A9 | 48 02 52 |   1 | Patch Part 10 | CC1 LFO2 Pitch Depth |
| 0x3CAAA | 0x80AA | 48 02 54 |   1 | Patch Part 10 | CC1 LFO2 TVF Depth |
| 0x3CAAB | 0x80AB | 48 02 56 |   1 | Patch Part 10 | CC1 LFO2 TVA Depth |
| 0x3CAAC | 0x80AC | 48 02 58 |   1 | Patch Part 10 | CC2 Pitch Control |
| 0x3CAAD | 0x80AD | 48 02 5A |   1 | Patch Part 10 | CC2 TVF Cutoff Control |
| 0x3CAAE | 0x80AE | 48 02 5C |   1 | Patch Part 10 | CC2 Amplitude Control |
| 0x3CAAF | 0x80AF | 48 02 5E |   1 | Patch Part 10 | Unknown |
| 0x3CAB0 | 0x80B0 | 48 02 60 |   1 | Patch Part 10 | CC2 LFO1 Rate Control |
| 0x3CAB1 | 0x80B1 | 48 02 62 |   1 | Patch Part 10 | CC2 LFO1 Pitch Depth |
| 0x3CAB2 | 0x80B2 | 48 02 64 |   1 | Patch Part 10 | CC2 LFO1 TVF Depth |
| 0x3CAB3 | 0x80B3 | 48 02 66 |   1 | Patch Part 10 | CC2 LFO1 TVA Depth |
| 0x3CAB4 | 0x80B4 | 48 02 68 |   1 | Patch Part 10 | CC2 LFO2 Rate Control |
| 0x3CAB5 | 0x80B5 | 48 02 6A |   1 | Patch Part 10 | CC2 LFO2 Pitch Depth |
| 0x3CAB6 | 0x80B6 | 48 02 6C |   1 | Patch Part 10 | CC2 LFO2 TVF Depth |
| 0x3CAB7 | 0x80B7 | 48 02 6E |   1 | Patch Part 10 | CC2 LFO2 TVA Depth |
| 0x3CAB8 | 0x80B8 | 48 02 70 | 112 | Patch Part 1  | (Same as Patch Part 10) |
| 0x3CB28 | 0x8128 | 48 04 50 | 112 | Patch Part 2  | (Same as Patch Part 10) |
| 0x3CB98 | 0x8198 | 48 06 30 | 112 | Patch Part 3  | (Same as Patch Part 10) |
| 0x3CC08 | 0x8208 | 48 08 10 | 112 | Patch Part 4  | (Same as Patch Part 10) |
| 0x3CC78 | 0x8278 | 48 09 70 | 112 | Patch Part 5  | (Same as Patch Part 10) |
| 0x3CCE8 | 0x82E8 | 48 0b 50 | 112 | Patch Part 6  | (Same as Patch Part 10) |
| 0x3CD58 | 0x8358 | 48 0d 30 | 112 | Patch Part 7  | (Same as Patch Part 10) |
| 0x3CDC8 | 0x83C8 | 48 0f 10 | 112 | Patch Part 8  | (Same as Patch Part 10) |
| 0x3CE38 | 0x8438 | 48 10 70 | 112 | Patch Part 9  | (Same as Patch Part 10) |
| 0x3CEA8 | 0x84A8 | 48 12 50 | 112 | Patch Part 11 | (Same as Patch Part 10) |
| 0x3CF18 | 0x8518 | 48 14 30 | 112 | Patch Part 12 | (Same as Patch Part 10) |
| 0x3CF88 | 0x8588 | 48 16 10 | 112 | Patch Part 13 | (Same as Patch Part 10) |
| 0x3CFF8 | 0x85F8 | 48 17 70 | 112 | Patch Part 14 | (Same as Patch Part 10) |
| 0x3D068 | 0x8668 | 48 19 50 | 112 | Patch Part 15 | (Same as Patch Part 10) |
| 0x3D0D8 | 0x86D8 | 48 1b 30 | 112 | Patch Part 16 | (Same as Patch Part 10) |
|         |        | 49 00 00 | 128 | Drum Setup 1  | Play Note Number |
|         |        | 49 02 00 | 128 | Drum Setup 1  | Level |
|         |        | 49 04 00 | 128 | Drum Setup 1  | Assign Group Number |
|         |        | 49 06 00 | 128 | Drum Setup 1  | Panpot |
|         |        | 49 08 00 | 128 | Drum Setup 1  | Reverb Depth |
|         |        | 49 0a 00 | 128 | Drum Setup 1  | Chorus Depth |
|         |        | 49 0c 00 | 128 | Drum Setup 1  | Rx. Note On/Off |
|         |        | 49 0e 00 |  12 | Drum Setup 1  | Drum Map Name |
|         |        | 49 10 00 | 128 | Drum Setup 2  | Play Note Number |
|         |        | 49 12 00 | 128 | Drum Setup 2  | Level |
|         |        | 49 14 00 | 128 | Drum Setup 2  | Assign Group Number |
|         |        | 49 16 00 | 128 | Drum Setup 2  | Panpot |
|         |        | 49 18 00 | 128 | Drum Setup 2  | Reverb Depth |
|         |        | 49 1a 00 | 128 | Drum Setup 2  | Chorus Depth |
|         |        | 49 1c 00 | 128 | Drum Setup 2  | Rx. Note On/Off |
|         |        | 49 1e 00 |  12 | Drum Setup 2  | Drum Map Name |


### Lookup tables
Most of the lookup tables are one the [CPU ROM](SC‐55-CPU-ROM#lookup-tables), but there are a few tables also in the Control ROM. This is most likely due to the size limitation of the CPU ROM and the Control ROM having free space.

| Address | Size <br/>(bytes) | Unit <br/>(bits) | EmuSC | Description |
| ------- | ----------------- | ---------------- | ----- | ----------- |
| 0x3D1E8 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #0** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D268 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #1** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D2E8 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #2** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D368 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #3** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D3E8 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #4** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D468 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #5** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D4E8 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #6** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D568 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #7** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D5E8 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #8** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D668 | 128   | 8    | ✔️    | **TVA/TVF Velocity Curve #9** <a href="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf"><img width="128" align="right" alt="Velocity Curves LUT" src="https://github.com/user-attachments/assets/cd4506ee-e50f-41ab-b4af-46040ff22aaf" /></a> <br/> &nbsp; Index: MIDI key velocity <br/> &nbsp; Output: Level (volume) |
| 0x3D6E8 | 1418  |      |       | *Unused*               |
| 0x3DC72 | 272 + <br/> 4608 | 16   | ✔️    | **Lookup table map for 9 parameters** (only 7 used) <br/>  &nbsp; Index: LUT/function + value <br/>  &nbsp; Output: Depends on LUT <br/> &rarr; LUT Map\[0\](0): TVA Bias Point <br/> &rarr; LUT Map\[1\](16): TVA Envelope Time Key Follow Presets T1-T4 <br/> &rarr; LUT Map\[2\](32): TVA Envelope Time Key Follow Presets T5 <br/> &rarr; LUT Map\[3\](48): TVF Cutoff Frequency Key Follow (dir. = 0 - 4) <br/> &rarr; LUT Map\[4\](64): TVF Envelope Key Follow T1-T4 <br/> &rarr; LUT Map\[5\](80): TVF Envelope Time Key Follow T5 <br/> &rarr; LUT Map\[6\](96): Pitch Correction Curves <br/> &rarr; LUT Map\[7\](104): *Not used* <br/> &rarr; LUT Map\[8\](120): *Not used*    |
| 0x3EF82 | 4002  | 16   | ❌    | **Unknown** <br/> Seems not to be used, and is also not present in the SC-55mkII ROM |
| 0x3FF24 | 220   |      |       | *Unused* |


## Credits
Most of the memory structure used in the original SC-55 was reverse-engineered and documented by [Kitrinx](https://github.com/Kitrinx) as part of the [SC55_Soundfont](https://github.com/Kitrinx/SC55_Soundfont) project. Initial values, SysEx messages and some other parts where found and documented by [shingo45endo](https://github.com/shingo45endo). The remaining details have been found and documented by [skjelten](https://github.com/skjelten) as part of the EmuSC project.