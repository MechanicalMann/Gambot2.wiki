Gambot has two kinds of configuration: application configuration, and module configuration.  Application configuration is configured per-process, and the Gambot process must be restarted in order to read changes.  Module configuration is stored in Gambot's database and is configurable at runtime.

## Runtime Configuration

Gambot modules can include configuration values that can be changed at runtime.  These settings are declared by each module and have default values that are populated when the module first runs.

#### Get a Configuration Value

To view the current value of a configuration setting, use the command `get config X`, where X is the name of the configuration setting.

#### Setting a Configuration Value

To set a configuration value, use the command `set config X Y`, where X is the name of the configuration setting, and Y is the value you wish to set.

**Only users who are set up as administrators on the server/guild that Gambot is in may set configuration values.**

## Application Configuration

Application configuration is set up and stored in the `appsettings.json` file.  This file must be present in the same directory as the Gambot.Bot executable.  If you are concerned about the `appsettings.json` file being overwritten by git or during deployment, you can create an `appsettings.local.json` file to store your application configuration.  If you do so, be sure to note any changes to the structure of `appsettings.json` and replicate these changes when deploying a new version.

The application configuration is broken into multiple sections.

### `logging`

Use these settings to change how Gambot handles logging.

- `defaultLevel` sets the level of detail at which Gambot will log.  The available levels are `Trace`, `Debug`, `Info`, `Warn`, and `Error`.  `Trace` is the most verbose logging level, while `Fatal` is the least.  The default value is `Info`.  The recommended value for running on a server is `Warn`.
- `logFile` is optional and configures the name of a log file that Gambot will write to if set.  If this is not set, Gambot will log everything to stdout.

### `connectionStrings`

Use this section to update Gambot's database connection string.  This section should have only one setting, `Gambot`, which should be set to a valid .NET connection string for the database that Gambot is using.  For more information, see [Database Setup](Database-Setup).

### `discord`

Use this section to set the Discord bot token for connecting to Discord.  For more information, see [Connecting to Discord](Connecting-to-Discord).

### `slack`

Use this section to set the Slack bot token for connecting to Slack.  For more information, see [Connecting to Slack](Connecting-to-Slack).

### `gambot`

Use this section to configure application-wide settings for the Gambot bot process.

- `io` configures the chat protocol that Gambot will use.  Default is `console`, which will print Gambot output to stdout and listen to user input from stdin.  Other values are `discord` and `slack`.
- `dataStoreProvider` configures the database that Gambot will use.  Possible values are `inmemory` and `sqlite`.  Default is `sqlite`.
- `dataDumpDirectory` should be a path to a directory which is writable by the Gambot.Bot process user.  Gambot will use this directory to dump data that is too long to fit into chat messages.