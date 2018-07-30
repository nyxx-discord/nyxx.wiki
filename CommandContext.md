[CommandContext](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/CommandContext-class.html) (previously `Command`) is class from which all commands must inherit. It provides few methods and 
properties to make easy creating bots.

### Properties
  - `channel` - Channel from where message come from
  - `author` - Author of message
  - `message` - Message that was sen
  - `guild` - Guild in which message was sent
  - `logger` - Logger for instance of command
  
Each field is filled by new commmand dispatch and contains information about execution context.

### Creating help for module

`CommandContext` now specifies `void getHelp(bool isAdmin, StringBuffer buffer)` method which is empty by default.
You can override this method to create help for your command class/module

```dart
@override
void getHelp(bool isAdmin, StringBuffer buffer) {
  buffer.writeln("* alias, aaa - Reply with given name");
  buffer.writeln("\t Usage: ![alias, aaa] <name>");
  buffer.writeln("\t - witam - Gets next 2 messages");
  buffer.writeln("\t - channel - returns id of channel");
}
```

### `reply()`

It just is shorthand for `channel.send(..)`.

```dart
@Maincommand
Future run() async {
  await reply(content: "hello!");
}
```

### `replyDelayed()`

It replies to message but after `duration` of time.

```dart
@Maincommand
Future run() async {
  await replyDelayed(const Duration(seconds: 2), content: "hello!");
}
```
This message will be sent to channel after 2 seconds.

### `replyTemp()`

It replies to message immediately and removes message after specified `duration`.

```dart
@Maincommand
Future run() async {
  await replyTemp(const Duration(seconds: 2), content: "hello!");
}
```

This message will be sent immediately and removed after 2 seconds.

### `collectEmojis()`

Method listens for new reactions and returns result as `Map<Emoji, int>`. Can be used to create polling bots.


```dart
@Maincommand
Future run() async {
  var message = await reply(content: "hello!");
  var result = collectEmojis(message, const Duration(seconds: 30));
  
  result.forEach((k, v) => print("${k.name}, $v"));
}
```

#### signature

```dart
Future<Map<Emoji, int>> collectEmojis(Message msg, Duration duration)
```
    * `msg` - message from collect emojis
    * `duration` - duration of emojis collecting

### `nextMessage()`

This command waits for additional messages/interaction from user. Basically it start listening for next matching command.

```dart
@Command("echo")
class EchoCommand extends command.Command {
  @Maincommand
  Future run() async {
    var mesg =
        await reply(content: message.content);
    var event = await nextMessage(prefix: "##");

    if (event != null) print(event.message.content);
  }
}
```

`nextMessage()` return `Future<MessageEvent>` so make sure to await it and extract message.

#### signature

```dart
 Future<MessageEvent> nextMessage({String prefix: "", bool ensureUser: false, Duration duration: const Duration(seconds: 2)});
```
    * `prefix` - matches commands with specified prefix
    * `ensureUser` - when true only matches message from original author of command invocation
    * `duration` - duration to wait for next message.

### `nextMessages()`

It takes x new messages from last message channel, and returns List of these messages.

```dart
@command.Subcommand("witam")
Future witam() async {
  var messages = await nextMessages(2);
  print(messages);
}
```

####  signature

```dart
nextMessages(int num, { Duration timeout: const Duration(seconds: 30) })
```
   * `num` - number of messages to get
   * `timeout` - timeout time
