_The orphaned daughter shall have her revenge._

Gambot 2 is a ground-up rewrite of [Gambot](https://github.com/Milk-Enterprises/Gambot) in .NET Core.

## What's a Gambot?

Gambot is a chat bot for Slack and Discord, (very) loosely based on [Bucket](https://github.com/zigdon/xkcd-Bucket/),
the XKCD IRC chat bot.

Gambot can learn factoids, which are automated responses to certain trigger
phrases.  She will also pick up on interesting band names, remember amusing
quotes, jump in on chains of repeated messages, and occasionally glitch out
and mangle a response.

Gambot is designed to be modular (though it's not _quite_ there yet) so other
features should be relatively easy to add.

Gambot is written in C# and designed to run anywhere .NET Core can be installed.

## Interacting with Gambot

Gambot will now listen to messages in your chat channels, and respond when she
hears various trigger phrases.  Certain trigger phrases are commands, which
change Gambot's configuration or data.  Gambot will only respond to commands
when addressed directly, by tagging her (`@gambot`), or beginning your message
with `gambot,` or `gambot:`, or by DMing her.