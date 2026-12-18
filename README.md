# Capacitor Android Kiosk Plugin: Kiosk Mode and Launcher

<a id="capacitor-android-kiosk"></a>

Lock an Android device into kiosk mode from your Capacitor app: hide system UI, block hardware buttons and run as the home launcher. Built for point of sale, signage and single-purpose devices.

`@capgo/capacitor-android-kiosk` is an Android-only Capacitor plugin, usable in Ionic and plain Capacitor apps. It hides system UI, blocks hardware buttons, and lets your app run as the default Android launcher; iOS and web are not supported.

<a href="https://capgo.app/?ref=plugin_android_kiosk"><img src="https://capgo.app/readme-banner.svg?repo=Cap-go/capacitor-android-kiosk" alt="Capgo - Build Capacitor apps with AI, ship updates instantly" /></a>

<div align="center">
  <p><b>Capgo</b>: push fixes to your Capacitor users in minutes, build signed iOS and Android apps without a Mac, and roll back in one click.</p>
  <h2><a href="https://capgo.app/register/?ref=plugin_android_kiosk">➡️ Get started for free</a></h2>
  <p>14-day unlimited free trial. No credit card required</p>
</div>

> 🤖 **Building with an AI coding agent?** Install [Capgo skills](https://capgo.app/skills/?ref=plugin_android_kiosk) so Claude Code, Codex, Cursor, Copilot, or Gemini CLI know how to install and use `@capgo/capacitor-android-kiosk` in your Capacitor app: `npx skills add Cap-go/capgo-skills`. Then ask your agent: *"Add @capgo/capacitor-android-kiosk to my Capacitor app and wire it up."* [Agent setup guides](https://capgo.app/agents/?ref=plugin_android_kiosk) · [Hosted MCP](https://capgo.app/docs/ai/mcp/?ref=plugin_android_kiosk)

<p align="center">
  <img src="https://raw.githubusercontent.com/Cap-go/capacitor-android-kiosk/main/assets/github-social-preview.png" alt="@capgo/capacitor-android-kiosk for Capacitor apps" width="300" />
</p>

## Built and maintained with AI

We build, improve and fix our plugins with heavy use of AI, so issues usually get fixed in under a day and pull requests get feedback the same day. A human still reviews, tests and merges 50+ pull requests daily.

- Most plugin issues get a fix pull request the same day, often within a couple of hours, and are usually resolved in one to two days.
- Every pull request goes through our AI review system, usually within minutes.
- Our AI pre-checks tests, code review, conventions and security, then a human reviews, tests and merges.
- A human, Martin, reviews, tests and merges 50+ pull requests every day.
- In the last 90 days, 95% of plugin issues were resolved.

[Learn more about how we build with AI](https://capgo.app/docs/plugins/ai-engineering/)

## Key features

- **Kiosk mode**: `enterKioskMode()` hides system UI and blocks hardware buttons, `exitKioskMode()` restores them.
- **Launcher**: `setAsLauncher()` opens home screen settings so your app can become the launcher, `isSetAsLauncher()` checks it.
- **Allowed keys**: `setAllowedKeys()` picks which hardware keys keep working in kiosk mode.
- **State check**: `isInKioskMode()` reports whether kiosk mode is active.
- **Platforms**: Android. Android only. iOS and web are not supported.

## Documentation

Read the full [Capacitor Android Kiosk plugin documentation](https://capgo.app/docs/plugins/android-kiosk/) and [getting started guide](https://capgo.app/docs/plugins/android-kiosk/getting-started/) on the Capgo docs.

<a id="compatibility"></a>

## Capacitor version compatibility

On Capacitor 8, see [Migrating from v8 to v9](#migrating-from-v8-to-v9) before you upgrade.

| Plugin version | Capacitor compatibility | Maintained |
| -------------- | ----------------------- | ---------- |
| v9.\*.\* | v9.\*.\* | ✅ |
| v8.\*.\* | v8.\*.\* | On demand |
| v7.\*.\*       | v7.\*.\*                | On demand   |
| v6.\*.\*       | v6.\*.\*                | ❌          |
| v5.\*.\*       | v5.\*.\*                | ❌          |

> **Note:** The major version of this plugin follows the major version of Capacitor. Use the version that matches your Capacitor installation (e.g., plugin v9 for Capacitor 9). Only the latest major version is actively maintained.

<a id="install"></a>

## Install the Capacitor Android Kiosk plugin

You can use our AI-Assisted Setup to install the plugin. Add the Capgo skills to your AI tool using the following command:

```bash
npx skills add https://github.com/cap-go/capacitor-skills --skill capacitor-plugins
```

Then use the following prompt:

```text
Use the `capacitor-plugins` skill from `cap-go/capacitor-skills` to install the `@capgo/capacitor-android-kiosk` plugin in my project.
```

If you prefer Manual Setup, install the plugin by running the following commands and follow the platform-specific instructions below:

```bash
npm install @capgo/capacitor-android-kiosk
npx cap sync
```

## Platform Support

This plugin is **Android-only**. For iOS kiosk mode functionality, please use the device's built-in [Guided Access](https://support.apple.com/en-us/HT202612) feature.

## Features

- **Kiosk Mode**: Hide system UI and enter immersive fullscreen mode
- **Keep-alive**: Foreground service while in kiosk; stopped when you call `exitKioskMode()`.
- **Session options**: `restoreAfterReboot` tries to opens the app again after reboot; `relaunch` + `relaunchIntervalMinutes` tries to bring the UI forward on a timer.
- **Launcher Integration**: Set your app as the device launcher/home app
- **Hardware Key Control**: Block or allow specific hardware buttons
- **Status Detection**: Check if kiosk mode is active or if app is set as launcher
- **Android 6.0+**: Supports Android API 23 through Android 15 (API 35)

## Usage

### Basic Kiosk Mode

```typescript
import { CapacitorAndroidKiosk } from '@capgo/capacitor-android-kiosk';

// Enter kiosk mode (with optional: restoreAfterReboot, relaunch, relaunchIntervalMinutes)
await CapacitorAndroidKiosk.enterKioskMode();

// Exit kiosk mode
await CapacitorAndroidKiosk.exitKioskMode();

// Check if in kiosk mode
const { isInKioskMode } = await CapacitorAndroidKiosk.isInKioskMode();
console.log('Kiosk mode active:', isInKioskMode);
```

### Launcher Functionality

For full kiosk mode functionality, you need to set your app as the device launcher:

```typescript
// Open home screen settings for user to select your app as launcher
await CapacitorAndroidKiosk.setAsLauncher();

// Check if app is set as launcher
const { isLauncher } = await CapacitorAndroidKiosk.isSetAsLauncher();
console.log('App is launcher:', isLauncher);
```

### Hardware Key Control

```typescript
// Allow only volume keys
await CapacitorAndroidKiosk.setAllowedKeys({
  volumeUp: true,
  volumeDown: true,
  back: false,
  home: false,
  recent: false
});

// Block all keys (default)
await CapacitorAndroidKiosk.setAllowedKeys({});
```

### Complete Example

```typescript
async function setupKioskMode() {
  try {
    // Check if already set as launcher
    const { isLauncher } = await CapacitorAndroidKiosk.isSetAsLauncher();

    if (!isLauncher) {
      // Prompt user to set as launcher
      await CapacitorAndroidKiosk.setAsLauncher();
      alert('Please select this app as your Home app');
      return;
    }

    // Configure allowed keys
    await CapacitorAndroidKiosk.setAllowedKeys({
      volumeUp: true,
      volumeDown: true,
      back: false,
      home: false,
      recent: false,
      power: false
    });

    // Enter kiosk mode
    await CapacitorAndroidKiosk.enterKioskMode();
    console.log('Kiosk mode activated');

  } catch (error) {
    console.error('Failed to setup kiosk mode:', error);
  }
}
```

## Migrating from v8 to v9

v9 of `@capgo/capacitor-android-kiosk` targets Capacitor 9. Update Capacitor and this plugin together, then sync the native projects:

```bash
npm install @capacitor/core@^9.0.0 @capacitor/cli@^9.0.0 @capacitor/ios@^9.0.0 @capacitor/android@^9.0.0 @capgo/capacitor-android-kiosk@^9.0.0
npx cap sync
```

Capacitor 9 needs Node.js 24+, iOS 16+ (Xcode 27) and Android minSdk 26 / compileSdk 37. Follow the official [Capacitor 9 update guide](https://capacitorjs.com/docs/updating/9-0) for the app side changes.

No plugin API was removed: the JavaScript API of v9 is the same as v8.

<a id="api"></a>

## Capacitor Android Kiosk plugin API

<docgen-index>

* [`isInKioskMode()`](#isinkioskmode)
* [`isSetAsLauncher()`](#issetaslauncher)
* [`enterKioskMode(...)`](#enterkioskmode)
* [`exitKioskMode()`](#exitkioskmode)
* [`setAsLauncher()`](#setaslauncher)
* [`setAllowedKeys(...)`](#setallowedkeys)
* [`getPluginVersion()`](#getpluginversion)
* [Interfaces](#interfaces)

</docgen-index>

<docgen-api>
<!--Update the source file JSDoc comments and rerun docgen to update the docs below-->

Capacitor Android Kiosk Plugin for controlling kiosk mode and launcher functionality.
This plugin is Android-only. For iOS kiosk mode, use the device's Guided Access feature.

### isInKioskMode()

```typescript
isInKioskMode() => Promise<{ isInKioskMode: boolean; }>
```

Checks if the app is currently running in kiosk mode.

**Returns:** <code>Promise&lt;{ isInKioskMode: boolean; }&gt;</code>

**Since:** 1.0.0

--------------------


### isSetAsLauncher()

```typescript
isSetAsLauncher() => Promise<{ isLauncher: boolean; }>
```

Checks if the app is set as the device launcher (home app).

**Returns:** <code>Promise&lt;{ isLauncher: boolean; }&gt;</code>

**Since:** 1.0.0

--------------------


### enterKioskMode(...)

```typescript
enterKioskMode(options?: EnterKioskModeOptions | undefined) => Promise<void>
```

Enters kiosk mode, hiding system UI and blocking hardware buttons.
Also starts a foreground keep-alive service so the app is less likely to be killed by the system.
The app must be set as the device launcher for this to work effectively.

| Param         | Type                                                                    | Description                                                                                                                                                              |
| ------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`options`** | <code><a href="#enterkioskmodeoptions">EnterKioskModeOptions</a></code> | Optional. On Android, an omitted `restoreAfterReboot` or `relaunch` is treated as `false`, not as the saved value. Pass each option explicitly when you want it enabled. |

**Since:** 1.0.0

--------------------


### exitKioskMode()

```typescript
exitKioskMode() => Promise<void>
```

Exits kiosk mode, restoring normal system UI and hardware button functionality.
Also stops the foreground keep-alive service started in enterKioskMode().

**Since:** 1.0.0

--------------------


### setAsLauncher()

```typescript
setAsLauncher() => Promise<void>
```

Opens the device's home screen settings to allow user to set this app as the launcher.
This is required for full kiosk mode functionality.

**Since:** 1.0.0

--------------------


### setAllowedKeys(...)

```typescript
setAllowedKeys(options: AllowedKeysOptions) => Promise<void>
```

Sets which hardware keys are allowed to function in kiosk mode.
By default, all hardware keys are blocked in kiosk mode.

| Param         | Type                                                              | Description                    |
| ------------- | ----------------------------------------------------------------- | ------------------------------ |
| **`options`** | <code><a href="#allowedkeysoptions">AllowedKeysOptions</a></code> | Configuration for allowed keys |

**Since:** 1.0.0

--------------------


### getPluginVersion()

```typescript
getPluginVersion() => Promise<{ version: string; }>
```

Get the native Capacitor plugin version.

**Returns:** <code>Promise&lt;{ version: string; }&gt;</code>

**Since:** 1.0.0

--------------------


### Interfaces


#### EnterKioskModeOptions

Optional flags for `enterKioskMode`.

| Prop                          | Type                 | Description                                                                                                                                                                                                                                                                                                                                            |
| ----------------------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`restoreAfterReboot`**      | <code>boolean</code> | After reboot, start the app so you can call `enterKioskMode()` again. Best-effort only (OEM behavior, force-stop). Defaults to `false` when omitted, which clears the saved value and any pending boot restore. Cleared when you call `exitKioskMode()`.                                                                                               |
| **`relaunch`**                | <code>boolean</code> | Periodically tries to bring the app to the foreground. Skipped while the screen is off. Often blocked from the background on some devices. Being the default launcher, relaxing battery limits, and allowing exact alarms (where required) improve odds. Defaults to `false` when omitted, which disables the relaunch watchdog and cancels its alarm. |
| **`relaunchIntervalMinutes`** | <code>number</code>  | Minutes between relaunch attempts when `relaunch` is on. Range 5 to 60; default 15.                                                                                                                                                                                                                                                                    |


#### AllowedKeysOptions

Configuration options for allowed hardware keys in kiosk mode.

| Prop             | Type                 | Description                      | Default            |
| ---------------- | -------------------- | -------------------------------- | ------------------ |
| **`volumeUp`**   | <code>boolean</code> | Allow volume up button           | <code>false</code> |
| **`volumeDown`** | <code>boolean</code> | Allow volume down button         | <code>false</code> |
| **`back`**       | <code>boolean</code> | Allow back button                | <code>false</code> |
| **`home`**       | <code>boolean</code> | Allow home button                | <code>false</code> |
| **`recent`**     | <code>boolean</code> | Allow recent apps button         | <code>false</code> |
| **`power`**      | <code>boolean</code> | Allow power button               | <code>false</code> |
| **`camera`**     | <code>boolean</code> | Allow camera button (if present) | <code>false</code> |
| **`menu`**       | <code>boolean</code> | Allow menu button (if present)   | <code>false</code> |

</docgen-api>

## Android Configuration

### 1. MainActivity Setup

To enable full hardware key blocking, you need to override `dispatchKeyEvent` in your `MainActivity.java`:

```java
import android.view.KeyEvent;
import ee.forgr.plugin.android_kiosk.CapacitorAndroidKioskPlugin;

public class MainActivity extends BridgeActivity {
    @Override
    public boolean dispatchKeyEvent(KeyEvent event) {
        // Get the kiosk plugin
        CapacitorAndroidKioskPlugin kioskPlugin = (CapacitorAndroidKioskPlugin)
            this.getBridge().getPlugin("CapacitorAndroidKiosk").getInstance();

        if (kioskPlugin != null && kioskPlugin.shouldBlockKey(event.getKeyCode())) {
            return true; // Block the key
        }

        return super.dispatchKeyEvent(event);
    }

    @Override
    public void onBackPressed() {
        // Don't call super.onBackPressed() to disable back button
        // Or call the plugin's handleOnBackPressed
    }
}
```

### 2. AndroidManifest.xml

Add launcher intent filter to make your app selectable as a launcher:

```xml
<activity
    android:name=".MainActivity"
    ...>

    <!-- Existing intent filter -->
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>

    <!-- Add this to make app selectable as launcher -->
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.HOME" />
        <category android:name="android.intent.category.DEFAULT" />
    </intent-filter>
</activity>
```

## Important Notes

1. **Launcher Requirement**: For full kiosk mode functionality (blocking home button, preventing task switching), your app must be set as the device launcher.

2. **Testing**: When testing, you can exit kiosk mode programmatically or by setting another app as the launcher.

3. **Android Versions**: The plugin uses modern Android APIs for Android 11+ and falls back to older methods for compatibility with Android 6.0+.

4. **Security**: This plugin is designed for legitimate kiosk applications. Ensure you provide users with a way to exit kiosk mode.

5. **Battery**: Kiosk mode keeps the screen on. Consider implementing your own screen timeout or brightness management.

## iOS Alternative

For iOS devices, use the built-in [Guided Access](https://support.apple.com/en-us/HT202612) feature:

1. Go to Settings > Accessibility > Guided Access
2. Turn on Guided Access
3. Set a passcode
4. Open your app
5. Triple-click the side button
6. Adjust settings and start Guided Access

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md)

## License

MIT

## Author

Martin Donadieu <martin@capgo.app>
