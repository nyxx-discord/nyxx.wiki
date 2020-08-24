***
### Attention

NYXX IS NOW UNDER REWRITE FOR DART 2.9. LOOK AT [THIS PULL REQUEST](https://github.com/l7ssha/nyxx/pull/43)

If you have further questions, contact me via emial (szymon.uglis@hotmail.com) or ask in `#dart_nyxx` channel in Discord API guild  (https://discord.gg/discord-api).

***

Welcome to the nyxx wiki!

This wiki is under development - contributions are welcome!

## Quick example
Basic usage:
```dart
void main() {
  var bot = Nyxx("TOKEN");

  bot.onMessageReceived.listen((event) {
    if (event.message.content == "!ping") {
      event.message.channel.send(content: "Pong!");
    }
  });
}
```

Commands:
```dart
void main() {
  final bot = Nyxx("TOKEN");

  Commander(bot, prefix: "!!!")
    ..registerCommand("ping", (context, message) => context.reply(content: "Pong!"));
}
```

## More examples


Nyxx examples can be found [here](https://github.com/l7ssha/nyxx/tree/development/nyxx/example).

Commander examples can be found [here](https://github.com/l7ssha/nyxx/tree/development/nyxx.commander/example)

### Example bots
 - [Running on Dart](https://github.com/l7ssha/running_on_dart)

## Documentation, help and examples

**Dartdoc documentation is hosted on [pub](https://www.dartdocs.org/documentation/nyxx/latest/). 
This wiki just fills gap in docs with more descriptive guides and tutorials.**

#### [Discord API docs](https://discordapp.com/developers/docs/intro)
Discord API documentation features rich descriptions about all topics that nyxx covers.

#### [Discord API Guild](https://discord.gg/discord-api)
The unofficial guild for Discord Bot developers. To get help with nyxx check `#dart_nyxx` channel.

#### [Dartdocs](https://www.dartdocs.org/documentation/nyxx/latest/)
The dartdocs page will always have the documentation for the latest release.

#### [Dev docs](https://nyxx.l7ssha.xyz)
You can read about upcoming changes in the library on my website.

#### [Wiki](https://github.com/l7ssha/nyxx/wiki)
Wiki documentation are designed to match the latest Nyxx release.

## Contributing to Nyxx

Read [contributing document](https://github.com/l7ssha/nyxx/blob/development/CONTRIBUTING.md)

