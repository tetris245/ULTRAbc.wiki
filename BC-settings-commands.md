Several commands allow to customize your using of ULTRAbc features. 

Your choice is automatically saved locally. If you need to go back to default settings, use the /killpar command.

## Club Card Game commands

* **/carddesk** (desk) to set a specific desk as default desk for the Bondage Club Card Game

  Available desks: 1 ABDL - 2 Asylum - 3 College - 4 Dominant - 5 Liability - 6 Maid - 7 Porn - 8 Extra

  Back to original default with value 0. Desk 8 includes all extra cards.

* **/cardextra** to get all extra cards in the Bondage Club Card Game

* **/cardfame** (fame) to set the fame level (between 200 and 600) for the high fame mode of the Bondage Club Card Game

  Note: To toggle between normal mode (fame 100) and high fame mode, you need to use /uset highfame

* **/cardnoextra** to remove all extra cards in the Bondage Club Card Game

  A warning is included, you need to confirm with /cardnoextra yes

## Killpar command

* **/killpar** to kill all UBC/Moaner parameters saved locally. Use it only when some parameters don't seem to work.

  A warning is included, you need to confirm with /killpar yes. After execution, make a full logout/login, then use the appropriate commands to set the parameters you like.

## Message command

* **/message** (option) (message) to create a custom message or select silent mode for a specific command 

  The custom message will replace the default message.

  Available options for commands used

  - on yourself: clothes, _IN NEXT VERSION: invisible_, lock, naked, pet, randomize, restrain, solidity, totalrelease, underwear, unlock, untie, _IN NEXT VERSION: visible_

  - on other players: tclothes, _IN NEXT VERSION: tinvisible_, tlock, tnaked, tpet, trandomize, trestrain, tsolidity, ttotalrelease, tunderwear, tunlock, tuntie, _IN NEXT VERSION: tvisible_

  When writing your message, don't forget that your name or nickname will be added before the message.

  If it is a message corresponding to an action on other players, the target name or nickname will be added after the message.

  Note: Your custom message for the totalrelease command on yourself will also be used when you click on the FREE button in a chat room.

  Special using:

  - Use ? as message to go back to default message

  - Use ! as message to select silent mode (no message) 

## Roomsize command

_IN NEXT VERSION: * **/roomsize** (players) to set maximum players (between 2 and 20) per room in Chat Search for normal and hybrid rooms_

  _By defaut, it is 20. If you prefer to see all players on an unique screen, choose a value between 2 and 10._

  _The rooms that don't respect this maximum will not be displayed in Chat Search, with exception for the full map rooms._

_* **/roomtype** (type) to set the room type you want to see in Chat Search_

  _type is a number between 0 and 3: 0 = all room types - 1 = normal rooms - 2 = hybrid rooms - 3 = map rooms_

## Uset command

* **/uset** (setting) to toggle a specific UBC setting

   Available options: 

     - autojoin to enable/disable Auto-Join feature to enter a full room as soon as it is possible

       When enabled, this feature is activated when you click on a chat room, even when the room is full.

     - exitmode to toggle between fast exit and slow exit for the OUT button in the chat room

     - fullseed to enable/disable full solution for intricate and high security locks

     - highfame to enable/disable the high fame mode in Bondage Club Card Game

     - hotkeys to enable/disable hotkeys on numeric pad:

       Numpad Divide (/) = fast leave - corresponds to the /quit command, but without a specific optional text

       Numpad Multiply (*) = total release - corresponds to the /totalrelease command, but only for yourself

       More info about the corresponding commands in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

     - magiccheat to enable/disable cheat mode in Bondage Brawl and Magic School

     - nowhisper to enable/disable the no-whisper mode

     - npcpunish to enable/disable NPC punishments, no matter your game difficulty

     - outbuttons to display + enable / hide + disable the OUT buttons in chat room, Pandora prison, photographic room and timer cell

       The position of the OUT button in a chat room is different according the room uses the map feature or not.

       It corresponds to the /quit command, but without a specific optional text

       More info about the corresponding command in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

     - sosbuttons to display + enable / hide + disable the emergency buttons (FREE) in chat room, Pandora prison, photographic room and timer cell

       The position of the FREE button in a chat room is different according the room uses the map feature or not.

       It corresponds to the /totalrelease command, but only for yourself

       More info about the corresponding command in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands).

       The default message in chat rooms for the FREE button can be replaced by a custom message or an absence of message) - see the /message command 

   For the Moaner settings, see the /moaner command in [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands).

## Automatic features

Several automatic features are provided by ULTRAbc:

* **Auto Alternative Support for OOC Mode** by allowing to use a comma to start a message. The comma is converted into a bracket and another bracket is added at the end of your message.

_IN NEXT VERSION: * **Auto Better Chat Search** by addition of room types buttons in Chat Search_

* **Auto Easy Access To Chat Rooms** by extra buttons in Main Hall, Chat Search and Friendlist, allowing to switch between lobbies + back to asylum entrance or main hall when leaving search screen corresponding to a lobby 

* **Auto Extra Buttons in Main Hall** to access changelog and wiki on github

* **Auto Extra Buttons In Wardrobe** - Export and Import for outfit + restraints - Note: the Export button can be used only when you come from a chat room - more info in  [BC bondage commands](https://github.com/tetris245/ULTRAbc/wiki/BC-bondage-commands)

* **Auto More Items Are Craftable** - Contrary to BC, you can also craft the items in ItemMisc. However, only a few extra items such as serving tray can be fully used. For locks and keys, you need to pretend you have a crafted version and rp! Also, don't forget that some items require the ULTRAbc unrestrict mode to be used.