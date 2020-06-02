**Note: Gambot connects to Slack using the RTM API, which is in the process of
being deprecated.**

To connect Gambot to your Slack workspace:

- First you will need to create a 
[Classic Slack App](https://api.slack.com/apps?new_classic_app=1).
- Once you've done that, click on Bots, and you should see a button **Add
Legacy Bot User**.
- Click this and setup Gambot however you like.
- Install your app into your Slack workspace.
- Once your app is installed, you should be taken to the OAuth and Permissions
page.
- Copy the **Bot User OAuth Access Token**.
- Edit `appsettings.json` and paste this token into your Slack configuration
section, like so:

```json
  "slack": {
    "token": "xoxb-EXAMPLE-TOKEN-PASTE-YOUR-TOKEN-HERE"
  }
```

- Then, still in `appsettings.json`, update your Gambot configuration section
to use Slack as the I/O provider, like so:

```json
    "io": "slack"
```

Restart Gambot.  You should now see her status appear as online in Slack.
Remember to invite her to whichever channels you want her to interact with.