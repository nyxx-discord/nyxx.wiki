CommandFramework is feature added in fork. It wraps around messageCreate event and automatically parses message and dispatches to best matching method. 

>*Note: Commands framework are currently in beta. It's working, but further feedback is needed.*

## Setup

All you had to do is create [`Client`](https://l7ssha.pl/nyxx/discord/Client-class.html) normally and pass client to new instance of [`Commands`](https://l7ssha.pl/nyxx/discord/Commands-class.html).

```dart
discord.Client bot =
new discord.Client(Platform.environment['DISCORD_TOKEN']);

var commands = new discord.Commands('!', bot);
```

Now you have to register some commands. Create commands by overriding [`Command`](https://l7ssha.pl/nyxx/discord/Command-class.html) class.

```dart
class PongCommand extends discord.Command {
  PongCommand() : super("ping", "Checks if bot is connected!", "!ping");

  @override
  run(discord.Message message) async {
    await message.channel.sendMessage(content: "Pong!");
  }
}
```

Command class constructor which you have to override. It consist (for now) of 3 vars:
 * name - Name of command or which text triggers this instance.
 * info - Information about what command does.
 * usage - Example usage of command.
 * isAdmin - boolean indicates if command can run *ONLY* predefined users
 * requiredRoles - List of role Ids as String which will be permitted to run command. 
 
Also `Commands` class has many fields to fill with:
 * `helpDirect` - if true bot sends help message to PM instead on current channel. True by default
 * 'few Streams' - handles command dispatch events
 * `ignoreBots` - If true bot will ignore all messages from other bots. True by default.
 * `cooldown` - in seconds if greater than 0, framework will rate limit command invocation for command for specific user
 
>*Note: Overriding a class isn't best way to achieve this - creating commands with lambdas is in WIP stage.*
 
When you're done with creating commands you can register these in handler:

```dart
commands.add(new PongCommand();

//or using list of commands

commands.addMany([new PongCommand(), ...]);
```

Now you're ready to rock!


### EventHandler - handler dispatch events

From version `0.18.0` you can handle few event which can take place when dispatching command

```dart
StreamController<Message> _cooldownEventController; /// Invoked when user hits rate limit
StreamController<Message> _commandNotFoundEventController; /// Invoked when can't find command
StreamController<Message> _requiredPermissionEventController; /// Invoked when user don't have permissions to run command 
StreamController<Message> _forAdminOnlyEventController; /// Invoked when non-admin user wants to run only admin command
``` 

To make use of streams just listen to it:
```dart
var commandsListener = new discord.Commands('~~', bot)
    ..add(new TestCommand())
    ..commandNotFoundEvent.listen((m) {
      m.channel.sendMessage(content: "Command '${m.content}' not found!");
    });
```