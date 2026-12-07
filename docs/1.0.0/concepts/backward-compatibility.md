# Backward compatibility

https://docs.serverpod.dev/1.0.0/concepts/backward-compatibility

This is documentation for Serverpod 1.0.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/framework.md).

As your app evolves, features will be added or changed. However, your users may still use older versions of the app as not everyone will update to the latest version and automatic updates through the app stores take time. Therefore it may be essential to make updates to your server compatible with older app versions.

Following a simple set of rules, your server will stay compatible with older app versions:

1. **Avoid changing parameter names in endpoint methods.** In the REST API Serverpod generates, the parameters are passed by name. This means that changing the parameter names of the endpoint methods will break backward compatibility.
2. **Do not delete endpoint methods or change their signature.** Instead, add new methods if you must pass another set of parameters. Technically, you can add new named parameters if they are not required, but creating a new method may still feel cleaner.
3. **Avoid changing or removing fields and types in the serialized classes.** However, you are free to add new fields as long as they are nullable.

:::info

If you are changing serialized objects with bindings to a database table, you will need to update the database structure manually. Future versions of Serverpod will assist with database migrations.

:::
