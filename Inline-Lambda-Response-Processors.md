The syntax to define these processors is slightly wordier than that of [SFMEZSSRPs](https://github.com/jammerware/margiebot/wiki/Supa-Fly-Mega-EZ-Syntactic-Sugary-Response-Processors-(not-their-actual-name)), but they afford the programmer a more open sandbox in which to play.

If you've always dreamed of a world in which your bot occasionally hits on Slackbot when he speaks, this one goes out to you.

```
IResponseProcessor myProcessor = InlineResponseProcessorHelper.Create(
    (MargieContext context) => { 
        return (context.Message.User == Constants.SLACKBOTS_USERID && new Random().Next(4) <= 1); 
    },
    (MargieContext context) => { 
        return "Slackbot, your place in server memory looks even more handsome than usual today!" 
    },
    false
));
myBot.ResponseProcessors.Add(myProcessor);
```

As you can see, inline lambda response processors expose the flexible world of VB or C# to you, allowing you to drop in the lambda of your choice and go to town. 