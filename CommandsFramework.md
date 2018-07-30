Version `0.23.0` deprecates all previous ways of handling command and introduces old, but rewritten system.
Now library features only one system of commands hadling, and it's new generation of old `MirrorsCommandFramework`.

###  How it works?

To read how barely it works read [[CommandIntroduction|CommandIntroduction]]
This Chapter will focus on more advanced topics.

## CommandFramework

`CommandsFramework` class is main point of all this. It registers commands dispatches it.

### Creating new instance

Constructor requires you to pass desired prefix for your commands and instance of [Client]().
Rest can be set up by few properties

 - `helpDirect` - Indicates if bots help message is sent to user via PM. True by default
 - `ignoreBots` - Indicator if you want to ignore all bot messages, even if messages is current command. True by default.
 - `game` - Sets default bots game

### Events 

`CommandsFramework` contains few which are used to control errors which can occur.
  - `onCommandNotFound` - Fires when invoked command dont exists in registry 
  - `onAdminOnlyError` - Invoked when non-admin user uses admin-only command.
  - `onRequiredPermissionError` - Invoked when user didn't have enough permissions. 
  - `onCooldown` Invoked when user hits command ratelimit. 
  - `onCommandExecutionFail` - Emitted when command execution fails 
  - `onWrongContext` - Emitted when command is only for DM and is invoked on Guild etc
  - `onUnauthorizedNsfwAccess` - Emitted  when nsfw command is invoked in non nsfw context;
  - `onRequiredTopicError` - Emitted when command is invoked in channel without required topic
  
### Methods

 - `add(CommandContext command)` - This methods registers new command
 - `addMany(List<CommandContext> commands)` - Registers list of commands
 - `registerLibraryCommands()` - performs search of all classes which inherits from `CommandsContext` and tries 
    to register these classes.
 - `registerServices(List<Object> services)` - register services which cannot be registered automatically 
    (constructor requires String with token etc)
 - `registerLibraryServices()` - searches current isolate for instances of `Service` classes and tries to register these
    as services.
 - `registerTypeConverters(List<TypeConverter> converters )` - register List of type converters
 
### Commands

> *More on [Command](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Command-class.html), 
[CommandContext](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/CommandContext-class.html) [[here|Command]].*

Command is creating by inheriting from 
[CommandContext](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/CommandContext-class.html) and annotating class with 
[@Command](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Command-class.html) annotation.
 - `CommandContext` provides some handy things to interact with discord API.
 - `@Command()` annotation just allow framework to do his work.
 
Command have to have specific build.
 - main method of command has to be annotated with `@Maincommand()`
 - methods of subcommands are annotated with `@Subcommand()`
 
```dart
@command.Subcommand("witam")
witam() async {
  var messages = await nextMessages(2);
  print(messages);
}
```

Methods should be async (and returns Future or Future<null>) - rest in on your way.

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
@command.Subcommand("witam")
witam(TextChannel channel) async {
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
  
  // For now converter must implement method which returns a type of converter.
  // Working on high performance fix for this
  @override
  Type getType() => Ex;

  // Logic for converting String message to your type.
  // Return null if converting isn't successful.
  @override
  Ex parse(String from, Message msg) {
    return new Ex(from);
  }
}
```

Type converter gives you additional `Message` object for converting context.