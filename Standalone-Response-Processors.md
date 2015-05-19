This method of configuring your bot is by far the most verbose, but if you're old school, looking to make a slightly more sophisticated breed of bot, or if classes were good enough for your dad and they're good enough for you, read on to learn the power of standalone response processors.

```
public class PatchNotesResponseProcessor : IResponseProcessor
{
    public bool CanRespond(ResponseContext context)
    {
        return context.Message.BotWasMentioned && Regex.IsMatch(context.Message.Text, @"\b(what's new)\b", RegexOptions.IgnoreCase);
    }

    public BotMessage GetResponse(ResponseContext context)
    {
        Version version = Assembly.GetExecutingAssembly().GetName().Version;
        string[] patchNotes = File.ReadAllLines("my-patch-notes.txt");

        StringBuilder builder = new StringBuilder();
        builder.AppendLine(@"I'm Margiebot v." + version.Major.ToString() + "." + version.Minor.ToString() + "." + version.Build.ToString() + "!");
        builder.Append("Here's what all's been goin' on with me lately.");

        builder.AppendLine("```");
        foreach (string line in patchNotes) {
            builder.AppendLine(line);
        }
        builder.AppendLine("```");

        return new BotMessage() { Text = builder.ToString() };
    }
}

myBot.ResponseProcessors.Add(new PatchNotesResponseProcessor());
```

All it takes to build your own fully customizable response processor is a class that implements the interface `IResponseProcessor` which you'll find in MargieBot's dll. Implement the two required methods `CanRespond` and `GetResponse`, and you're off to the races.

![Don't you love it when your software tells your users what's been going on for you?](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/patch-notes-processor.png)

Now, if you're saying to yourself, "Sure, that's fine, but I could do that with an [inline lambda response processor](https://github.com/jammerware/margiebot/wiki/Inline-Lambda-Response-Processors), I have one thing to say to you:

_Get out._

Just kidding. You're right. But if you want to see an example of a response processor that couldn't have been realized any other way, check out the [WeatherRequestResponseProcessor](https://github.com/jammerware/margiebot/blob/master/MargieBot.ExampleResponseProcessors/ResponseProcessors/WeatherRequestResponseProcessor.cs) in the example application in the repository. The bottom line is that if a C# or VB class can do it, your response processor can too if you create it this way. Go nuts!

### Notes about Standalone Response Processors
* the argument `context` of type `ResponseContext` is passed to both the `CanRespond` and `GetResponse` methods of your processor. It contains helpful state information about your bot and the details of the message triggering the evaluation. You can find more details on `ResponseContext` on the [Tips & Tricks](https://github.com/jammerware/margiebot/wiki/Tips-&-Tricks-for-MargieBot-Pros) page.
* If you've worked with either of the other two types of Response Processors before trying a Standalone, you might be a little confused to see that the `GetResponse` method doesn't return a string, but instead returns an object of type `BotMessage`. This allows you to return slightly more complex responses, including things like file attachments, or to respond in a different Slack channel than the original message came from. These features are powerful, but remember what Uncle Ben said: with great power comes great responsibility.