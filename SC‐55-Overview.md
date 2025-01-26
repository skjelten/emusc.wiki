
NOTE: This page is work in progress. Please just ignore it for now.

# Parts
The original SC-55 line has support for playing 16 different instruments simultaneously. Roland called this Parts and each Part has individual settings for:
 * Instrument
 * Volume level
 * Pan
 * Reverb
 * Chorus
 * Key shift
 * Midi channel
 * .. and a number of other settings. See ...
 
 From the introduction of the SC-88 the Sound Canvas has support for 32 parts.



```
                     ┌─────────┐   ┌─────────┐            
                     │  LFO 1  │   │  LFO 2  │            
                     └─┬──┬───┬┘   └─┬──┬───┬┘            
               ┌───────┘  └─┐ └──────┼──┼─┐ │             
               │ ┌──────────┼────────┘  │ │ │             
               │ │          │ ┌─────────┘ │ │             
               ▼ ▼          ▼ ▼           ▼ ▼             
            ┌───────┐    ┌───────┐    ┌───────┐           
Partial 1   │ PCM   ├─┐─►│ Filter├─┐─►│ Level ├─┐───► Output
Partial 2   └───────┘ │  └───────┘ |  └───────┘ |          
              └───────┘    └───────┘    └───────┘
                ▲            ▲            ▲               
                │            │            │               
           ┌────┴────┐  ┌────┴────┐  ┌────┴────┐          
           │ Pitch   │  │ TVF     │  │ TVA     │          
           │ Envelope│  │ Envelope│  │ Envelope│          
           └─────────┘  └─────────┘  └─────────┘          

   Fig. 1: System overview
```

# LFOs

The SoundCanvas line have 2 independent LFOs (Low Frequency Oscillators) for audio modulation. LFO 1 defined in the instrument definition and affects both partials, while LFO2 is defined inside the partial definition and only affect the local partial. It is therefore possible to have up to 3 LFOs per instrument if the instrument have 2 partials and both utilize the LFO2.

Each LFO, have 4 basic parameters:
 * Waveform
 * Rate
 * Dealy
 * Fade

In addition, all LFOs definitionas also have 3 accompanying depth parameters:
 * Pitch depth (vibrato)
 * TVF depth (wah-wah)
 * TVA depth (tremolo)


# Pitch
The first processing stage after reading the PCM data from the ROM files is the pitch adjustment. The following pitch paramteters must be considered:

 * Fine pitch (cents) from partial definition
 * Master pitch
 * In hz
 * part pitch?
 * Pitch Key Follow : in partial definition
 * 


# Filter (TVF)
Second processing stage is filtering, known as "Time Variant Filter" (TVF). The Sound Canvas uses low pass or high pass filtering in this stage, even though all official documentation only mentiones low pass filtering. The filters are both biquad 2nd. order filters with a cutoff slope of 12 dB/octave.

Filtering is defined per partial (P35) and can be either:
 * Turned off
 * Low pass filter
 * High pass filter

If filtering is enabled for a partial, the filter is defined by a static cutoff frequency and resonance level. In addition, the TVF envelope is always used (but if init level = 0, or all phase levels = 64 (0) it will for all practical purposes be disabled).

A summary of all partial parameters affecting filtering (excluding envelope parameters):
 * P33: TVF Cutoff frequency
 * P34: TVF Resonance
 * P35: TVF Filter Type
 * P36: TVF Cutoff Frequency Key Follow Direction
 * P37: TVF Cutoff Frequency Key Follow
 * P38: LFO1 TVF Depth
 * P39: LFO2 TVF Depth

# Level (TVA)
Third stage is volume corrections and stereo positioning to the audio data. There are a number of individual volume attenuations defined across the control ROM to help the synth to have properly set volumes relatively among different partials and instruments.

A summary of all partial parameters affecting TVA (excluding envelope parameters):
 * Pxx: 

# Envelopes
The Sound Canvas line uses a 5 phase envelope with 2 attack phases, 2 decay pahses + sustain, and release. In the official documentation this is just referred to as a standard ADSR envelope.

Envelopes are defined in the partial definitions so that each partial have independent envelopes. Pitch, TVF and TVA all use the same envelope system, even though only the TVA envelope is required and always defined for every partial.

## Pitch
The pitch envelope is adjusting the existing pitch over time. Pitch can be both higher or lower than the inital state.

Pitch envelope definition has 1 multiplier, 5 level (L1 - L5) and 5 time (T1 - T5) parameters:
 * Multiplier paramter is factor used for all level calculations
 * L0, L1 and L2 combined with T1 and T2 defines attack phases
 * L3 and L4 combined with T3 and T4 defines decay phases
 * L4 is also the sustain level
 * L5 and T5 defines release phase

