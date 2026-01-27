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
|  -0x74 | Byte | Total rate of LFO1: sum of LFO1 rate and Vibrato rate |
|  -0x72 | Word | Controller Value: LFO1 Rate |
|  -0x70 | Word | LFO1 Fade-in (from LUT) LFO2 perhaps? |
|  -0x6e | Word | LFO1 Fade-in from LUT?? LFO2? LFO Delay? Just after LUT.LFODelayFade[] |
|  -0x6c | Word | LFO1 Waveform Roland ID |
|  -0x6a | Word | LFO1 Waveform from inst. def. in Control ROM |
|  -0x68 | Word | LFO2? related counter? if 0xffff we are running, if not we have not initialized all yet!? LFO TVA/F |
|  -0x66 | Word | LFO1 fade used when calc. TVA/F Depth. When 0xffff -> -0x7a = 0x80 and -0x78 = 0x7e |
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
|  -0x3c | Word | Random number used for random pitch (word_34 + swap) |
|  -0x3b |      | Initialized at NewNote from 0xc9d4. Tst bit 7 -> 0xac42 = 0xff. |
|  -0x38 |      | Pitch Envelope Depth from LUT |
|  -0x30 |      | TVF Phase Segments used in Envelope Segments LUT and derived from phase duration |
|  -0x2e |      | TVF Cutoff Velocity Sensitivity OR Part Settings???!? |
|  -0x2c |      | TVF Envelope Time Key Follow T1 |
|  -0x2a |      | TVF Envelope Time Key Follow T5 |
|  -0x28 |      | TVF Envelope Time Velocity Sensitivity T1&T2 |
|  -0x26 |      | TVF Envelope Time Velocity Sensitivity T3-> |
|  -0x24 | Word | TVF related. Unknown |
|  -0x22 | Word | TVA Envelope Time Key Follow #2 LUT |
|  -0x20 | Word | Envelope Time Key Follow? |
|  -0x1a | Byte | Used as flag to indicate that a Note Partial is being processed 
|  -0x19 | Byte | LFO1 Rate from Instrument definition in Control ROM |
|  -0x18 |      | Cleared if TVF disabled, and in TVF init, 0x26 (MSB) 0xBAr2 (LSB). Copy of TVF Envelope output MSB and 0xba LSB |
|  -0x16 |      | Cleared if TVF disabled, and in TVF init, set to 0x24 in Vsens (16 bit). Copy of TVF Envelope internal value (0x24) |
|  -0x14 | Byte | 1st. byte in the 3 byte memory address to Note Partial's sample. Byte 2 & 3 are in offset -0x10. |
|  -0x13 | Byte | 1st. byte in the 3 byte memory address to sample close (2 steps away?) to current sample |
|  -0x12 | Byte | 1st. byte in the 3 byte memory address to sample very close (neighbor sample?) to current sample |
|  -0x10 | Word | 2nd. and 3rd. byte in the memory address to Note Partial's sample (linked to -0x14) |
|  -0x0e | Word | 2nd. and 3rd. byte in the memory address to sample close (2 steps away?) to current sample (linked to -0x13) |
|  -0x0c | Word | 2nd. and 3rd. byte in the memory address to sample very close (neighbor sample?) to current sample (linked to -0x12) |
|  -0x0a | Word | ? Used during note partial init stuff |
|  -0x08 | Byte | Linear (0x00) or exponential (0x04) curve for TVA Envelope Time |
|  -0x07 | Byte | 0 or 4, depending on 8th bit on TVA Envelope Time T2 (exp vs lin) |
|  -0x06 | Byte | 0 or 4, depending on 8th bit on TVA Envelope Time T3 (exp vs lin) |
|  -0x05 | Byte | 0 or 4, depending on 8th bit on TVA Envelope Time T4 (exp vs lin) |
|  -0x04 | Byte | 0 or 4, depending on 8th bit on TVA Envelope Time T5 (exp vs lin) |
|  -0x02 |      | Note Partial ID, integer from 0 - 0x17. Used as memory offset (usually r1) for storing dynamic data for a Note Partial |
|   0x00 | Word | TVA envelope phase. Used as index for e.g. LUT.EnvelopPhases[] <br/> &nbsp; 0x0 => Ready to be started <br/> &nbsp; 0x2 => Atatck 1 <br/> &nbsp; 0x4 => Attack 2 <br/> &nbsp; 0x6 => Decay 1 <br/> &nbsp; 0x8 => Decay 2 <br/> &nbsp; 0xa => Sustain <br/> &nbsp; 0xc => Release <br/> &nbsp; 0xe => Termination? <br/> &nbsp; 0x10 => Variation of termination? <br/> &nbsp; 0x12 => Variation of termination? |
|   0x02 | Word | TVF envelope phase (to be verified!) |
|   0x04 | Word | Pitch envelope phase (to be verified!) |
|   0x06 | Word | Some kind of TVA counter (0-0xffff) working as fade-in? Unable to trigger, always 0xffff |
|   0x08 | Word | Normalized phase accumulator for TVA envelope AD&R phases (0 - 0xffff) |
|   0x0a | Word | Normalized phase accumulator for TVF envelope AD&R phases (0 - 0xffff) |
|   0x0c | Word | Normalized phase accumulator for Pitch envelope AD&R phases (0 - 0xffff) |
|   0x0e | Word | Tested for 0 during Note Partial initialization. If 0 -> start in Envelope phase 0x00 |
|   0x12 | Word | TVA Envelope fractional time remainder. Stores leftover fractions from previous divisions. |
|   0x14 | Word | 0. Used and cleared for each TVF update. Releated to time step size. Same as above, but for TVF? |
|   0x14 | Word | Also used for storing waveform on LFO waveform (index to LUT) Only LFO1? |
|   0x16 | Word | Magic word added to the magic word in 0xAC5A. Related to 0x12. Simul. notes!?  |
|   0x18 | Word | LSB Accumulated volume, including mster vol, part vol, expr, etc. |
|   0x1a | Word | LSB Accumulated volume defined as: MSB=MSB from +0x18 LSB=0xba |
|   0x1c | Word | TVA internal envelope value (TVA output is derived from this value) |
|   0x1e | Word | TVA envelope output |
|   0x20 | Word | Interpolation of previous and current TVF Level Init used in TVF envelope phase calculations |
|   0x22 | Word | TVF accumulated depth (used as index for the TVF Cutoff Frequency LUT) |
|   0x24 | Word | TVF envelope ResonanceFromFreq LUT index |
|   0x26 | Word | TVF envelope output |
|   0x28 | Byte | Coarse pitch offset (8 bit) |
|   0x29 | Byte | Original Key from Sample definition + some minor adjustment (see 0x48a3) |
|   0x2b |      | Pitch related somehow - related to 0x42 |
|   0x2c | Byte | Pitch env releated? Observed initialized to same as 0x6b and 0x2d |
|   0x2d | Byte | Pitch env releated? Observed initialized to same as 0x6b and 0x2c |
|   0x2e | Word | Memory address to the active Part Settings |
|   0x30 | Word | Instrument drum reference (drumset[key]). Always 0 if not a drum. |
|   0x34 | Word | Calculated left and right pan (one byte each) |
|   0x36 | Word | Current PAN value in Part (only LSB in use) |
|   0x38 | Word | Panpot from partial definition |
|   0x3a | Word | Seems to store (LSB) Chorus + (MSB) Reverb |
|   0x3c | Word | Fine pitch offset. Overflow goes to 0x28. (16 bit + 8 bit 0x28) |
|   0x3e | Word | Some Pitch related stuff (changes with e.g. pitch key follow)(16 bit). See 0x29. |
|   0x40 | Word | Same as 0x3e, but with Fine Volume from Sample definition subtracted (more or less?) |
|   0x42 |      | Pitch related somehow (see 0x2b) |
|   0x44 | Word | Related to 0x6b, same as 0x46 in certain scenario. Related to envelopes somehow |
|   0x46 | Word | Related to 0x6b, same as 0x44 in certain scenario. Related to envelopes somehow |
|   0x48 | Word | Pitch (details unknown) |
|   0x4a | Byte | TVF Envelope Time T1 from Control ROM (updated in phase 2 -> to current phase TVF Envelope Time) |
|   0x4b | Byte | TVF Envelope Time T2 from Control ROM |
|   0x4c | Byte | TVF Envelope Time T3 from Control ROM |
|   0x4d | Byte | TVF Envelope Time T4 from Control ROM |
|   0x4e | Byte | TVF Envelope Time T5 from Control ROM |
|   0x4f | Byte | TVF Envelope Time T1 & 0x7f  TVA?????????? |
|   0x50 | Byte | TVF Envelope Time T2 & 0x7f |
|   0x51 | Byte | TVF Envelope Time T3 & 0x7f |
|   0x52 | Byte | TVF Envelope Time T4 & 0x7f |
|   0x53 | Byte | TVF Envelope Time T5 & 0x7f |
|   0x54 | Word | Temporary variable for previous TVF Level LX init value |
|   0x56 | Word | TVF Level L1 init (updated in phase 2 -> to current phase TVF Level LX init value) |
|   0x58 | Word | TVF Level L2 init |
|   0x5a | Word | TVF Level L3 init |
|   0x5c | Word | TVF Level L4 init |
|   0x5e | Word | TVF Level L5 init |
|   0x60 | Byte | TVA Phase start value |
|   0x61 | Byte | TVA Phase end value |
|   0x65 | Byte | TVF status, 0 => enabled, 0xff => disabled |
|   0x66 | Byte | TVF filter type <br/> &nbsp; 0 => No filter <br/> &nbsp; 1 => Low-pass filter <br/> &nbsp; 3 => High-pass filter|
|   0x67 | Byte | TVF Resonance from Control ROM |
|   0x68 | Byte | TVF Resonance calculated and used in filter |
|   0x69 | Byte | TVF Resonance output from TVFResonanceFromFreq LUT calculated in TVF initialization |
|   0x6a | Byte | Pitch Envelope Level L0 -> Pitch Envelope Level L0 ADJUSTED |
|   0x6b | Byte | Pitch Envelope Level L1 -> Pitch Envelope Level L1 ADJUSTED |
|   0x6c | Byte | Pitch Envelope Level L2 -> Pitch Envelope Level L2 ADJUSTED |
|   0x6d | Byte | Pitch Envelope Level L3 -> Pitch Envelope Level L3 ADJUSTED |
|   0x6e | Byte | Coarse pitch offset (8 bit) |
|   0x6f | Byte | Pitch Envelope Level L4 -> Pitch Envelope Level L4 ADJUSTED |
|   0x70 |      | Related to 0x6a |
|   0x72 |      | Related to 0x6b, same as 0x44 and 0x46 |
|   0x74 |      | Related to 0x6c |
|   0x76 |      | Related to 0x6d |
|   0x78 |      | Fine pitch offset (16 bit) |
|   0x7a |      | Related to 0x6f |
|   0x7c | Word | Magic stuff for the 0xAC5A RAM variable. Very much related to e.g. +0x16 |
|   0x86 | Word | Used but unknown |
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
|   0xa4 | Byte | Unknown |
|   0xa6 | Word | A calculated vale (sub and 32bit divide) of +0xa4 (byte) |
|   0xa8 |      | LFO1 Pitch Depth from Control ROM (before using LUT). Needs Vibrato Depth before LUT! See -0x7c |


