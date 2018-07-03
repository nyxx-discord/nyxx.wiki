Snowflake object replaces all `String id` things. It has seamless integration - it can be easly converted to String and provides data about things wiich implememts this id system.

`toString()` returns `id` property - actual entity id

 * `id` - Full snowflake id
 * `processId` - Internal process id
 * `sequence` - For every ID that is generated on that process, this number is incremented
 * `timestamp` - Time when id was created.
 * `workerId` - Internal worker id
