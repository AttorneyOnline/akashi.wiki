These commands are related to the moderation and administration of the server.

### /help
**Usage:** `/help`
<br> **Permissions:** `NONE`
<br> Prints all commands the caller has permission to use.

### /motd
**Usage:** `/motd [message]`
<br> **Permissions:** `NONE`
<br> Sends the server's message of the day. If the client has `MOTD` permissions, they can supply a message to change the MOTD to.

### /about
**Usage:** `/about`
<br> **Permissions:** `NONE`
<br> Gives a brief description of Akashi.

### /mods
**Usage:** `/mods`
<br> **Permissions:** `NONE`
<br> Lists the currently logged in moderators on the server.

### /ban
**Usage:** `/ban <ipid> <duration> <reason>`
<br> **Permissions:** `BAN`
<br> Bans a client from the server, severing their connection and preventing them from returning. Both the reason and duration must be given in quotes. The duration can either be `perma` for a permanent ban, or given in the format `YYyWWwDDdHHhMMmSSs` to mean a YY years, WW weeks, DD days, HH hours, MM minutes and SS seconds long ban. Any of these may be left out, for example, `1h30m` for a 1.5 hour long ban.

### /unban
**Usage:** `/unban <id>`
<br> **Permissions:** `BAN`
<br> Removes a ban from the server database.

### /kick
**Usage:** `/kick <ipid> <"reason">`
<br> **Permissions:** `KICK`
<br> Kicks all clients with the given IPID from the server, severing their connection.

### /mute
**Usage:** `/mute <uid>`
<br> **Permissions:** `MUTE`
<br> Mutes a client, preventing them from speaking IC.

### /unmute
**Usage:** `/unmute <uid>`
<br> **Permissions:** `MUTE`
<br> Unmutes a client, allowing them to speak IC.

### /oocmute
**Aliases:** `/ooc_mute`
<br> **Usage:** `/oocmute <uid>`
<br> **Permissions:** `MUTE`
<br> Mutes a client, preventing them from speaking OOC.

### /oocunmute
**Aliases:** `/ooc_unmute`
<br> **Usage:** `/oocunmute <uid>`
<br> **Permissions:** `MUTE`
<br> Unmutes a client, allowing them to speak OOC.

### /blockwtce
**Aliases:** `/block_wtce`
<br> **Usage:** `/blockwtce <uid>`
<br> **Permissions:** `MUTE`
<br> Revokes judge controls from a client, preventing them from using WT/CE buttons or updating penalties.

### /unblockwtce
**Aliases:** `/unblock_wtce`
<br> **Usage:** `/unblockwtce <uid>`
<br> **Permissions:** `MUTE`
<br> Grants judge controls back to a client.

### /bans
**Usage:** `/bans`
<br> **Permissions:** `BAN`
<br> Lists the last 5 bans made on the server.

### /allowblankposting
**Aliases:** `/allow_blankposting`
<br> **Usage:** `/allowblankposting`
<br> **Permissions:** `MODCHAT`
<br> Toggles whether sending IC messages purely of blank spaces is allowed.

### /getbaninfo
**Usage:** `/getbaninfo <banid> OR {banid|ipid|hdid} {"banid"|"ipid"|"hdid"}`
<br> **Permissions:** `BAN`
<br> Looks up info on a given ban, returning all results matching a given banid, ipid, or hdid. This can either be done by supplying a banid, or supplying an ID and then specifying the type.

### /reload
**Usage:** `/reload`
<br> **Permissions:** `SUPER`
<br> Reloads all server configuration files.

### /forceimmediate
**Aliases:** `/force_noint_pres`
<br> **Usage:** `/forceimmediate`
<br> **Permissions:** `CM`
<br> Toggles immediate text processing in the current area.

### /allowiniswap
**Aliases:** `/allow_iniswap`
<br> **Usage:** `/allowiniswap`
<br> **Permissions:** `CM`
<br> Toggles whether iniswaps are allowed in the current area.

### /kickuid
**Aliases:** `/kick_uid`
<br> **Usage:** `/kickuid <uid> <reason>`
<br> **Permissions:** `KICK`
<br> Kicks a specific client from the server with the specified reason. This command only kicks the client with the corresponding UID, and will not kick multiclients.

### /updateban
**Usage:** `/updateban <ban id> <field> <updated info>`
<br> **Permissions:** `BAN`
<br> Updates the ban with the specified ban ID. <field> is either `duration` or `reason` and <updated info> is the info to change the field to.

### /clearcm
**Usage:** `/clearcm`
<br> **Permissions:** `KICK`
<br> Removes all CMs from the current area.