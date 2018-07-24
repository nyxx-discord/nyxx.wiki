[Command](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Command-class.html) class is base class for all commands. 
Constructor of subclass must define it's 3 variables:
 * `name` - Command's name
 * `help` - Help for command
 * `usage` - example usage of command
    
```dart
class PongCommand {
    PongCommand() {
        this.name = "ping";
        this.help = "Checks if bot is connected!";
        this.usage = "!ping";
    }
    
    // [CLASS BODY]
}
```

### Properties
  * `name` - Name of command. Text which will trigger execution
  * `help` - Help string. Used to generate help message.
  * `usage` - Example usage of command.
  * `isAdmin` - True if command requires user registered as user.
  * `requiredRoles` - `List<String>` of roles required to run command.
  * `cooldown` - Cooldown for command in seconds
  * `isHidden` - True if command is hidden, and it won't be displayed in help.
  * `aliases` - `List<String>` of aliases for command. Without `prefix`.
  * `logger` - Logger instance
  * `context` - Contains context information about execution environment

### `delay()`

This command `delays` execution of command and starts waiting for another input from user. Basically it start listening for next matching command.

```dart
class EchoCommand extends command.Command {
  EchoCommand() {
    this.name = "echo";
    this.help = "Echoes bot message!";
    this.usage = "!echo <message>";
  }

  @override
  run() async {
    var mesg =
        await context.message.channel.send(content: context.message.content);
    var event = await delay(prefix: "##");

    if (event != null) print(event.message.content);
  }
}
```

Let's take a closed look.
```dart
@override
run() async {
    var mesg = await context.channel.send(content: context.message.content);
    var event = await delay(prefix: "##");

    if (event != null) print(event.message.content);
}
```

It send a new message:
```dart
var mesg = await context.message.channel.send(content: context.message.content);
```

and then delays execution which means starts waiting for another message with `prefix: "##"`.
```dart
var event = await delay(prefix: "##");
```
Next let's check if user responded for our command by null-checking `delay()` result:
```dart
if (event != null) print(event.message.content);
```

`delay()` return `Future<MessageEvent>` so make sure to await it.

#### `delay()` signature

```dart
 Future<MessageEvent> delay({String prefix: "", bool ensureUser = false});
```
    * `prefix` - matches commands with specified prefix
    * `ensureUser` - when true only matches message from original author of command invocation 

### `nextMessages()`

It takes x new messages from last messages channel. 

```dart
@command.Subcommand("witam")
witam() async {
  var messages = await nextMessages(2);
  print(messages);
}
```

#### `senMessage()` signature

```dart
nextMessages(int num, { Duration timeout: const Duration(seconds: 30) })
```
   * `num` - number of messages to get
   * `timeout` - timeout time
