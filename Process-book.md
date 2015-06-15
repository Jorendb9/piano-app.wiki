Tuesday 09-06-2015

- Implemented custom UI buttons.
- Improved touch response to play samples during a user touch rather than after it.
- Implemented velocity control (deviating from design doc). Rather than giving each piano key multiple buttons that each trigger a different note velocity, the program now registers the y coordinate where a touch command occurs as a floating point value and converts it to a note volume value. Implementing separate samples for different velocities is still an option, but it can simply be coded to play a particular sample in a particular range of y coordinates.
- Expanded piano UI to cover multiple octaves using a scroll view for fast navigation by swiping (this deviates from the original plan to have a set of buttons to switch between octaves). This means more samples have to be loaded into memory at once, but it allows for a much more natural traversal of the keyboard.

Wednesday 10-06-2015

- Implemented Mod wheel slider(deviates from design doc) and FX button in UI to allow for navigation to the FX activity (not functional yet)
- The sample set loaded is no longer hardcoded but takes an 'instrument' String as an argument and selects an appropriate sample set to load based on the given argument.
- Altered the load order in onCreate to generate the UI *after* loading the sounds, this should fix issues with some buttons not playing sounds on startup.

Thursday 11-06-2015

- Implemented mod wheel functionality with Release time as a default setting.
- Implemented aftertouch functionality with two settings (pitch and volume). Not in the design document, but it's a more natural way of controlling sound modifications without taking up more precious screen space.
- Implemented stop/killswitch button to mute all sounds currently playing (a temporary necessity given the apps propensity for the sound to hang (and loop infinitely) when a button press conflicts with a scroll view fling.

Friday 12-06-2015

- Implemented secondary set of loopable samples.

Saturday 13-06-2015

- Implemented custom scroll view class in order to fix the hanging notes bug.

Sunday  14-06-2015

- Added FX Activity and a button on the main activity to start it.
- Refactored all the functions that handle the sounds into a single SoundBank class.