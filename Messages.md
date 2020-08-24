## Send message in channel

If you have object of `ITextChannel` you can send message and/or embed within that channel.
To do that use `send()` method:

```dart
final ITextChannel channel;

channel.send(content: "This is example message");
```

Either `content`, `embed` or `messageBuilder` need to be supplied in order to send a message properly.

## Send message to user

To send a message to an user you have to call `send()` method on `User` object.

```dart
final User user;

user.send(content: "Hey, this will send message to user.");
```

Alternatively you can search for user's `DMChannel` in cache:

```dart
final channel = client.channels.findOne((c) => c is DMChannel && c.recipient == 123);

channel.send(content: "Hey, this will be sent in dm channel also");
``` 


Or use `dmChannel` property of `User` object.

```dart
user.dmChannel.send(content: "This is another message sent in dm!");
```

## Send embed

### Creating new embed

New embeds can be created using `EmbedBuilder` class and then sent same as plain message would be send:

```dart
final embed = EmbedBuilder()
    ..title = "Output"
    ..description = output.toString()
    ..addField(name: "Output type", content: output.runtimeType.toString())
    ..footer = footer;

channel.send(embed: embed);
```

### Using existing embed from received message

Another way of constructing embeds is reusing existing one sent in another message: 

```dart
// Taking first embed from message object and converting it to EmbedBuilder.
final embedBuilder = message.embeds.first.toBuilder();

// Replacing content of field with given name. 
embedBuilder.replaceField(name: "test", content: "Jednak nie test");

// Sending back modified embed
channel.send(embed: embedBuilder);
```

## Further example

```dart
var embed = EmbedBuilder()
  ..title = "title ~~(did you know you can have markdown here too?)~~"
  ..description = "this supports [named links](https://discordapp.com) on top of the previously shown subset of markdown. ```\nyes, even code blocks```"
  ..url = "https://discordapp.com"
  ..color = DiscordColor.fromInt(13369286)
  ..timestamp = DateTime.parse("2019-01-11T13:04:07.042Z")
  ..addFooter((footer) {
    footer.iconUrl = "https://cdn.discordapp.com/embed/avatars/0.png";
    footer.text = "footer text";
  })
  ..thumbnailUrl = "https://cdn.discordapp.com/embed/avatars/0.png"
  ..imageUrl = "https://cdn.discordapp.com/embed/avatars/0.png"
  ..addAuthor((author) {
    author.iconUrl = "https://cdn.discordapp.com/embed/avatars/0.png";
    author.name = "author name";
    author.url = "https://discordapp.com";
  })
  ..addField(name: "🤔", content: "some of these properties have certain limits...", inline: false)
  ..addField(name: "😱", content: "try exceeding some of them!", inline: false)
  ..addField(name: "🙄", content: "an informative error should show up, and this view will remain as-is until all issues are fixed", inline: false)
  ..addField(name: "<:thonkang:219069250692841473>", content: "these last two", inline: true)
  ..addField(name: "<:thonkang:219069250692841473>", content: "are inline fields", inline: true);

// Send embed via appropriate method: ISend#send or CommandContext#reply
await channel.send(content: "this `supports` __a__ **subset** *of* ~~markdown~~ 😃 ```js\nfunction foo(bar) {\n  console.log(bar);\n}\n\nfoo(1);```", embed: embed);
```