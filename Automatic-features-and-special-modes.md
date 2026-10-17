## Automatic features

### Better Chat Search

**Auto Better Chat Search** by 

  - addition of buttons for direct access to the lobbies you can join according your gender and your setting about Asylum limitations

  - similar addition in the Chat Search menu

  - addition of buttons for direct access to rooms with a specific type or mini-game

  - addition of the AutoJoin feature in the Chat Search menu

  - addition of the "First rooms with friends" and "Players in Room" parameters in the Chat Search menu

  - possibility to enable Hotkeys in UBC GUI - Hotkeys:
    
    Left Alt = fast access to Preferences

    Left Arrow = fast access to Wardrobe
   
    Right Arrow = fast access to Extensions 

    Notes: 
    
    - It's possible to remove the bottom bar in Chat Search (there's a setting for that in GUI - Visual Preferences). In this case, it's recommended to enable the hotkeys in GUI - Hotkeys. The other missing options are available in the Chat Search menu.

    - Another setting in GUI - Visual Preferences allows to disable all UBC changes in Chat Search.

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
    
   In addition, you can find 

   * a setting in GUI - Cheats to add/remove the extra cards to/from the cards that you own

   * buttons in Club Card Builder to randomly change background and go back to default background

### Better Friend List

   **Auto Better Friend List** by addition of hotkeys.

   These hotkeys allow to get clickable links in a lobby different from the current lobby:

   F = Female lobby - G = Mixed lobby - H = Male lobby - J = Asylum

   Another series of hotkeys are related to background: D = Default background - R = Random background - S = Select Background

   You can enable all these hotkeys in UBC GUI - Hotkeys

### Better Pandora Prison Game

