<p align="center"><img src="art/homeux.svg" width="100%" alt="Homeux — Android home shell"></p>

# Homeux

**Press Home to return to your Termux shell.** Homeux registers the original Termux terminal as an Android launcher. Your session drawer, keyboard shortcuts and dotfiles work as usual. Launch apps with commands, without an extra app grid or launcher buttons.

**[Download for ARM64 phones](https://raw.githubusercontent.com/thsnek/Homeux-termux-but-as-a-launcher/5f78bfde16381f699c5d7baca72d651793390340/Homeux-arm64-v8a.apk)** · [All builds](#downloads) · [Setup](#setup) · [Plugins](#plugins) · [Release notes](https://github.com/thsnek/Homeux-termux-but-as-a-launcher/releases/tag/homeux-0.1.0)

## Downloads

Homeux 0.1.0 · Android 7+ · Termux 0.118.0

| Device | APK |
| --- | --- |
| Most modern phones and tablets | [ARM64](https://raw.githubusercontent.com/thsnek/Homeux-termux-but-as-a-launcher/5f78bfde16381f699c5d7baca72d651793390340/Homeux-arm64-v8a.apk) |
| Older 32-bit ARM devices | [ARMv7](https://raw.githubusercontent.com/thsnek/Homeux-termux-but-as-a-launcher/5f78bfde16381f699c5d7baca72d651793390340/Homeux-armeabi-v7a.apk) |
| 64-bit Intel devices and emulators | [x86_64](https://raw.githubusercontent.com/thsnek/Homeux-termux-but-as-a-launcher/5f78bfde16381f699c5d7baca72d651793390340/Homeux-x86_64.apk) |
| 32-bit Intel devices and emulators | [x86](https://raw.githubusercontent.com/thsnek/Homeux-termux-but-as-a-launcher/5f78bfde16381f699c5d7baca72d651793390340/Homeux-x86.apk) |

Check your device with `getprop ro.product.cpu.abi`. Compare the output of `sha256sum Homeux-*.apk` with [SHA256SUMS](https://raw.githubusercontent.com/thsnek/Homeux-termux-but-as-a-launcher/5f78bfde16381f699c5d7baca72d651793390340/SHA256SUMS).

> [!WARNING]
> **Back up your Termux data first.** Homeux uses the same package name and shared user ID as Termux (`com.termux`). You cannot install both side by side. Uninstalling Termux deletes its private files.
>
> These APKs use the public Termux GitHub debug key. Anyone can sign with that key. Only install builds and plugins from sources you trust. F-Droid releases use a different key.

## Setup

1. Install one APK and open **Termux**. Let the initial setup finish.
2. Run the command below and select **Termux** as your Home app.
3. Press Home to return to the shell. To switch back, run the same command and select your previous launcher.

```sh
am start -a android.settings.HOME_SETTINGS
```

You can also use **Android Settings → Apps → Default apps → Home app**.

### Open apps from the shell

```sh
# Open Android settings
am start -a android.settings.SETTINGS

# Open a URL with your browser
am start -a android.intent.action.VIEW -d https://termux.dev
```

## Plugins

Install plugins separately. Styling and API require a matching GitHub signing certificate. APK signatures and Home registration were verified. On-device plugin testing is still pending.

| Plugin | Getting started |
| --- | --- |
| [Termux:Styling](https://github.com/termux/termux-styling) | Long-press the terminal and choose **Style** to change colors or fonts. |
| [Termux:API](https://github.com/termux/termux-api) | Run `pkg install termux-api`, then `termux-battery-status`. |
| [Termux:X11](https://github.com/termux/termux-x11) | On Android 8+, install the X11 APK, then run `pkg install x11-repo` and `pkg install termux-x11-nightly xterm`. Start with `termux-x11 :1 -xstartup "xterm"`. |

## Build from source

Use JDK 17, Android SDK 36 and NDK 29.0.14206865. The first build downloads the Termux bootstrap archives.

```sh
git clone https://github.com/thsnek/Homeux-termux-but-as-a-launcher.git
cd Homeux-termux-but-as-a-launcher
./gradlew :app:assembleDebug
```

Find the APKs in `app/build/outputs/apk/debug/`, including a universal build.

## Credits and license

Homeux is an independent fork of [Termux](https://github.com/termux/termux-app). The [launcher change](https://github.com/thsnek/Homeux-termux-but-as-a-launcher/commit/bd3efecdf4ec67802ce99767aa426995265ef2cb) adds a Home intent filter to the existing terminal activity.

[Upstream documentation](https://github.com/termux/termux-app/blob/29e2f153cbc2434c7a448b16125cd800889ccf15/README.md) · [GPL-3.0-only and exceptions](LICENSE.md)
