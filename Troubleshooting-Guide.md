This Troubleshooting Guide is updated based on reported issues. If you do not find any help here you can create a new issue.

## Issue: EmuSC application keeps crashing immediately after start

This is usually caused by a device configuration that for some reason is not working as expected, combined with the option to automatically start the synth emulation on start. To fix this issue we first need to start EmuSC with auto_power_on=false and then change the audio / MIDI device configuration.

### Start EmuSC with the auto_power_on disabled

This first step can be done in two different ways; either to use a command line parameter or manually change the application settings.
#### Start EmuSC application with a command line parameter

If you are able to execute the emusc binary from command line then start EmuSC like this:

`./emusc --power-off`  (Linux & macOS)

or 

`emusc.exe --power-off`   (Windows)

#### Alternative solution: Edit application settings

The aim is to change the _auto_power_on_ setting to _false_. There are different approaches to this depending on which platform you are running on:

**Linux**
* Edit the configuration file in `~/.config/emusc/EmuSC.conf` and change _auto_power_on_ in the [Synth] section from _true_ to _false_.

**macOS**
* Edit the configuration file in `~/Library/Preferences/com.emusc.EmuSC.plist` and  change _auto_power_on_ in the [Synth] section from _true_ to _false_.
* Run `killall -u $USER cfprefsd` to prevent the plist from being cached.

**Windows**
* Run `regedit`
* Look for `HKEY_CURRENT_USER\Software\emusc\EmuSC\Synth`
* Edit key _auto_power_on_ and set value to _false_

### Change the device configuration
Start EmuSC and note that it starts without turning on the emulator. Open the Preferences dialog and try to change the audio device and then start the emulator. If EmuSC still crash, restart and try changing the MIDI device instead.

Note: When you have configured stable device configurations you can re-enable _auto_power_on_ in the General section in the Preferences dialog.
