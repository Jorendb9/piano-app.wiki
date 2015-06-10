Tuesday 09-06-2015

- Implemented custom UI buttons.
- Improved touch response to play samples during a user touch rather than after it.
- Implemented velocity control (deviating from design doc). Rather than giving each piano key multiple buttons that each trigger a different note velocity, the program now registers the y coordinate where a touch command occurs as a floating point value and converts it to a note volume value. Implementing separate samples for different velocities is still an option, but it can simply be coded to play a particular sample in a particular range of y coordinates.
- Expanded piano UI to cover multiple octaves using a scroll view for fast navigation by swiping (this deviates from the original plan to have a set of buttons to switch between octaves). This means more samples have to be loaded into memory at once, but it allows for a much more natural traversal of he keyboard.