Basic usage means not using `CommandFramework`, but it's highly recommended.

[`Client`](https://l7ssha.pl/nyxx/discord/Client-class.html) class provides few `Stream`s to which you can listen for events. Basic event is [`onMessage`](https://l7ssha.pl/nyxx/discord/Client/onMessage.html).

## Initializing bot

Create instance of `Nyxx` class:

```dart
Nyxx('discord_token');
```
You don't event need to keep reference to bot instance. Library creates global getter to access bot instance (`client` getter).

## Subscribe to events

Basic listener to get all messages in channels to which bot has access. 

```dart
client.onReady.listen((ReadyEvent e) {
  print("Ready!");
});
```

To get further info [[navigate here|Events]].

