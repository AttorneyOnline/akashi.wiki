Once you have Akashi installed, you should take a moment to configure your settings. Your server configuration can be found in config/config.ini.

Optionally, you can enable the Webhook Support for Akashi in config/discord.ini.

Options that should generally always be changed prior to running the server are marked with a ⭐.


### Options
- **advertise**
   - Toggles whether your server will list itself on the masterserver. Set it to false to disable advertising.
- **max_players**
   - The maximum amount of clients that can occupy your server at the same time.
- **ms_ip**
   - The IP of the master server. You shouldn't change this.
- **ms_port**
   - The port of the master server. You shouldn't change this.
- **port**
   - The port that your server will listen for incoming connections on. This port should be free, open to your firewall, and forwarded on your router.
- ⭐ **server_description**
   - The description of your server that will be displayed on its master server listing. You can use this to tell users about your server, and provide a link to your server files or discord.
- ⭐ **server_name**
   - The name of your server. This will be displayed on its master server listing, and will display in server messages. This should be something unique and easy to identify.
- **motd**
   - The "Message of the Day" for your server. This will be displayed when users first join, and can be displayed by running /motd.
- **webao_enable**
   - Toggles whether your server will accept webAO connections.
- **webao_port**
   - The port your server will listen for incoming webAO connections on. This port should be free, open to your firewall, and forwarded on your router. This cannot be the same as your regular server port.
- **auth**
   - The level of authorization on your server. Permitted values are "simple" and "advanced" This should only be changed by running /changeauth from within the server.
- ⭐ **modpass**
   - The modpass used to login as a moderator under simple authorization. This should be set to something secure.
- **logbuffer**
   - The amount of logged messages the server will store. If the log is not flushed before this limit is reached, the server will start deleting the oldest messages in the buffer to make room for new ones.
- **logging**
   - The type of logging the server will use. Permitted values are "modcall" and "full". Modcall logging will flush the server log whenever a client calls a moderator. Full logging will flush the logger every time a message is sent, logging everything in the server.
- **maximum_statements**
   - The maximum amount of statements a recorded testimony can have.
- **multiclient_limit**
   - The maximum amount of simultaneous connections a remote IP can make.
- **maximum_characters**
   - The maximum amount of characters that can be sent in an IC or OOC message.
- **message_floodguard**
   - The minimum time in milliseconds after an IC message is sent, before a new IC message can be sent.
- **asset_url**
   - The URL of your server's remote asset repository.
### Dice
- **max_value**
   - The maximum number of faces a dice can have.
- **max_dice**
   - The maximum amount of dice that can be rolled at once.

### Password
- **password_requirements**
   - Toggles whether password requirements are enforced.
- **pass_min_length**
   - The minimum length passwords must be.
- **pass_max_length**
   - The maximum length passwords can be. Set to 0 for unlimited length.
- **pass_required_mix_case**
   - Toggles whether passwords must have both uppercase and lowercase letters.
- **pass_required_numbers**
   - Toggles whether passwords must contain numbers.
- **pass_required_special**
   - Toggles whether passwords must contain special characters.
- **pass_can_contain_username**
   - Toggles whether passwords can contain the user's username.

### Discord
- **webhook_enabled**
   - Enables the Discord Webhook Integration
- **webhook_modcall_enabled**
   - Enables the modcall webhook to post a message when a modcall is made.
- **webhook_modcall_url**
   - The URL of the modcall webhook. Must contain the webhook ID and token.
- **webhook_modcall_content**
   - Optional text. Usually for adding tags for roles. Ensure the format is <@&[RoleID]>.
- **webhook_modcall_sendfile**
   - Attaches a logfile of the area to the modcall webhook.
- **webhook_ban_enabled**
   - Enables the ban webhook.
- **webhook_ban_url**
   - The URL of the ban discord webhook to send messages to. Must contain the webhook ID and token.
- **webhook_uptime_enabled**
   - Enables Uptime Webhook.
- **webhook_uptime_time**
   - The time between message posting. Time is in minutes. The default value is 60 minutes.
- **webhook_uptime_url**
   - The URL of the Uptime Webhook. Must contain the webhook ID and token.