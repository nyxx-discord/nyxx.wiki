[Guild](https://pub.dartlang.org/documentation/nyxx/latest/discord/Guild-class.html) is single server in Discord's ecosystem.

### Properties
 * `AfkChannel` - The guild's afk channel ID, null if not set.
 * `afkTime` - The guild's AFK timeout.
 * `available` - Whether or not the guild is available.
 * `channels` - The guild's channels.
 * `client` - The Client object.
 * `createdAt` - A timestamp for when the guild was created.
 * `defaultChannel` - The guild's default channel.
 * `embedChannelID` - The channel ID for the guild's widget if enabled.
 * `embedEnable` - If the guild's widabled.
 * `emojis` - List of guild custom emojis
 * `icon` - The guild's icon hash.
 * `id` - The guild's ID.
 * `memberCount` - The guild's member count.
 * `members` - The guild's members.
 * `mfaLevel` - The guild's MFA level.
 * `name` - The guild's name.
 * `notificationLevel`- The guild's notification level.
 * `ownerID` - The guild owner's ID
 * `region` - The guild's voice region.
 * `roles` - The guild's roles.
 * `shard` - The shard that the guild is on.
 * `verificationLevel` - The guild's verification level.
 
### Methods
 * `ban(String id, [ int deleteMessageDays = 0 ])` - ban user by it's id.
    - `id` - [User's](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html) id
    - `deleteMessageDays` - number of days user will be banned
    ```dart
    await guild.ban("302359032612651009");
    ```
 * `changeOwner(String id)` - change guild's owner
    - `id` - [User's](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html) id
   ```dart
   await guild.changeOwner("302359032612651009");
   ```
 * `createChannel(String name, String type, { int bitrate: 64000, int userLimit: 0 })` - creates new channel based on `type`.
    - `name` - name of Channel
    - `type` - channel type. [See here](https://discordapp.com/developers/docs/resources/channel#channel-object-channel-types)
    - `bitrate` - if creating [VoiceChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/VoiceChannel-class.html) sets bitrate of channel
    - `userLimit` -  if creating [VoiceChannel](https://pub.dartlang.org/documentation/nyxx/latest/discord/VoiceChannel-class.html) sets max users
    ```dart
    var channel = await guild.createChannel("Nowy kanal", "0");
    ```   
 