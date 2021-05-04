These commands are related to messages or the client's self-management.

### /pos 
**Usage:** `/pos <position>`
<br> **Permissions:** `NONE`
<br> Moves a client to the target position.

### /forcepos 
**Usage:** `/forcepos <position> <id>`
<br> **Permissions:** `CM`
<br> Forces a client, or all clients in an area, to a specific position. This command can reach across areas. To target all clients in the current area, use `\*` in place of an id.

### /switch
**Usage:** `/switch <charid>`
<br> **Permissions:** `NONE`
<br> Switches to a different character based on character ID.

### /randomchar
**Usage:** `/randomchar`
<br> **Permissions:** `NONE`
<br> Switches to a new, random character. This command may fail if it selects a character that has already been picked.

### /g
**Usage:** `/g`
<br> **Permissions:** `NONE`
<br> Sends a global message to all clients on the server.

### /toggleglobal
**Usage:** `/toggleglobal`
<br> **Permissions:** `NONE`
<br> Toggles whether the client will receive global messages or not.

### /pm
**Usage:** `/pm <uid> <message>`
<br> **Permissions:** `NONE`
<br> Privately messages another client.

### /need
**Usage:** `/need <message>`
<br> **Permissions:** `NONE`
<br> Sends a global message expressing that the area needs something, such as players for something.

### /announce
**Usage:** `/announce <message>`
<br> **Permissions:** `ANNOUNCE`
<br> Sends an announcement to all clients on the server.

### /m
**Usage:** `/m <message>`
<br> **Permissions:** `MODCHAT`
<br> Sends a message to the server-wide, moderator-only chat.

### /gm
**Usage:** `/gm <message>`
<br> **Permissions:** `MODCHAT`
<br> Sends a global message, speaking officially as a moderator.

### /lm
**Usage:** `/lm <message>`
<br> **Permissions:** `MODCHAT`
<br> Sends an OOC message, speaking officially as a moderator.

### /gimp
**Usage:** `/gimp <uid>`
<br> **Permissions:** `MUTE`
<br> Replaces a target client's IC messages with strings randomly selected from gimp.txt.

### /ungimp
**Usage:** `/ungimp <uid>`
<br> **Permissions:** `MUTE`
<br> Ungimps a client.

### /disemvowel
**Usage:** `/disemvowel <uid>`
<br> **Permissions:** `MUTE`
<br> Removes all vowels from a target client's IC messages.

### /undisemvowel
**Usage:** `/undisemvowel <uid>`
<br> **Permissions:** `MUTE`
<br> Undisemvowels a client.

### /shake
**Usage:** `/shake <uid>`
<br> **Permissions:** `MUTE`
<br> Shuffles the order of words in a target client's IC messages.

### /unshake
**Usage:** `/unshake <uid>`
<br> **Permissions:** `MUTE`
<br> Unshakes a client.

### /afk
**Usage:** `/afk`
<br> **Permissions:** `NONE`
<br> Sets the caller to AFK.

### /charselect
**Usage:** `/charselect [uid]`
<br> **Permissions:** `NONE`
<br> Sends the caller to the char select screen. If a uid is given, and the caller has `FORCE_CHARSELECT` permissions, then the target will be forced to the char select screen.

### /mutepm
**Usage:** `/mutepm`
<br> **Permissions:** `NONE`
<br> Toggles whether the caller will ignore PMs.

### /toggleadverts
**Usage:** `/toggleadverts`
<br> **Permissions:** `NONE`
<br> Toggles whether the caller will receive `/need` advertisements.

### /charcurse
**Usage:** `/charcurse <uid> [character1,character2,...]`
<br> **Permissions:** `MUTE`
<br> Restricts a target client into only being able to switch between a set of characters. If no characters are given, the client is locked to only their current character. Characters must be given in a comma-separated list.

### /uncharcurse
**Usage:** `/uncharcurse <uid>`
<br> **Permissions:** `MUTE`
<br> Uncharcurses a target client, allowing them to switch normally again.

### /a
**Usage:** `/a <area> <message>`
<br> **Permissions:** `NONE`
<br> Sends a message to an area the caller is a CM in.

### /s
**Usage:** `/s <message>`
<br> **Permissions:** `NONE`
<br> Sends a message to all areas the caller is a CM in.

### /firstperson
**Usage:** `/firstperson`
<br> **Permissions:** `NONE`
<br> Toggles whether the caller's messages will be sent in first person mode.