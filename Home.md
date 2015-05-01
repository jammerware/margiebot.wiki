# Welcome to MargieBot
MargieBot is a very simple bot framework for [Slack](http://slack.com), one of the coolest free chat and collaboration web applications in the history of time. MargieBot is written in C#.NET, and it's designed to make creating bots for Slack accessible to anyone who knows a little C# or VB and has a vision for fun and/or helpful bot interactions. 

## Getting Started
### Configuring Slack
The first step on your journey to bot mastery is defining a new bot in the settings area of your Slack team. Go to `<yourteam>.slack.com/services`, and you'll be confronted with a menu that looks a bit like this: 

![Configuring Slack](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/configuring-slack-bot.png)

Expand the "Bots" section and add a new one. Give it the name of your choice, and your bot is born! Be sure to make a note of the API token Slack issues your bot - you'll need it to party with MargieBot.

### Cloning & Compiling MargieBot
Get the MargieBot solution from this github repository ([here](https://github.com/jammerware/margiebot) if you don't know where you are). Clone it if you want to stay up to date on new development with MargieBot, or just download the zip if you're not sold yet.

![Downloading MargieBot's Source](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/downloading-margie-source.png)

Open the solution in Visual Studio 2013 or greater (Community Edition works if you, too, are a poor developer) and Build All. This will kick a file called `MargieBot.dll` file into the `/bin/Debug` folder of the solution. You'll reference this when you start your own project.