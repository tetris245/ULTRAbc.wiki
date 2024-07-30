### RGL button and talk -2 command

   **RGL** means Real Garbling Level. You can enable/disable the RGL button with the toggle command **/uset rglbuttons**.

   This button and the equivalent command **/talk -2** allows to get info about your current garbling level at any moment. This garbling level is based on the currently worn gags and other items restraining talking (including LSCG collar and spells).

  This info is automatically given when using the emergency buttons, hotkeys or commands to release yourself.

  You can also use this button as emergency button if you can't talk while not being gagged, in some cases.

## Talking modes

### Doll talk (and whisper) mode

   Use the **/uset dolltalk** command to enable/disable this mode.

   When enabled, maximum 5 words by message or whisper, and you can't use words with more than 6 characters.

   The respect of these rules is checked in the original version of your message or whisper, before its altering by stuttering, the Moaner, babytalk, gagtalk.
 
### No-whisper mode

   Use the toggle command **/uset nowhisper** to enable/disable this mode that will prevent you to whisper.

## Commands
Several commands are related to talking or whispering.

Note that the different garbling commands have as effect that your messages and whispers are garbled before being sent to the server, they can't therefore be ungarbled by a cheat command or tool. However, you can use the double talk (and whisper) mode.

### Permanent commands

* **/hear** (hearmode) to force a specified hearing mode, no matter you have items that make you deaf or not.

  Hearmode is a number between 0 and 4:

  - 0 normal hearing - 1 light deafness - 2 normal deafness - 3 heavy deafness - 4 total deafness

  Notes:

  - a full relog is requested to leave this forced hearing mode

  - this command can trigger a BCX warning. Just ignore it (close the breaking message)!

* **/moaner** to apply specific moans when you're horny and stimulated. More info in [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands).

_IN NEXT VERSION: **/ptalk** (animal) to force a specific animal talk (or whisper) mode_

_Available animals:_

_1 bunny - 2 cow - 3 fox - 4 kitty - 5 mouse - 6 pig - 7 pony - 8 puppy_

_Use 0 to go back to human talk mode_

_Remark about whispers: use the click on the other character, or select it by /whisper without message, or use the FBC/WCE /w command to stay in the animal whisper mode_ 

* **/stutter** (stuttermode) to force a specified stuttering mode to talk or whisper, no matter you are vibed or not.
 
  Stuttermode is a number between 0 and 4:

  - 0 no stuttering - 1 light stuttering - 2 normal stuttering - 3 heavy stuttering - 4 total stuttering

* **/talk** (talkmode) to enable a specific talk or whisper mode, no matter you are gagged or not. 

   If you are gagged, only higher garbling levels to the level produced by the gag can become effective this way. The garbling level will be applied in all cases, even if you are in rp difficulty and have checked the case to ignore garbling.

  Talkmode is a number between -2 and 9:

  - -2 real gag talk with garbling level based on the currently worn gags and other items restraining talking (including LSCG collar and spells)
  - -1 baby talk
  - 0 normal talk
  - 1 almost no gag talk - 2 very light gag talk - 3 light gag talk - 4 easy gag talk
  - 5 normal gag talk - 6 medium gag talk - 7 heavy gag talk - 8 very heavy gag talk - 9 total gag talk
   
### Temporary commands

_IN NEXT VERSION: **/atalk** (animal) (stuffhere) to speak once as a specified animal_ 

_Available animals:_

_1 bunny - 2 cow - 3 fox - 4 kitty - 5 mouse - 6 pig - 7 pony - 8 puppy_

_This command does not override the 'permanent' animal talk mode, forced witb the /ptalk command. That's why it is recommended to use /atalk only when you are in human talk mode._

* **/btalk** (stuffhere) to speak once as a baby 

* **/gtalk** (talkmode) (stuffhere) to speak once in gag talk. 

   If you are gagged, only higher garbling levels to the level produced by the gag can become effective this way. The garbling level will be applied in all cases, even if you are in rp difficulty and have checked the case to ignore garbling.

   Talkmode is a number between 0 and 9:

   - 0 real gag talk with garbling level based on the currently worn gags and other items restraining talking (including LSCG collar and spells)
   - 1 almost no gag talk
   - 2 very light gag talk - 3 light gag talk - 4 easy gag talk - 5 normal gag talk 
   - 6 medium gag talk - 7 heavy gag talk - 8 very heavy gag talk - 9 total gag talk
   
* **/s1** (stuffhere) to speak once in light stuttering mode

* **/s2** (stuffhere) to speak once in normal stuttering mode

* **/s3** (stuffhere) to speak once in heavy stuttering mode

* **/s4** (stuffhere) to speak once in total stuttering mode

_IN NEXT VERSION: the /s1, /s2, /s3 and /s4 commands will be replaced by a command that mderges them:_

_**/stalk** (stuttermode) (words) to speak once in a specified stuttering mode_

_Stuttermode is a number between 0 and 4_

_0 no stuttering - 1 light stuttering - 2 normal stuttering - 3 heavy stuttering - 4 total stuttering_

_This command can only be used when you are not in a 'permanent' stuttering mode, forced by the /stutter command_
