## Memory Layout

This is the memory layout of the SC-55 CPU ROM v. 1.20. Total size of ROM is 32767 bytes.

| Address         | Short name  | Description |
| --------------- | ----------- | ----------- |
| 0x0000 - 0x6769 | CPU code    | CPU instructions for all audio generation |
| 0x676a - 0x7FFF | LUTs        | Lookup tables                             |

### Lookup tables
There is about 39 lookup tables in the CPU ROM, but a few have also been placed at the end of the [Control ROM](SC‐55-Control-ROM#lookup-tables).

| Address | Bytes | Unit | EmuSC | Description |
| ------- | ----- | ---- | ----- | ----------- |
| 0x676a  | 48    | 16   | N/A   | **Note ring buffer** <a name="NoteRingBufferLUT"></a><br/> A table of 24 memory addresses to where note data is stored <br/><br/> Index: Note number (0 - 23) <br/> Output: Memory address to note data structure |
| 0x679a  | 21    | 8    | ✔️    | **Envelope Time Key Follow #1 (fixme: new description)** <br/> &nbsp; Index: unknown <br/> Output: unknown |
| 0x67af  | 11    | 8    | ❌    | *Unknown* |
| 0x67ba  | 12    | 8    | ❌    | *Unknown* |
| 0x67c6  | 512   | 16   | ✔️    | **Envelope Time Key Follow #2 (FIXME)** <br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown|
| 0x69c6  | 129   | 8    | ✔️    | **TVA Bias Level** <a name="TVABiasLevelLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x6a47  | 128   | 8    | ❌    | *Unknown* |
| 0x6ac8  | 24    | 16   |       | **Envelope Phase Index** <a name="EnvelopePhaseIndexLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x6ae0  | 24    | 16   | N/A   | **TVA Envelope Change Phase** <br/> &nbsp; Index: Envelope phase number (fixme)<br/> &nbsp; Output: Memory address in CPU ROM to start execute |
| 0x6af8  | 14    | 16   | N/A   | **TVA Envelope Update Phase** <br/> &nbsp; Index: Envelope phase number (fixme)<br/> &nbsp; Output: Memory address in CPU ROM to start execute |
| 0x6b06  | 9     | 8    | ❌    | *Unknown*  |
| 0x6b0f  | 128   | 8    | ✔️    | **TVA Level Index** <a name="TVALevelIndexLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_TVA_Level_Index.png" target="_blank"><img width="128" align="right" alt="Velocity Curves LUT" src="/skjelten/emusc/wiki/images/LUT_TVA_Level_Index.png" /></a> <br/> Part of the calculation to set level (volume) attenuation based on several parameters: <br/>  &nbsp; - Partial level <br/> &nbsp; - Sample level <br/> &nbsp; - Instrument level <br/> &nbsp; - Key velocity (after [velocity curve](SC‐55-Control-ROM#lookup-tables) is applied <br/> &nbsp; - TVA bias level<br/> &nbsp; - Envelope level (calculated for each envelope phases) <br/><br/> Index: Level for given parameter <br/> Output: Index to *TVA Level* LUT |
| 0x6b8f  | 256   | 8    |       | **TVA Level** <a name="TVALevelLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_TVA_Level.png" target="_blank"><img width="128" align="right" alt="Velocity Curves LUT" src="/skjelten/emusc/wiki/images/LUT_TVA_Level.png" /></a> <br/>Used for level (volume) corrections<br/><br/> Index: Output from *TVA Level Index* LUT<br/> Output: Parameter for volume correction (but exact conversion is unknown) |
| 0x6c8f  | 129   | 8    | ✔️    | **Panpot** <a name="PanpotLUT"></a><br/>Used to calculate the exact volume attenuation for each channel to give proper stereo position.<br/>Index: The sum of pan settings (master + part + drum) clamped between 0 and 127. Right channel = 128 - left.<br/>Output: Multiplication factor for volume attenuation for each channel |
| 0x6d10  | 512   | 8    | ✔️    | **TVA Envelope Exponential Decay** <a name="TVAEnvelopeExponentialDecay"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x6f12  | 256   | 16   | ✔️    | **Envelope Times** <a name="EnvelopeTimesLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7012  | 256   | 16   | ✔️    | **LFO Rate** <a name="LFORateLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_LFO_Rate.png" target="_blank"><img width="128" align="right" alt="LFO Rate LUT" src="/skjelten/emusc/wiki/images/LUT_LFO_Rate.png" /></a><br/>Converting LFO Rate as specified in the instrument definition (LFO1) and instrument partial definitions (LFO2), in addition to controller modifiers, to frequency (Hz). The LFO is updated at 125 Hz, and the value from this LUT is added to a rate accumulator. A rate accumulation of 0xffff equals one period (2&pi;).<br/> Conversion to Hz: $125 \cdot LUT \over 65535$ <br><br/>Index: LFO Rate from instrument definition + Vibrato Rate (LFO1 only) + LFO Rate from controllers <br/>Output: Value to add to the rate accumulator variable for each LFO update|
| 0x7112  | 256   | 16   | ✔️    | **LFO Delay & Fade** <a name="LFODelayFadeLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_LFO_DelayFade.png" target="_blank"><img width="128" align="right" alt="LFO Delay and Fade-in LUT" src="/skjelten/emusc/wiki/images/LUT_LFO_DelayFade.png" /></a><br/>Converting LFO Delay and Fade functions to time. The LFO is updated at 125 Hz, and the value from this LUT is added to a Delay or Fade accumulator until it reaches 0xffff. When the accumulator passes 0xffff, the function is complete. <br/>Delay function is started when a new LFO is created and results in 0 value from the LFO until it is complete. Immediately after the completion of the Delay function starts the Fade (fade-in) function. The same accumulation as with Delay, but in the fade phase the TVA/TVF/Pitch LFO Depth parameters are multiplied with the fraction of completed accumulation of the Fade variable.<br/>Converting Delay / Fade to time (s): $65535 \over 125 \cdot LUT$<br/><br/>Index: Delay or Fade from the LFO definition in ROM + Vibrato Delay (Delay only) <br/>Output: Value to add to the function accumulator for each LFO update |
| 0x7212  | 256   | 16   | ✔️    | **LFO TVF Depth** <a name="LFOTVFDepthLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_LFO_TVF_Depth.png" target="_blank"><img width="128" align="right" alt="LFO TVF Depth LUT" src="/skjelten/emusc/wiki/images/LUT_LFO_TVF_Depth.png" /></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7312  | 256   | 16   | ✔️    | **LFO Pitch Depth** <a name="LFOPitchDepthLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7412  | 129   | 8    | ✔️    | **LFO Sine** <a name="LFOSineLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_LFO_Sine.png" target="_blank"><img width="128" align="right" alt="LFO Sine LUT" src="/skjelten/emusc/wiki/images/LUT_LFO_Sine.png" /></a><br/> Half-sine table for generating LFO sine waveform. The SC-55 uses a 2-point linear interpolation and produces a function with 15-bit amplitude. <br/><br/>Index: Time position on waveform <br/>Output: Amplitude of sine function at given time |
| 0x7493  | 16    | 8    | N/A   | **LFO Waveform ID** <br/>Converts the LFO[1,2] waveform as specified in the instrument definition to another 8-bit ID used internally. This also ensures that unused waveform values (between 0 and 16) will default to sine output. <br/><br/>Index: LFO waveform from instrument definition in the control ROM<br/>Output: LFO waveform ID used internally |
| 0x74a4  | 32    | 16   | N/A   | **Part settings** <br/> Index: Roland ID <br/> Output: RAM address to Part settings for given part ID |
| 0x74c4  | 14    | 16   | N/A   | **LFO Waveform Generation** <br/>Used to set the MCUs program counter (PC) to the ROM address for function generating correct LFO waveform.<br/><br/>Index: LFO waveform from instrument definition in the control ROM<br/> Output: Memory address to jump to in the CPUROM for code generating correct waveform |
| 0x74d2  | 42    | 16   | ✔️    | **TVF Cutoff Frequency Key Follow (index = ROM)** <a name="TVFCutoffFreqKeyFollowLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x74fc  | 22    | 16   | ✔️    | **TVF Cutoff Velocity Sensitivity** <a name="TVFCutoffVelSensLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7512  | 256   | 16   | ✔️    | **TVF Envelope Depth** <a name="TVFEnvelopeDepthLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7612  | 258   | 16   | ✔️    | **TVF Cutoff Frequency** <a name="TVFCutoffFreqLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7714  | 256   | 8    | ✔️    | **TVF Resonance From Frequency (FIXME)** <a name="TVFResonanceFromFreqLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7816  | 128   | 8    | ✔️    | **TVF Resonance** <a name="TVFResonmanceLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7896  | 48    | 16   |       | **TVF Envelope Phase** <a name="TVFEnvelopePhaseLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x78c6  | 22    | 16   | ❌    | **Pitch Envelope Velocity Sensitivity #1** <a name="PitchEnvelopeVelSens1LUT"></a><br/>Used during note initialization to calculate the correct adjustment of the pitch envelope based on the instrument partial's _Pitch Envelope Velocity Sensitivity_ parameter.<br/><br/>Index: Pitch Envelope Velocity Sensitivity <br/>Output: Part of calculation used to modify Pitch Envelope Depth |
| 0x78dc  | 22    | 16   | ❌    | **Pitch Envelope Velocity Sensitivity #2** <a name="PitchEnvelopeVelSens2LUT"></a><br/>Used during note initialization to calculate the correct adjustment of the pitch envelope based on the instrument partial's _Pitch Envelope Velocity Sensitivity_ parameter.<br/><br/>Index: Pitch Envelope Velocity Sensitivity <br/>Output: Part of calculation used to modify Pitch Envelope Depth |
| 0x78f2  | 256   | 16   |       | **Pitch Envelope Depth** <a name="PitchEnvelopeDepthLUT"></a><a href="/skjelten/emusc/wiki/images/LUT_LFO_TVP_Depth.png" target="_blank"><img width="128" align="right" alt="LFO Pitch Depth LUT" src="/skjelten/emusc/wiki/images/LUT_LFO_TVP_Depth.png" /></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x79f2  | 64    | 8    |       | **TVF Envelope (just 2x multiplication)** <br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7a32  | 256   | 8    | ❌    | *Unknown* <br/>Related to pitch adjustment|
| 0x7b32  | 24    | 16   | N/A   | **TVA Envelope Phase memory address#1** <br/> &nbsp; Index: unknown <br/>Output: Memory address to jump to in the CPUROM for continuing TVA initialization |
| 0x7b4a  | 24    | 16   | N/A   | **TVA Envelope Phase memory address#2** <br/> &nbsp; Index: unknown <br/>Output: Memory address to jump to in the CPUROM for continuing TVA initialization |
| 0x7b62  | 24    | 16   | N/A   | **TVA Envelope Phase memory address#3** <br/> &nbsp; Index: unknown <br/>Output: Memory address to jump to in the CPUROM for continuing TVA initialization |
| 0x7b7a  | 512   | 16   | ❌    | **Fine Pitch Correction** <a name="FinePitchCorrLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |
| 0x7d7a  | 94    | 16   | ❌    | **Coarse Pitch Correction** <a name="CoarsePitchCorrLUT"></a><br/> &nbsp; Index: unknown <br/> &nbsp; Output: unknown |

## Credits
All details have been found and documented by [skjelten](https://github.com/skjelten) as part of the EmuSC project.