These commands are related to server authentication and setting up multiple moderators.

### /login
**Usage:** `/login <password> OR /login <username> <password>`
<br> **Permissions:** `NONE`
<br> Logs a user in as a moderator. If the server is in simple authentication mode, then the modpass set in config.ini must be given. If the server is in advanced authentication mode, then the username and password of a moderator user must be given.

### /changeauth
**Usage:** `/changeauth`
<br> **Permissions:** `SUPER`
<br> Starts the process to change authentication from simple to advanced.

### /rootpass
**Usage:** `/rootpass <password>`
<br> **Permissions:** `SUPER`
<br> Sets the root user's password and sets the server to advanced authentication. This can only be run while the server is in the process of changing authentication.

### /adduser
**Usage:** `/adduser <username> <password>`
<br> **Permissions:** `MODIFY_USERS`
<br> Adds a new user to the server with the specified username and password.

### /removeuser
**Usage:** `/removeuser <username>`
<br> **Permissions:** `MODIFY_USERS`
<br> Removes a user from the server.

### /listusers
**Usage:** `/listusers`
<br> **Permissions:** `MODIFY_USERS`
<br> Lists all users in the server's database.

### /addperm
**Usage:** `/addperm <username> <permission>`
<br> **Permissions:** `MODIFY_USERS`
<br> Adds a permission to a given user.

### /listperms
**Usage:** `/listperms [<username>]`
<br> **Permissions:** `NONE`
<br> Lists all permissions of a given user. If a username is not provided, it lists the permissions of the caller.

### /logout
**Usage:** `/logout`
<br> **Permissions:** `NONE`
<br> Logs a user out as a moderator.