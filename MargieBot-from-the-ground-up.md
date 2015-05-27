If you're new to Slack, Github, or even the object-oriented principles that make interacting with MargieBot a breeze, this guide is for you. Read on to build your own bot from the ground up.

# Configuring Slack
The first step on your journey to bot mastery is defining a new bot in the settings area of your Slack team. Go to `<yourteam>.slack.com/services`, and you'll be confronted with a menu that looks a bit like this: 

![Configuring Slack](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/configuring-slack-bot.png)

Expand the "Bots" section and add a new one. Give it the name of your choice, and your bot is born! Be sure to make a note of the API token Slack issues your bot - you'll need it when you start building your bot.

# A fateful choice
At this point in the process, you have two choices. If you want to write a bot with custom behavior but don't have any interest in creating your own method of hosting it, you can borrow ours and modify it to suit your needs. On the other hand, if you want to oversee every detail of your bot's life and want to experience the fun and almost-definitely-not-nausea-inducing process of creating your own way to host and control it, you'll want to build your own bot host.

## Using MargieBot UI
![MargieBot UI](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/debug-ui.png)

MargieBot UI isn't much, but it's a great way to get up and running if your UI and control needs are small and your appetite for bot-driven fun is large. It's a simple WPF application designed to be run on your PC or a server of your choice - not ideal for situations with high-uptime requirements, but just fine for the casual bot author. We use it daily in our Slack.

In the [repository](https://github.com/jammerware/margiebot) for MargieBot, you'll find a project called MargieBot.UI. After you've built the solution, you'll find MargieBot.UI.exe in the build output folder. Run it, enter your bot's API token in the "slack key" field, and hit Connect. Just like that, the party's started - if all goes well, your bot will now appear as an online user in your Slack.

![Margie's online.](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/margie-online.png)

Now, the bot running in your Slack is by default configured with a bunch of stock response processors that may not be what you're interested. It's also [aliased](https://github.com/jammerware/margiebot/wiki/Tips-&-Tricks-for-MargieBot-Pros#bot-mentions) as "Margie," which may or may not be appropriate for your bot. To open the hood and create your own custom response processors, open the file `MainWindowViewModel.cs` in the MargieBot.UI project and navigate to the method `GetResponseProcessors()`. You can, at your own pace, completely obliterate and/or modify the contents of this method to customize your bot's behavior and responses - see the guide[here](https://github.com/jammerware/margiebot/wiki/Configuring-responses) to learn about custom response processors. Similarly, you can modify the `GetAliases()` method to return any aliases you want your bot to respond to and the `GetStaticResponseContextData()` method to pass static data to your bot's processors.

That's all it takes - you've got your very own bot!

## Building your own bot host
Building a custom method of hosting your bot might seem like a daunting task, but it depending on your requirements it can be done with minimal head-and-or-heartache. The reward is unparalleled control over your bot. If you're curious about what an example bot host might look like, you can refer to the MargieBot.UI project in the repository. It's a simple example, but it does host a bot very effectively. 

Your first task will be to decide what .NET technology you want to use to host your bot. Reasonable candidates (not necessarily in order of reasonableness) include Windows Forms, WPF, a console application, and Windows Services. Once you've decided, create your solution and get ready to reference MargieBot.

### Adding MargieBot to your project
To add MargieBot to your project, you can either install her via [NuGet](https://www.nuget.org/) or clone the repository and compile the source yourself. Once you do, you'll have access to the core `Bot` class that you'll use to create your bot.

#### Getting MargieBot via NuGet
To add MargieBot to your project via NuGet, just go to `Tools` > `NuGet Package Manager` > `Package Manager Console` and type:

```Install-Package MargieBot```

Boom. The DLL will be downloaded and referenced in your project. Isn't NuGet sweet?

#### Cloning and Compiling MargieBot
Get the MargieBot solution from this github repository ([here](https://github.com/jammerware/margiebot) if you don't know where you are). Clone it if you want to stay up to date on new development with MargieBot, or just download the zip if you're not sold yet.

![Downloading MargieBot's Source](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/downloading-margie-source.png)

Open the solution in Visual Studio 2013 or greater ([Community Edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx) works if you, too, are a poor developer) and Build All. 

# Bringing your bot to life
To create your bot in code, all you need to do is call a parameterless constructor:

`Bot myBot = new Bot();`

The Bot class raises a couple of events that you can optionally listen for, if that's your thing:

```
myBot.ConnectionStatusChanged += (bool isConnected) => {
    // occurs every time your bot connects or disconnects
};

myBot.MessageReceived += (string messageData) {
    // the messageData parameter contains the complete json message the bot receives from Slack
    // this is fired each time your bot receives a message, which, let me tell you, will be often
};
```

Don't forget to use the `.ResponseProcessors` and `.Aliases` to customize your bot - that's the whole point, right?

```
myBot.Aliases = new List<string>() { "Margie" };
myBot.ResponseProcessors.Add(myCustomProcessorThatIMadeUp);
```

When your bot has been configured to your satisfaction, just call `.Connect()` on it and pass the API token given to you when you defined your bot in your Slack team settings. Then watch the magic start:

``` await myBot.Connect("your key goes here"); // this is where the magic starts ```

And there you have it - a custom bot running in the solution and architecture of your choice.