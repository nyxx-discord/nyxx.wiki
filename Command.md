## Command annotation

[Command](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Command-class.html) class is annotation which
is used by library to recognize commands
Constructor of subclass must define it's 3 variables:
 * `name` - Command's name
 * `aliases` - Optional aliases for command
    
```dart
@Command("ping")
class PongCommand extends CommandContext {
  // [CLASS BODY]
}
```

## Maincommand annotation

`@Maincommand()` tells framework which methods is main entry of command. When no subcommand is matching, framework
invokes main one.

```dart
@Command("ping")
class PongCommand extends CommandContext {
  @Maincommand()
  Future main() async {
    // Method body
  }
  // [CLASS BODY]
}
```

Main command inherits from [AnnotCommand](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/AnnotCommand-class.html) 
which privides some sweeties to customize command. (About this later)

## Subcommand annotation

`@Subcommand(name)` indicates methods which handles subcommand. Only `name` parameter is required, this class also 
inherits from [AnnotCommand](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/AnnotCommand-class.html) 
which privides few useful things.

## AnnotCommand

This class provides properties which can help you create command which can be uses in specific context, by specific
people and defined channels.

   - `isAdmin` - Indicates if commands is restricted to admins
   - `requiredRoles` - List of roles required to execute command
   - `requiredPermissions` -  List of required permissions to invoke command
   - `cooldown` - Cooldown for command in seconds
   - `isHidden` - Indicated if command is hidden from help
   - `guildOnly` - Indicates if command can be executed in Guild, DM or both.
   - `isNsfw` - If command is nsfw
   - `topics` - Topic of command. Can only execute this command if channel has specific topics indicated. 
        Adding to channel topic `[games, PC]` will allow to only execute commands annotated with this phrases.
        
## Remainder annotation

This annotations tells framework to collect all unmatched parmeters to `List<String>` which is type required for parmeter
annotated with this class. Useful when you don't know how long can be parameters list.

```dart
@Maincommand()
Future main(String firstArg, TextChannel secondArg, @Remainder() List<String> remainder) async {
  // Method body
}
```