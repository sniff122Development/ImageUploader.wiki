The flask web server configuration will look something like 
```JSON
"bot": {
    "token": "dghihgihrighvnirigr",
    "prefix": "f/",
    "playingstatus": "for files",
    "owner": {
      "id": "123456789",
      "name": "discord#1234"
    },
    "AuthUsers": [
      123456789,
      987654321
    ], 
    "webhook": {
      "url": "discord.webhook.whatever.the.hell.goes.here",
      "avatar_url": "webhook.avatar.link"
    },
    "Enabled": "True"
  }
```
in Config.json. Here you can set the bot token, prefix, status, owner ID and username, users that are permitted to run commands, webhook information and whether the bot is enabled or not.

## `token`
This defines the Discord bot token to login to Discord with
## `prefix`
This defines the prefix for Discord bot commands
## `playingstatus`
This defines the "watching" status of the bot
## `owner`
This defines the owner information for the bot
## `upload_directory`
This defines the directory to store the uploaded files
## `admin_auth`
This defines the credentials used for the web admin interface
* `username`
    * This defines the username to use for the HTTP authentication
* `password`
    * This defines the password to use for the HTTP authentication 