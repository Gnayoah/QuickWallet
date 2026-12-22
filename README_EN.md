# QuickWallet

[简体中文](README.md) | English

QuickWallet is an LSPosed module for HyperOS 4 that replaces the double-press power button shortcut with Google Wallet.

By default, HyperOS only allows the double-press power button shortcut to launch the camera or Xiaomi Wallet. With QuickWallet, you can open the Google Wallet payment cards screen directly by double-pressing the power button, without navigating through the app's home screen.

It works when the screen is on, off, or locked.

## Features

- **Direct access to payment cards**: Opens the Google Wallet payment cards screen directly, without additional navigation.
- **Lock screen support**: Allows the payment screen to appear over the lock screen. Actual payments still follow Google Wallet's authentication requirements.
- **Duplicate launch prevention**: Uses an 800ms cooldown to prevent multiple Hooks from launching Google Wallet simultaneously.
- **Lightweight design**: Requires no additional permissions, standalone interface, or background service. The APK is approximately 20 KB.

## Screenshot
<img width="250" alt="QuickWallet Screenshot" src="https://github.com/user-attachments/assets/6152adb9-2ea7-454f-89ee-64e6cf8f2d5b" />

## Technical Implementation

QuickWallet primarily Hooks methods related to power button shortcuts within `system_server` to override their default behavior.

| Hook Target | Function |
| --- | --- |
| `MiuiSingleKeyRule` / `PowerKeyRule` | Intercepts `getFunction("double_click_power_key")` to modify the double-press power button shortcut |
| `ShortCutActionsUtils.launchDefaultWallet` | Intercepts the default wallet launch method and redirects it to Google Wallet |
| `ActivityRecord.canShowWhenLocked` | Allows the Google Wallet payment screen to appear over the lock screen |
| `PhoneWindowManager.powerPress` | Provides compatibility with AOSP power button handling by detecting double-press actions and launching Google Wallet |

The module first attempts to launch Google Wallet's `PresentationModeActivity` to display the payment cards screen directly.

If this Activity is unavailable in the installed Google Wallet version, the module falls back to the app's default launch Activity.

Each Hook operates independently. If a method is unavailable on a particular system version, the other Hooks can continue functioning.

## Logs

If the module does not work as expected, search for `QuickWallet` in the LSPosed logs.

When the Hooks are successfully installed, the logs should contain entries similar to:

```text
QuickWallet: getFunction hooked x1
QuickWallet: launchDefaultWallet hooked x1
QuickWallet: canShowWhenLocked hooked
QuickWallet: com.android.server.policy.PhoneWindowManager powerPress hooked x1
```

Common log messages:

| Log Message | Description |
| --- | --- |
| `hooked x0` / `not found` | The target method could not be found, possibly due to system version differences |
| `Google Wallet is not installed` | Google Wallet is not installed on the device |
| `launch failed` | Failed to launch Google Wallet. Check the detailed exception logs |

## Disclaimer

This project is intended for educational and technical research purposes only. It is not officially affiliated with Google, Xiaomi, or the LSPosed project.

The module Hooks system framework components, and compatibility may vary across devices and system versions. Please evaluate the potential risks before using it.

## License

This project is licensed under the [GNU General Public License v3.0 (GPL-3.0)](https://www.gnu.org/licenses/gpl-3.0.html).

## Acknowledgements

This project was developed with AI assistance from Claude and OpenAI Codex.
