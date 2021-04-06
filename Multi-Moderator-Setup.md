These commands are for setting up multiple moderators under the advanced authentication mode.

### /changeauth
**Usage:** `/changeauth `
<br>Starts the process to change authentication from simple to advanced.

### /rootpass
**Usage:** `/rootpass <password>`
<br>Sets the root user's password and sets the server to advanced authentication. This can only be run while the server is in the process of changing authentication.

### /adduser
**Usage:** `/adduser <username> <password>`
<br>Adds a new user to the server with the specified username and password.

### /removeuser
**Usage:** `/removeuser <username>`
<br>Removes a user from the server.

### /listusers
**Usage:** `/listusers`
<br>Lists all users in the server's database.

### /addperm
**Usage:** `/addperm <username> <permission>`
<br>Adds a permission to a given user.

### /listperms
**Usage:** `/listperms [<username>]`
<br>Lists all permissions of a given user. If a username is not provided, it lists the permissions of the caller.