## Part Settings memory structure
Part Settings consists of 16 buffers, one for each available part, and all their settings. The Part Settings memory location is found by using the Part Settings lookup table and each Part has 0x70 (112) bytes memory.

| Offset | Size | Description |
| -----: | :--: | :---------- |
|   0x10 | Byte | Tone Modify 1: Vibrato rate |
|   0x11 | Byte | Tone Modify 2: Vibrato depth |
|   0x12 | Byte | Tone Modify 3: TVF Cutoff Frequency |
|   0x13 | Byte | Tone Modify 4: TVF Resonance |
|   0x14 | Byte | Tone Modify 5: TVF & TVA Envelope Attack |
|   0x15 | Byte | Tone Modify 6: TVF & TVA Envelope Decay |
|   0x16 | Byte | Tone Modify 7: TVF & TVA Envelope Release |
|   0x17 | Byte | Tone Modify 8: Vibrato delay |


## Absolute addresses used to access data
These addresses are used to access data without any relative index. Typically used for reading external events such as note information from a new note. Often read from an absolute address and then immediately placed in a new memory position that is offset to the dedicated Note Partial for that note (see next table below).

| Address | Size | Description |
| ------: | :--: | :---------- |
|  0xac42 |      | Related to TVA output. Extremely noisy signal, but fixed at phase end value during sustain phase. Used many places, inc. in MainLoop. Set in NewNote to 0xff if 0xc9d4 bit 7 = 0. Set to 0 whenever TVA phase is set beyond release (-> termination) |
|  0xa090 | Word | Unknown |
|  0xa1b0 | Byte | Unknown. See ROM:121f |
|  0xa1b1 | Byte | Unknown. See ROM:125d |
|  0xa1b2 | Byte | Unknown. See ROM:134e |
|  0xa1b3 | Byte | Unknown. See ROM:1352 |
|  0xa1b4 | Byte | Unknown. See ROM:13ad |
|  0xa1b8 | Byte | Unknown. Used to replace value in 0xa1ba |
|  0xa1b9 | Byte | Slightly processed Key Velocity (moved to -> 0xc944,r1) |
|  0xa1ba | Byte | Unknown |
|  0xa1bb | Byte | Unknown |
|  0xa1bc | Byte | Key velocity (moved to -> 0xc95c,r1) |
|  0xa1be | Byte | Unknown |
|  0xa1c2 | Word | Unknown. See ROM:1226 |
|  0xa1c6 | Word | Unknown. See ROM:1346 |
|  0xa1c8 | Word | Unknown. See ROM:15df |
|  0xa1ca | Word | Unknown. See ROM:13d1 |
|  0xa1cc | Byte | Portamento Control |
|  0xa3d4 | Byte | Unknown |
|  0xcb24 | Word | Unknown. See sub_582e |
|  0xcb26 | Word | Unknown. See sub_582e |
|  0xcb28 | Word | Unknown. See sub_582e |
|  0xcb2a | Word | Unknown. See sub_582e |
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
|  0xcb6c | Byte | Reverb something. Reverb macro? |
|  0xcb6e | Byte | Chorus related. Chorus macro |
|  0xe000 | Word | Unknown. See sub_582e |
|  0xe002 | Word | Unknown. See sub_582e |
|  0xe010 | Word | Pitch (unknown details) (0x48,NP) |
|  0xe012 | Word | Pan level left / right (0x34,NP) |
|  0xe014 | Word | Reverb (MSB) and Chorus (LSB) (0x3a,NP) |
|  0xe016 | Word | Accumulated volume (0x1a,NP) |
|  0xe018 | Word | TVA Envelope output (0x1e,NP) |
|  0xe01a | Word | TVF output from EnvelopePhaseSegment[] LUT (0x26,NP) |
|  0xe01c | Word | LSB=TVF something (0x68,NP)  MSB=TVF Filter type (0x66,NP)|
|  0xe03e | Word | Note Partial ID |


