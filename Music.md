These commands are related to music.

### /play
**Usage:** `/play <filename|URL>`
<br> **Permissions:** `CM`
<br> Plays an audio file. If the file is a local file, then the filename (and the path, if it is outside of base/sounds/music/) must be provided. If it is a remote file to be streamed, then a URL to the file must be provided.

### /play_ambience
**Aliases:** `/playambience`, `/playa`
<br>**Usage:** `/play_ambience <filename|URL>`
<br> **Permissions:** `CM`
<br> Plays an audio file in the second "ambience" channel. If the file is a local file, then the filename (and the path, if it is outside of base/sounds/music/) must be provided. If it is a remote file to be streamed, then a URL to the file must be provided.

### /blockdj
**Aliases:** `/block_dj`
<br> **Usage:** `/blockdj <uid>`
<br> **Permissions:** `MUTE`
<br> Restricts a target client from changing music.

### /unblockdj
**Aliases:** `/unblock_dj`
<br> **Usage:** `/unblockdj <uid>`
<br> **Permissions:** `MUTE`
<br> Restores a client's DJ controls.

### /currentmusic
**Usage:** `/currentmusic`
<br> **Permissions:** `NONE`
<br> Returns the currently playing music in the area, and who played it.

### /togglemusic
**Usage:** `/togglemusic`
<br> **Permissions:** `CM`
<br> Toggles whether music is allowed to be played in the area. CM users can still play music normally.