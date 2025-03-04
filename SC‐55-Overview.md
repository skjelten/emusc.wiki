
NOTE: This page is work in progress. Please just ignore it for now.

# Parts
The original SC-55 line has support for playing 16 different instruments simultaneously. Roland called this Parts and each Part defaults to each of the 16 MIDI channels in the General MIDI standard. Each Part has it's own settings for a number of parameters, such as e.g.:
 * Instrument
 * Volume level
 * Pan
 * Reverb
 * Chorus
 * Key shift
 * Midi channel

The SC-55 have max polyphony of 24 voices (the SC-55mkII supports 28 voices). This means that it will at maximum support 24 (or 28 for the SC-55mkII) notes at the same time. And this number will be reduced for notes of instruments using two partials (see below). The correct maximum number of simultaneous notes for the SC-55 is therefore between 12 and 24 (or 14 and 28 for the mkII), depending on the instruments being used.

In addition to these Parts and their parameters, the SC-55 have a number of system parameters that affects all parts equally, such as e.g.:
 * Master level
 * Master pan
 * Master key shift

Each of the Parts have an instrument selected which generate a certain audio when notes are played. Each instrument is defined by a number of parameters, and the biggest parameter group is called a Partial. Each instrument have either one or two Partial definitions. On top of this the Instrument sound is affected by LFOs, PCM data, filters, audio level, three envelopes and finally the system effects. See Fig. 1 for an illustration of the system before the system effect.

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

Note that the SC-88 and newer models of the Sound Canvas have support for 32 Parts, but this was never the case for the SC-55 models.


# LFOs

The Sound Canvas line have 2 independent LFOs (Low Frequency Oscillators) for audio modulation. LFO 1 defined in the instrument definition and affects both partials, while LFO2 is defined inside the partial definition and only affect the local partial. It is therefore possible to have up to 3 LFOs per instrument if the instrument have 2 partials and both utilize the LFO2.

Each LFO, have 4 basic parameters:
 * Waveform
 * Rate
 * Delay
 * Fade

In addition, all LFOs definitions also have three accompanying depth parameters:
 * Pitch depth (vibrato)
 * TVF depth (wah-wah)
 * TVA depth (tremolo)


# Pitch
The first processing stage after reading the PCM data from the ROM files is the pitch adjustment. The following pitch parameters must be considered:

 * Fine pitch (cents) from partial definition
 * Master pitch
 * In Hz
 * part pitch?
 * Pitch Key Follow : in partial definition
 * 


# Filter (TVF)
Second processing stage is filtering, known as "Time Variant Filter" (TVF). The Sound Canvas uses low pass or high pass filtering in this stage, even though all official documentation only mentions low pass filtering. The filters are both bi-quad 2nd. order filters with a cutoff slope of 12 dB/octave.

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
The Sound Canvas line uses a 5 phase envelope with 2 attack phases, 2 decay phases + sustain, and release. In the official documentation this is just referred to as a standard ADSR envelope.

Envelopes are defined in the partial definitions so that each partial have independent envelopes. Pitch, TVF and TVA all use the same envelope system, even though only the TVA envelope is required and always defined for every partial.

## Pitch
The pitch envelope is adjusting the existing pitch over time. Pitch can be both higher or lower than the inital state.

Pitch envelope definition has depth, 5 level (L0 - L3 + L5) and 5 time (T1 - T5) parameters:
 * Depth parameter is factor used for all level calculations to scale the envelope's pitch effect
 * L0, L1 and L2 combined with T1 and T2 defines the attack phases
 * L3 and L4, which is always 0 (0x40 in the ROM), combined with T3 and T4 defines decay phases
 * L4 (0) is also the sustain level
 * L5 and T5 defines release phase

```
  |  │ T1 │ T2  │   T3    │T4 │ (Sustain)  │ T5 │
  │  │    │     │         │   │            │    │
  │  │  L1│_____│L2       │   │            │    │
  │  │    /     \         │   │            │    │
  │  │   /       \        |   │            │    │
  │  │  /         \       │   |            │    │______
  │  │ /           \      |   |            │   /│L5
  │  │/             \     |   |            │  / |
  │  │L0             \    |   |            │ /  |
  │__│________________\___|___|____________│/___|______\  Time
  |  ▲                 \  |  /L4=0         ▲           /
  |Note on              \ | /          Note off
  |                      \|/                     
  |                       L3

   Fig. 2 Pitch envelope phases
```

A list of all partial parameters affecting the pitch envelope:
 * P12: Pitch Envelope Depth
 * P14-18: Pitch Envelope Level 0 - 3 and 5
 * P19-23: Pitch Envelope Time 1 - 5
 * P28-29: Pitch Envelope Time Key Follow for T1-T4 and T5
 * P30: ?Pitch Envelope Velocity Sensitivity?
 * TODO: There are still a few unknown pitch parameters

## TVF
The TVF envelope is a differential envelope meaning that the envelope output is a modifier for the cutoff frequency of the base filter definition.

TVF envelope definition has depth, 5 level (L1 - L5) and 5 time (T1 - T5) parameters:
 * Depth parameter is multiplication factor used for all level calculations
 * L0, which is always 0 (0x40 in the ROM), L1 and L2 combined with T1 and T2 defines attack phases
 * L3 and L4 combined with T3 and T4 defines decay phases
 * L4 is also the sustain level
 * L5 and T5 defines release phase

```
  │  │  T1  │ T2  │T3│T4│    (Sustain)     │ T5 │
  │  │      │     │  │  │                  │    │
  │  │    L1│_____│L2│  │                  │    │
  │  │      /     \  │  │__________________│    │
  │  │     /       \ │ /L4                 │\   │
  │  │    /         \│/                    │ \  │
  │  │   /           L3                    │  \ │
  │  │  /                                  │   \│____
  │  │ /                                   │    │L5
  │__│/____________________________________│____│_____\  Time
     ▲ L0=0                                ▲          /
  Note on                                Note off

   Fig. 3 TVF envelope phases
```

A list of all partial parameters affecting TVF envelope:
 * P40: TVF Envelope Depth
 * P41-45: TVF Envelope Level 1 - 5
 * P46-50: TVF Envelope Time 1 - 5
 * P55-56: TVF Envelope Time Key Follow T1-T4 and T5
 * P58-59: TVF Envelope Time Velocity Sensitivity T1-T2 and T3-T4

## TVA

The TVA envelope has 4 level (L1 - L4) and 5 time (T1 - T5) parameters:
 * L0 and L5 are always 0
 * L1 and L2 combined with T1 and T2 defines attack phases
 * L3 and L4 combined with T3 and T4 defines decay phases
 * L4 ≠ 0 => sustain level
 * T5 defines release time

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
     ▲L0=0                                 ▲     L5=0   /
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
The SC-55 has support for two system effects:
 * __Reverb__: Simulates the natural reflections of sound in a space, creating a sense of depth, ambiance, and spatial dimension
 * __Chorus__: Creates a rich, shimmering effect by duplicating the sound, slightly detuning and delaying the copies, and blending them together to mimic the warmth of multiple instruments playing in unison

The reverb and chorus effects are applied to each part after the pitch -> TVF -> TVA pipeline is completed and right before audio output. The audio signal is first sent to the Chorus unit for processing. The output from Chorus is, if selected, added to the Reverb input for processing. Outputs from the Chorus and Reverb are then added to the original output from the 16 Parts before it is sent to the audio device. See fig. 5 for an illustration of System Effects on the SC-55.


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

Note that the SC-88 introduced the additional system effect _Delay_ and a 2-band equalizer, but these are not part of the SC-55 family.