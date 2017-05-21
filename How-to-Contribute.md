## Contributing to JIRA Journal

There are many ways to contribute to the [`jira-journal`](https://github.com/99xt/jira-journal) project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

Issues labeled [`beginner`](https://github.com/99xt/jira-journal/issues?q=is%3Aopen+is%3Aissue+label%3A%22beginner%22) are good candidates to pick up if you are in the code for the first time.

## Build and Run from Source
To understand how JIRA Journal works or to debug an issue, get the source, build it, and run the tool locally.

### Installing Prerequisites
1. Install [.NET Core](https://www.microsoft.com/net/core#macos)
2. Install Git
3. Install a recent version of [NodeJS](https://nodejs.org/en/download/)
4. Checkout the code and install dependencies
```
git clone https://github.com/99xt/jira-journal
cd jira-journal
npm install
```
5. Download [ngrok](https://ngrok.com/download) and copy to `bot` folder
6. Install [Bot Framework Emulator](https://github.com/Microsoft/BotFramework-Emulator/releases)

### Packaging
JIRA Journal can be packaged to Skype Bot and other [channels that is supported by Bot Framework](https://docs.botframework.com/en-us/csharp/builder/sdkreference/gettingstarted.html#channels).

## Development Workflow

### Validate your changes
TBD

### Debugging
JIRA Journal has multi-process architecture and your code is executed in different processes.

The `bot` process runs the UI code in a node shell.

1. Create a `.env` file inside `bot` folder with following [schema](https://github.com/99xt/jira-journal/blob/master/bot/.env.schema)
2. Fill in the configurations accordingly
3. Run the bot
```
cd bot
node .
```

The `seranet` backend API code runs in a .NET host process.

1. Create a `appsettings.json` file inside `seranet` folder with following [schema](https://github.com/99xt/jira-journal/tree/master/seranet/appsettings.Schema.json)
2. Fill in the configurations accordingly
3. Run the service
```
cd seranet
dotnet run
```

We use the Bot Framework Emulator for [Testing and Debugging](https://docs.microsoft.com/en-us/bot-framework/debug-bots-emulator) locally.

### Linting
TBD

## Pull Requests
To quickly review and accept your pull requests, always create one pull request per issue and [link the issue in the pull request](https://github.com/blog/957-introducing-issue-mentions).

Be sure to follow our [Coding Guidelines](https://github.com/99xt/jira-journal/wiki/Coding-Guidelines).

Keep code changes small as possibile.

### Where to contribute
Check out the [full list of issues](https://github.com/99xt/jira-journal/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue) for all potential areas for contributions.

## Etiquette
Limit discussion to English.

Keep the conversations clear, transparent, and direct.

Be courteous and professional at all times.