[Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html) is most common object in nyxx.

### Properties

* `attachments` - Map of (Id, [Attachment](https://pub.dartlang.org/documentation/nyxx/latest/discord/Attachment-class.html))
* `author` - Author of message as [User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html) instance
* `channel` - Channel in which message was sent
* `client` - Instance of bot as [Client](https://pub.dartlang.org/documentation/nyxx/latest/discord/Client-class.html)
* `content` - Contents of message
* `createdAt` - [DateTime](https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-core/DateTime-class.html) when message was created
* `editedTimestamp` - [DateTime](https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-core/DateTime-class.html) when message was last edited
* `embeds` - Map of (Embed Title, [Embed](https://pub.dartlang.org/documentation/nyxx/latest/discord/Embed-class.html))
* `guild` - Messages [Guild](https://pub.dartlang.org/documentation/nyxx/latest/discord/Guild-class.html) where message was sent
* `id` - Id of message
* `member` - The message's author in a [Member](https://pub.dartlang.org/documentation/nyxx/latest/discord/Member-class.html) form. Very rarely can be null if forceFetchMembers is disabled.
* `mentionEveryone` - Whether or @everyone was mentioned in the message.
* `mentions` - Map of (Id, [User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html)). Contains all mentions in message.
* `nonce` - The message's nonce, null if not set.
* `pinned` - Whether or not the message is pinned.
* `reactions` - List of message's [Reactions](https://pub.dartlang.org/documentation/nyxx/latest/discord/Reaction-class.html)
* `roleMentions` - Map of (Id, [Role](https://pub.dartlang.org/documentation/nyxx/latest/discord/Role-class.html)) A list of IDs for the [Role](https://pub.dartlang.org/documentation/nyxx/latest/discord/Role-class.html) mentions in the message.
* `timestamp` - [DateTime](https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-core/DateTime-class.html) when message was created
* `tss` - Whether or not the message was sent with TTS enabled

### Methods

* `delete()`  - deletes given message
    ```dart
    var msg = await channel.send(content: "Message");
    await msg.delete();
    ```
* `deleteAllReactions()` - deletes all reactions of message
    ```dart
    await msg.deleteAllReactions();
    ```
* `deleteReaction(String emoji)` - deletes given reaction. `emoji` is emoji name, eg: `:heart:`
    ```dart
    await msg.deleteReaction(":heart:");
    ```
* `deleteUserReaction(String emoji, String userId)` - as above, but removes emoji of specifed user in `userId`
    ```dart
    await msg.deleteReaction(":heart:", "302359032612651009");
    ```
* `edit({String content, Map embed, bool tts: false, String nonce, bool disableEveryone })` - edits message. 
    You can override all message settings.
    - `content` - message content
    - `embed` - message embed
    - `tts` - idicates if message is precessed by 'Text to Speak'
    - `nonce` - "a nonce that can be used for optimistic message sending" ~ (Discord wiki)
    - `disableEveryone` - if true `@everyone` wont work
    ```dart
    await msg.edit(content: "Edited message", tts: false);
    ```
* `pinMessage()` - pins message in given channel
    ```dart
    await msg.pinMessage();
    ```
* `unpinMessage()` - unpins message in given channel
    ```dart
    await msg.unpinMessage();
    ```