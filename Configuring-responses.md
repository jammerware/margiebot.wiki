MargieBot has a few different methods for defining bot behavior. Some are great for simple interactions (like canned automatic responses), while others are more suited to more complex operations that demand their own scope. Check them out below for further details, or [download the source of the repository](https://github.com/jammerware/margiebot) to see examples in motion. 

## Super-Fly Mega-EZ Syntactic Sugary Responses (not their actual name)
This method of defining response behavior is highly limited, but the tradeoff is that they're _super_ easy to create.

```
myBot.RespondsTo("Heya").With("Heya, amigo!");
```

Unsurprisingly, this does exactly what it says on the tin:

