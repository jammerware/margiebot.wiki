MargieBot has a few different methods for defining bot behavior. Some are great for simple interactions (like canned automatic responses), while others are more suited to more complex operations that demand their own scope. Check them out below for further details, or [download the source of the repository](https://github.com/jammerware/margiebot) to see examples in motion. 

## Super-Fly Mega-EZ Syntactic Sugary Responses (not their actual name)
This method of defining response behavior is highly limited, but the tradeoff is that they're _super_ easy to create.

```
myBot.RespondsTo("Heya").With("Heya, amigo!");
```

Unsurprisingly, this does exactly what it says on the tin:
![Super simple syntactically sugar-like response](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/sugar-response.png)

As of now, this kind of thing is most of what this configuration syntax can do. It's also possible to force your bot only to respond when it's specifically mentioned in the message received (which is often advisable to avoid spam) by appending `.IfBotIsMentioned()` to the end of the call like this:

```
myBot.RespondsTo("Heya").With("Heya, amigo!").IfBotIsMentioned();
```

This stops your bot from rudely interrupting if users are "heya"-ing each other and not your bot. Without `.IfBotIsMentioned()`:

![Calm down, Margie.](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/margie-gets-hype.png)

And with `.IfBotIsMentioned()`:

![Much better.](http://jammerware.blob.core.windows.net/asset-repo/MargieBot%20Wiki/margie-calms-down.png)

### Notes about SFMEZSSRs
* Unless the `bool isRegex` argument is passed to the `.RespondsTo()` method, the expression will be matched case-insensitively.
* You can chain `.With()` calls when configuring this way to provide multiple responses to a specific expression (like this: `myBot.RespondsTo("Heya").With("Hey").With("Hi").With("How are ya?")`). Your bot will choose a random expression if multiple responses are provided.