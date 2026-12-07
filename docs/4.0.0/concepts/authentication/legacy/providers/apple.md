# Apple sign-in

https://docs.serverpod.dev/4.0.0/concepts/authentication/legacy/providers/apple

This is documentation for Serverpod 4.0.0, which is no longer actively maintained. For up-to-date documentation, see the [latest version (4.2.0)](https://docs.serverpod.dev/concepts/authentication/legacy/providers/apple.md).

:::info
This page documents the legacy `serverpod_auth` module. To move an existing app to the current authentication framework, see [Migrate from legacy auth](https://docs.serverpod.dev/4.0.0/upgrading/migrate-from-legacy-auth.md).
:::

Sign-in with Apple, requires that you have a subscription to the [Apple developer program](https://developer.apple.com/programs/), even if you only want to test the feature in development mode.

A comprehensive tutorial covering Sign in with Apple is available [here](https://medium.com/serverpod/integrating-apple-sign-in-with-serverpod-authentication-part-3-f5a49d006800).

:::note
Right now, we have official support for iOS and MacOS for Sign in with Apple.
:::

:::caution
You need to install the auth module before you continue, see [Setup](https://docs.serverpod.dev/4.0.0/concepts/authentication/legacy/setup.md).
:::

## Server-side configuration

Set `appleClientIds` on `AuthConfig` to the client identifiers your server accepts Sign in with Apple tokens for: your app's bundle IDs and any services IDs. Sign in with Apple is disabled until this is set, so every sign-in request fails.

```dart
auth.AuthConfig.set(auth.AuthConfig(
  appleClientIds: {'com.example.myapp'},
));
```

If you already call `AuthConfig.set`, add `appleClientIds` to that call, because `set` replaces the whole configuration. See [Setup](https://docs.serverpod.dev/4.0.0/concepts/authentication/legacy/setup.md) for where to set `AuthConfig`.

## Client-side configuration

Add the dependency to your `pubspec.yaml` in your flutter project.

```yaml
dependencies:
  ...
  serverpod_auth_apple_flutter: 4.0.0
```

### Config

Enable the sign-in with Apple capability in your Xcode project, this is the same type of configuration for your iOS and MacOS projects respectively.

![Add capabilities](https://docs.serverpod.dev/img/authentication/providers/apple/1-xcode-add.png)

![Sign in with Apple](https://docs.serverpod.dev/img/authentication/providers/apple/2-xcode-sign-in-with-apple.png)

### Sign in button

`serverpod_auth_apple_flutter` package comes with the widget `SignInWithAppleButton` that renders a nice Sign in with Apple button and triggers the native sign-in UI.

```dart
import 'package:serverpod_auth_apple_flutter/serverpod_auth_apple_flutter.dart';

SignInWithAppleButton(
  caller: client.modules.auth,
);
```

The SignInWithAppleButton widget takes a caller parameter that you pass in the authentication module from your Serverpod client, in this case, client.modules.auth.

![Sign-in button](https://docs.serverpod.dev/img/authentication/providers/apple/3-button.png)

## Extra

The `serverpod_auth_apple_flutter` implements the sign-in logic using [sign\_in\_with\_apple](https://pub.dev/packages/sign_in_with_apple). The documentation for this package should in most cases also apply to the Serverpod integration.

*Note that Sign in with Apple may not work on some versions of the Simulator (iOS 13.5 works). This issue doesn't affect real devices.*
