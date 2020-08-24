`CommandContext` is class from which wraps context in which command will be executed. It provides few methods and 
properties to make easy creating bots.

### `reply()`

It just is shorthand for `channel.send(..)`.

```dart
Future<void> run(CommandContext ctx, String messageContent) async {
  await reply(content: "hello!");
}
```

### `replyDelayed()`

It replies to message but after `duration` of time.

```dart
Future<void> run(CommandContext ctx, String messageContent) async {
  await ctx.replyDelayed(const Duration(seconds: 2), content: "hello!");
}
```
This message will be sent to channel after 2 seconds.

### `replyTemp()`

It replies to message immediately and removes message after specified `duration`.

```dart
Future<void> run(CommandContext ctx, String messageContent) async {
  await ctx.replyTemp(const Duration(seconds: 2), content: "hello!");
}
```

This message will be sent immediately and removed after 2 seconds.

### `awaitEmojis()`

Method listens for new reactions and returns result as `Map<Emoji, int>`. Can be used to create polling bots.

```dart
Future<void> run(CommandContext ctx, String messageContent) async {
  var message = await reply(content: "hello!");
  var result = awaitEmojis(message, const Duration(seconds: 30));
  
  result.forEach((k, v) => print("${k.name}, $v"));
}
```

### `nextMessages()`

It takes x new messages from last message channel, and returns List of these messages.

```dart
Future<void> run(CommandContext ctx) async {
  var messages = await ctx.nextMessages(2);
  print(messages);
}
```

### `getCodeBlocks()`

This method is async generator which parses codeblocks from message and returns source code as String.

```dart
Future<void> run() async {
  var codeblocks = await getCodeBlocks().toList();
}
```
