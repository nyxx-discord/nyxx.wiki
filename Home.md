Welcome to the nyxx wiki!

This wiki is under development - contributions are welcome!

## Quick example
```dart
import 'package:nyxx/nyxx.dart';

import 'dart:async';
import 'dart:io';

void main() {
  Nyxx(Platform.environment['DISCORD_TOKEN']);
  
  // Client is global getter for current bot instance
  client.onReady.listen((discord.ReadyEvent e) {
    print("Ready!");
  });

  client.onMessage.listen((MessageEvent e) {
    if (e.message.content == "!ping") {
      e.message.channel.sendMessage(content: "Pong!");
    }
  });
}

```

## More examples

We provide examples [here](https://github.com/l7ssha/nyxx/tree/master/example).

## Documentation, help and examples

**Documentation on how, why and where everything works is hosted on pub. 
This wiki just fills gap in docs with more descriptive guides and tutorials.**

#### [Discord API docs](https://discordapp.com/developers/docs/intro)
Discord API documentation features rich descriptions about all topics that nyxx covers.

#### [Discord API Guild](https://discord.gg/discord-api)
Unofficial guild for Discord Bot developers. To get help with nyxx check `#dart_nyxx` channel.

#### [Dartdocs](https://www.dartdocs.org/documentation/nyxx/latest/)
The dartdocs page will always have the documentation for the latest release.

#### [Dev docs](https://l7ssha.github.io/nyxx)
You can read about upcoming changes to the library on my website.

#### [Wiki](https://github.com/l7ssha/nyxx/wiki)
Wiki documentation are designed to match the latest Nyxx release.

## Contributing to Nyxx

If you want to contribute to Nyxx, make sure to base your branch off of our development branch (or a feature-branch) and create your PR into that same branch. We will be rejecting any PRs between branches or into release branches!

It is also highly recommended to get in touch with the Devs before opening Pull Requests (either through an issue or the Discord servers mentioned above).
It is very possible that your change might already be in development or you missed something.

More information can be found at the wiki page [[Contributing|Contributing]]

