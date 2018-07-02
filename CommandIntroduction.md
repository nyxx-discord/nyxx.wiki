CommandFramework is feature added in fork. It wraps around messageCreate event and automatically parses message and dispatches to best matching method. 

>*Note: Commands framework are currently in beta. It's working, but further feedback is needed.*

## Fast forward

All you had to do is create [`Client`](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Client-class.html) normally and pass client to new instance of [InstanceCommandFramework](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/InstanceCommandFramework-class.html) or [MirrorsCommandFramework](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/MirrorsCommandFramework-class.html).
First one is faster but doesn't have subcommands feature.

```dart
discord.Client bot = new discord.Client(Platform.environment['DISCORD_TOKEN']);
var commands = new discord.InstanceCommandFramework('!', bot);
```

Now you have to register some commands. Create commands by overriding [`Command`](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Command-class.html) class.
This class featurs `context` variable which provides all data from event.

```dart
class PongCommand extends discord.Command {
  PongCommand() : super("ping", "Checks if bot is connected!", "!ping");

  @override
  run() async {
    await context.message.channel.send(content: "Pong!");
  }
}
```
 
>*Note: Overriding a class isn't best way to achieve this - creating commands with lambdas is in WIP stage.*

When you're done with creating commands you can register these in handler:

```dart
commands.add(new PongCommand();

//or using list of commands

commands.addMany([new PongCommand(), ...]);
```

Now you're ready to rock!
