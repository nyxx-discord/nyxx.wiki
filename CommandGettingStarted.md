`Nyxx 1.0.0` comes with rewritten brand-new command framework called `Commander`. It's more lightweight, more performant
command companion. It doesn't use `dart:mirrors` and anything like that.

### Getting started

To get started with commander you have to create instance of commander and register commands.
Commander requires to specify prefix string or callback which will return prefix and `Nyxx` instance.

```dart
main() {
  final bot = Nyxx("<TOKEN>");

  // Creating instance of commander
  final commander = Commander(bot, prefix: "test>");
}
```

Next you have to register commands. Registering commands requires callback and command name:

```dart
main() {
  final bot = Nyxx("<TOKEN>");

  // Creating instance of commander
  final commander = Commander(bot, prefix: "test>");

  commander.registerCommand("echo", echoCommand);
}

Future<void> echoCommand(CommandContext ctx, String messageContent) {
  await ctx.reply(content: messageContent);
}
```

> Note: You can use `..` cascade operator to register multiple commands in more elegant way:

```dart
final commander = Commander(bot, prefix: "test>")
  ..registerCommand("echo", echoCommand)
  ..registerCommand("another", anotherCommand);
```

### Invoking code before and after executing command

Framework allows to run code before and after executing command - you can do that with `beforeHandler` and `afterHandler`.
It's configurable per command and globally per command framework instance - callback will be run with all commands.

```dart
Future<void> globalBeforeCallback(CommandContext ctx) {
  print("I'm running before any command!");
}

Future<void> commandAfterCallback(CommandContext ctx) {
  print("I'm running before command command!");
}

main() {
  final bot = Nyxx("<TOKEN>");

  // Creating instance of commander
  final commander = Commander(bot, prefix: "test>", beforeHandler: globalBeforeCallback)
    ..registerCommand("echo", echoCommand, afterHandler: commandAfterCallback);
}

Future<void> echoCommand(CommandContext ctx, String messageContent) {
  await ctx.reply(content: messageContent);
}
```

### Setting different prefixes for different guilds

Commander accepts prefix string for commands or callback which result will be later used to match against message content as prefix.
If callback returns null as a result command won't be executed.

```dart
main() {
  final bot = Nyxx("<TOKEN>");

  // Creating instance of commander
  final commander = Commander(bot, prefix: "test>");
}

FutureOr<String?> prefixHandler(Message message) {
  if (message.content.contains("MARIO")) {
    return null;
  }

  return "!";
}
```