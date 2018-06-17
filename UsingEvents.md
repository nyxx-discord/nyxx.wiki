There are concept of discord events. Discord sends events via websocket and Nyxx serves events via asynchronous Streams (`Stream<T>`). 

[`Client`](https://l7ssha.pl/nyxx/discord/Client-class.html) class has all supported events. To get data from just `.listen(() => ...)` to it:

```dart
bot.onMessage.listen((discord.MessageEvent e) {
    if (e.message.content == "!ping") {
        e.message.channel.sendMessage(content: "Pong!");
    }
});
```

`MessageEvent` has payload sent by discord via websocket with related data.
