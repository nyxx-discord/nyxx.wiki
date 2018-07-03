Nyxx has few channel-like classes:
 * [Channel](https://pub.dartlang.org/documentation/nyxx/latest/discord/Channel-class.html)
 * [DMChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/DMChannel-class.html)
 * [GroupDMChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/GroupDMChannel-class.html)
 * [GuildChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/GuildChannel-class.html)
 * [TextChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/TextChannel-class.html)
 * [VoiceChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/VoiceChannel-class.html)
 
## Channel

Main class defining channel. Rest channel-like classes inherit from this class. Repetitive methods and properties I'll leave.

### Properties
 * `client` - Instance of bot as [Client](https://pub.dartlang.org/documentation/nyxx/latest/discord/Client-class.html)
 * `createdAt` - [DateTime](https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-core/DateTime-class.html) when channel was created
 * `id` - Id of channel
 * `type` - channel type. Look [here](https://discordapp.com/developers/docs/resources/channel#channel-object-channel-types)
 
### Methods
 * `delete()` - deletes channel
    ```dart
    await channel.delete();
    ```
    
## DMChannel
Inherits from [Channel](https://pub.dartlang.org/documentation/nyxx/latest/discord/Channel-class.html). Represents channel between 2 users (private message).

### Properties
 * `lastMessageID` - The ID for the last message in the channel.
 * `messages` - [LinkedHashMap](https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-collection/LinkedHashMap-class.html) of (Id, [Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html)). Contains all sent messages in channel
 * `recipient` - [User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html) - recipient
 
### Methods
 * `getMessage()` - Gets a Message object. Only usable by bot accounts
 * `getMessages({int limit: 50, String after: null, String before: null, String around: null })` - Gets many messages. If everything is null gets 50 (as in `limit`) most recent messages
    - `limit` - Max number of messages to get
    - `after` - Id of message to get all messages after
    - `before` - Id of message to get all messages before
    - `around` - Id of message. Gets event number after and before specified message
     ```dart
        var messages = await channel.getMessages(around: message.id);
     ```
 * `send({String content, Map embed, bool tts: false, String nonce, bool disableEveryone })` - sends a new [Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html)
    - `content` - message content
    - `embed` - message embed
    - `tts` - indicates if message is precessed by 'Text to Speak'
    - `nonce` - "a nonce that can be used for optimistic message sending" ~ (Discord wiki)
    - `disableEveryone` - if true `@everyone` wont work
    ```dart
    await channel.send(content: "Edited message");
    ```
 * `startTyping()` - Starts 'typing'. It appears as '{Nick} is typing' under message input box.
    ```dart
    await channel.startTyping();
    ```
 * `startTypingLoop()` - Loops startTyping until stopTypingLoop is called. (Look below)
 * `stopTypingLoop()` - Stops a typing loop if one is running
    ```dart
    await channel.startTypingLoop();
    await channel.send(content: "Witam");
    await channel.stopTypingLoop();
    ```
 
## GroupDMChannel

Same as [Channel](https://pub.dartlang.org/documentation/nyxx/latest/discord/Channel-class.html) but if DM has many recipients.

This object has only different from [Channel](https://pub.dartlang.org/documentation/nyxx/latest/discord/Channel-class.html) one property:
 * `recipients` - Map of (Id, [User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html)) all recipients
 
### GuildChannel
Represent channel on server. It's base class for 
[VoiceChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/VoiceChannel-class.html) and
[TextChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/TextChannel-class.html).

### Properties
 * `guild` - The [Guild](https://pub.dartlang.org/documentation/nyxx/latest/discord/Guild-class.html) that the channel is in.
 * `name` - Channel's name as String
 * `positions` - The channel's position in the channel list.
 
## TextChannel
Represent text channel in guild aka server. Contains all tools to manipulate channel and messages.

### Properties
 * `lastMessageID` - The ID for the last message in the channel.
 * `messages` - [LinkedHashMap](https://api.dartlang.org/dev/2.0.0-dev.63.0/dart-collection/LinkedHashMap-class.html) of (Id, [Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html)). Contains all sent messages in channel
 * `mention` - Channel's mention string
 * `topic` - Channel's topic
 
### Methods
 - `bulkRemoveMessages(List<String> messagesIds)` - bulk removes many messages. `messagesIds` are list of messages to delete;
    ```dart
    var messages = await channel.getMessages(around: message.id);
    await channel.bulkRemoveMessages(messages.keys.toList());
    ```
 - `createInvite({int maxAge: 0, int maxUses: 0, bool temporary: false, bool unique: false })` - creates invite for channel.
    - `maxAge` - max age of invite. In days.
    - `maxUses` - max number of uses of invite
    - `temporary` - indicates if invite will expire in 24h
    - `unique` - makes sure that invite is unique for channel
    ```dart
    await channel.createInvite(maxAge: 10, unique: true);
    ```
 - `createWebhook(String name)` - creates new [Webhook](https://pub.dartlang.org/documentation/nyxx/latest/discord/Webhook-class.html) with given name
    ```dart
    await channel.createWebhook("Noice");
    ```
 - `edit({String name: null, String topic: null, int position: null })` - edits basic channel properties
    - `name` - channel's name
    - `topic` - topis of channel
    - `position` - position in channels hierarchy
    ```dart
    await channel.edit(name: "New name");
    ```
 - `getChannelInvites()` - Map of (Id, [Invite](https://pub.dartlang.org/documentation/nyxx/latest/discord/Invite-class.html)). Returns all channel's invites.
    ```dart
    var invites = channel.getChannelInvites();
    ```  
 * `getMessage(dynamic message)` - gets message with specified id
 * `getMessages({int limit: 50, String after: null, String before: null, String around: null })` - Gets many messages. If everything is null gets 50 (as in `limit`) most recent messages
    - `limit` - Max number of messages to get
    - `after` - Id of message to get all messages after
    - `before` - Id of message to get all messages before
    - `around` - Id of message. Gets event number after and before specified message
     ```dart
     var messages = await channel.getMessages(around: message.id);
     ```
 * `getPinnedMessages()` - returns Map of (Id, [Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html)) pinned messages
    ```dart
    var pinnedMessages = await channel.getPinnedMessages();
    ```
 * `getWebhooks()` - returns Map of (Id, [Webhook](https://pub.dartlang.org/documentation/nyxx/latest/discord/Webhook-class.html)) of webhooks attached to [Channel](https://pub.dartlang.org/documentation/nyxx/latest/discord/Channel-class.html)
 * `send({String content, Map embed, bool tts: false, String nonce, bool disableEveryone })` - sends a new [Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html)
    - `content` - message content
    - `embed` - message embed
    - `tts` - indicates if message is precessed by 'Text to Speak'
    - `nonce` - "a nonce that can be used for optimistic message sending" ~ (Discord wiki)
    - `disableEveryone` - if true `@everyone` wont work
    ```dart
    await channel.send(content: "Edited message");
    ```
 * `startTyping()` - Starts 'typing'. It appears as '{Nick} is typing' under message input box.
    ```dart
    await channel.startTyping();
    ```
 * `startTypingLoop()` - Loops startTyping until stopTypingLoop is called. (Look below)
 * `stopTypingLoop()` - Stops a typing loop if one is running
    ```dart
    await channel.startTypingLoop();
    await channel.send(content: "Witam");
    await channel.stopTypingLoop();
    ```
* `sendFile(List<String> filepaths, { String content: "", EmbedBuilder embed: null })` - sends files from `filepaths` to channel. Files alone are sent as is. In embed to reference to file use `{filename}` and file will be included.

## VoiceChannel

Represents [Guilds](https://pub.dartlang.org/documentation/nyxx/latest/discord/Guild-class.html) VoiceChannel. Inherits from  [GuildChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/GuildChannel-class.html).

### Properties
 * `bitrate` - The channel's bitrate.
 * `userLimit` - The channel's user limit.
 
### Methods
 * `edit({String name: null, int bitrate: null, int position: null, int userLimit: null })` - edits channel
    - `name` - Channel's name
    - `bitrate` - Channel's bitrate
    - `position` - Channel's position
    - `userLimit` - The channel's user limit.
    
