Several commands allow to customize your using of ULTRAbc features. Note: Since version 4.0, many settings are available in the GUI and the old commands have been removed.

Your choice is automatically saved locally. If you need to go back to default settings, use the **/killpar** command.

## Background commands

* **/bg4** (screen) (background) to select a standard background for the Friend List, the Main Hall, the Private Room (SP) or the Timer Cell

  The bg4 command must be followed by two numbers:
 
  - a number for the concerned screen: 0 = Friend List - 1 = Main Hall - 2 = Private Room (SP) - 3 = Timer Cell

    _IN NEXT VERSION: 0 = Club Card Game - 1 = Friend List - 2 = Main Hall - 3 = Private Room (SP) - 4 = Timer Cell_
 
  - a number between -1 and a maximum that can vary:
 
    If you don't use BCX: 0 to 164 for official BC backgrounds, 165 to 259 are added if you use the **/bg1** command.
 
    If you use BCX: 0 to 164 for official BC backgrounds, 165 to 257 are added by BCX, 258 and 259 are added if you use the **/bg1** command.
 
    Use -1 to go back to the default background.

    To know which number corresponds to a background that you like, use the **/bglist** command

* **/bglist** to display the list of all available standard backgrounds (between 0 and a maximum that can vary)
  
Note: there are also background commands that can only be used if you are administrator of a chat room - see [BC admin commands](https://github.com/tetris245/ULTRAbc/wiki/BC-admin-commands), especially the above mentioned **/bg1** command

## Killpar command

* **/killpar** to kill all UBC/Moaner parameters saved locally. Use it only when some parameters don't seem to work.

  A warning is included, you need to confirm with /killpar yes. After execution, make a full logout/login, then use the appropriate commands to set the parameters you like.

## Message command

* **/message** (option) (message) to create a custom message or select silent mode for a specific command 

  The custom message will replace the default message.

  Available options for commands used

  - on yourself: clothes, invisible, lock, naked, pet, randomize, restrain, solidity, totalrelease, underwear, unlock, untie, visible

  - on other players: tclothes, tinvisible, tlock, tnaked, tpet, trandomize, trestrain, tsolidity, ttotalrelease, tunderwear, tunlock, tuntie, tvisible

  When writing your message, don't forget that your name or nickname will be added before the message.

  If it is a message corresponding to an action on other players, the target name or nickname will be added after the message.

  Note: Your custom message for the totalrelease command on yourself will also be used when you click on the FREE button in a chat room.

  Special using:

  - Use ? as message to go back to default message

  - Use ! as message to select silent mode (no message) 

## Room commands

* **/roomsize** (players) to set maximum players (between 2 and 20) per room in Chat Search for normal and hybrid rooms

  By defaut, it is 20. If you prefer to see all players on an unique screen, choose a value between 2 and 10.

  The rooms that don't respect this maximum will not be displayed in Chat Search, with exception for the full map rooms.

* **/roomtype** (type) to set the room type you want to see in Chat Search

  type is a number between 0 and 3: 0 = all room types - 1 = normal rooms - 2 = hybrid rooms - 3 = map rooms

## Uset command

* **/uset** (setting) to toggle a specific UBC setting

   Available options: 

     - _autojoin_ to enable/disable Auto-Join feature to enter a full room as soon as it is possible

       When enabled, this feature is activated when you click on a chat room, even when the room is full.

     - _dolltalk_ to enable/disable the doll talk (and whisper) mode _IN NEXT VERSION: Will be integrated in the GUI_

        When enabled, maximum 5 words by message or whisper, and you can't use words with more than 6 characters

     - _magictoys_ to enable/disable addition of vibes under locked chastity for trap mode in map rooms 

       For more info, see **/maptrap** command in [BC chat commands](https://github.com/tetris245/ULTRAbc/wiki/BC-chat-commands).

     - _nowhisper_ to enable/disable the no-whisper mode _IN NEXT VERSION: Will be integrated in the GUI_

     
  



