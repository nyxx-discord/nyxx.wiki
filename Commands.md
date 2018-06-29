Commands class constructor which you have to override. It consist (for now) of 3 vars:
 * `name` - Name of command or which text triggers this instance.
 * `info` - Information about what command does.
 * `usage` - Example usage of command.
 * `isAdmin` - boolean indicates if command can run *ONLY* predefined users
 * `requiredRoles` - List of role Ids as String which will be permitted to run command. 

### Properties
 
Also Commands class has many fields to fill with:
 * `helpDirect` - if true bot sends help message to PM instead on current channel. True by default
 * `ignoreBots` - If true bot will ignore all messages from other bots. True by default.
 * `cooldown` - in seconds if greater than 0, framework will rate limit command invocation for command for specific user

### Methods

 * `add(Command command)` - registers new [Command](https://pub.dartlang.org/documentation/nyxx/latest/discord/Command-class.html)
 * `addMany(List<Command> commands)` - register List of [Command](https://pub.dartlang.org/documentation/nyxx/latest/discord/Command-class.html)
```dart
commands.add(new PingCommand());
```
 
### Streams

From version `0.18.0` you can handle few event which can take place when dispatching command

 * `cooldownEvent` - Invoked when user hits rate limit
 * `commandNotFoundEvent` - Invoked when can't find command
 * `requiredPermissionEvent` - Invoked when user don't have permissions to run command 
 * `forAdminOnlyEvent` - Invoked when non-admin user wants to run only admin command

To make use of streams just listen to it:
```dart
var commandsListener = new discord.Commands('~~', bot)
    ..add(new TestCommand())
    ..commandNotFoundEvent.listen((m) {
      m.channel.sendMessage(content: "Command '${m.content}' not found!");
    });
```
