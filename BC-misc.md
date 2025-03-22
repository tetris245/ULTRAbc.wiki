## Automatic features

Several automatic features are provided by ULTRAbc:

* **Auto Alternative Support for OOC Mode** by allowing to use a comma to start a message. The comma is converted into a bracket and another bracket is added at the end of your message.

* **Auto BACK button in all Preferences screens**  (except the screens added by extensions), so you can fastly go back to the chat room, the Main Hall or the Asylum Entrance (or any other starting screen)

* **Auto Better Chat Search** by addition of room types buttons and Extensions button in Chat Search

* **Auto Easy Access To Chat Rooms** by extra buttons in Main Hall and Chat Search, allowing to switch between lobbies + back to asylum entrance or main hall when leaving search screen corresponding to a lobby 

* **Auto Extension of Emotes to Whispers** (messages starting with * or **). If you are in whisper mode, you need to first leave this mode if you want to send a public emote, that will be seen by every player in the chat room. Other solution: use /me or /action (standard BC commands).

* **Auto Extra Buttons in Main Hall** for direct access to the "Main" Preferences screen, the Extensions screen, the changelog and wiki on github

* **Auto Extra Buttons in Private Room (SP)** to change background of Friend List and Timer Cell

* **Auto Extra Buttons In Wardrobe** - Export and Import for outfit + restraints - Note: the Export button can be used only when you come from a chat room - more info in  [BC bondage commands](https://github.com/tetris245/ULTRAbc/wiki/BC-bondage-commands)

## Hotkeys

   Several hotkeys can be enabled/disabled with UBC - See Hotkeys option of the GUI

## Special modes
  
   Several special modes are available in the GUI.

   GUI - Misc for No-Escape, Unrestrict Soft and Unrestrict Total modes
   
   GUI - Talking for No-Whisper mode

### No-Escape mode
   
   This mode disables the FREE/OUT buttons and hotkeys, and prevents to use some commands for yourself: 

   boost, leave (BCAR), quit, safeworditem, safewordspecific (BCAR), slowleave, solidity (if value < 20), totalrelease, unlock, untie. 

   If you are in unrestrict total mode when selecting this option, an automatic relog will disable the special goddess mode.

### No-Whisper mode

   When enabled, you can't use normal whispers. Only OOC and emote whispers are possible. 

   This option is not available when a similar BCX rule is detected as active. In this case, UBC will apply the BCX whisper restrictions, but will not send public messages or add entries to the behaviour log if you try to whisper when it is not allowed.
 
### Unrestrict Soft mode

   This mode is recommended to submissives, but can also be used by dommes.

   Effects of the unrestrict soft mode
   - all hidden items are added in your inventory
   - when blindfolded, you still can use the examine feature, except if you have selected the Total sensory deprivation setting.
   - special items such as suitcase, wooden maid tray, wooden paddle can be used on yourself - using on another player is only possible if this player also uses ULTRAbc in one of the unrestrict modes

   It does not remove the conditions to use assets. All these effects are also included in the unrestrict total mode. 

   Note: the only item that can't be used, even in unrestrict mode, is the Sleeping Pill - however, it is partially usable with the /sleep command - see [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands)

   To leave this mode, you need to make a page refresh or a complete log out/in (as when you leave the club and log in again). If you uncheck the box or use the relog  command, it will have no any effect, you will stay in this special mode.

### Unrestrict Total mode

   This mode is the most powerful ULTRAbc mode. Its main goal is to make possible what is normally impossible, it gives you a goddess power. 

   Besides the /unrestrict soft effects, it allows to be domme and submissive at the same time, so you can act like an unbound person while being bound, and there are so many possibilities: change the item settings, bind other players, remove your bindings, etc...

  Notes: 
  - Removing of items protected by Devious locks in the unrestrict total mode is possible only if the locked player uses a modified version of the DOGS mod, as these locks are normally protected from cheats.
  - This mode can trigger a BCX warning. Just ignore it (close the breaking message) and enjoy your goddess powers!
  - To prevent some abuses, a feature of the unrestrict total mode can be blocked by Uwall and allowed by Ulist: simulation that the player has always the appropriate keys 

  This mode is not available if you are in no-escape mode. 

  To leave this mode, you need to make a page refresh or a complete log out/in (as when you leave the club and log in again). If you uncheck the box or use the relog  command, it will have no any effect, you will stay in this special mode.

## Help commands

* **/mstatus** to display current status of the Moaner

* **/pmenu** for direct access to the Preferences menu

* **/uhelp** (category) to display the list of ULTRAbc commands. 
  
  Available categories: bondage, character, chat, clothing, escape, extra, fun, kd, misc, pleasure, settings, talking, visual, zones. 
  These categories correspond to the concerned pages of this wiki.

  Notes: 

  - Many commands require parameters. When used without any parameter, they will give you info about their using.

    Special case: To know how to use the /kd command (access to Kinky Dungeon), you need to use **/uhelp kd**.

  - To display the standard BC commands and ULTRAbc commands in alphabetic order, use **/help**

    Commands from other add-ons can also be displayed in this list.

* **/uroom** to display infos about UBC users (including the no-escape mode if this mode is enabled) and Uwall protection in current room

* **/ustatus** to display current status of main UBC settings (except the Moaner) _Will be removed in next version_

## Info commands 

_Are currently displayed with /uhelp extra - Will be moved to /uhelp misc in next version_

Several commands can give info about current settings or features of other add-ons:

* **/mbsroom** to give infos about MBS wheels of fortune in current chat room

  For each player, you can have different results:

  - No any wheel of fortune

  - No MBS wheel of fortune, only the standard BC wheel

  - A MBS wheel of fortune without custom options

  - A MBS wheel of fortune with custom options - in this case, the list of custom options is displayed

  In all cases, it also gives info about UBC using (including the no-escape mode if this mode is enabled) and Uwall status, so you know if you can try the spin command or not

* **/xmenu** for direct access to the Extensions menu

* **/xstatus** (add-on) to display current status of main settings for a specific add-on

  Available options:

  - bcar for BCAR (https://github.com/DrBranestawm/BCAR)

  - bcr for Chinese BC Responsive (https://dynilath.gitlab.io/SaotomeToyStore/en/Plugins/Responsive)

  - bctw for BCTweaks (https://github.com/agicitag/BCTweaks)

  - dogs for DOGS (https://github.com/FurryZoi/Devious-Obligate-Great-Stuff)

  - ebch for EBCH (https://gitlab.com/e2466/ebch)

  - lscg for LSCG (https://github.com/littlesera/LSCG)

  - mbs for MBS (https://github.com/bananarama92/MBS)

  - rsp for Responsive (https://github.com/dDeepLb/BC-Responsive)

  - thm for Themed-BC (https://github.com/dDeepLb/Themed-BC)

  - wce for WCE (https://github.com/KittenApps/WCE)

## Log commands

Two commands are related to log in/out:

* **/login**  (accountname) (password) to log in another account corresponding to another character

+ **/relog** to relog in the current room 

## Ulist commands

* **/ulistadd** (membernumber) to add a player to the list allowing to bypass Uwall

* **/ulistremove** (membernumber) to remove a player from the list allowing to bypass Uwall

* **/ulistshow** to display the list of players allowed to bypass Uwall



     



  