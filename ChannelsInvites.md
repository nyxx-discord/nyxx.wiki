## Create channel in guild

To create channel use `Guild#createChannel` method.

```dart
var newChannel = await guild.createChannel("Super duper channel", ChannelType.text);
```
Code above create new text channel witj name 'Super duper channel'.

## Create invite to channel

Creating new invites can be achieved with `GuildChannel#createInvite` method. `GuildChannel` is supertype for `VoiceChannel` and `TextChannel`.

```dart
var invite = await channel.createInvite(maxUses: 10, temporary: true)
```

Code above creates temporary invite with 10 max uses.