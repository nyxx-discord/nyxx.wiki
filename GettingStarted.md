To start crating a bot with Nyxx create new Dart project in your IDE or create single dart file and `pubspec.yaml`.

Your `pubspec.yaml` must declare `nyxx` dependency - to learn how to do it, [[navigate here|Installation]].

### Bot setup

This is simple bot which replies to `!ping` with `pong`. 
```dart
void main() {
  final bot = Nyxx("TOKEN", GatewayIntents.allUnprivileged);

  bot.onMessageReceived.listen((event) {
    if (event.message.content == "!ping") {
      event.message.channel.getFromCache()?.sendMessage(content: "Pong!");
    }
  });
}
```

Let's explain what each line does:

```dart
final bot = Nyxx("TOKEN", GatewayIntents.allUnprivileged);
```
Here we are creating and starting new client with your token and desired gateway intents. 
In that case bot will request all intents except privileged ones.

```dart
bot.onMessageReceived.listen((event) {
    if (event.message.content == "!ping") {
      event.message.channel.sendMessage(MessageBuilder.content("Pong!"));
    }
});
```
Here we are subscribing to `onMessageReceived` stream which will 'deliver' new messages to bind handler. 
Event is invoked with `MessageEvent` object which contains `Message` object for your usage.

```dart
if (event.message.content == "!ping") {
  event.message.channel.sendMessage(MessageBuilder.content("Pong!"));
}
```
We are checking if message's content is equal to `!ping` and if true we'll send `pong` message in original message channel.
To send message we have to access channel which is in form of `Cacheable` object. This is because channel might not 
be cached inside client. 
