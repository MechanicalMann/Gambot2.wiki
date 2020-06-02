Connecting Gambot to Discord first requires you to create a new application, generate a bot token, and then add Gambot to your Discord server/guild.

## Getting a Bot Token

To create an application and get a bot token:

- Create a new Discord application through the Discord developer portal.
- Click on **Bot** in the left-hand menu.
- Click **Add Bot** and accept the dialog that appears.
- Configure the Bot however you like.
    - Scroll down to the **Public Bot** setting and turn it off so that other
    Discord users can't add your Gambot instance.
- Click **Copy** under the Token header to copy your bot token.
- Edit `appsettings.json` and paste this token into your Discord configuration
section, like so:

```json
  "discord": {
    "token": "EXAMPLE-TOKEN-PASTE-YOUR-TOKEN-HERE"
  }
```

- Then, still in `appsettings.json`, update your Gambot configuration section
to use Discord as the I/O provider, like so:

```json
    "io": "discord"
```

Restart Gambot.  She should now be connected to Discord.

## Adding Gambot to Your Guild

To add Gambot to your Discord server (guild):

- On your application page, click **OAuth2** in the left-hand menu.
- Under **OAuth2 URL Generator**, check off `bot`.
- Below that, check off `Send Messages`, `Read Message History`, and `View Channels`.
    - You can add further permissions if you like, but Gambot doesn't require
    anything else.
- Copy the generated URL and open it in a new browser tab.
- Choose the server you'd like to add Gambot to and accept the permissions.

You should now see Gambot join your Discord server.