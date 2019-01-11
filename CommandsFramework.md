`CommandsFramework` allows to create commands for your bot with beautiful, declarative way.

Each properly declared method can be annotated with `Command` class. Command handler have to have `CommandContext` parameter and can declare any number of optional parameters of services or supported types to inject.

### Services

Framework allows to perform dependency injection into command handler method.
To [Service](https://pub.dartlang.org/documentation/nyxx/latest/nyxx.commands/Service-class.html) instances
can also be injected other services (which were previously registered).

Can be registered in 2 ways (all described above): 
 - `registerServices(List<Object> services)`
 - `registerLibraryServices()`

### Type converters

Framework can inject your command parameters and automatically convert it to proper type.
If you're not happy of built-in type converters you can create your own and register it along with default.

These can be injected out of the box: 
 - int, double, num
 - String (obviously)
 - DateTime
 - TextChannel
 - VoiceState, VoiceChannel (under special conditions)
 - User, Member
 - GuildEmoji, UnicodeEmoji
 - Role

#### How it works?

We have command like that:
`!get channel #some-channel`

This command returns information about channel, so as parameter we are taking mention of channel.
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