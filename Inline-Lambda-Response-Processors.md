The syntax to define these processors is slightly wordier than that of [SFMEZSSRPs](https://github.com/jammerware/margiebot/wiki/Supa-Fly-Mega-EZ-Syntactic-Sugary-Response-Processors-(not-their-actual-name)), but they afford the programmer a more open sandbox in which to play.

If you've always dreamed of a world in which your bot occasionally hits on Slackbot when he speaks, this one goes out to you.

```
IResponseProcessor myProcessor = myBot.Create(
    (ResponseContext context) => { 
        return (context.Message.User.IsSlackbot && new Random().Next(4) <= 1); 
    },
    (ResponseContext context) => { 
        return "Slackbot, your place in server memory looks even more handsome than usual today!" 
    }
));
myBot.ResponseProcessors.Add(myProcessor);
```

The first parameter, `canRespond`, should be a lambda expression that returns a simple boolean indicating whether your processor wants to respond to the incoming message. The second parameter, `getResponse`, should be another lambda that returns a string containing the response.

As you can see, inline lambda response processors expose the flexible world of VB or C# to you, allowing you to drop in the lambda of your choice and go to town. 

![Down, girl!](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/hitting-on-slackbot.png)

### Notes about Inline Lambda Response Processors
* the argument `context` of type `ResponseContext` is passed to both the `canRespond` and `getResponse` parameterized methods of the processor created using this syntax. It contains helpful state information about your bot and the details of the message triggering the evaluation. You can find more details on `ResponseContext` on the [Tips & Tricks](https://github.com/jammerware/margiebot/wiki/Tips-&-Tricks-for-MargieBot-Pros) page.