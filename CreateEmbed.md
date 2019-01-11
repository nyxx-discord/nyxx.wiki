To create embed use `EmbedBuilder` class. It contains few properties which can be filled with your data and method to assist you with creating process.

Example:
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