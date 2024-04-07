Several commands are related to animations in the game or game background:

## Backgroud commands

* **/bg1** to extend the list of backgrounds that can be used to create or change a chat room in the main part of the game. It includes the asylum backgrounds and many hidden backgrounds such as the Pandora backgrounds. However, the Platform backgrounds can't be used with this command.

  You need to be administrator of the chat room to use this command, which does not modify the limited list of backgrounds available in your private room (to play with NPC) or in the asylum. 

  Important: do not use a tag to search for a specific background, because you will lose the asylum backgrounds this way (except if you use also BCX). You can use the search based on a name or just browse through the backgrounds until you find the one that interests you.

  **Note for BCX users** (https://github.com/Jomshir98/bondage-club-extended)

  BCX automatically adds most of the hidden backgrounds and puts them after the standard backgrounds with the [Hidden] tag. However, it ignores a few hidden backgrounds, such as the hypnotic backgrounds.

  It is recommended to enable BCX before loging and using the /bg1 command. By doing that, you will always have the maximum of non-platform backgrounds. 

* **/bg2** (number) to use Bondage Brawl backgrounds as standard backgrounds. Number must be between 1 and 99.

  Use /bg2 to get the list of these backgrounds.

  You need to be administrator of the chat room to use this command.

* **/bg3** (number) to use Bondage College backgrounds as custom backgrounds. Number must be between 1 and 32.

  Use /bg3 to get the list of these backgrounds.

  You need to be administrator of the chat room to use this command.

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

   Note: Many poses are based and/or inspired by the FBC add-on https://sidiousious.gitlab.io/bce/ - the name pose2 has been choosen to avoid conflict with this add-on. 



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
