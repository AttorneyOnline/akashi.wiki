These commands are related to various kinds of roleplay actions.

### /coinflip
**Usage:** `/coinflip`
<br> **Permissions:** `NONE`
<br> Flips a coin, returning heads or tails.

### /roll
**Usage:** `/roll [faces] [dice]`
<br> **Permissions:** `NONE`
<br> Rolls a dice, sending the results.

### /rollp
**Usage:** `/rollp [faces] [dice]`
<br> **Permissions:** `NONE`
<br> Rolls a dice, sending the results. The results are private to the roller.

### /timer
**Usage:** `/timer [<timer>] [<hh>:<mm>:<ss>|start|pause OR stop|hide OR unset]`
<br> **Permissions:** `CM`
<br> Gets or sets a given timer. The first argument is the timer [0-4, where '0' is the global timer and '1-3' are the area-specific timers]. The second argument either sets the timer with the given time in hh:mm:ss format, starts the timer, pauses/stops the timer, or stops and hides/unsets the timer.

### /subtheme
**Usage:** `/subtheme <name>`
<br> **Permissions:** `CM`
<br> Changes the subtheme of all clients in the current area.

### /notecard
**Usage:** `/notecard <message>`
<br> **Permissions:** `NONE`
<br> Writes a note card in the current area. The note card is not readable until all note cards in the area are revealed by a CM.
A message will appear to all clients in the area indicating that a note card has been written.

### /notecardreveal 
**Aliases:** `/notecard_reveal`
<br> **Usage:** `/notecardreveal`
<br> **Permissions:** `CM`
<br> Reveals all note cards in the current area.

### /notecardclear
**Aliases:** `/notecard_clear`
<br> **Usage:** `/notecardclear`
<br> **Permissions:** `NONE`
<br> Clears a client's note card. A message will appear to all clients in the area indicating that a note card has been cleared.

### /8ball
**Usage:** `/8ball <question>`
<br> **Permissions:** `NONE`
<br> Asks a question to the magic 8ball, returning a randomly selected answer from 8ball.txt.