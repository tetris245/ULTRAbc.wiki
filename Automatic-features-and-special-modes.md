## Automatic features

### Better Chat Search

**Auto Better Chat Search** by addition of 
  - Preferences button 

_NOTE: In next version, an Extensions button will be added_

  - Wardrobe button (only if you are in normal mode of Chat Search)

_NOTE: In next version, the below features related to Chat Search will be removed as BC comes with an advanced Chat Search menu - however the 'Players in Room" parameter will be available in the UBC GUI_
  - button to enable control of room size for normal and hybrid rooms (with customisable parameters - minimum and maximum of allowed players)
  - button to enable/disable AutoJoin feature (which allows to enter a full room as soon as it is possible, if you don't have clicked on a non-full room in the meantime)
  - button to filter all rooms according the number of players in the room (with customisable parameters - minimum and maximum)
  - button to also check the descriptions for your search of a specific word used for the chat rooms
  - room types buttons
  - button to hide/show the listed locked rooms you can't access
  - buttons corresponding to games used in chat rooms (Club Card, GGTS, LARP, Magic Battle, Pandora Prison)

  When you want to change minimum/maximum for room size or players in the room: 
  - first make a search with the current settings enabled for this parameter
  - then disable the settings and make the changes
  - then click on the green top button and enable the setting
  - then click on ALL or a lobby button

  To initialize the 'Also check Descriptions' feature, make a first search for a specific word used for the chat rooms when it's disabled, then enable it and click on the green button

  If you click on the buttons corresponding to a game, the limitations about room type, room size and number of present players in room will not be applied.

  In addition, you have an option in the GUI - Misc to hide the filters according the room size or the number of players in rooms, and the AutoJoin button. Note that these settings are still applied if they were enabled before being hidden.

### Better Club Card Game

**Auto Better Club Card Game** by addition of settings on the deck selection screen:

  - a button to switch from Normal mode to High Fame mode (or the contrary) on the deck selection screen
  - a button to actualise the parameters other than mode when you have modified them (after the exit from the settings screen, you just need to go back to the game!)
  - possibility to set the level of the High Fame mode between between 150 and 550
  - possibility to set the number of cards (between 30 and 40) for the preselected default card decks
  - selection of a built-in preselected card deck
  - selection of the card deck for the NPC player
    
    Available options are: 0 Original - 1 ABDL - 2 Asylum - 3 College - 4 Dominant - 5 Liability - 6 Maid - 7 Pet - 8 Porn - 9 Shibari - 10 Extra

    Only for the NPC player, you can also choose -1 to use the deck defined by the original BC code for the concerned NPC

    Other improvements:

   * Automatic adjustment of the number of cards that NPCs can have to be the same as your own number of cards (you will find these NPCs in Asylum, Cafe, Club Card Lounge, Infiltration, Introduction, Kidnap, LARP, Movie Studio, Pandora, Private Room, Shibari and Stable)

   * Automatic application of the selected background on the intro screen of the Club Card Game editor
    
   In addition, you can find a setting in GUI - Cheats to add/remove the extra cards to/from the cards that you own

### Better Pandora Prison Game

**Auto Better Pandora Prison Game** (you need to enable the appropriate Immersion settings to auto-remake rooms): 

  - If you decide to be a prisoner in Infiltration dialog, a new room will always be created, and you will get admin powers (make a full relog if you don't get them directly)

  - If you decide to be a guardian in Infiltration dialog and choose the new room option, you can also get admin powers (make a full relog if you don't get them directly)

  - You can also directly create a Pandora room in any BC lobby (what's not possible with the Infiltration method, that is limited to the Mixed lobby) - in this case, it's not requested to start the name of the room with "Pandora"

  - To join a specific existing Pandora room as prisoner, first enter it as 'normal player', then use the /prison2 command to be prisoner after the full automatic relog provoked by this command - more info in [BC zones commands](https://github.com/tetris245/ULTRAbc/wiki/BC-zones-commands)

### Misc

* **Auto Alternative Support for OOC Mode** by allowing to use a comma to start a message. The comma is converted into a bracket and another bracket is added at the end of your message.

* **Auto BACK button in all Preferences screens**  (except the screens added by extensions), so you can fastly go back to the chat room, the Main Hall or the Asylum Entrance (or any other starting screen) _IN NEXT VERSION this button will not be available if you come from Chat Search_

* **Auto Easy Access To Chat Rooms** by extra buttons in Main Hall and Chat Search, allowing to switch between lobbies + back to asylum entrance or main hall when leaving search screen corresponding to a lobby 

* **Auto Extension of Emotes to Whispers** (messages starting with * or **). If you are in whisper mode, you need to first leave this mode if you want to send a public emote, that will be seen by every player in the chat room. Other solution: use /me or /action (standard BC commands).

  This feature also supports attempt emotes in whispers when using *. If you want to switch to normal attempt emotes while being in whisper mode, use the /attempt BC command.

* **Auto Extra Buttons in Main Hall** for direct access to the Preferences screen, the Extensions screen, the Friend List, the changelog and wiki on github 

* **Auto Extra Buttons in Private Room (SP)** to change background of Friend List and Timer Cell

* **Auto Extra Buttons In Wardrobe** - Export and Import for outfit + restraints - Note: the Export button can be used only when you come from a chat room - more info in  [BC bondage commands](https://github.com/tetris245/ULTRAbc/wiki/BC-bondage-commands)

* **Auto RANDOM Buttons** to randomly change background in Chat Room creation screen, Main Hall and Online settings (default room background)

## Special modes

   The No-Toast mode can be enabled on Login screen. _IN NEXT VERSION: Two different No-Toast modes_
  
   Several special modes are available in the GUI - Special Modes

   Check also GUI - Talking for the No-Whisper mode
   
### No-Escape mode
   
   This mode disables the FREE/OUT buttons and hotkeys, and prevents to use some commands for yourself: 

   boost, leave (BCAR), quit, safeworditem, safewordspecific (BCAR), slowleave, solidity (if value < 20), totalrelease, unlock, untie. 

   If you are in unrestrict total mode when selecting this option, an automatic relog will disable the special goddess mode.

### No-Toast mode 1

   This mode disables all beep toast messages, no matter their origin (message created by BC or any mod you use). It disables also all the Audio notifications, even if they are enabled in the BC Notifications settings.

   To enable this mode, you just need to click a specific button on the Login screen, before login.

   To leave this mode, you need to make a page refresh or a complete log out/in (as when you leave the club and log in again).

   Note: To remove only toasts that don't interest you, you will find examples in the Settings page - see [here](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands)

### No-Toast mode 2 _Will be available in next version_

   This mode disables all Chat Search toast messages. So don't be surprised if nothing explains you that a room is locked or that you have just been banned from a room for example.

   To enable this mode, you just need to click a specific button on the Login screen, before login.

   To leave this mode, you need to make a page refresh or a complete log out/in (as when you leave the club and log in again).

   Note: To remove only toasts that don't interest you, you will find examples in the Settings page - see [here](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands)

### No-Whisper mode

   When enabled, you can't use normal whispers. Only OOC and emote whispers are possible. 

   This option is not available when a similar BCX rule is detected as active. In this case, UBC will apply the BCX whisper restrictions, but will not send public messages or add entries to the behaviour log if you try to whisper when it is not allowed.

### Silent mode

   This mode 
   - prevents to use the message command (see [BC setings commands](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands))
   - has as main effect that these commands will not display a message in chat rooms: clothes, invisible, lock, naked, pet, randomize, restrain, solidity, totalrelease, underwear, unlock, untie, visible

   To go back to default messages and have access again to the message command, you will need to disable this mode.
 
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