These are commands users with the CM permission or clients promoted to CM can use.

### /cm
**Usage:** `/cm [uid]`
<br>Promotes a target client to CM. If no user ID is given, it promotes the caller.

### /uncm
**Usage:** `/uncm`
<br>Removes the CM status from the caller.

### /invite
**Usage:** `/invite <uid>`
<br>Invites the target client to a locked area.

### /uninvite
**Usage:** `/uninvite <uid>`
<br>Uninvites the target client to a locked area.

### /lock 
**Aliases:** `/area_lock`
<br>**Usage:** `/lock`
<br>Locks the current area, preventing uninvited users from joining. Anyone currently in the area is considered invited.

### /spectatable 
**Aliases:** `/area_spectate`
<br>**Usage:** `/spectatable`
<br>Sets the current area to spectatable, where anyone may join but only invited users may communicate in-character. Anyone currently in the area is considered invited.

### /unlock 
**Aliases:** `/area_unlock`
<br>**Usage:** `/unlock`
<br>Unlocks the current area.

### /timer
**Usage:** `/timer [<timer>] [<hh>:<mm>:<ss>|start|pause|stop|hide|unset]`
<br>Gets or sets a given timer. The first argument is the timer [0-4, where '0' is the global timer and '1-3' are the area-specific timers]. The second argument either sets the timer with the given time in hh:mm:ss format, starts the timer, pauses/stops the timer, or stops and hides/unsets the timer. Pause/stop and hide/unset are aliases.

If called without an argument, it returns the statuses of all timers. If it is called with only the first argument, it returns the status about that timer. If it is called with both arguments, then it sets/starts/pauses/or hides that timer.

### /play
**Usage:** `/play <filename|URL>`
<br>Plays an audio file. If the file is a local file, then the filename (and the path, if it is outside of base/sounds/music/) must be provided. If it is a remote file to be streamed, then a URL to the file must be provided.

### /areakick 
**Aliases:** `/area_kick`
<br>**Usage:** `/areakick <uid>`
<br>Kicks the target client from the current area, moving them back to the default area.

### /forcepos
**Usage:** `/forcepos <uid> <position>`
<br>Forces a target client into a specific position. \* may be used instead of an ID to force all clients in an area into a position.

### /subtheme
**Usage:** `/subtheme <name>`
<br>Changes the subtheme of all clients in the current area.

### /evidence_swap
**Usage:** `/evidence_swap <evidence1> <evidence2>`
<br>Swaps the position of two pieces of evidence in the current area.

### /notecardreveal 
**Aliases:** `/notecard_reveal`
<br>**Usage:** `/notecardreveal`
<br> Reveals all note cards in the current area.
