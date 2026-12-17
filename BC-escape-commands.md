Several commands give a limited or extended help when you are helpless in the Bondage Club. Some of these commands can be used on any player.

## Limited help 

* **/boost** to boost all your skills during one hour

  The effect is similar to some maid quarters items and can be checked in your profile.

  The current existing state before using it is taken in account.

  The command can be used several times to boost (+5) all skills, but there will be no any UBC message when the limit (+10) is already reached for all skills.

  This command can't be used when you are in no-escape mode.

* **/quit** (action) to leave a chat room, even if the room is locked or your bondage prevents this action. Action is optional, you can add text corresponding to personal action(s).

  This command can't be used when you are in no-escape mode.

* **/removecollar** to temporarily remove the slave/owner collar

  The item will reappear if you leave the current chat room and enter another room, or when relogging.

* **/resetdifficulty** to quit a difficulty mode other than the regular mode. A warning is included, you need to confirm with /resetdifficulty yes

  You can then select a new mode in your profile, but it can happen you need to repeat the procedure during 7 days after relogging.

* **/safeworditem** to remove a specific item on any player. 

  You will have 5 seconds to click on target and select area. If you are successful, the item will be removed, otherwise you need to retry. 

  This command can't remove items protected by lover or owner locks, except if you use it on yourself or are the lover/owner.

  It can't be used when you are in no-escape mode.

## Extended help

* **/infolock** to give info (code, password, time left) for lock used on worn item in slot selected by clicking on yourself or another player.

   An option in the GUI gives access to this command.

   Note: The code or password used with a devious lock can't be revealed by this command, because they are encrypted under the form of a sha-256 value.

* **/solidity** (value) (target) to change the solidity of most current bindings on specified player.

  The value must be between 1 and 99. Use low values to make escape more easy, because high values will make it impossible!

  This command can't be used with a value lower than 20 when you are in no-escape mode.

  Special case: this command does not change the solidity of some modular items whose the difficulty is actually the sum of hardcoded values for each module.

  To bypass this limitation, use the value 1, it will make disappear some special restraints in which the prisoner is. Supported restraints:
  - armbinder suit
  - futuristic crate
  - wooden rack

  The default message when escaping these restraints or helping another player to escape them can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).


* **/totalrelease** (target) to remove all bindings, collar, harness, chastity, toys on a specified player.

  This command can't be used when you are in no-escape mode.

  It can't remove items protected by Lover or Owner locks, except if you use it on yourself or are the lover/owner.  Similar restrictions exist for the Best Friend and Family locks.

  Removing of items protected by Devious _or Heart_ locks with this command is possible only if the locked player uses a modified version of the DOGS _or AFC_ mod, as these locks are normally protected from cheats.

  It can't remove the slave collar.

  The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

* **/unlock** (target) (locktype) to remove all locks or only a specified type of lock on yourself or another player. 

  This command can't be used when you are in no-escape mode.

  The lock type is specified by a number between 1 and 20. Specifying the target is mandatory.

  If you enter a wrong value, the command will use the metal lock.

  The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

  Available lock types:
  - 1 Metal - 2 Exclusive - 3 Intricate - 4 High Security - 5 Pandora - 6 Mistress - 7 Lover - 8 Owner 
  - 9 Five Minutes - 10 Combination - 11 Safeword - 12 Password - 13 Mistress Timer - 14 Lover Timer 
  - 15 Owner Timer - 16 Timer Password - 17 Family
  - 18 Lewd Crest** - 19 Devious*** (when enabled) - 20 Heart**** (when enabled)
  - 21 Best Friend - 22 Best Friend Timer

  Note: Support for the Best Friend and Best Friend Timer locks, provided by BCTweaks, will be removed in next version. These locks are fully broken since BC R132. It's recommended to switch to the Heart Locks, provided by the AFC (Abundantia Florum ─Chromatica-) mod.

  (**) This lock requires Echo's items/clothes mod - see https://github.com/SugarChain-Studio/echo-clothing-ext

  (***) This lock requires that players uses a modified version of the alternative DOGS mod, as it is normally protected from cheats - see https://github.com/AdyaAagni/Devious-Obligate-Great-Stuff

  Besides, only fully registered devious locks can be removed this way.

  (****) This lock requires that the locked player uses a modified version of the AFC mod, as it is normally protected from cheats - see https://github.com/awdrrawd/liko-Plugin-Repository and search for Abundantia Florum ─Chromatica

  This command can't remove Lover or Owner locks, except if you use it on yourself or are the lover/owner. Similar restrictions exist for the Best Friend and Family locks.

* **/untie** (target) to remove all bindings on a specified player.

  This command can't be used when you are in no-escape mode.

  It can't remove items protected by Lover or Owner locks, except if you use it on yourself or are the lover/owner.  Similar restrictions exist for the Best Friend and Family locks.

  Removing of items protected by Devious or Heart locks with this command is possible only if players use a modified version of the DOGS or AFC mod, as these locks are normally protected from cheats.

  The default message can be replaced by a custom message - see the /message command in [BC misc](https://github.com/tetris245/ULTRAbc/wiki/BC-misc).

Note: The Unrestrict Total mode can also help you to escape - see [Automatic features and special modes](https://github.com/tetris245/ULTRAbc/wiki/Automatic-features-and-special-modes).
