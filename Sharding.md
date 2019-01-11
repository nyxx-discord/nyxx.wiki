[Sharding]() allows to split traffic of big bots.
Starting with nyxx version `0.3.0` each istance of client is one shard - sharding is achieved with creating many bot instances. Every shard can be spawned in same script on started on completely different computer.

### Starting bot with one shard

If you don't specify any shard informations nyxx will create only one shard within current process.

```dart 
var bot = Nyxx(Platform.environment['DISCORD_TOKEN']);
```

### Specify client shard

```dart
void main() {
  var bot = Nyxx(Platform.environment['DISCORD_TOKEN'],
    options: ClientOptions(shardIndex: 0, shardCount: 2));

  bot.onMessageReceived.listen((MessageEvent e) {
    if (e.message.content == "!ping") {
      e.message.channel.send(content: "Pong!");
    }
  });
}
```

In Nyxx constructor you have to specify `options` parameter with optional sharding info. Script above will start client as first shard of 2 shards in total. In another script replace `shardindex` with 1 and same shardCount, and second client will behave as second shard.