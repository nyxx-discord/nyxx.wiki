Embeds are super-fine way to crete structured messages. Embeds can fit images, fields, footers.

From version `0.19.0` Nyxx support Embeds and provides easy way to create and handle them.

## Creating embeds

Embeds can contain many fields, every field can be fully customized, moreover everything is made as easy as possible.

Basic creating of embed looks like this. Every particular element will be discussed in later chapters.
```dart
var footer = new nyxx.EmbedFooterBuilder()
  ..text = "Stopka";

var author = new nyxx.EmbedAuthorBuilder()
  ..name = "l7ssha"
  ..iconUrl = e.message.author.avatarURL();

var embed = new nyxx.EmbedBuilder("Witam")
  ..footer = footer
  ..author = author
  ..addField(name: "Witam", value: "Elo");

await channel.send(content: "Siema", embed: embed);
```

Example consist of [EmbedFooterBuilder](https://pub.dartlang.org/documentation/nyxx/latest/discord/EmbedFooter-class.html),
[EmbedAuthorBuilder](https://pub.dartlang.org/documentation/nyxx/latest/discord/EmbedAuthorBuilder-class.html),
[EmbedBuilder](https://pub.dartlang.org/documentation/nyxx/latest/discord/EmbedBuilder-class.html).

### EmbedBuilder

Base class with bootstraps embed with all other elements

#### Properties
 * `author` - Author of embed
 * `color` - Color code of the embed
 * `description` - Embed description.
 * `footer` - Embed Footer
 * `imageUrl` - Image Url
 * `provider` - Author aka provider
 * `thumbnailUrl` - Thumbnail Url
 * `timestamp` - Timestamp of embed content
 * `title` - Embed title
 * `type` - Embed type
 * `url` - Url of Embed
 * `videoUrl` - Video url
 
#### Methods
 * `addField({String name, String value, bool inline: false })` - Add fields to embed
    - `name` - embeds name aka title
    - `value` - embeds value aka content
    - `inline` - sets fields to be inline in context of other fields
 * `addFieldBuilder(EmbedFieldBuilder field)` - same as above, but accepts [EmbedAuthorBuilder](https://pub.dartlang.org/documentation/nyxx/latest/discord/EmbedAuthorBuilder-class.html)

### EmbedAuthorBuilder

Creates Author field of an embed - it's bar at first row of embed

 * `iconUrl` - Author icon url
 * `name` - Author name
 * `url` - Author url

### EmbedFieldBuilder

Created single instance of embed field which can be used in EmbedBuilder to create embed.

 * `content` - Field content
 * `inline` - Whether or not this field should display inline
 * `name` - Field name/title
 
### EmbedFooterBuilder
Creates embed's footer. It's at bottom of embed. Can thumbnails.

 * `iconUrl` - Url of footer icon. Supports only http(s) for now
 * `text` - Footer text
 
### EmbedProviderBuilder
 * `name` - Name of provider
 * `url` - Url of provider

## Attaching custom files to embed fileds

When you want send file and attach it to embed you have to use `sendFile()` method from [MessagChannel](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Message-class.html).
 
When referencing in embed to file surround file name with `{}` like in example:
 ```dart
 var embed = new EmbedBuilder("Title")
   ..thumbnail = "{kitten.png}";
 
 var msg = channel.sendFile(["kitten.png"], embed: embed)
 ```
File name in `{}` will be expanded to proper format and file will be included and displayed in embed.
