[User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html) class represent single User.

### Properties

 * `avatar` - The user's avatar hash.
 * `bot` - Whether or not the user is a bot.
 * `client` - The Client object.
 * `createdAt` - A timestamp of when the user was created.
 * `discriminator` - The user's discriminator.
 * `id` - The user's ID.
 * `mention` - The string to mention the user.
 * `raw` - The raw object returned by the API
 * `username` - The user's username.
 
## Methods

 * `avatarURL({String format: 'webp', int size: 128 })` - The user's avatar, represented as URL.
   - `format` - format to get avatar
   - `size` - size in pixels
   ```dart
   var url = await user.avatarURL();
   ```
 * `getChannel()` - Gets the DMChannel for the user.
   ```dart
   var dmChannel = await user.getChannel();
   ```
 * `getMessage(dynamic message)` - Gets a Message object. Only usable by bot accounts. [...]
 * `send({String content, Map embed, bool tts: false, String nonce, bool disableEveryone })` - Sends a message. [...]
 * `startTyping()` - Starts typing.
 * `startTypingLoop()` - Loops startTyping until stopTypingLoop is called.
 * `stopTypingLoop()` -Stops a typing loop if one is running.
 
 Above functions was described [[here|Message]].
