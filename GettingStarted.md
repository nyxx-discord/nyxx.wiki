To start using Nyxx create new Dart project in your IDE or create single dart file and `pubspec.yaml`.

Your `pubspec.yaml` must declare `nyxx` dependency - to learn how to do it, [[navigate here|Installation]].

### Bot setup

This is simple bot which replies to `!ping` with `pong`. 
```dart
void main() {
  var bot = Nyxx(Platform.environment['DISCORD_TOKEN']);

  bot.onMessageReceived.listen((MessageEvent e) {
    if (e.message.content == "!ping") {
      e.message.channel.send(content: "Pong!");
    }
  });
}
```

Let's explain what each line does:

```dart
var bot = Nyxx(Platform.environment['DISCORD_TOKEN']);
```
Here we are creating and starting new client with token specified in environment variable (NEVER hardcode your token into script), then assigning it into bot variable for later use.

```dart
bot.onMessageReceived.listen((MessageEvent e) {
  if (e.message.content == "!ping") {
    e.message.channel.send(content: "Pong!");
  }
}
```
Here we are subscribing to `onMessageReceived` stream which will 'deliver' new messages to binded handler. Event is invoked with `MessageEvent` object which contains `Message` object for your usage.

```dart
if (e.message.content == "!ping") {
  e.message.channel.send(content: "Pong!");
}
```
We are checking if message's content is equal to `!ping` and if true we'll send `pong` message in original message channel.