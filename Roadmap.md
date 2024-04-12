# Roadmap

The main goal of the EmuSC project is to create a software synthesizer that emulates the SC-55 hardware so well that most users will be unable to distinguish the audio output. This roadmap is used to plan all the improvements needed for getting to our goal, referred to as version 1.0.

If you think we are missing important elements in this roadmap, please open an issue with a description of the missing feature(s).


## Future releases
⚙️ Indicates that it is currently being worked on

| Description                                           | Target release |
|-------------------------------------------------------|----------------|
| Fix proper DPCM decoding ⚙️                           | v0.2.0         |
| Add support for cubic and/or sinh interpolation       | v0.2.0         |
| Fix QtMultimedia audio output for all platforms       | v0.2.0         |
| Fix volume envelope (TVA) timing (partial 83/84)      | v0.3.0         |
| Add static filtering                                  | v0.3.0         |
| Add proper filter envelope (TVF)                      |                |
| Add proper pitch envelope                             |                |
| Improved ROM recognition (SHA256 -> libemusc?)        |                |
| Fix pitch wheel to be flexible as other controllers   |                |
| Add script to generate fully contaioned .app packages (macOS)   |      |
| Fix Pulse Audio output for Linux                      |                |
| Fix MIDI input selection in Preferences dialog for Windows and macOS | |
|                                                       |                |

-WIP-

## Release 0.1.0 (The very first)
* Initial release