To run Gambot, you will need a machine with the .NET Core runtime version 8 or higher installed.  To build and develop Gambot, you'll need the .NET SDK version 8 or higher installed.  If you have the .NET command-line tools installed already, you can find out which runtimes and SDKs you have on your machine by running:

```bash
dotnet --info
```

## Building and Running Locally

Before running Gambot, you will need to compile the executable for your target platform.

```bash
git clone https://github.com/malorisdead/Gambot2.git
cd Gambot2/src
dotnet restore
dotnet build
```

You can then run Gambot using

```bash
dotnet run Gambot.Bot
```
## Publishing Gambot

If you want to publish a packaged executable, for example to a server, you can use the publish command to get a build for your target OS and platform.

```bash
dotnet publish -c Release -o ../publish -r linux-x64
```

Copy the contents of your output directory to your server and run the main bot executable:

```bash
./Gambot.Bot
```

For more options, see the [.NET Application Publishing documentation](https://docs.microsoft.com/en-us/dotnet/core/deploying/).