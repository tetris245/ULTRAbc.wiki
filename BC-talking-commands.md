Several commands are related to talking or whispering.

Note that the different garbling commands have as effect that your messages and whispers are garbled before being sent to the server, they can't therefore be ungarbled by a cheat command or tool. However, you can use the double talk (and whisper) mode.

_IN NEXT VERSION: ## Doll talk (and whisper) mode_

   _Use the **/uset dolltalk** command to enable/disable this mode._

   _When enabled, maximum 5 words by message or whisper, and you can't use words with more than 6 characters._

   _The respect of these rules is checked in the original version of your message or whisper, before its altering by stuttering, the Moaner, babytalk, gagtalk or double talk mode._
 
## Double talk (and whisper) mode

   To switch betwen normal and double modes, use the command **/uset doubletalk**. When the double mode is enabled, babytalk or gagtalk is displayed as an action with both versions of message or whisper.

   The 'permanent' garbling level needs to be set with the **/talk** command (see below).  This garbling level will be applied in all cases, even if you are in rp difficulty and have checked the case to ignore garbling.

   It is recommended to base the garbling level on your current situation, use therefore the **/talk -2** command or the **RGL (Real Garbling Level) button** after each change with items or spells that restrain or prevent talking.

   The 'double talk' mode is not supported by the standard /whisper and FBC /w commands. Use the click under the character or the UBC **/murmur** command (see below).

   If you like moans, it is recommended to use the Moaner, included in UBC. There are other mods to produce moans, but **only the Moaner works correctly in UBC double talk mode** - all info in [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands) 

   Note: There is also a toggle command for the RGL button: **/uset rglbuttons**

## Temporary commands

* **/btalk** (stuffhere) to speak once as a baby 

* **/gtalk** (talkmode) (stuffhere) to speak once in gag talk. 

   If you are gagged, only higher garbling levels to the level produced by the gag can become effective this way. The garbling level will be applied in all cases, even if you are in rp difficulty and have checked the case to ignore garbling.

   Talkmode is a number between 0 and 9:

   - 0 real gag talk with garbling level based on the currently worn gags and other items restraining talking (including LSCG collar and spells)
   - 1 almost no gag talk
   - 2 very light gag talk - 3 light gag talk - 4 easy gag talk - 5 normal gag talk 
   - 6 medium gag talk - 7 heavy gag talk - 8 very heavy gag talk - 9 total gag talk
   
    (In R102 - 1 to 8 corresponds to what be 2 to 9 in R103)
   

* **/murmur** (target) (message) to sends whisper to specified target. If you don't add a message, it will only set whisper target. 

  Contrary to the standard /whisper and FBC /w commands, the /murmur command supports the  'double talk' mode.  When the no-whisper mode is enabled, the /murmur command is not executed. For more info, see /uset doubletalk and /uset nowhisper commands in [BC settings commands](https://github.com/tetris245/ULTRAbc/wiki/BC-settings-commands).

* **/s1** (stuffhere) to speak once in light stuttering mode

* **/s2** (stuffhere) to speak once in normal stuttering mode

* **/s3** (stuffhere) to speak once in heavy stuttering mode

* **/s4** (stuffhere) to speak once in total stuttering mode

## Permanent commands

* **/hear** (hearmode) to force a specified hearing mode, no matter you have items that make you deaf or not.

  Hearmode is a number between 0 and 4:

  - 0 normal hearing - 1 light deafness - 2 normal deafness - 3 heavy deafness - 4 total deafness

  Notes:

  - a full relog is requested to leave this forced hearing mode

  - this command can trigger a BCX warning. Just ignore it (close the breaking message)!

* **/moaner** to apply specific moans when you're horny and stimulated. More info in [BC fun commands](https://github.com/tetris245/ULTRAbc/wiki/BC-fun-commands).

   Note: If you like moans, it is recommended to use the Moaner, included in UBC. There are other mods to produce moans, but **only the Moaner works correctly in UBC double talk mode**.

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
   
   (In R102 - 1 to 8 corresponds to what be 2 to 9 in R103) 

  ** Notes about the /talk -2 command and the RGL button**

  - In normal talk mode, its using is only required to garble the whispers

  - In double talk mode, its using is mandatory to garble messages and whispers

  - It needs to be used again when gagging items or spells have been added or removed

  - Special case: if you use the alternative MBS garbling and are in normal mode, you need also to use it when you switch to whispers or go back to public messages

  - For your comfort, using the RGL button in chat rooms is recommended to update in real time your garbling level

  - The effect will be doubled in real baby talk (but not in real baby whispers) when using this command.
