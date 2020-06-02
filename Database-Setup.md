Gambot can use either a SQLite database, or store data entirely in application memory.  In-memory storage is **not** recommended for anything other than local development.

Gambot uses SQLite by default.

## SQLite

To use SQLite, make sure your `appsettings.json` file has a valid SQLite connection string.

```json
  "connectionStrings": {
    "Gambot": "Data Source=Gambot.db;Version=3;Compress=True;"
  }
```

The `Data Source` attribute indicates where the database file will be stored. This can be a path relative to the executable or an absolute path.

You don't need to perform any setup steps or even create a database file. Gambot will handle that for you.

Then, in the `Gambot` configuration section, make sure that `dataStoreProvider` is set to `sqlite`.

```
  "gambot": {
    "io": "discord",
    "dataStoreProvider": "sqlite",
    "dataDumpDirectory": "dump"
  }
```