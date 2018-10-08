`CommandContext` is class from which all commands must inherit. It provides few methods and 
properties to make easy creating bots.

### `reply()`

It just is shorthand for `channel.send(..)`.

```dart
@Command()
Future<void> run() async {
  await reply(content: "hello!");
}
```

### `replyDelayed()`

It replies to message but after `duration` of time.

```dart
@Command()
Future<> run() async {
  await replyDelayed(const Duration(seconds: 2), content: "hello!");
}
```
This message will be sent to channel after 2 seconds.

### `replyTemp()`

It replies to message immediately and removes message after specified `duration`.

```dart
@Command()
Future<void> run() async {
  await replyTemp(const Duration(seconds: 2), content: "hello!");
}
```

This message will be sent immediately and removed after 2 seconds.

### `collectEmojis()`

Method listens for new reactions and returns result as `Map<Emoji, int>`. Can be used to create polling bots.


```dart
@Command()
Future<void> run() async {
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

This method command waits for additional messages/interaction from user. Basically it start listening for next matching command.

```dart
@Command("echo")
class EchoCommand extends command.Command {
  @Command()
  Future<void> run() async {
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
@Command(name: "witam")
Future<void> witam() async {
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

### `getCodeBlocks()`

This method is async generator which parses codeblocks from message and returns source code as String.

```dart
@Command(name: "witam")
Future<void> witam() async {
  var codeblocks = await getCodeBlocks().toList();
}
```

####  signature

```dart
Stream<String> getCodeBlocks() async*
```