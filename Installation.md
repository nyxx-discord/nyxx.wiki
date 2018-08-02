### Dart version

Versions of nyxx <= `0.23.0` are using Dart `1.24.x`. If you wanna use older version of nyxx make supe you are using
first version of nyxx;

Versions >= `0.24.0` of nyxx are using Dart >= `2.0-dev.61`.

### Create new project

Create new project by using embeded tools in IDEs like in IntelliJ Idea, generate project by [Stagehand]().
Or just cretate `.pubspec.yml` and dart file in `/bin/bot.dart/`. 

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=1.20.1 <2.0.0'

dependencies:
  nyxx: "^0.23.0"
```

And add it to you pubspec:

```yaml
dependencies:
  nyxx: "^0.23.0"
``` 

Run command to get dependencies

```bash
pub get
```

### Running bot

To run run bot use:

```bash
dart --preview-dart-2 bin/filename.dart
```

Where `filename` is you executable file. `--preview-dart-2` allows to use new Dart2 syntax and features. 