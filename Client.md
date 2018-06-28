[Client](https://pub.dartlang.org/documentation/nyxx/latest/discord/Client-class.html) is main class, handler for framework.

It's created by its contructor:
```dart
Client(String _token, [ClientOptions _options]);
```
 - `_token` - load token with environment variable or by reading file. Never hardcode you token.
 - `_options` - factory object to create custom bot instance
 
### Properties
 * `channels` - Map of (Id, [Channel](https://pub.dartlang.org/documentation/nyxx/latest/discord/Channel-class.html)). Complete list of channels that bot is in
 * `guilds` - Map of (Id, [Guild](https://pub.dartlang.org/documentation/nyxx/latest/discord/Guild-class.html)). Complete list of guild that bot is in.
 * `ready` - Indicates if bot is ready
 * `shards` - [Clients](https://pub.dartlang.org/documentation/nyxx/latest/discord/Client-class.html) list of internal shard
 * `uptime` - Client's uptime
 * `user` - [ClientUser](https://pub.dartlang.org/documentation/nyxx/latest/discord/ClientUser-class.html) instance of bot
 * `users` - Complete list of users bot can see. Does not always have offline users without forceFetchUsers enabled.
     As Map of (Id, [User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html)).
 * `version` - Nyxx version

### Methods
 * `destroy()` - Destroys the websocket connection, and all streams. Always call this method before terminating program. 
 * `getinvite(String code)` - gets [Invite](https://pub.dartlang.org/documentation/nyxx/latest/discord/Invite-class.html) of specified code
 * `getUser(dynamic User)` - Gets [User](https://pub.dartlang.org/documentation/nyxx/latest/discord/User-class.html) object for given user id.

## ClientOptions

ClientOptions is `factory` to create custom instance of Client.

```dart
ClientOptions({bool disableEveryone: false, bool autoShard: true, List<int> shardIds: const [0], int shardCount: 1, List<String> disabledEvents: const [], int messageCacheSize: 200, bool ignoreUncachedEvents: true, bool forceFetchMembers: false });
```
 - `disableEveryone` - Whether or not to disable @everyone and @here mentions at a global level.
 - `autoShard` - Whether or not to automatically shard the client if the default shard values are untouched.
 - `shardIds` - A list of shards for the client to run.
 - `shardCount` - The total number of shards.
 - `disabledEvents` - A list of discord formatted events to be disabled. Note: some of these events can be dangerous to disable. Ex: TYPING_START.
    For events codes [look here](https://discordapp.com/developers/docs/topics/gateway#commands-and-events-gateway-events)
 - `messageCacheSize` - The number of messages to cache for each channel.
 - `ignoreUncachedEvents` - Whether or not to skip events if their object is not cached. Ex: onMessageUpdate.
 - `forceFetchMembers` - Whether or not to force fetch all of the members the client can see. Can slow down ready times but is recommended if you rely on Message.member or the member cache. Bots only, will break userbots.