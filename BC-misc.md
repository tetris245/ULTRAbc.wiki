## Automatic features

Several automatic features are provided by ULTRAbc:

* **Auto Alternative Support for OOC Mode** by allowing to use a comma to start a message. The comma is converted into a bracket and another bracket is added at the end of your message.

* _IN NEXT VERSION: **Auto BACK button in all Preferences screens**  (except the screens added by extensions), so you can fastly go back to the chat room, the Main Hall or the Asylum Entrance_

* **Auto Better Chat Search** by addition of room types buttons in Chat Search

* **Auto Easy Access To Chat Rooms** by extra buttons in Main Hall and Chat Search, allowing to switch between lobbies + back to asylum entrance or main hall when leaving search screen corresponding to a lobby 

* **Auto Extension of Emotes to Whispers** (messages starting with * or **). If you are in whisper mode, you need to first leave this mode if you want to send a public emote, that will be seen by every player in the chat room. Other solution: use /me or /action (standard BC commands).

* **Auto Extra Buttons in Main Hall** to access changelog and wiki on github (+ _IN NEXT VERSION: direct access to the "Main" Preferences screen and the Extensions screen_)

* **Auto Extra Buttons in Private Room (SP)** to change background of Friend List and Timer Cell

* **Auto Extra Buttons In Wardrobe** - Export and Import for outfit + restraints - Note: the Export button can be used only when you come from a chat room - more info in  [BC bondage commands](https://github.com/tetris245/ULTRAbc/wiki/BC-bondage-commands)

## Help commands

* **/pmenu** for direct access to the Preferences menu

* **/uhelp** (category) to display the list of ULTRAbc commands. 
  
  Available categories: bondage, character, chat, clothing, escape, extra, fun, kd, misc, pleasure, settings, talking, visual, zones. 
  These categories correspond to the concerned pages of this wiki.

  Notes: 

  - Many commands require parameters. When used without any parameter, they will give you info about their using.

    Special case: To know how to use the /kd command (access to Kinky Dungeon), you need to use **/uhelp kd**.

  - To display the standard BC commands and ULTRAbc commands in alphabetic order, use **/help**

    Commands from other add-ons can also be displayed in this list.

* **/uroom** to display infos about UBC users and Uwall protection in current room

* **/ustatus** to display current status of main UBC settings - see [BC settings commands](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands). 

  Note: for the status of Moaner settings, you need to use /moaner status - see [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands).

## Hotkeys

Several hotkeys can be enabled/disabled with UBC - for more info about the options of the /uset command, see [BC settings commands](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands).

### In friendlist

Toggle commmand: **/uset frkeys** 

They allow to get clickable links in another lobby you have access if you are in a lobby (not in a room):

F = female club - G = mixed club - H = male club - J = asylum

They can be used only when you are only in the list of current online friends

Note that they will not work if  you are in the search input or send beep zone.

### On numeric pad

Toggle commmand: **/uset hotkeys** 

Numpad Divide (/) = fast leave - corresponds to the /quit command, but without a specific optional text

Numpad Multiply (*) = total release - corresponds to the /totalrelease command, but only for yourself

More info about the corresponding commands in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

## Log commands

Two commands are related to log in/out:

* **/login**  (accountname) (password) to log in another account corresponding to another character

+ **/relog** to relog in the current room 

## Ulist commands

* **/ulistadd** (membernumber) to add a player to the list allowing to bypass Uwall

* **/ulistremove** (membernumber) to remove a player from the list allowing to bypass Uwall

* **/ulistshow** to display the list of players allowed to bypass Uwall

## Unrestrict command

The unrestrict command is the most powerful ULTRAbc command. Its main goal is to make possible what is normally impossible, it gives you a goddess power. It exists also in a limited version (recommended to submissives).

To quit the unrestrict mode, you need to make a page refresh or a complete log out/in (as when you leave the club and log in again). If you use the relog  command, you will stay in this special mode.

* **/unrestrict soft** is the limited version for submissives (but can also be used by dommes).

  Effects of the /unrestrict soft command:
     - all hidden items are added in your inventory
     - when blindfolded, you still can use the examine feature, except if you have selected the Total sensory deprivation setting.
     - special items such as suitcase, wooden maid tray, wooden paddle can be used on yourself - using on another player is only possible if this player also uses ULTRAbc in unrestrict mode
     - in the map rooms, you get general scrolling everywhere in the map, also through the walls, trees, etc.

  Notes: 
  - the only item that can't be used, even in unrestrict mode, is the Sleeping Pill - however, it is partially usable with the /sleep command - see [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands)
  - On request from BC main coder, and because some developers act like the BC 'asset' police, a feature removing conditions (except those related to gender) to use assets is no more included since version 2.5
     
* **/unrestrict total** is the full version for dommes (especially the switches).

  Besides the /unrestrict soft effects, it allows to be domme and submissive at the same time, so you can act like an unbound person while being bound, and there are so many possibilities: change the item settings, bind other players, remove your bindings, etc...

  Notes: 
  - Removing of items protected by Devious locks in the unrestrict total mode is possible only if the locked player uses a modified version of the DOGS mod, as these locks are normally protected from cheats.
  - This command can trigger a BCX warning. Just ignore it (close the breaking message) and enjoy your goddess powers!
  - To prevent some abuses, a feature of the unrestrict total mode can be blocked by Uwall and allowed by Ulist: simulation that the player has always the appropriate keys