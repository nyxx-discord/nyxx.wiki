[Sharding](https://discord.com/developers/docs/topics/gateway#sharding) allows splitting traffic of big bots.
Each shard is single connection to gateway and each shard receives new events from different guilds.

### Running bot with one shard

If you don't specify any shard information - nyxx will create number of shards that discord gateway requests, 
which will be most likely 1 for most bots. 

```dart
void main() {
  final bot = Nyxx("TOKEN", GatewayIntents.allUnprivileged);
}
```

### Forcing certain number of shards

```dart
void main() {
  final bot = Nyxx(
      Platform.environment['DISCORD_TOKEN'], 
      GatewayIntents.allUnprivileged, 
      options: ClientOptions(shardCount: 2)
  );

  bot.onMessageReceived.listen((MessageEvent e) {
    if (e.message.content == "!ping") {
      e.message.channel.send(MessageBuilder.content("Pong!"));
    }
  });
}
```

In Nyxx constructor you have to specify `options` parameter with optional sharding info. 
Now client will spawn 2 shards and each shard will receive events from different guilds.
