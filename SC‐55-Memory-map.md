When analyzing the machine code on the CPU and Control ROMs, the memory map is important to understand which values are used where. Below are the most important memory structures, such as the Note Partial, and their data and memory locations. The memory map is based on the SC-55 CPU ROM v. 1.20.

## Note Partial memory structure
The Note Partial is the main building block of the SC-55 synth and contains all calculations needed to play a Partial. These are ordered in a ring buffer of 24 (the SC-55 have a maximum polyphony of 24 Note Partials) structs with data. The memory location for each of these Note Partials are defined in the Note Partials lookup table, with each Note Partial having 0x12a (298) bytes of memory, indexed from -0x80 to 0xaa.

| Offset | Size | Description |
| -----: | :--: | :---------- |
|  -0x80 | Word | LFO1 TVA Depth corrected for neg. value and byte swap |
|  -0x7e | Word | LFO1 TVF Depth corrected for neg. value and after LUT.LFOTVFDepth[] |
|  -0x7c | Word | LFO1 Pitch Depth corrected for Vibrato Depth etc. and after LUT.LFOPitchDepth[] |
|  -0x7a | Word | LFO1 TVA Depth including LFO1 fade (after -0x80) |
|  -0x78 | Word | LFO1 TVF Depth including LFO1 fade (after -0x7e) |
|  -0x76 | Word | LFO1 Pitch Depth including LFO1 fade (after -0x7c), ready for applying
|  -0x74 | Byte | Effective LFO1 rate, sum of LFO1 rate (Partial definition) and Vibrato rate |
|  -0x73 | Byte | Partial update flag <br/> &nbsp; &nbsp; 0 &rArr; No update <br/> &nbsp; &ge;1 &rArr; Update needed |
|  -0x72 | Word | Controller Value: LFO1 Rate |
|  -0x70 | Word | LFO1 Fade-in (from LUT) LFO2 perhaps? |
|  -0x6e | Word | LFO1 Fade-in from LUT?? LFO2? LFO Delay? Just after LUT.LFODelayFade[] |
|  -0x6c | Word | LFO1 Waveform Roland ID |
|  -0x6a | Word | LFO1 Waveform from inst. def. in Control ROM |
|  -0x68 | Word | LFO1 Delay counter (0 &rarr; 0xffff) |
|  -0x66 | Word | LFO1 Fade used when calc. TVA/F Depth. When 0xffff -> -0x7a = 0x80 and -0x78 = 0x7e |
|  -0x64 | Word | Random number related to LFO stuff (same as -0x62) |
|  -0x62 | Word | Random number related to LFO stuff (same as -0x64) |
|  -0x60 | Word | LFO1 output |
|  -0x5e | Word | LFO2 TVA Depth |
|  -0x5c | Word | LFO TVF Depth (after LUT) |
|  -0x5a | Word | LFO2 Pitch Depth after LUT.PitchDepth[] |
|  -0x58 | Word | LFO2 TVA Depth (including LFO2 fade) |
|  -0x56 | Word | LFO2 TVF Depth (including LFO2 fade) |
|  -0x54 | Word | LFO but what? |
|  -0x52 | Byte | LFO2 rate from partial definition (PD#1) |
|  -0x51 | Byte | Tested against every LFO update as a check to see we if have LFO at all. Rate from ROM? |
|  -0x50 | Word | Controller Value: LFO2 Rate |
|  -0x4e | Word | LFO2 delay from LUT |
|  -0x4c | Word | LFO2 fade from LUT |
|  -0x4a | Word | LFO2 waveform ID from WaveformLUT |
|  -0x48 | Word | LFO2 phase shift (the two most significant bits in waveform byte from ROM) |
|  -0x46 | Word | LFO2 but what? |
|  -0x44 | Word | LFO2 but what? |
|  -0x42 | Word | Random number. Same as -0x40. Related to LFO2. |
|  -0x40 | Word | Random number. Same as -0x42. Related to LFO2. |
|  -0x3e | Word | LFO2 output |
|  -0x3c | Byte | Random number used for random pitch (word_34 + swap) |
|  -0x3b | Byte | Flag for note using portamento / legato (bit 7) |
|  -0x3a | Word | Memory offset to Portamento Time for active Part, only used in the Pitch Envelope |
|  -0x38 | Word | Calculated Pitch Envelope Velocity Sensitivity |
|  -0x36 | Word | Calculated Pitch Envelope Time Key Follow T1-T4 |
|  -0x34 | Word | Calculated Pitch Envelope Time Key Follow T5 |
|  -0x32 | Word | Calculated Pitch Envelope Time Velocity Sensitivity |
|  -0x30 | Word | TVF Phase Segments used in Envelope Segments LUT and derived from phase duration |
|  -0x2e | Word | TVF Cutoff Velocity Sensitivity OR Part Settings???!? |
|  -0x2c | Word | TVF Envelope Time Key Follow T1 |
|  -0x2a | Word | TVF Envelope Time Key Follow T5 |
|  -0x28 | Word | TVF Envelope Time Velocity Sensitivity T1&T2 |
|  -0x26 | Word | TVF Envelope Time Velocity Sensitivity T3-> |
|  -0x24 | Word | TVF related. Unknown |
|  -0x22 | Word | TVA Envelope Time Key Follow #2 LUT |
|  -0x20 | Word | Envelope Time Key Follow? |
|  -0x1a | Byte | Used as flag to indicate that a Note Partial is being processed 
|  -0x19 | Byte | LFO1 Rate from Instrument definition in Control ROM |
|  -0x18 | Word | Cleared if TVF disabled, and in TVF init, 0x26 (MSB) 0xBAr2 (LSB). Copy of TVF Envelope output MSB and 0xba LSB |
|  -0x16 | Word | Cleared if TVF disabled, and in TVF init, set to 0x24 in Vsens (16 bit). Copy of TVF Envelope internal value (0x24) |
|  -0x14 | Byte | 1st. byte in the 3 byte memory address to Note Partial's sample address (linked to -0x10). Later updated to adjust for Attack Start |
|  -0x13 | Byte | 1st. byte in the 3 byte memory address to Note Partial's sample address + sample length (linked to -0x0e) |
|  -0x12 | Byte | 1st. byte in the 3 byte memory address to Note Partial's sample address + sample length - loop length (linked to -0x0c) |
|  -0x11 | Byte | Flag for whether sample is looping <br/> &nbsp; 0 &rArr; Looping <br/> &nbsp; 2 &rArr; Not looping |
|  -0x10 | Word | 2nd. and 3rd. byte in the memory address to Note Partial's sample (linked to -0x14). Later updated to adjust for Attack Start |
|  -0x0e | Word | 2nd. and 3rd. byte in the memory address to Note Partial's sample + sample length (linked to -0x13) |
|  -0x0c | Word | 2nd. and 3rd. byte in the memory address to Note Partial's sample + sample length - loop length (linked to -0x12) |
|  -0x0a | Word | Computed sample address start pointer |
|  -0x08 | Byte | Linear (0x00) or exponential (0x04) curve for TVA Envelope Time T1 |
|  -0x07 | Byte | Linear (0x00) or exponential (0x04) curve for TVA Envelope Time T2 |
|  -0x06 | Byte | Linear (0x00) or exponential (0x04) curve for TVA Envelope Time T3 |
|  -0x05 | Byte | Linear (0x00) or exponential (0x04) curve for TVA Envelope Time T4 |
|  -0x04 | Byte | Linear (0x00) or exponential (0x04) curve for TVA Envelope Time T5 |
|  -0x03 | Byte | Pitch envelope phase direction flag |
|  -0x02 | Byte | Note Partial ID, integer from 0 - 0x17. Used as memory offset (usually r1) for storing dynamic data for a Note Partial |
|   0x00 | Word | TVA envelope phase. Used as index for e.g. LUT.EnvelopPhases[] <br/> &nbsp; 0x0 &rArr; Init <br/> &nbsp; 0x2 &rArr; Attack 1 <br/> &nbsp; 0x4 &rArr; Attack 2 <br/> &nbsp; 0x6 &rArr; Decay 1 <br/> &nbsp; 0x8 &rArr; Decay 2 <br/> &nbsp; 0xa &rArr; Sustain <br/> &nbsp; 0xc &rArr; Release <br/> &nbsp; 0xe &rArr; Termination (TVA dynamic level stop &rArr; 0x1a state=0xb6)<br/> &nbsp; 0x10 &rArr; Termination (TVA envelope stop &rArr; 0x1e state=0xb6) <br/> &nbsp; 0x12 &rArr; Terminated / not in use <br/> &nbsp; 0x16 &rArr; Terminated / not in use (TVA output level = 0 &rArr; 0x18@ext_chip state=0xb6) |
|   0x02 | Word | TVF envelope phase (same phase numbers as for TVA above) |
|   0x04 | Word | Pitch envelope phase (same phase numbers as for TVA above) |
|   0x06 | Word | Some kind of TVA counter (0-0xffff) working as fade-in? Unable to trigger, always 0xffff |
|   0x08 | Word | Normalized phase accumulator for TVA envelope AD&R phases (0 - 0xffff) |
|   0x0a | Word | Normalized phase accumulator for TVF envelope AD&R phases (0 - 0xffff) |
|   0x0c | Word | Normalized phase accumulator for Pitch envelope AD&R phases (0 - 0xffff) |
|   0x0e | Word | Tested for 0 during Note Partial initialization. If 0 -> start in Envelope phase 0x00 |
|   0x12 | Word | TVA Envelope fractional time remainder. Stores leftover fractions from previous divisions. |
|   0x14 | Word | TVF Envelope fractional time remainder. Stores leftover fractions from previous divisions. |
|   0x16 | Word | Pitch Envelope fractional time remainder. Stores leftover fractions from previous divisions.  |
|   0x18 | Word | TVA Dynamic Level (including master vol, part vol, expression, LFO modulation and controller parameters) |
|   0x1a | Word | TVA Dynamic Level Mode: MSB = MSB TVA Dynamic Level and LSB = mode <br/> &nbsp; mode = 0xb4 &rArr; Use smoothening <br/> &nbsp; mode = 0xb6 &rArr; Phase &ge; 0xe (termination) Some kind of fading down? <br/> &nbsp; value = 0xff00 &rArr; Do *not* use smoothening |
|   0x1c | Word | TVA Envelope Level                                                         |
|   0x1e | Word | TVA Envelope Level Mode: MSB = MSB TVA Envelope Level, and LSB = mode <br/> &nbsp; mode = 0xba &rArr; Unknown <br/> &nbsp; mode = 0xaf &rArr; Last value in phase       |
|   0x20 | Word | Interpolation of previous and current TVF Level Init used in TVF envelope phase calculations |
|   0x22 | Word | TVF accumulated depth (used as index for the TVF Cutoff Frequency LUT) |
|   0x24 | Word | TVF Phase Output |
|   0x26 | Word | TVF Phase Output Mode: MSB = MSB TVF Phase Output, and LSB (mode) = phase accumulator / segment state <br/> &nbsp; mode = 0xaf &rArr; Last value in phase <br/> &nbsp; value = 0xff00 &rArr; Do *not* use smoothening (no change in TVA Phase Output or flat segment) |
|   0x28 | Byte | Temporary coarse pitch offset (paired with 0x3c), final value &rarr; 0x6e?? This is wrong.. |
|   0x29 | Byte | Initial Sample Pitch Offset, coarse, paired with 0x3e, and later overwritten with Sustained (0x2a) and used as "Active Sample Pitch Offset" |
|   0x2a | Byte | Sustained Sample Pitch Offset, coarse, paired with 0x40 |
|   0x2b | Byte | Portamento delta coarse pitch, paired with 0x42 |
|   0x2c | Byte | Pitch Envelope release phase start coarse pitch, paired with 0x44 |
|   0x2d | Byte | Pitch Envelope target coarse pitch, paired with 0x46 |
|   0x2e | Word | Memory address to the active Part Settings |
|   0x30 | Word | Instrument drum reference (drumset[key]). Always 0 if not a drum. |
|   0x34 | Word | Calculated left and right pan (one byte each) |
|   0x36 | Word | Current PAN value in Part (only LSB in use) |
|   0x38 | Word | Panpot from partial definition |
|   0x3a | Word | Seems to store (LSB) Chorus + (MSB) Reverb |
|   0x3c | Word | Temporary fine pitch offset (paired with 0x28), final value &rarr; 0x78 |
|   0x3e | Word | Initial Sample Pitch Offset, fine, paired with 0x29, and later overwritten with Sustained (0x40) and used as "Active Sample Pitch Offset" |
|   0x40 | Word | Sustained Sample Pitch Offset, fine, paired with 0x2a |
|   0x42 | Word | Portamento delta fine pitch, paired with 0x2b |
|   0x44 | Word | Pitch Envelope release phase start fine pitch, paired with 0x2c |
|   0x46 | Word | Pitch Envelope target fine pitch, paired with 0x2d |
|   0x48 | Word | Pitch Phase Increment, the final output from the pitch envelope that tells how far the next sample position increases |
|   0x4a | Byte | TVF Envelope Time T1 from Control ROM (updated in phase 2 -> to current phase TVF Envelope Time) |
|   0x4b | Byte | TVF Envelope Time T2 from Control ROM |
|   0x4c | Byte | TVF Envelope Time T3 from Control ROM |
|   0x4d | Byte | TVF Envelope Time T4 from Control ROM |
|   0x4e | Byte | TVF Envelope Time T5 from Control ROM |
|   0x4f | Byte | TVF Envelope Time T1 & 0x7f  TVA??? |
|   0x50 | Byte | TVF Envelope Time T2 & 0x7f |
|   0x51 | Byte | TVF Envelope Time T3 & 0x7f |
|   0x52 | Byte | TVF Envelope Time T4 & 0x7f |
|   0x53 | Byte | TVF Envelope Time T5 & 0x7f |
|   0x54 | Word | Temporary variable for previous TVF Level LX init value |
|   0x56 | Word | TVF Level L1 init (updated in phase 2 -> to current phase TVF Level init value) |
|   0x58 | Word | TVF Level L2 init |
|   0x5a | Word | TVF Level L3 init |
|   0x5c | Word | TVF Level L4 init |
|   0x5e | Word | TVF Level L5 init |
|   0x60 | Byte | TVA Phase start value (updated to always be current phase start value) |
|   0x61 | Byte | TVA envelope level L1 (updated to always be current phase end value)   |
|   0x62 | Byte | TVA envelope level L2 |
|   0x63 | Byte | TVA envelope level L3 |
|   0x64 | Byte | TVA envelope level L4 |
|   0x65 | Byte | TVF status, 0 => enabled, 0xff => disabled |
|   0x66 | Byte | TVF filter type <br/> &nbsp; 0 &rArr; No filter <br/> &nbsp; 1 &rArr; Low-pass filter <br/> &nbsp; 3 &rArr; High-pass filter|
|   0x67 | Byte | TVF Resonance from Control ROM |
|   0x68 | Byte | TVF Resonance calculated and used in filter |
|   0x69 | Byte | TVF Resonance output from TVFResonanceFromFreq LUT calculated in TVF initialization |
|   0x6a | Byte | Coarse Pitch Envelope Level L0 scaled to envelope; also used in Attack2 &rarr; as storage for current phase *start* Level (paired to 0x70) |
|   0x6b | Byte | Coarse Pitch Envelope Level L1 scaled to envelope; also used in Attack2 &rarr; as storage for current phase *end* Level (paired to 0x72) |
|   0x6c | Byte | Coarse Pitch Envelope Level L2 scaled to envelope (paired to +0x74)|
|   0x6d | Byte | Coarse Pitch Envelope Level L3 scaled to envelope (paired to +0x76)|
|   0x6e | Byte | Coarse Pitch Envelope Level for sustain (not verified!) (paired to +0x78) |
|   0x6f | Byte | Coarse Pitch Envelope Level L5 scaled to envelope (paired to +0x7a) |
|   0x70 | Word | Fine Pitch Envelope Level L0 scaled to envelope; also used in Attack2 &rarr; as storage for current phase *start* Level (paired to 0x6a) |
|   0x72 | Word | Fine Pitch Envelope Level L1 scaled to envelope; also used in Attack2 &rarr; as storage for current phase *end* Level (paired to 0x6b) |
|   0x74 | Word | Fine Pitch Envelope Level L2 scaled to envelope (paired to +0x6c) |
|   0x76 | Word | Fine Pitch Envelope Level L3 scaled to envelope (paired to +0x6d) |
|   0x78 | Word | Fine Pitch Envelope Level for sustain? (paired to +0x6e) |
|   0x7a | Word | Fine Pitch Envelope Level L5 scaled to envelope (paired to +0x6f) |
|   0x7c | Word | Pitch Envelope Phase Rate for T1 and later updated to current phase value (+0x7e &rarr; +0x84) |
|   0x7e | Word | Pitch Envelope Phase Rate for T2 |
|   0x80 | Word | Pitch Envelope Phase Rate for T3 |
|   0x82 | Word | Pitch Envelope Phase Rate for T4 |
|   0x84 | Word | Pitch Envelope Phase Rate for T5 |
|   0x86 | Word | Global pitch modulation |
|   0x88 | Word | Controller Value: TVF Cutoff |
|   0x8a | Word | Controller Value: Amplitude |
|   0x8c | Word | Controller Value: LFO1 TVF Depth |
|   0x8e | Word | Controller Value: LFO1 TVA Depth |
|   0x90 | Word | Controller Value: LFO1 Pitch Depth |
|   0x92 | Word | Controller Value: LFO2 Pitch Depth |
|   0x94 | Word | Controller Value: LFO2 TVF Depth |
|   0x96 | Word | Controller Value: LFO2 TVA Depth |
|   0x98 | Byte | Used with +0x9c to reach extended RAM (Control ROM). Initialized at NewNote to 0xca1c. |
|   0x99 | Byte | Used with +0x9e to reach extended RAM (Control ROM). Initialized at NewNote to 0xca64. |
|   0x9a | Byte | Used with +0xa0 to reach extended RAM (Control ROM). Initialized at NewNote to 0xcaac. |
|   0x9b | Byte | Seems to active Part ID (in Roland ID format) |
|   0x9c | Word | Memory offset to Instrument Parameters in the Control ROM. Used with +0x98. |
|   0x9e | Word | Memory offset to Instrument Partial definitions in the Control ROM. Used with +0x99. |
|   0xa0 | Word | Memory offset to Sample definitions in the Control ROM. Used with +0x9a. |
|   0xa2 | Byte | Instrument Partial definition byte 8. Always unused in Control ROM for v1.21 and always 0xff. |
|   0xa3 | Byte | TVF Base Filter Cutoff Frequency |
|   0xa4 | Byte | Part Fine Pitch value as of last Pitch Envelope iteration (to test if Part Fine Tune has changed since last update) |
|   0xa6 | Word | Value in +0xa4 divided on calculated pitch correction resulting from Part Fine Tune |
|   0xa8 | Byte | LFO1 Pitch Depth from Control ROM (before using LUT). Needs Vibrato Depth before LUT! See -0x7c |


## Part Settings memory structure
Part Settings consists of 16 buffers, one for each available part, and all their settings. The Part Settings memory location is found by using the Part Settings lookup table and each Part has 0x70 (112) bytes memory. See also [Initial values section](https://github.com/skjelten/emusc/wiki/SC%E2%80%9055-Control-ROM#initial-values) in the Control ROM for a complete overview.

| Offset | Size | Description |
| -----: | :--: | :---------- |
|   0x05 | Byte | Instrument type (Normal, Rhythm1, Rhyhtm2) |
|   0x06 | Byte | Key Shift |
|   0x10 | Byte | Tone Modify 1: Vibrato rate |
|   0x11 | Byte | Tone Modify 2: Vibrato depth |
|   0x12 | Byte | Tone Modify 3: TVF Cutoff Frequency |
|   0x13 | Byte | Tone Modify 4: TVF Resonance |
|   0x14 | Byte | Tone Modify 5: TVF & TVA Envelope Attack |
|   0x15 | Byte | Tone Modify 6: TVF & TVA Envelope Decay |
|   0x16 | Byte | Tone Modify 7: TVF & TVA Envelope Release |
|   0x17 | Byte | Tone Modify 8: Vibrato delay |
|   0x1a | Byte | Scale Tune C  |
|   0x1b | Byte | Scale Tune C# |
|   0x1c | Byte | Scale Tune D  |
|   0x1d | Byte | Scale Tune Eb |
|   0x1e | Byte | Scale Tune E  |
|   0x1f | Byte | Scale Tune F  |
|   0x20 | Byte | Scale Tune F# |
|   0x21 | Byte | Scale Tune G  |
|   0x22 | Byte | Scale Tune G# |
|   0x23 | Byte | Scale Tune A  |
|   0x24 | Byte | Scale Tune Bb |
|   0x25 | Byte | Scale Tune B  |


## Absolute addresses used to access data
These addresses are used to access data without any relative index. Typically used for reading external events such as note information from a new note. Often read from an absolute address and then immediately placed in a new memory position that is offset to the dedicated Note Partial for that note (see next table below).

| Address | Size | Description |
| ------: | :--: | :---------- |
|  0xa090 | Word | Unknown |
|  0xa1b0 | Byte | Unknown. See ROM:121f |
|  0xa1b1 | Byte | Unknown. See ROM:125d (copied to &rarr; 0xc9d4,r1)|
|  0xa1b2 | Byte | MIDI key number first. Updated later to weighted key from center. Always 0 at MIDI key 60. With drums it is set to the Key Shift value. Often copied directly over 0xa1b3 and 0xa1b4. |
|  0xa1b3 | Byte | Base Pitch Coarse (semitone) offset. Fraction (in 1/1000) is stored in 0xa1ca. (copied to &rarr; 0xc98c,r1) |
|  0xa1b4 | Byte | MIDI key number. Often a direct copy of 0xa1b2 |
|  0xa1b5 | Byte | Unknown (copied to &rarr; 0xcb0c,r1) |
|  0xa1b6 | Byte | Unknown (copied to &rarr; 0xc92c,r1) |
|  0xa1b7 | Byte | Unknown |
|  0xa1b8 | Byte | Unknown. Used to replace value in 0xa1ba |
|  0xa1b9 | Byte | Slightly processed Key Velocity for Note Partial 1 (copied to &rarr; 0xc944,r1) |
|  0xa1ba | Byte | Slightly processed Key Velocity for Note Partial 2 (copied to &rarr; 0xc944,r1) |
|  0xa1bb | Byte | Unknown |
|  0xa1bc | Byte | Key velocity for Note Partial 1 (copied to &rarr; 0xc95c,r1) |
|  0xa1bd | Byte | Key velocity for Note Partial 2 (copied to &rarr; 0xc95c,r1) |
|  0xa1be | Byte | Unknown flag. 7th bit set early in some Note Partial initialization subroutine, and then cleared again at the very end of the same subroutine |
|  0xa1c0 | Word | Current Part base address (see [Part Settings memory structure](#part-settings-memory-structure))
|  0xa1c2 | Word | Memory address to *Instrument Parameters* in Control ROM (just after *Instrument Name* definition) |
|  0xa1c4 | Word | Used to temporarily store memory address for working *Instrument Partial* (either 0 or 1) in Control ROM (same as 0xa1c2 + 0x20 or 0xa1c2 + 0x7c) |
|  0xa1c6 | Word | Drum ID (the ID that is linked to note number and shared between drumsets) |
|  0xa1c8 | Word | Unknown. See ROM:15df |
|  0xa1ca | Word | Base Pitch fractional semitone accumulator (0-999) (copied to &rarr; 0xc9a4,r1) |
|  0xa1cc | Byte | Portamento Control for Note Partial 1 (copied to &rarr; 0xc974,r1) |
|  0xa1cd | Byte | Portamento Control for Note Partial 2 (copied to &rarr; 0xc974,r1) |
|  0xa1d0 | Word | Sample ID note being initialized |
|  0xa1d2 | Byte | Unknown (copied to &rarr; 0xca1c,r1 and 0xca64,r1) |
|  0xa1d3 | Byte | Instrument type: 1 &rArr; Normal instrument, 2 &rArr; Rhythm instrument (copied to &rarr; 0xcaac,r1) |
|  0xa1d4 | Word | Note Partial ID which is set when a note is being fully terminated (phase set to 0x16) |
|  0xa3d1 | Byte | Exclusive group:<br/> &nbsp; 0 &rArr; Exclusive group Off (drums only) <br/> &nbsp; 1 - 0x7f &rArr; Exclusive group number (drums only) <br/> &nbsp; 0x80 &rArr; Normal instruments <br/> &nbsp; 0x81 &rArr; Unknown |
|  0xa3d3 | Byte | Unknown (copied to &rarr; 0xc914,r1) |
|  0xa3d0 | Byte | Roland ID for Part / MIDI channel |
|  0xa3d4 | Byte | Unknown |
|  0xa3d6 | Byte | Note Partial ID for 1st partial (0 - 0x17 on mk1 and 0 - 0x1b on mk2) |
|  0xa3d7 | Byte | Note Partial ID for 2nd. partial if used (0 - 0x17 on mk1 and 0 - 0x1b on mk2) |
|  0xac22 | Byte | Last used controller ID; used when iterating changes to controllers |
|  0xac23 | Byte | Unknown, but strongly related to 0xac22 |
|  0xac42 |      | Related to TVA output. Extremely noisy signal, but fixed at phase end value during sustain phase. Used many places, inc. in MainLoop. Set in NewNote to 0xff if 0xc9d4 bit 7 = 0. Set to 0 whenever TVA phase is set beyond release (-> termination) |
|  0xc8ae | Word | Fine pitch (temp variable) |
|  0xc8b2 | Byte | Coarse pitch (temp variable) |
|  0xcb24 | Word | Unknown. See sub_582e |
|  0xcb26 | Word | Unknown. See sub_582e |
|  0xcb28 | Word | Unknown. See sub_582e |
|  0xcb2a | Word | Unknown. See sub_582e |
|  0xcb48 | Word | Partial ID |
|  0xcb4a | Word | Memory location for active Note Partial 1 struct |
|  0xcb4c | Word | Memory location for active Note Partial 2 struct (only used for Notes with 2 partials) |
|  0xcb4e | Byte | Used for storing memory offset for active Part for a Note Partial (output from LUT.PartSettings[]) |
|  0xcb50 | Byte | Used as some index for controller value inputs, but seems always = 0 |
|  0xcb51 | Byte | Reverb character |
|  0xcb52 | Byte | Reverb Pre-LPF |
|  0xcb53 | Byte | Reverb Level |
|  0xcb54 | Byte | Reverb Time |
|  0xcb55 | Byte | Reverb Delay Feedback |
|  0xcb56 | Byte | shlr - Reverb Send Level to Chorus |
|  0xcb57 | Byte | Chorus Pre-LPF |
|  0xcb58 | Byte | Chorus Level |
|  0xcb59 | Byte | Chorus Feedback |
|  0xcb5a | Byte | shlr - Chorus Delay |
|  0xcb5b | Byte | Chorus Rate |
|  0xcb5c | Byte | Chorus Depth |
|  0xcb5d | Byte | shlr - Chorus Send Level to Reverb |
|  0xcb6c | Word | Reverb input state / jump table index in subroutine for updating parameter input (0x0, 0x02, 0x04, 0x6, 0x8, 0x0a, 0x0c) |
|  0xcb6e | Word | Chorus input state / jump table index in subroutine for updating parameter input (0x0, 0x02, 0x04, 0x6, 0x8, 0x0a) |
|  0xcb70 | Byte | Reverb state flags where 0 indicates that current value = target value, and 1 indicates ongoing transission <br/> &nbsp; Bit 0 &rArr; Pre-LPF <br/> &nbsp; Bit 1 &rArr; Level <br/> &nbsp; Bit 2 &rArr; Time <br/> &nbsp; Bit 3 &rArr; Delay Feedback <br/> &nbsp; Bit 4 &rArr; Send to Chorus |
|  0xcb71 | Byte | Chorus state flags where 0 indicates that current value = target value, and 1 indicates ongoing transission <br/> &nbsp; Bit 0 &rArr; Pre-LPF <br/> &nbsp; Bit 1 &rArr; Level <br/> &nbsp; Bit 2 &rArr; Feedback <br/> &nbsp; Bit 3 &rArr; Send Level to Reverb <br/> &nbsp; Bit 4 &rArr; (inverse of bit0 LPF ?) |
|  0xcb72 | Byte | Timer / countdown for reverb update loop. Counts 0x21 iterations at 125 Hz before updating continues |


## Relative addresses used to place data inside a Note Partial
After data has been received from e.g. an interrupt handler in the event of a _note on_ event, and this has been read from an absolute address (see above), it is typically placed inside a Note Partial buffer. This is done by using the following offsets together with an integer address in the range of 0 - 0x17 (the index is found in Note Partial offset -0x02). This is also why each address offset increases with 24 bytes for each variable.

| Offset | Size | Description |
| -----: | :--: | :---------- |
| 0xac2a | Byte | Used to check the state or envelope phase of the Note Partial |
| 0xac42 | Byte | The MSB of active TVA output (either dynamic level or internal envelope output) |
| 0xc8e4 |      | Roland Part ID. Used as index to LUT.PartSettings[] |
| 0xc8fc |      | MIDI key |
| 0xc914 | Byte | Init to? |
| 0xc92c | Byte | Init to? (0xa1b6) |
| 0xc944 | Byte | Slightly processed Key Velocity. Initialized from 0xa1ba during note initialization. |
| 0xc95c | Byte | Key Velocity |
| 0xc974 | Byte | Portamento Control |
| 0xc98c | Byte | MIDI key + Coarse Pitch from Partial definition in Control ROM |
| 0xc9a4 | Word | Unknown. A copy of 0xa1ca (absolute address) during note initialization
| 0xc9d4 | Byte | Flag for portamento / legato and used to set Note Partial parameter -0x3b |
| 0xc9ec | Byte | Memory offset to Instrument Parameters in the Control ROM and used to set PD+0x9c |
| 0xca1c | Byte | Used to set PD+0x98 to reach extended RAM (Control ROM) |
| 0xca34 | Byte | Memory offset to Instrument Partial definitions in the Control ROM and used to set PD+0x9e |
| 0xca64 | Byte | Used to set PD+0x99 to reach extended RAM (Control ROM) |
| 0xca7c | Byte | Memory offset to Sample definitions in the Control ROM and used to set PD+a0 |
| 0xcaac | Byte | Used to set PD+0x9a to reach extended RAM (Control ROM) |
| 0xcac4 | Byte | Used as index for LUT.NoteRingBuf[]. Used both with r1 and r3. Def 0xff |
| 0xcadc | Byte | Seems always used similarly and together with 0xcac4. Partials? |
| 0xcaf4 | Byte | Memory offset (ROM:0x54e4) for internal jump in CPUROM. Also used as flag (0 / non-0) in loop tests during Note Partial initialization |
| 0xcb0c | Byte | Init ? |
| 0xcb30 | Byte | Unknown |
| 0xcb48 | Byte | Observed used for storing r1 in relation to LUT.676a and cac4 & cadc |


## Other commonly used address offsets
This is just a loose list of offsets that are typically used in combination with r1 or r3 to access common parameters.

| Offset | Size | Description |
| -----: | :--: | :---------- |
| 0x9060 | Word | Pitch Control controller value from ModWheel |
| 0x91c0 | Word | Pitch Control controller value from PitchBend |
| 0x9320 | Word | Pitch Control controller value from AfterTouch (not verified) |
| 0x9480 | Word | Pitch Control controller value from CC#1 |
| 0x95e0 | Word | Pitch Control controller value from CC#2 |
| 0x90a0 | Word | Amplitude controller value from ModWheel |
| 0x9200 | Word | Amplitude controller value from PitchBend |
| 0x9360 | Word | Amplitude controller value from AfterTouch (not verified) |
| 0x94c0 | Word | Amplitude controller value from CC#1 |
| 0x9620 | Word | Amplitude controller value from CC#2 |
| 0x9080 | Word | TVF Cutoff controller value from ModWheel |
| 0x91e0 | Word | TVF Cutoff controller value from PitchBend |
| 0x9340 | Word | TVF Cutoff controller value from AfterTouch (not verified) |
| 0x94a0 | Word | TVF Cutoff controller value from CC#1 |
| 0x9600 | Word | TVF Cutoff controller value from CC#2 |
| 0x9140 | Word | LFO2 Rate controller value from ModWheel |
| 0x92a0 | Word | LFO2 Rate controller value from PitchBend |
| 0x9400 | Word | LFO2 Rate controller value from AfterTouch (not verified) |
| 0x9560 | Word | LFO2 Rate controller value from CC#1 |
| 0x96c0 | Word | LFO2 Rate controller value from CC#2 |
| 0x90c0 | Word | LFO1 Rate controller value from ModWheel |
| 0x9220 | Word | LFO1 Rate controller value from PitchBend |
| 0x9380 | Word | LFO1 Rate controller value from AfterTouch (not verified) |
| 0x94e0 | Word | LFO1 Rate controller value from CC#1 |
| 0x9640 | Word | LFO1 Rate controller value from CC#2 |
| 0x91a0 | Word | LFO2 TVA Depth controller value from ModWheel |
| 0x9300 | Word | LFO2 TVA Depth controller value from PitchBend |
| 0x9460 | Word | LFO2 TVA Depth controller value from AfterTouch (not verified) |
| 0x95c0 | Word | LFO2 TVA Depth controller value from CC#1 |
| 0x9720 | Word | LFO2 TVA Depth controller value from CC#2 |
| 0x9120 | Word | LFO1 TVA Depth controller value from ModWheel |
| 0x9280 | Word | LFO1 TVA Depth controller value from PitchBend |
| 0x93e0 | Word | LFO1 TVA Depth controller value from AfterTouch (not verified) |
| 0x9540 | Word | LFO1 TVA Depth controller value from CC#1 |
| 0x96a0 | Word | LFO1 TVA Depth controller value from CC#2 |
| 0x9180 | Word | LFO2 TVF Depth controller value from ModWheel |
| 0x92e0 | Word | LFO2 TVF Depth controller value from PitchBend |
| 0x9440 | Word | LFO2 TVF Depth controller value from AfterTouch (not verified) |
| 0x95a0 | Word | LFO2 TVF Depth controller value from CC#1 |
| 0x9700 | Word | LFO2 TVF Depth controller value from CC#2 |
| 0x9100 | Word | LFO1 TVF Depth controller value from ModWheel |
| 0x9260 | Word | LFO1 TVF Depth controller value from PitchBend |
| 0x93c0 | Word | LFO1 TVF Depth controller value from AfterTouch (not verified) |
| 0x9520 | Word | LFO1 TVF Depth controller value from CC#1 |
| 0x9680 | Word | LFO1 TVF Depth controller value from CC#2 |
| 0x9160 | Word | LFO2 Pitch Depth value from ModWheel |
| 0x92c0 | Word | LFO2 Pitch Depth value from PitchBend |
| 0x9420 | Word | LFO2 Pitch Depth value from AfterTouch (not verified) |
| 0x9580 | Word | LFO2 Pitch Depth value from CC#1 |
| 0x96e0 | Word | LFO2 Pitch Depth value from CC#2 |
| 0x90e0 | Word | LFO1 Pitch Depth value from ModWheel |
| 0x9240 | Word | LFO1 Pitch Depth value from PitchBend |
| 0x93a0 | Word | LFO1 Pitch Depth value from AfterTouch (not verfied) |
| 0x9500 | Word | LFO1 Pitch Depth value from CC#1 |
| 0x9660 | Word | LFO1 Pitch Depth value from CC#2 |


## External audio chip (R15239148)
This chip is memory mapped with 0x40 (64) bytes. The memory mapped area is pointing to an array of segments where the index is controlled by the last word value (memory location 0x3e). There are a total of 0x20 (32) segments, where the first 0x17 / 0x1b are for partial (voices) data, the last 4 are mostly for reverb / system effects. Note that 0x1e in combination with 0x34 is used for generating random numbers throughout.

### 0x3e: Partial ID [0 - 0x17 (mk1) or 0 - 0x1b (mk2)]
| Address | Size | Description |
| ------: | :--: | :---------- |
| 0x05    | Byte | Memory address to sample start + attack start (byte #1)                       |
| 0x06    | Word | Memory address to sample start + attack start (byte #2 and #3)                |
| 0x09    | Byte | Memory address to sample start + sample length - loop length (byte #1)        |
| 0x0a    | Word | Memory address to sample start + sample length - loop length (byte #2 and #3) |
| 0x0d    | Byte | Memory address to sample start + sample length (byte #1)                      |
| 0x0e    | Word | Memory address to sample start + sample length (byte #2 and #3)               |
| 0x10    | Word | Final pitch phase segment |
| 0x12    | Word | Pan level |
| 0x14    | Word | Reverb (MSB) & Chorus (LSB) |
| 0x16    | Word | TVA dynamic level mode |
| 0x18    | Word | TVA envelope output |
| 0x1a    | Word | TVF envelope phase segment |
| 0x1c    | Word | TVF Filter type & resonance|
| 0x1e    | Word | Computed sample address start pointer |
| 0x32    | Word | TVA dynamic level smoothing |
| 0x34    | Word | TVA envelope smoothing |
| 0x36    | Word | TVF envelope smoothing |
| 0x3a    | Word | Shared compute pipeline (0x32, 0x34, 0x36) |

### 0x3e: 0x1c
| Address | Size | Description |
| ------: | :--: | :---------- |
| 0x10    | Word | Unknown. Reverb related |

### 0x3e: 0x1d
| Address | Size | Description |
| ------: | :--: | :---------- |
| 0x10    | Word | Unknown. Reverb related |

### 0x3e: 0x1e
| Address | Size | Description |
| ------: | :--: | :---------- |
| 0x10    | Word | Pre-calculated version of Reverb Time and Reverb Delay Feedback (MSB) while LSB = 0xa (how to separate?) |
| 0x12    | Word | Unknown value in 0xcb60 |
| 0x14    | Word | Reverb Send Level to Chorus |
| 0x16    | Word | Reverb Send Level to Chorus |
| 0x34    | Word | Random number between 0 and 0xffff |
| 0x3a    | Word | Shared compute pipeline |

### 0x3e: 0x1f
| Address | Size | Description |
| ------: | :--: | :---------- |
| 0x10    | Word | Unknown. Reverb related |