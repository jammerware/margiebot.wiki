The syntax to define these processors is slightly wordier than that of [SFMEZSSRPs](https://github.com/jammerware/margiebot/wiki/Supa-Fly-Mega-EZ-Syntactic-Sugary-Response-Processors-(not-their-actual-name)), but they afford the programmer a more open sandbox in which to play.

If you've always dreamed of a world in which your bot occasionally hits on Slackbot when he speaks, this one goes out to you.

```
IResponseProcessor myProcessor = InlineResponseProcessorHelper.Create(
    (ResponseContext context) => { 
        return (context.Message.User == Constants.SLACKBOTS_USERID && new Random().Next(4) <= 1); 
    },
    (ResponseContext context) => { 
        return "Slackbot, your place in server memory looks even more handsome than usual today!" 
    },
    false
));
myBot.ResponseProcessors.Add(myProcessor);
```

The first lambda expression should return a simple boolean indicating whether your processor wants to respond to the incoming message. The second should return a string containing the response. Note that in the example above, we also had to pass an optional third boolean parameter `requiresBotMention` indicating that our processor should always be called on to respond if its first expression (parameter `canRespond`) returns true, even if the incoming message doesn't mention our bot by name. By default, this parameter is `true`.

As you can see, inline lambda response processors expose the flexible world of VB or C# to you, allowing you to drop in the lambda of your choice and go to town. 

![Down, girl!](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/hitting-on-slackbot.png)

### Notes about Inline Lambda Response Processors
* the argument `context` of type `MargieContext` is passed to both the `canRespond` and `getResponse` parameterized methods of the processor created using this syntax. It contains helpful state information about your bot and the details of the message triggering the evaluation. You can find more details on `MargieContext` on the [Tips & Tricks](https://github.com/jammerware/margiebot/wiki/Tips-&-Tricks-for-MargieBot-Pros) page.