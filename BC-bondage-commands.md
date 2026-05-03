Several commands are related to bondage:

## Simple commands

* **/pet** (target) to become a fully restrained pet. 

  The type of pet and bondage is random, but with more options and any player as target, by comparison with the BC minigame.

  The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

+ **/randomize** (target) to put the specified player in random bondage, after having randomly changed underwear and clothes. 

  It is actually the combination of several commands: /restrain (see below), /naked, /underwear and /clothes (see [BC clothing commands](https://github.com/tetris245/ULTRAbc/wiki/BC-clothing-commands)).

  The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

* **/restrain** (target) to put the specified player in random bondage without changing the clothes

  The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

* **/solidity** (value) (target) to change the solidity of most current bindings on specified player. 

  The value must be between 1 and 99. When low values will make escape more easy, high values will make it impossible!

  Note: this command does not change the solidity of some modular items whose the difficulty is actually the sum of hardcoded values for each module.


* **/spin** (target) (mode) to allow access to target's wheel of fortune, even when not displayed

  If the target does not have a wheel of fortune, a message will inform you.

  Tip: If only MBS wheels interest you, it is recommended to first use the /mbsroom command - see [BC extra commands](https://github.com/tetris245/ULTRAbc/wiki/BC-extra-commands) 

  Without any option, you will access to the Wheel of Fortune with all available buttons.

  The options skip this screen for more direct action or info:
     
  - **a** = automatic real spinning (only the options selected by the wheel creator)

  - **i** = info about the maximum of options on the wheel (recommended before using r mode)

  - **r**= full random spinning (includes also the options not selected by the wheel creator)

   Note: modes a and r disable the roleplay option

* **/weaken** to weaken all your skills during one hour

  The effect is similar to a specific maid quarters item and can be checked in your profile.

You can also use
- the several options of the /outfit command, which always include the restraints - see [BC clothing commands](https://github.com/tetris245/ULTRAbc/wiki/BC-clothing-commands)
- the extra buttons in wardrobe and the /lock command (see below)

## Extra buttons in wardrobe

4 extra buttons in the wardrobe give easy access to options previously available as commands

When used in the wardrobe of another player, the target must be an UBC user without the Uwall protection enabled or allowed to be bypassed, otherwise these buttons will not work.

  * Export button to get the code corresponding to an outfit, including the restraints (click on the button, then leave the wardrobe, you will find the code in the chat and you can copy it in a file and/or the clipboard.

     Notes:
      - The Export button can be used only when you come from a chat room
      - This code is compatible with the BCG tool, used by Chinese BC users.

  * 3 Import buttons to apply this code to yourself or another player (click on the button, then copy the code in the prompt, press 'Ok', then leave the wardrobe)

    - Import1 = only clothing + restraints

    - Import2 = clothing + restraints + cosplay items correponding to TailStraps, Wings and all HairAccessories slots

    - Import3 = full import including body changes (Eyes, Hair, Mouth, etc.)

    The import is not allowed to a locked slot (it implies you need first to remove the locks if you want a more complete import - see /unlock command in [BC escape commands](https://github.com/tetris245/ULTRAbc/wiki/BC-escape-commands))

    Worn collar, harness, chastity, toys are removed only if they are replaced by the import operation.
    
    The items with several options are always imported in their default state, you need to manually change the settings.

Notes:  

- The extra slots added by Echo's items/clothes mod are also supported
- If you don't have direct access to the wardrobe, use the /wrobe (target) command. See [BC clothing commands](https://github.com/tetris245/ULTRAbc/wiki/BC-clothing-commands)
- BCX and FBC options inside the wardrobe are without any effect on ULTRAbc export/import.
- ULTRAbc export/import does not handle the keys, you can use the /lock command (see below)
- If the outfit code begins with JTVC, it's only for ULTRAbc and BCG. When it begins with Nobw, it's only for BCX, LSCG, MBS and WCE.

_NEXT VERSION: ## Autoheart command_

_* **/autoheart** (vibe level) (orgasm mode) (lock time)_

_This command allows to puts heart locks on yourself and configure them._

_This lock requires the AFC mod - see https://github.com/awdrrawd/liko-Plugin-Repository and search for Abundantia Florum ─Chromatica - available in her PCM mod manager._

_The command must be followed by 3 numbers for vibe level, orgasm mode and lock time._
                 
_Available vibe levels: 0 = Off - 1 = Low - 2 = Medium - 3 = High_

_Available orgasm modes:0 = Normal - 1 = Edge - 2 = Deny_
      
_The time is expressed in hours. The minimum is 1 hour. Use 0 for unlimited time, ? if you want a time randomly choosen by the game (between 1 and 720 hours)._

## Hint command

* **/hint** (target) (hint)

This command allows to add or change a hint for all current standard locks with password on the specified target.

## Lock command

This command allows to add locks on all lockable items for yourself or another player. The lock type is specified by a number between 1 and 22. Specifying the target is mandatory.

It will not change the lock on already locked items. It will not work on another player for lover locks if you are not lover or owner of the specified player. It will not work on another player for owner locks if you are not owner of the specified player.

The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

The syntax is different according the used lock, as all concerned parameters (except the hint for locks with password) can be defined for most locks.

If you don't specify the lock type or enter a wrong value, the command will use the metal lock.

* **/lock** (target) (locktype) for these 13 locks:

  - 1 Metal - 2 Exclusive - 3 Intricate - 4 High Security - 5 Pandora - 6 Mistress - 7 Lover - 8 Owner
  - 17 Best Friend* - 19 Family - 20 Lewd Crest** - 21 Devious*** (when enabled) - _IN NEXT VERSION: 22 Heart*** (when enabled)_

  (*) This lock requires BCTweaks - see https://github.com/agicitag/BCTweaks

  (**) This lock requires Echo's items/clothes mod - see https://github.com/SugarChain-Studio/echo-clothing-ext

  (***) This lock requires the DOGS mod. Besides, both players (source and target) need to have enabled the Devious Padlock in the DOGS menu - see https://github.com/FurryZoi/Devious-Obligate-Great-Stuff

  _(****) This lock requires the AFC mod - see https://github.com/awdrrawd/liko-Plugin-Repository and search for Abundantia Florum ─Chromatica - available in her PCM mod manager._

* **/lock** (target) (locktype) (r) for this lock: 9 Five Minutes

  The **r** parameter can be used to allow automatic removal of the item when the lock timer runs out. 

* **/lock** (target) (locktype) (code) for this lock: 10 Combination

  The code must be between 0 and 9999.

* **/lock** (target) (locktype) (password) (r) for these locks: 11 Safeword - 12 Password

  The password must use only standard characters from the English alphabet. Its length is limited to 8 characters.

  The **r** parameter can be used to allow automatic removal of the item when the correct password is entered. 

* **/lock** (target) (locktype) (minutes) (h) (i) (r) for these locks:

  13 Mistress Timer - 14 Lover Timer - 15 Owner Timer - 18 Best Friend Timer (*)

  (*) This lock requires BCTweaks - see https://github.com/agicitag/BCTweaks

  The maximum time is 

  - 240 minutes (= 4 hours) for the Mistress Timer lock
  - 10080 minutes (= 7 days) for the Lover Timer, Owner Timer and Best Friend Timer locks

  The time can be randomly choosen by the game: for that, you need to use ? instead of specifying the number of minutes.

  The **h** parameter can be used to hide the time remaining or being added. 

  The **i** parameter can be used to enable random input of time from everyone else. 

  The **r** parameter can be used to allow automatic removal of the item when the lock timer runs out. 

* **/lock** (target) (locktype) (password) (minutes) (h) (i) (r) for this lock: 16 Timer Password

  The password must use only standard characters from the English alphabet. Its length is limited to 8 characters.

  The maximum time is 240 minutes (= 4 hours).

  The time can be randomly choosen by the game: for that, you need to use ? instead of specifying the number of minutes.

  The **h** parameter can be used to hide the time remaining or being added. 

  The **i** parameter can be used to enable random input of time from everyone else. 

  The **r** parameter can be used to allow automatic removal of the item when the correct password is entered or the lock timer runs out.
  
**Note for the lock types 13 to 16 + 18:**

It is very important to respect the order of the parameters as indicated above. If you need to 'skip' the optional 'h' and/or 'i' parameters, just use another character than 'h' or 'i'.

Example for the lock type 16 with parameter 'r', but without the parameters 'h' and 'i':

/lock Nemesea 16 test 120 b b r

**Note for the lock types 21 and 22:**

The /lock command does not allow to configure these locks. If you want to configure them on yourself, then you need to process like this:

- for the heart lock, use directly the /autoheart command

- for the devious lock, use first /lock, then the /setdevious command

_NEXT VERSION: ## Setdevious command_

_* **/setdevious** (vibe level) (lock time) (anticheat)_

_This command allows to configure all current devious locks on yourself._

_This lock requires the DOGS mod with the Devious Padlock enabled in the DOGS menu - see https://github.com/FurryZoi/Devious-Obligate-Great-Stuff_

_The command must be followed by two numbers for lock time and anticheat option._
      
_The time is expressed in hours. The minimum is 1 hour. Use 0 for unlimited time, ? if you want a time randomly choosen by the game (between 1 and 720 hours)._

_For the anticheat option, use 0 ( = disabled) or 1 ( = enabled)._
              
_Note: the settings will not automatically be reflected in the DOGS interface, you will see them only after a ful relog. It is recommended to make this full relog immediately after correct execution of this command to preserve the updated data._
