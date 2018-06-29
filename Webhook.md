Webhooks are easy way to send message to channel using internet magic.

### Properties

 * `channel` - The webhook's channel, if this is accessed using a normal client and the client has that channel in it's cache.
 * `channelId` - The webhook's channel id.
 * `client` - The Client object.
 * `createdAt` - When the webhook was created;
 * `guild` - The webhook's guild, if this is accessed using a normal client and the client has that guild in it's cache.
 * `guildId` - The webhook's guild id.
 * `http` - The HTTP client.
 * `id` - The webhook's id.
 * `name` - The webhook's name.
 * `token` - The webhook's token.
 * `user` - The user, if this is accessed using a normal client.
 
 
### Methods
 
 * `delete()` - Deletes the webhook.
 * `edit({String name })` - edit webhook name.
 * `send({String content, List<Map<String, dynamic>> embeds, String username, String avatarUrl, bool tts })` - a [Message](https://pub.dartlang.org/documentation/nyxx/latest/discord/Message-class.html)  with the webhook.
    - `content` - message content
    - `embeds` - Map of message embed
    - `tts` - indicates if message is precessed by 'Text to Speak'
    - `username` - Send message with username
    - `avatarUrl` - url to avatar
    ```dart
    await channel.send(content: "Edited message");
    ```
