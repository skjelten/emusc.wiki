To understand how these synths where designed and implemented can be a challenging task. Here are a few approaches that can help you understanding what is going on under the hood.


## Hardware modifications

One way to find out the effect of changing the ROM files is to actually change the content of the ROM in the real SC-55. To achieve this you can replace the ROM chip with a reprogrammable chip that has a copy of the original ROM. You can then change specific bytes in the ROM and listen to the changes this has to audio output.

This was the main method used by Kitrinx who mapped the majority of how the SC-55 Control ROM controls audio generation (see [SC-55 Control ROM](https://docs.google.com/spreadsheets/d/1936CgqnIhdzoQAyyiRpklnvkqnG3GdGbMrXk3oQbPDE/edit#gid=435496249) and [Heatmap](https://docs.google.com/spreadsheets/d/13LyKT-0czQfSz1jF42GhiQShXHAfGFzOqpFD5J0UZf0/edit#gid=1739698529)). It does require some hardware skills, but is in no way impossible if you have some interest in hardware modifications.


## Study documentation of other synths

The SC-55 is very poorly documented from a technical point of view, and very little information is available outside the basics in the owners manual. Other Roland synthesizers are on the other hand much better documented and can be used for inspiration on guessing the parameters of the SC-55. Keep in mind that synthesizers that are well documented on a technical level are often more expensive models that have more advanced parameters. It is also recommended to look for synthesizers from approximately the same time era as earlier synth was typically analog synths - and later synths significantly more advanced.

An example of a synthesizer with better technical documentation is the [Roland JD-Xi](https://synth.market/media/shop_items_docs/Roland_JD_Xi_ParameterGuide.pdf). This synth both have an analog part in addition to the digital, and is much more modern (2015) than the SC-55, but can still be interesting for certain parts, such as the envelope parameters.


## Use software to tweak the SC-55

There are different software available that can communicate with the SC-55 via SysEx messages. Such programs can show knobs and sliders for all the available parameters of the synth. By selecting different instruments, observing their ROM values (see Kitrinx spreadsheets mentioned above) and changing the parameters you can understand a lot of what the change of ROM value implies.

A program that is very nice for testing and tuning the SC-55 is [88 Edit](https://www.novatone.net/software/88edit.htm). Here you can get very familiar with all the parameters for the SC-55. Another nice thing with 88 Edit is that it works like charm with Wine (Linux & macOS).
> [!NOTE]
> 88 Edit program is designed for the SC-88 series. Because of this you will also see some options that are not relevant for the SC-55, such as Delay and equalizer. It will also has knobs to tune parameters from -64 - +63, but keep in mind that the SC-55 is usually limited to values from -50 - +50.


## Nuked-SC55

The latest alternative to reverse engineering the SC-55, and the one that could really revolutionize the easy and power of debugging, is the new [Nuked-SC55](https://github.com/nukeykt/Nuked-SC55) project. The author of this text has not had time to try it yet, but if Nuked-SC55 is able to emulate properly the hardware, it should be possible to do the same trick as mention in the first section (**Hardware modifications**) without anything but free software. Modifying the control ROM given to Nuked-SC55 should in other words result in the same changes to the audio output as the real hardware. This way it should be possible to investigate the effect of changing _any_ value in the control ROM.