Basic usage means not using `CommandFramework`, but it's highly recommended.

[`Client`](https://l7ssha.pl/nyxx/discord/Client-class.html) class provides few `Stream`s to which you can listen for events. Basic event is [`onMessage`](https://l7ssha.pl/nyxx/discord/Client/onMessage.html).

## Creating bot instance

Before creating bot instance make sure you have run desired method in which Nyxx will setup environment for VM or browser, because Nyxx can run in both environments.

```dart
import 'package:nyxx/vm.dart' as discord;
discord.configureDiscordForVM();

//or
import 'package:nyxx/browser.dart' as discord;
discord.configureDiscordForBrowser();
```

## Subscribe to events

Basic listener to get all messages in channels to which bot has access. 

```dart
bot.onReady.listen((discord.ReadyEvent e) {
    print("Ready!");
});
```

There are also few more events [[described here|EventList]].

