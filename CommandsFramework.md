`CommandsFramework` allows to create commands for your bot with beautiful, declarative way.

### Commands, Modules

To create a command you have to use `Command` and `Module` annotations. They associate classes as modules 
and methods as command handlers. Nyxx allows to create modules with subcommands 
or single top-level functions as singe keyword commands.

Top-level function as single keyword command:
```dart
/// `<prefix>single`, eq: `&&single`
@Command(name: "single")
Futute<void> singleCommand(CommandContext context) async {
  await context.reply(content: "Example message");
}
```

Example of creating modules with subcommands:
```dart
@Module("lvl")
class LvlModule extends CommandContext {
  /// `<prefix>lvl add`
  @Command(name: "add") 
  Future<void> addExp() async {
    // Example of command that adds experience
  }
  
  /// `<prefix>lvl check`
  @Command(name: "check") 
  Future<void> checkExp() async {
    // Example of command that check user experience
  }
}
```

Command Modules have to extend `CommandContext` class.
This class provides many useful methods to access and gather data from API. More about [[here|CommandContext]].

### Services

Framework allows to perform dependency injection in both command method and command constructor.
To [Service](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Service-class.html)s instances
can also be injected other services (previously injected of course).

Can be registered in 2 ways (all described above): 
 - `registerServices(List<Object> services)`
 - `registerLibraryServices()`

### Type converters

Framework can inject your command parameters and automatically convert it to proper type.
If you're not happy of built-in type converters you can create your own and register it along with default.

Out of the box type converters supports:
 - int
 - double
 - String (obviously)
 - DateTime
 - TextChannel
 - User
 - GuildEmoji, UnicodeEmoji
 - Role

#### How it works?

We have command like that:
`!get channel #some-channel`

This command returns information about channel. As parameter we are taking mention of channel. 
In command handler it can be automatically converted to `TextChannel instance`.

 ```dart
@Command(name: "witam")
Future<void> exHandler(TextChannel channel) async {
  reply(content: "${channel.id} - ${channel.name}");
}
 ```
 
#### Implementing TypeConverter

```dart
// Example `service` to convert message to
class Ex {
  String gg;
  
  Ex(this.gg);
}

// Example converter
class ExConverter extends TypeConverter<Ex> {
  // Logic for converting String message to your type.
  // Return null if converting isn't successful.
  @override
  Ex parse(String from, Message msg) {
    return new Ex(from);
  }
}
```

Type converter gives you additional `Message` object for converting context.