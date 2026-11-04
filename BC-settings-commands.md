Several commands allow to customize your using of ULTRAbc features. 

Your choice is automatically saved locally. If you need to go back to default settings, use the **/killpar** command.

Since version 4.0, most settings are available in the GUI and the old commands have been removed. Only a few settings are not in the GUI, they are explained below.

## Background commands
Note: there are also background commands that can only be used if you are administrator of a chat room - see [BC admin commands](https://github.com/tetris245/ULTRAbc/wiki/BC-admin-commands), especially the **/bg1** command

* **/bglist** to display the list of all available standard backgrounds
  
* **/bgshow1** (bgnumber) to display locally clickable link to a specific standard background and embedded picture

  The bgnumber is between 0 and a maximum that can vary - use /bglist to know which numbers are available

* **/bgshow2** (bgnumber) to send in chat link to a specific standard background (when used with WCE feature, the link is clickable and the picture can be embedded in the chat)

   The bgnumber is between 0 and a maximum that can vary - use /bglist to know which numbers are available

## Killpar command

* **/killpar** to kill all UBC/Moaner parameters saved locally. Use it only when some parameters don't seem to work.

  A warning is included, you need to confirm with /killpar yes. After execution, make a full logout/login, then use the appropriate commands to set the parameters you like.

## Message command

* **/message** (option) (message) to create a custom message or select silent mode for a specific command 

  The custom message will replace the default message.

  Available options for commands used

  - on yourself: allcolor, clothes, invisible, lock, naked, pet, randomize, restrain, solidity, totalrelease, underwear, unlock, untie, visible

  - on other players: tallcolor, tinvisible, tlock, tnaked, tpet, trandomize, trestrain, tsolidity, ttotalrelease, tunderwear, tunlock, tuntie, tvisible

  When writing your message, don't forget that your name or nickname will be added before the message.

  If it is a message corresponding to an action on other players, the target name or nickname will be added after the message.

  Note: Your custom message for the totalrelease command on yourself will also be used when you click on the FREE button in a chat room.

  Special using:

  - Use ? as message to go back to default message

  - Use ! as message to select silent mode (no message) 

## Ulang command

   When you are in a chat room, the **/ulang** command allows to change the language used by UBC and save your choice to your BC account.

   <b>If you prefer to choose language before login, never use this command, as the data saved to your account will override your choices in the language screen.</b>

   Used without any option, it will only provide info about the command and the current UBC language.

   Available options are:

   * auto to follow the BC language (English is the BC language is not supported by UBC)
   * en for English
   * cn for Chinese
   * es for Spanish

## Wtoggle command

   When you are in a chat room, the **/wtoggle** command allows to toggle between the UBC Alternative Wardrobe and the BC/BCX Wardrobe.

## Tips to remove specific beep toasts

   To remove only specific beep toasts, you need to enter modified functions in the console.
 
   **Example** - to remove beep toasts if you are not in a chat room or if a mini-game is active in the room where you are, enter this modified function in console:

```javascript
function ServerShowBeep(message, duration, options, title) {
    if (!options?.silent) {
        NotificationRaise(NotificationEventType.BEEP, {
	        memberNumber: options?.memberNumber,
	        characterName: options?.memberName,
	        chatRoomName: options?.chatRoomName,
	        body: title ? `${title}\n${message}` : message,
	        alarmWhenFocused: true,
	    });
    }
    if ((CurrentScreen == "ChatRoom") && (ChatRoomData.Game == ""))
        ToastManager.info(message, { duration: duration, onClick: options?.onClick, icon: '', title: title });
    TimerCreate(() => {
        NotificationReset(NotificationEventType.BEEP);
    }, 0, false, 'foreground');
}
```