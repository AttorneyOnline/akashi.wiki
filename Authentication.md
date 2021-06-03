These commands are related to server authentication and setting up multiple moderators.

### /login
**Usage:** `/login`
<br> **Permissions:** `NONE`
<br> Enters the login prompt to login as a moderator. The next OOC message the caller sends will be interpreted as the login attempt. In simple auth, the modpass must be sent. In advanced auth, the username and password must be sent. After any login attempt, successful or failed, the caller will exit the login prompt, and will send messages as normal.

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

### /changepass
**Usage:** `/changepass [username] <password>`
<br> **Permissions:** `NONE`
<br> Changes the caller's password, if logged in as a moderator. If the caller has SUPER permissions, the username of the password to change can be specified.