## Relative addresses used to place data inside a Note Partial
After data has been received from e.g. an interrupt handler in the event of a _note on_ event, and this has been read from an absolute address (see above), it is typically placed inside a Note Partial buffer. This is done by using the following offsets together with an integer address in the range of 0 - 0x17 (the index is found in Note Partial offset -0x02). This is also why each address offset increases with 24 bytes for each variable.

| Offset | Size | Description |
| -----: | :--: | :---------- |
| 0xac2a | Byte | Used to check the state or envelope phase of the Note Partial |
| 0xc8e4 |      | Roland Part ID. Used as index to LUT.PartSettings[] |
| 0xc8fc |      | MIDI key |
| 0xc914 | Byte | Init to? |
| 0xc92c | Byte | Init to? (0xa1b6) |
| 0xc944 | Byte | Slightly processed Key Velocity |
| 0xc95c | Byte | Key Velocity |
| 0xc974 | Byte | Portamento Control |
| 0xc98c | Byte | Some value directly related to Pitch Key Follow and pitch correction curve. <br/>MSB = inst.index somehow (Piano 1/2 = 0), LSB = MIDI key |
| 0xc9d4 | Byte | MSB = inst.index somehow (Piano 1/2 = 0), LSB = ? Always 0xff?(0xa1b1) |
| 0xc9ec | Byte | Some kind of memory index. 0 at Piano1 and increase 0xd8 per instr. (0xa1c2) |
| 0xca1c | Byte | Init to? = 0xca64 (0xa1d2) |
| 0xca34 | Byte | Init to? (0xa1c4) |
| 0xca64 | Byte | Init to? = 0xca1c (0xa1d2) |
| 0xca7c | Byte | Cr.Pitch related. Changes when changing both Key Shifts, but not tune |
| 0xcaac | Byte | Init to? (0xa1d3) |
| 0xcac4 | Byte | Used as index for LUT.NoteRingBuf[]. Used both with r1 and r3 i ||. Def 0xff |
| 0xcadc | Byte | Seems always used similarly and together with 0xcac4. Partials? |
| 0xcaf4 | Byte | Unknown. Some memory offset used with notes. 0x54e4 from 0xcaf4 = memory address jump in ROM:54DE |
| 0xcb0c | Byte | Init ? |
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
