If you're new to Slack, Github, or even the object-oriented principles that make interacting with MargieBot a breeze, this guide is for you. Read on to build your own bot from the ground up.

## Configuring Slack
The first step on your journey to bot mastery is defining a new bot in the settings area of your Slack team. Go to `<yourteam>.slack.com/services`, and you'll be confronted with a menu that looks a bit like this: 

![Configuring Slack](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/configuring-slack-bot.png)

Expand the "Bots" section and add a new one. Give it the name of your choice, and your bot is born! Be sure to make a note of the API token Slack issues your bot - you'll need it when you start building your bot.

## Cloning & Compiling MargieBot
Get the MargieBot solution from this github repository ([here](https://github.com/jammerware/margiebot) if you don't know where you are). Clone it if you want to stay up to date on new development with MargieBot, or just download the zip if you're not sold yet.

![Downloading MargieBot's Source](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/downloading-margie-source.png)

Open the solution in Visual Studio 2013 or greater ([Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) works if you, too, are a poor developer) and Build All. 

## A fateful choice
At this point in the process, you have two choices. If you want to write a bot with custom behavior but don't have any interest in creating your own method of hosting it, you can borrow ours and modify it to suit your needs. On the other hand, if you want to oversee every detail of your bot's life and want to experience the fun and almost-definitely-not-nausea-inducing process of creating your own way to host and control it, you'll want to build your own bot host.

### Using MargieBot UI
![MargieBot UI](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/debug-ui.png)

MargieBot UI isn't much, but it's a great way to get up and running if your UI and control needs are small and your appetite for bot-driven fun is large. It's a simple WPF application designed to be run on your PC or a server of your choice - not ideal for situations with high-uptime requirements, but just fine for the casual bot author. We use it daily in our Slack.

In the [repository](https://github.com/jammerware/margiebot) for MargieBot, you'll find a project called MargieBot.UI. After you've built the solution, you'll find MargieBot.UI.exe in the build output folder. Run it, enter your bot's API token in the "slack key" field, and hit Connect. Just like that, the party's started - if all goes well, your bot will now appear as an online user in your Slack.

![Margie's online.](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/margie-online.png)

Now, the bot running in your Slack is by default configured with a bunch of stock response processors that may not be what you're interested. It's also [aliased](https://github.com/jammerware/margiebot/wiki/Tips-&-Tricks-for-MargieBot-Pros#bot-mentions) as "Margie," which may or may not be appropriate for your bot. To open the hood and create your own custom response processors, open the file `MainWindowViewModel.cs` in the MargieBot.UI project and navigate to the method `GetResponseProcessors()`. You can, at your own pace, completely obliterate and/or modify the contents of this method to customize your bot's behavior and responses. Similarly, you can modify the `GetAliases` method to return any aliases you want your bot to respond to.

That's all it takes - you've got your very own bot!

### Building your own bot host

This will kick a file called `MargieBot.dll` file into the `/bin/Debug` folder of the solution. You'll reference this when you start your own project.

(to be continued)