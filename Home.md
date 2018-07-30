Welcome to the nyxx wiki!  <br>
This wiki is under development - contributions are welcome!

## Quick example
```dart
import 'package:nyxx/nyxx.dart' as discord;

import 'dart:async';
import 'dart:io';

void main() {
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

## Documentation and examples

#### [Dartdocs](https://www.dartdocs.org/documentation/nyxx/latest/)
Latest docs for newest release.

#### [Dev docs](https://l7ssha.pl/nyxx)
My website has docs for latests commits - You can read about incoming changes

#### [Wiki](https://github.com/l7ssha/nyxx/wiki)
Wiki docs are designed to match latest release.

## Contributing to Nyxx

If you want to contribute to Nyxx, make sure to base your branch off of our development branch (or a feature-branch) and create your PR into that same branch. We will be rejecting any PRs between branches or into release branches!

It is also highly recommended to get in touch with the Devs before opening Pull Requests (either through an issue or the Discord servers mentioned above).
It is very possible that your change might already be in development or you missed something.

More information can be found at the wiki page [[Contributing|Contributing]]
