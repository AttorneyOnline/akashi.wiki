These commands relate to casing.

### /doc
**Usage:** `/doc <text>`
<br> **Permissions:** `NONE`
<br> Sets the area's document. This can be any text or URL.

### /cleardoc
**Usage:** `/cleardoc`
<br> **Permissions:** `NONE`
<br> Clears the area's document.

### /evidence_mod
**Usage:** `/evidence_mod <mod>`
<br> **Permissions:** `EVI_MOD`
<br> Changes the evidence mod in an area.

### /evidence_swap
**Usage:** `/evidence_swap <evidence1> <evidence2>`
<br> **Permissions:** `CM`
<br> Swaps the position of two pieces of evidence in the current area.

### /testify
**Usage:** `/testify`
<br> **Permissions:** `CM`
<br> Starts the area's testimony recorder. Any IC message sent from witness pos will be recorded by the testimony recorder.

### /examine
**Usage:** `/examine`
<br> **Permissions:** `CM`
<br> Sets the testimony recorder to playback mode. The playback can be navigated with `>` `<` and `>[number]` IC messages.

### /update
**Usage:** `/update`
<br> **Permissions:** `CM`
<br> Updates the currently displayed statement from the testimony recorder. The next IC message will replace that statement.

### /delete
**Usage:** `/delete`
<br> **Permissions:** `CM`
<br> Deletes the currently displayed statement from the testimony recorder.

### /add
**Usage:** `/add`
<br> **Permissions:** `CM`
<br> Adds a statement to the testimony recorder. The next IC message will be inserted.

### /pause
**Usage:** `/pause`
<br> **Permissions:** `CM`
<br> Pauses the testimony playback.