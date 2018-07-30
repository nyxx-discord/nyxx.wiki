CommandFramework is feature added in fork. It wraps around messageCreate event and automatically parses message and dispatches to best matching method. 

>*Note: Commands framework are currently in beta. It's working, but further feedback is needed.*

## Fast forward

All you had to do is create [`Client`](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Client-class.html) 
normally and pass client to new instance of 
[CommandsFramework](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/CommandsFramework-class.html).

```dart
discord.Client bot = new discord.Client(Platform.environment['DISCORD_TOKEN']);
var commands = new discord.CommandsFramework('!', bot);
```

There is more configuration options than first - prefix, and second - bot instance. But about this later.

Now you have to register some commands. Create commands by overriding 
[`CommandContext`]() class.
`CommandContext` features properties and method which are created to provide you a help to create robust discord bots. 
(About this also later )

Command class have to be also annotated with [Command](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Command-class.html) 
annotation. `@Command(name)` provides also ability to specify
aliases for your command.

Main class have to be annotated with `@Maincommand` annotation to tell framework that is our entry point. 
`@Maincommand()` (and `@Subcommand(name)`, but about this later) provids command name, 
and allow to customize you command (or subcommand, eg. add required topics, roles).

```dart
@Command("ping")
class PongCommand extends CommandContext {
  PongCommand() : super("ping", "Checks if bot is connected!", "!ping");

  @Maincommand
  Future main() async => await reply(content: "Pong!");
}
```

When you're done with creating commands you can register these in handler:

```dart
commands.add(new PongCommand();

//or using list of commands

commands.addMany([new PongCommand(), ...]);
```

or even better use automatic way to register commands:
```dart
commands.registerLibraryCommands();
```
This methods searches for all classes which inherits from `CommandContext` in current isolate.