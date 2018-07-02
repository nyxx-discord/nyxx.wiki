From version `0.20.0` Nyxx features 2 ways to handle commands, via:
 * [MirrorsCommandFramework](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/MirrorsCommandFramework-class.html)
 * [InstanceCommandFramework](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/InstanceCommandFramework-class.html)
 
### MirrorsCommandFramework

This implementation uses 'dart:mirrors' to dispatch subcommands, so it provides subcommands capability.
```dart
class PongCommand extends command.Command {
  PongCommand() {
    this.name = "ping";
    this.help = "Checks if bot is connected!";
    this.usage = "!ping";
  }

  @override
  run() async {
    await context.message.channel.send(content: "Pong!");
  }

  @command.Subcommand("gz")
  Future<Null> witam() async {
    await context.message.channel.send(content: "TO JEST GZ");
  }
}
```

When dispatcher detects if message content is longer than 2 words, it tries to find command in registry and match subcommand. If no subcommand found but there is more than 2 words it invokes main method (`run()`);

When message content is shorter than 2 words it invokes main methods without even searching for subcommands.

### InstanceCommandFramework

`Old-style` command handler which just holds registry of commands and tries to match message to registered commands.
It's faster than [MirrorsCommandFramework](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/MirrorsCommandFramework-class.html) because it doesn't look up for subcommands - just matches command and runs main method.

```dart
class AliasCommand extends command.Command {
  AliasCommand() {
    this.name = "alias";
    this.help = "Example of aliases";
    this.usage = "!alias or !aaa";
    this.aliases = ["aaa"];
  }

  @override
  run() async {
    await context.message.channel.send(content: context.message.content);
  }
}
```
