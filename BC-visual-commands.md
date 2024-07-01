Several commands are related to animations in the game or game background:

## Pose2 command

* **/pose2** (posehere) (target) to change the pose of any player

  This command is also used for a series of poses with the exercise option. Some poses can be used only on yourself.

  Availables poses are:
  - armsfree, belly, boxtied, cuffed, elbowtied, kneel1, kneel2, legsclosed, legsopen
  - pet, spreadarms1, spreadarms2, spreadeagle1, spreadeagle2, spreadlegs, stand, suspension, tapedhands
  - Only on yourself: exercise, jump, roof

  Tips:
  - Use /pose2 reset (target) to go back to neutral pose - if it fails on yourself when FBC ie enabled, use /pose baseupper
  - To leave the roof pose, use first /pose2 jump, then /pose2 reset (or /pose baseupper if FBC is enabled)

## Visual commands

* **/blur** (blurlevel) to force a specific global blur level, without need to be blindfolded

   Blurlevel is a number between 0 and 4:

   - 0 no forced blur effect - 1 light blur effect - 2 normal blur effect - 3 heavy  blur effect - 4 total blur effect

    Note that all will be blurred, also your own character!

* **/colorchanger** (option) to generate an animation with color changing on a part of any character. Only one target can be active at a time. 

  You will have 5 seconds to click on target and select area. If you are successful, the animation will start, otherwise you need to retry.

  Available options are: 
  - custom or set or select for the areas of your choice (maximum 10)
  - eyes
  - hair
  - reset or stop to stop the animation - note: the color does not back to its default value.

* **/see** (visionmode) (blurlevel) to force a specified vision mode and optionally a blur effect level, no matter you have items that make you blind or not, or your settings for the blur effect.

  Visionmode is a number between 0 and 3:

  - 0 normal vision - 1 light blindness - 2 normal blindness - 3 heavy blindness

  Blurlevel is a number between 0 and 4:

  - 0 no blur effect - 1 light blur effect - 2 normal blur effect - 3 heavy blur effect - 4 total blur effect

  Notes:

  - a full relog is requested to leave this forced vision mode +

  - this command can trigger a BCX warning. Just ignore it (close the breaking message)!

* **/trsee** (visor) (deafening module) (chin strap) to change the settings of a worn Techno Helmet, even when you are bound

  Available visors:

  0 No visor - 1 transparent - 2 light tinted - 3 heavy tinted - 4 opaque - 5 hypnotic
 
  Available deafening modules:

  0 no module - 1 light - 2 heavy - 3 noise-cancelling
 
  Available options for chin strap:

  0 No chin strap - 1 chin strap

* **/vrsee** (background) (mode) (game) to change the settings of a worn VR Headset, even when you are bound

  Available backgrounds:

  0 No background - 1 Virtual World - 2 Dungeon - 3 High-Tech - 4 Ancient Ruins - 5 Trance
 
  Available modes:

  0 Passthrough - 1 VR off - 2 VR on - 3 VR on + Hide restraints
 
  Available games:

  0 No game - 1 Kinky Dungeon
