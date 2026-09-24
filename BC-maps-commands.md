Besides the commands mentioned here, you will find many options related to the map rooms in the GUI.

## Map commands

  Note: See also the options in the GUI

* **/mapfog** to enable/disable fog in current map room

  Note: No visible effect if you have enabled full vision and hearing in mapped rooms

* **/mapforce** to force map access in current normal room (only for yourself)

* **/mapkeys** (keynumber) (action) to find or lose all keys or a specific key in current map room

  keynumber is 1 = Bronze key - 2 = Silver key - 3 = Gold key - 4 = All keys

  action is 1 = Find - 2 = Lose

* **/maproom** to give infos about location of players in current mapped chat room 

   It also determines if the UBC users are active in the map when a room is hybrid

   In all cases, it also gives info about UBC using (including the no-escape mode if this mode is enabled) and Uwall status

   It also adds info about the keys found in the map, but only for the player using the command

* **/mapx** (y-position) to change your X coordinate in the map

  The x-position is a number between 0 and 39, but avoid a number corresponding to a place where you can't move (black tile for example)

* **/mapy** (y-position) to change your Y coordinate in the map

   The y-position is a number between 0 and 39, but avoid a number corresponding to a place  where you can't move (black tile for example)

* **/mapz** (target) to give coordinates in the map for specified target (yourself when not specified)

  It also adds info about the keys found in the map, but only if it concerns the user of the command

* **/mapzoom** (value) to change zoom level in map rooms. Value must be between 7 and 50.

**Note about /maproom and /mapz commands:**

In some map rooms, the administrators block the Location Sharing. In this case:

* The commands won't give the coordinates of other players if the current map room has blocked Location Sharing, except if the new setting in GUI - Maps has been selected (or if you are administrator)

* They can be also be used by the administrators of the map room; if you have enabled the special UBC setting, they will inform them that you use the UBC cheat, so it means that using this cheat in such rooms can have bad consequences.

## Tplist commands 

* **/tplistadd** (membernumber) to add a player to the list allowing to teleport you

* **/tplistremove** (membernumber) to remove a player from the list allowing to teleport you

* **/tplistshow** to display the list of players allowed to teleport you

These commands are complementary to a setting in GUI - Maps, that prevents that BC commands teleport you in map rooms, except if at least one admin of the chat room is on your Tplist.


 