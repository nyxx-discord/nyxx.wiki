### Get Dart

To develop and run bot you will need Dart sdk
 - **Windows:**
    - [Official website](https://dart.dev/get-dart)
    - [Chocolatey](https://community.chocolatey.org/packages/dart-sdk)
 - **Linux:**
   Checkout if your distro has dart sdk in its repositories. Otherwise, you can download sdk from [Official website](https://dart.dev/get-dart)
 - **MacOS:**
   - Brew:
    ```shell
       $ brew tap dart-lang/dart
       $ brew install dart
    ```
   
### Create new project

Create new project by using tools in IDEs like in IntelliJ Idea, generate project by [Stagehand](https://github.com/dart-lang/stagehand)
or just cretate `.pubspec.yml` and dart file in `bot.dart` in same directory. 

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=2.12 <3.0.0'

dependencies:
  nyxx: "^2.0.0"
```
> Always use latest version of of nyxx from [pub](https://pub.dev/packages/nyxx)

Then run command to get dependencies

```bash
pub get
```

### Running bot

To run bot use:

```bash
dart bin/filename.dart
```

## Nyxx from git branch

Nyxx can be obtained directly from repo. This can be useful if you want for ex. test new features
or if you just want to use mainline version of nyxx.

Example pubspec: 

```yaml
name: DiscordBot
description: A sample command-line application.
version: 0.0.1

environment:
  sdk: '>=2.12 <3.0.0'

dependencies:
  nyxx:
      git:
        url: git://github.com/l7ssha/nyxx.git
        ref: dev
        path: nyxx
```

Other packages like `nyxx.commander` or `nyxx.interactions` can be installed tha way by changing path 
to their respective directory name inside repo.
