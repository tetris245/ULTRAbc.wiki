Several commands allow to customize your using of ULTRAbc features. _IN NEXT VERSION: You will find many settings with info in the GUI_

Your choice is automatically saved locally. If you need to go back to default settings, use the **/killpar** command.

## Background commands

* **/bg4** (screen) (background) to select a standard background for the Friend List, the Main Hall, the Private Room (SP) or the Timer Cell

  The bg4 command must be followed by two numbers:
 
  - a number for the concerned screen: 0 = Friend List - 1 = Main Hall - 2 = Private Room (SP) - 3 = Timer Cell
 
  - a number between -1 and a maximum that can vary:
 
    If you don't use BCX: 0 to 164 for official BC backgrounds, 165 to 259 are added if you use the **/bg1** command.
 
    If you use BCX: 0 to 164 for official BC backgrounds, 165 to 257 are added by BCX, 258 and 259 are added if you use the **/bg1** command.
 
    Use -1 to go back to the default background.

    To know which number corresponds to a background that you like, use the **/bglist** command

* **/bglist** to display the list of all available standard backgrounds (between 0 and a maximum that can vary)
  
Note: there are also background commands that can only be used if you are administrator of a chat room - see [BC admin commands](https://github.com/tetris245/ULTRAbc/wiki/BC-admin-commands), especially the above mentioned **/bg1** command

## Club Card Game commands

_IN NEXT VERSION: these commands will be removed as the corresponding settings can be found in the GUI_

* **/carddesk** (desk) to set a specific desk as default desk for the Bondage Club Card Game

  Available desks: 1 ABDL - 2 Asylum - 3 College - 4 Dominant - 5 Liability - 6 Maid - 7 Porn - 8 Extra

  Back to original default with value 0. Desk 8 includes all extra cards.

* **/cardextra** to get all extra cards in the Bondage Club Card Game

* **/cardfame** (fame) to set the fame level (between 200 and 600) for the high fame mode of the Bondage Club Card Game

  Note: To toggle between normal mode (fame 100) and high fame mode, you need to use **/uset highfame**

* **/cardnoextra** to remove all extra cards in the Bondage Club Card Game

  A warning is included, you need to confirm with /cardnoextra yes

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
        
       _IN NEXT VERSION: most of these options will be removed as the corresponding settings can be found in the GUI_

     - _autojoin_ to enable/disable Auto-Join feature to enter a full room as soon as it is possible

       When enabled, this feature is activated when you click on a chat room, even when the room is full.

     - _bgall_ to use all available standard backgrounds with the buttons in Private Room (SP) instead of only 43 backgrounds

       Note: Besides the existing buttons to change background of Main Hall and Private Rom (SP), UBC adds 2 extra buttons to change background of Friend List and Timer Cell

     - _dolltalk_ to enable/disable the doll talk (and whisper) mode

        When enabled, maximum 5 words by message or whisper, and you can't use words with more than 6 characters

     - _exitmode_ to toggle between fast exit and slow exit for the OUT button in the chat room

     - _extbuttons_ to display + enable / hide + disable the EXT button in chat room for direct access to the Extensions menu

       It corresponds to the /xmenu command - see [BC extra commands](https://github.com/tetris245/ULTRAbc/wiki/BC-extra-commands).

     - _fixperm_ to enable/disable automatic change of your general item permission when using the BC safeword command or the revert option in the safeword menu

     - _frkeys_ to enable/disable hotkeys in the Friendlist, only on the list of current online friends:
        
       They allow to get clickable links in another lobby you have access if you are in a lobby (not in a room):

       F = female club - G = mixed club - H = male club - J = asylum

       Note that they will not work if  you are in the search input or send beep zone.

     - _fullseed_ to enable/disable full solution for intricate and high security locks

     - _highfame_ to enable/disable the high fame mode in Bondage Club Card Game

     - _hotkeys_ to enable/disable hotkeys on numeric pad:       

       Numpad Divide (/) = fast leave - corresponds to the /quit command, but without a specific optional text

       Numpad Multiply (*) = total release - corresponds to the /totalrelease command, but only for yourself

       More info about the corresponding commands in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

     - _magiccheat_ to enable/disable cheat mode in Bondage Brawl and Magic School

     - _magictoys_ to enable/disable addition of vibes under locked chastity for trap mode in map rooms 

       For more info, see **/maptrap** command in [BC chat commands](https://github.com/tetris245/ULTRAbc/wiki/BC-chat-commands).

     - _nogarble_ to enable/disable ungarbling in default BC talk mode, no matter your game difficulty

       Note that this setting is automatically replaced by the similar WCE settings if they are enabled.

     - _nostruggle_ to enable/disable automatic struggle in mini-games, no matter your game difficulty

       Note that this setting is automatically replaced by the similar WCE setting if it is enabled.

     - _notimeout_ to enable/disable the time-out for BC help provided by TAB key

     - _nowhisper_ to enable/disable the no-whisper mode

     - _npcpunish_ to enable/disable NPC punishments, no matter your game difficulty

       Note that this setting overrides the corresponding setting in BC (set directly or by another mod).

     - _outbuttons_ to display + enable / hide + disable the OUT buttons in chat room, Pandora prison, photographic room and timer cell

       It corresponds to the /quit command, but without a specific optional text

       More info about the corresponding command in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

     - _rglbuttons_ to display + enable / hide + disable the RGL (Real Garbling Level) button in chat room

       It corresponds to the /talk -2 command.

       More info about the corresponding command in [BC talking commands](https://github.com/tetris245/ULTRAbc/wiki/BC-talking-commands).

     - _sosbuttons_ to display + enable / hide + disable the emergency buttons (FREE) in chat room, Pandora prison, photographic room and timer cell

       It corresponds to the /totalrelease command, but only for yourself

       More info about the corresponding command in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

       The default message in chat rooms for the FREE button can be replaced by a custom message or an absence of message) - see the /message command 
 
  



