### Send emoji

Use emoji directly:
```dart
channel.send(content: "Hi! 😃");
```
or use discord's 'tag' for emoji:

```dart
channel.send(content: "Hi! :smiley:");
```

### React with emoji
Adding unicode reactions is only possible by using the “real” reaction. It doesn’t support tags like `:smiley:`

To react with emoji you have to pass Emoji instance. Which can be achieved wih both `UnicodeEmoji` or `GuildEmoji`: 
```dart
message.createReaction(UnicodeEmoji('😃'));
```


