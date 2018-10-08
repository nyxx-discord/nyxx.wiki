### Dart version

Nyxx `>= 1.0.0` requires at least Dart 2.0 stable. Dart also works on latest Dart Dev.

### Create new project

Create new project by using embeded tools in IDEs like in IntelliJ Idea, generate project by [Stagehand]().
Or just cretate `.pubspec.yml` and dart file in `/bin/bot.dart/`. 

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=2.0.0 <3.0.0'

dependencies:
  nyxx: "^1.0.0"
```

And add it to your `.pubspec`:

```yaml
dependencies:
  nyxx: "^1.0.0"
``` 

Run command to get dependencies

```bash
pub get
```

### Running bot

To run run bot use:

```bash
dart bin/filename.dart
```