**Auto Better Pandora Prison Game** (you need to enable the appropriate Immersion settings to auto-remake rooms): 

  - If you decide to be a prisoner in Infiltration dialog, a new room will always be created, and you will get admin powers (make a full relog if you don't get them directly)

  - If you decide to be a guardian in Infiltration dialog and choose the new room option, you can also get admin powers (make a full relog if you don't get them directly)

  - You can also directly create a Pandora room in any BC lobby (what's not possible with the Infiltration method, that is limited to the Mixed lobby) - in this case, it's not requested to start the name of the room with "Pandora"

  - To join a specific existing Pandora room as prisoner, first enter it as 'normal player', then use the /prison2 command to be prisoner after the full automatic relog provoked by this command - more info in [BC zones commands](https://github.com/tetris245/ULTRAbc/wiki/BC-zones-commands)

### Better Wardrobe

Automatic alternative Wardrobe that almost works like the old BC Wardrobe:

  - The non-preview mode includes only 12 label slots per page, what simplifies the synchronisation with the preview mode

  - Each slot contains 4 buttons (Save, Paste from clipboard, Copy to clipboard, Load), all limited to clothes

  - The Copy function automatically loads the slot outfit before copying data to clipboard

  - The Paste function does not automatically save the pasted outfit (it's a safety to avoid mistakes)

  - Access to BCX Wardrobe features is not possible when the UBC Alternative Wardrobe is enabled

  - The empty space at the bottom is reserved for future UBC additions

Notes:

   - When being in a chat room, you can toggle between the UBC Wardrobe and the BC/BCX Wardrobe with the **/wtoggle **command.

   - A setting in GUI - Visual Preferences allows to disable all UBC changesfor the Wardrobe.
   

### Misc

* **Auto Addition of Standard Backgrounds** + correct alphabetic order

This feature extends the list of backgrounds that can be used to create or change a chat room in the main part of the game, if you are admin. It includes the asylum backgrounds and many hidden backgrounds such as the Pandora backgrounds or the Hypnotic backgrounds, with exclusion of the Platform backgrounds used by Bondage Brawl.

Contrary to BCX, UBC does not hide the added backgrounds. The correct alphabetic order is guaranteed by automatically removing the [Hidden] prefix added by BCX for these backgrounds. However, the [Hidden] category remains available.

* **Auto Alternative Support for OOC Mode** by allowing to use a comma to start a message. The comma is converted into a bracket and another bracket is added at the end of your message.

* **Auto Better Display and Order of Background Names** in the Background Selection screen by removing the "[Hidden]" prefix added by BCX (Note: The [Hidden] category is still available. Use the /bg1 command to integrate these hidden backgrounds in the correct alphabetic order!)

* **Auto Better Display of Extensions Names** in the Extensions screen by removing the "Settings" word included in the code of many add-ons

* **Auto Easy Access To Chat Rooms** by extra buttons in Main Hall and Asylum Entrance, allowing to switch between lobbies + back to asylum entrance or main hall when leaving search screen corresponding to a lobby (some buttons will not be available if you enable the Asylum limitations)

* **Auto Extension of Emotes to Whispers** (messages starting with * or **). If you are in whisper mode, you need to first leave this mode if you want to send a public emote, that will be seen by every player in the chat room. Other solution: use /me or /action (standard BC commands).

  This feature also supports attempt emotes in whispers when using *. If you want to switch to normal attempt emotes while being in whisper mode, use the /attempt BC command.) 

* **Auto Extra Buttons in Character Info** to change background (will also be applied to all BCX screens)

  In addition: You can extend the selected background to the following screens: Title, Profile, Preferences (also from most add-ons other than BCX) by checking a setting in GUI-Visual

* **Auto Extra Buttons in Main Hall** to change background and directly access the Preferences screen, the Extensions screen, the changelog and wiki on github 

* **Auto Extra Buttons on Login Screen** to load BC + UBC in a specific language via FUSAM (you can also use the standard Login button to load UBC without UBC)

  Notes: 

  - You can bypass this step, by using especially the TamperMonkey way or the bookmark way (and disable UBC in FUSAM) -  More info and all the links here: https://github.com/tetris245/ULTRAbc/blob/main/README.md

  - The NO BEEP TOAST button has been removed - To hide beep toasts that don't interest you, you can find an example in the Settings page - see [here](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands)

* **Auto Extra Buttons in Private Room (SP)** to change randomly the background or go back to the default background

* **Auto Extra Buttons in Timer Cell** to change background

* **Auto Extra Buttons In Wardrobe**: 
  
  - Background buttons

  - Export and Import for outfit + restraints - Note: the Export button can be used only when you come from a chat room - more info in  [BC bondage commands](https://github.com/tetris245/ULTRAbc/wiki/BC-bondage-commands)

* **Auto RANDOM Buttons** to 

  - randomly change background in Chat Room creation screen and Online settings (default room background)

  - go back to "Cosy Chalet" as default background when creating a new room in Online Settings

## Special modes

   Several special modes are available in the GUI - Special Modes

   Check also GUI - Talking for the No-Whisper mode

### No-Escape mode
   
   This mode disables the FREE/OUT buttons and hotkeys, and prevents to use some commands for yourself: 

   boost, leave (BCAR), quit, safeworditem, safewordspecific (BCAR), slowleave, solidity (if value < 20), totalrelease, unlock, untie. 

   This mode can be 

   - enabled manually

   - automatically forced when you have devious locks on you (even if these locks don't forbid some commands); however, this mechanism requires that you have enabled it before while not enabling manually the no-escape mode

  It is impossible to disable this mode when you are bound or forced to stay in this mode by devious locks.

  If you are in unrestrict total mode when this option is selected or forced, the special goddess mode will automatically be disabled.

  Also note that this mode will remain enabled when devious locks have been removed: you need to disable it manually.

### No-Whisper mode

   When enabled, you can't use normal whispers. Only OOC and emote whispers are possible. 

   This option is not available when a similar BCX rule is detected as active. In this case, UBC will apply the BCX whisper restrictions, but will not send public messages or add entries to the behaviour log if you try to whisper when it is not allowed.

### Silent mode

   This mode 
   - prevents to use the message command (see [BC setings commands](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands))
   - has as main effect that these commands will not display a message in chat rooms: allcolor, clothes, invisible, lock, naked, pet, randomize, restrain, solidity, totalrelease, underwear, unlock, untie, visible

   To go back to default messages and have access again to the message command, you will need to disable this mode.

   You can also extend this silent mode to the BC safeword!
 
### Unrestrict Soft mode

   This mode is recommended to submissives, but can also be used by dommes.

   Effects of the unrestrict soft mode
   - all hidden items are added in your inventory
   - when blindfolded, you still can use the examine feature, except if you have selected the Total sensory deprivation setting
   - it allows access to items that are covered by other items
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