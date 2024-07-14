These commands relate to area management.

### /cm
**Usage:** `/cm [uid]`
<br> **Permissions:** `NONE`
<br> Promotes a client to CM status. If a user ID is provided, it promotes that client to CM.

### /uncm
**Usage:** `/uncm`
<br> **Permissions:** `CM`
<br> Removes CM status from the caller.

### /invite
**Usage:** `/invite <uid>`
<br> **Permissions:** `CM`
<br> Invites the target client to a locked area.

### /uninvite
**Usage:** `/uninvite <uid>`
<br> **Permissions:** `CM`
<br> Uninvites the target client to a locked area.

### /lock 
**Aliases:** `/area_lock`
<br> **Usage:** `/lock`
<br> **Permissions:** `CM`
<br> Locks the current area, preventing uninvited users from joining. Anyone currently in the area is considered invited.

### /spectatable 
**Aliases:** `/area_spectate`
<br> **Usage:** `/spectatable`
<br> **Permissions:** `CM`
<br> Sets the current area to spectatable, where anyone may join but only invited users may communicate in-character. Anyone currently in the area is considered invited.

### /unlock 
**Aliases:** `/area_unlock`
<br> **Usage:** `/unlock`
<br> **Permissions:** `CM`
<br> Unlocks the current area.

### /getareas
**Usage:** `/getareas`
<br> **Permissions:** `NONE`
<br> Lists all clients in all areas.

### /getarea
**Usage:** `/getarea`
<br> **Permissions:** `NONE`
<br> Lists all clients in the current area.

### /area
**Usage:** `/area <id>`
<br> **Permissions:** `NONE`
<br> Moves the caller to the area with the given ID.

### /areakick 
**Aliases:** `/area_kick`
<br> **Usage:** `/areakick <uid>`
<br> **Permissions:** `CM`
<br> Kicks the target client from the current area, moving them back to the default area.

### /background
**Aliases:** `/bg`
<br> **Usage:** `/background <bg>`
<br> **Permissions:** `NONE`
<br> Changes the background of the current area to the one specified.

### /side
<br> **Usage:** `/side <side>` or `/side`
<br> **Permissions:** `NONE`
<br> Locks the background's side of the current area to the one specified. If blank, unlocks the background's side.

### /bglock
**Usage:** `/bglock`
<br> **Permissions:** `BGLOCK`
<br> Locks the background of the current area, preventing it from being changed.

### /bgunlock
**Usage:** `/bgunlock`
<br> **Permissions:** `BGLOCK`
<br> Unlocks the background of the current area, allowing it to be changed.

### /ignorebglist
**Usage:** `/ignorebglist`
<br> **Permissions:** `IGNORE_BGLIST`
<br> Toggles whether the BG list is ignored in an area.

### /status
**Usage:** `/status {idle|rp|casing|looking-for-players OR lfp|recess|gaming}`
<br> **Permissions:** `NONE`
<br> Sets the status of the current area.

### /judgelog
**Usage:** `/judgelog`
<br> **Permissions:** `CM`
<br> Sends the last 10 judge actions in an area.

### /togglemessage
**Usage:** `/togglemessage`
<br> **Permissions:** `CM`
<br> Toggles whether the client shows the area message when joining the current area.

### /clearmessage
**Usage:** `/clearmessage`
<br> **Permissions:** `CM`
<br> Clears the areas message and disables automatic sending.

### /areamessage
**Usage:** `/areamessage [Message]`
<br> **Permissions:** `CM`
<br> Returns the area message in OOC. Doubles to set the current area message.