```
  │  │ T1 │ T2  │   T3    │ T4 │ (Sustain)  │ T5 │
  │  │    │     │         │    │            │    │
  │  │  L1│_____│L2       │    │            │    │
  │  │    /     \         │    │            │    │
  │  │   /       \        |    │            │    │
  │  │  /         \       │    |            │    │
  │  │ /           \      |    |            │    │
  │  │/             \     |  L4|____________│    │
  │  │L0             \    |    /            │\   |
  │__│________________\___|___/_____________│_\__|______\  Time
     ▲                 \  |  /              ▲  \ |      /
  Note on               \ | /          Note off \|____
                         \|/                     L5
                          L3

   Fig. 2 Pitch envelope phases
```

A list of all partial parameters affecting pitch envelope:
 * P12: Pitch Envelope Multiplier
 * P14-18: Pitch Envelope Level 0 - 5
 * P19-23: Pitch Envelope Time 1 - 5
 * P30: ?Pitch Envelope Velocity Sensitivity?
 * TODO: FIXME

## TVF
The TVF envelope is a differential envelope meaning that the envelope output is a modifier for the cutoff frequency of the static filter definition.

TVF envelope definition has 1 init (factor), 5 level (L1 - L5) and 5 time (T1 - T5) parameters:
 * Init paramter is multiplication factor used for all level calculations
 * L0, L1 and L2 combined with T1 and T2 defines attack phases
 * L3 and L4 combined with T3 and T4 defines decay phases
 * L4 ≠ 0 => sustain level
 * L5 and T5 defines release phase

```
  │  │ T1 │ T2  │T3│T4│ (Sustain)        │ T5 │
  │  │    │     │  │  │                  │    │
  │  │  L1│_____│L2│  │                  │    │
  │  │    /     \  │  │__________________│    │
  │  │   /       \ │ /L4                 │\   │
  │  │  /         \│/                    │ \  │
  │  │ /           L3                    │  \ │
  │  │/                                  │   \│____
  │  │L0                                 │    │L5
  │__│___________________________________│____│_____\  Time
     ▲                                   ▲          /
  Note on                               Note off

   Fig. 3 TVF envelope phases
```

A list of all partial parameters affecting TVF envelope:
 * P40: TVF Envelope Level Initial
 * P41-45: TVF Envelope Level 1 - 5
 * P46-50: TVF Envelope Time 1 - 5
 * P55: TVF Envelope Time Key Follow T1-T4
 * P56: TVF Envelope Time Key Follow T5
 * P57: TVF Cutoff Velocity Sensitivity
 * P58: TVF Envelope Time Velocity Sensitivity T1-T2
 * P59: TVF Envelope Time Velocity Sensitivity T3-T4

## TVA

The TVA envelope has 4 level (L1 - L4) and 5 time (T1 - T5) parameters:
 * L0 is always assumed to 0
 * L1 and L2 combined with T1 and T2 defines attack phases
 * L3 and L4 combined with T3 and T4 defines decay phases
 * L4 ≠ 0 => sustain level
 * T5 defines release time, L5 is always assumed to be 0

```
  │  │  T1  │ T2  │T3│T4│ (Sustain)        │  T5  │
  │  │      │     │  │  │                  │      │
  │  │    L1│_____│L2│  │                  │      │
  │  │      /     \  │  │__________________│      │
  │  │     /       \ │ /L4                 │\     │
  │  │    /         \│/                    │ \    │
  │  │   /           L3                    │  \   │
  │  │  /                                  │   \  │
  │  │ /                                   │    \ │
  │__│/____________________________________│_____\│_____\  Time
     ▲L0                                   ▲     L5     /
  Note on                               Note off

   Fig. 4 TVA envelope phases
```

A summary of all partial parameters affecting TVA envelope:
 * P81: TVA Envelope Time Key Presets T1-T4
 * P82: TVA Envelope Time Key Presets T5
 * P83: TVA Envelope Time Key Follow T1-T4
 * P84: TVA Envelope Time Key Follow T5
 * P85: TVA Envelope Time Velocity Sensitivity T1-T4
 * P86: TVA Envelope Time Velocity Sensitivity T5


# System Effects
After the pitch / TVF / TVA pipeline is completed for all 16 parts the audio is sent to the System Effects unit; see Fig. 2.

```
        Reverb send level    ┌─────────┐  Reverb level
      ┌───────────>─────►+──►│ Reverb  ├──────>────────┐
      │           x16    ▲   └─────────┘               │
      │                  │ Chorus send level to reverb │
      │                  └────────<──────┐             │
      │                                  │             │
      │ Chorus send level    ┌─────────┐ │Chorus level ▼
      ├───────────>─────────►│ Chorus  ├─┴────>───────►+
      │           x16        └─────────┘               │
Parts │                                                ▼
==>===┴===============================================►+===► Output
  x16

   Fig. 5: System effects (chorus and reverb) overview
```

The audio signal is first sent to the Chorus unit for processing. The output from Chorus is then added to the Reverb input for processing. Output from the Chorus and Reverb is then added to the original output from the 16 Parts before be sent to the speakers.

Both Chorus and Reverb have a number paramters for tuning the effects. See ..
