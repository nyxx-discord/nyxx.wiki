### Dart version

Nyxx `>= 0.3.0` requires at least Dart 2.0 stable. Nyxx also works on latest Dart Dev.

### Create new project

Create new project by using tools in IDEs like in IntelliJ Idea, generate project by [Stagehand](https://github.com/dart-lang/stagehand)
or just cretate `.pubspec.yml` and dart file in `bot.dart` in same directory. 

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=2.0.0 <3.0.0'

dependencies:
  nyxx: "^0.3.0"
```

Then run command to get dependencies

```bash
pub get
```

### Running bot

To run bot use:

```bash
dart bin/filename.dart
```