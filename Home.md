Welcome to the nyxx wiki!  <br>
This wiki is under development - contributions are welcome!

## Quick example
```dart
import 'package:nyxx/nyxx.dart' as discord;
import 'package:nyxx/setup.wm.dart' as discord;

import 'dart:async';
import 'dart:io';

void main() {
  discord.configureDiscordForVM();
  discord.Client bot =
      new discord.Client(Platform.environment['DISCORD_TOKEN']);

  bot.onReady.listen((discord.ReadyEvent e) {
    print("Ready!");
  });

  bot.onMessage.listen((discord.MessageEvent e) {
    if (e.message.content == "!ping") {
      e.message.channel.sendMessage(content: "Pong!");
    }
  });
}

```
## More examples
We provide small set of examples in [example directory](https://github.com/l7ssha/nyxx/tree/master/example).

## Docs
~~Dartdocs are available at [my webiste](https://l7ssha.pl/nyxx). There are docs for latest builds.~~

Docs are published at [dartdocs.org](https://www.dartdocs.org/documentation/nyxx/latest/): [Read here](https://www.dartdocs.org/documentation/nyxx/latest/)

[Here](https://l7ssha.pl/nyxx) you can read docs for `development` branch.

## Contributing to Nyxx

If you want to contribute to Nyxx, make sure to base your branch off of our development branch (or a feature-branch) and create your PR into that same branch. We will be rejecting any PRs between branches or into release branches!

It is also highly recommended to get in touch with the Devs before opening Pull Requests (either through an issue or the Discord servers mentioned above).
It is very possible that your change might already be in development or you missed something.

More information can be found at the wiki page [[Contributing|Contributing]]
