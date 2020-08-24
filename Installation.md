## Stable

### Create new project

Create new project by using tools in IDEs like in IntelliJ Idea, generate project by [Stagehand](https://github.com/dart-lang/stagehand)
or just cretate `.pubspec.yml` and dart file in `bot.dart` in same directory. 

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=2.9.0 <3.0.0'

dependencies:
  nyxx: "^1.0.0"
```

Then run command to get dependencies

```bash
pub get
```

### Running bot

To run bot use:

```bash
dart --enable-experiment=non-nullable --no-null-safety bin/filename.dart
```

## Latest release from git

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=2.9.0 <3.0.0'

dependencies:
  nyxx:
      git:
        url: git://github.com/l7ssha/nyxx.git
        ref: development
        path: nyxx
```