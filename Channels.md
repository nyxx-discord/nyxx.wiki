## Manipulating channels

### Editing its properties

To modify channels properties use `edit()` method on `GuildTextChannel` mixin:

```dart
// Edit channels name and topic at the same time
channel.edit(name: "Thats new name", topic: "Thats new topic");
```

### Editing permission overrides

To add new permission override use `editChannelPermissionOverrides` method on `IGuildChannel` object.

```dart
final IGuildChannel channel;

final permissionBuilder = PermissionOverrideBuilder("role", 123)
                            ..manageChannels = true
                            ..addReactions = false;

channel.editChannelPermissionOverrides(permissionBuilder);
```

### Creating invites

To create channel invite use `createInvite()` method on `IGuild` instance.
This method allows to specify all possible modifications of invite like `max age`, `max uses`, etc.

```dart
final IGuildChannel channel;

final invite = await channel.createInvite(maxAge: 30, maxUses: 5);
```

### Creating new channel

To create new channel you will need instance of `Guild` object. At lest name and channel type need to be supplied.

```dart
final IGuild guild;

final channel = await guild.createChannel("New name", ChannelType.text);
```