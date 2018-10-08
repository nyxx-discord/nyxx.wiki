Discord sends events via websocket and Nyxx serves events via asynchronous Streams (`Stream<T>`). 

[`Nyxx`](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Nyxx-class.html) class has all supported events. 
To get data from just `.listen(() => ...)` to it:

```dart
bot.onMessage.listen((nyxx.MessageEvent e) {
    if (e.message.content == "!ping") {
        e.message.channel.sendMessage(content: "Pong!");
    }
});
```

Alternatively you can bind to event via additional util.

Just annotate top level method with `Bind` class and call `bindEvents` method after initializing client.
```dart
import 'package:nyxx/utils.dart';

@Bind("onMessage")
Future<void> onMessage(nyxx.MessageEvent e) async {
  print(e.message.content);
}

main() {
  Nyxx(Platform.environment['DISCORD_TOKEN']);
  bindEvents();
}
```
