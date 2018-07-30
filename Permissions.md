From version `0.23.0` permissions are `READ/WRITE` so you can set permission for 
[GuildChannel](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/GuildChannel-class.html) and 
[Role](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Role-class.html).

## Permissions class

[Permissions](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Permissions-class.html) 
class represents permissions of specific entity

## PermissionBuilder
[PermissionsBuilder](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/PermissionsBuilder-class.html) 
can be used to modify existing permissions units.

>*Example [here](https://github.com/l7ssha/nyxx/blob/development/example/commands-example.dart#L40)*

#### Editing channel permissions


```dart
await (channel as GuildChannel).editChannelPermission(
  new PermissionsBuilder()..sendMessages = true..sendTtsMessages = false, 
  new Snowflake("471349482307715102"));
```

Channel have to be casted to `GuildChannel` or one of it's subclasses.

You just creates a new `PermissionBuilder` and starts to defining your fields. Fileds where you don't specify `true|false`
will be ignored. At the end you have to provide a [Snowflake](https://pub.dartlang.org/documentation/nyxx/latest/nyxx/Snowflake-class.html) 
of editied Entity (Role id or User id)

#### Editing role permissions

Role can be also edited by `edit()` method:

```dart
await role.edit(permissions: new PermissionsBuilder()
  ..viewChannel = false);
```