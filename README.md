# SurfacePHP AdMob

Native Google Mobile Ads for SurfacePHP on Android and iOS. Supports banner,
interstitial and rewarded ads. All three formats were tested on an Android
emulator and in the iOS simulator using Google's demo ad units.

## Installation

Run in your SurfacePHP project:

```bash
composer require surfacephp/admob
```

The plugin declares its Maven dependencies, static XCFrameworks and app
settings in `composer.json`. The mobile builder reads them automatically.
SurfacePHP 0.4.1 ships the PHP API but predates native dependency discovery.
With that release, use this source builder. Surface Go cannot load this plugin.

```bash
export SURFACE_SOURCE_ROOT="$HOME/surface-admob-builder"
git clone https://github.com/SurfacePHP/surface.git "$SURFACE_SOURCE_ROOT"
git -C "$SURFACE_SOURCE_ROOT" checkout 9c2695659ae323d52fa704114f91596a7b000a27
```

## Android

Follow the [Android source build prerequisites](https://github.com/SurfacePHP/surface/blob/9c2695659ae323d52fa704114f91596a7b000a27/platform/android/README.md)
in that checkout. Use JDK 17 or 21 and Gradle 8.14.5 on PATH (or set `GRADLE`
to the executable). The first build downloads Google Mobile Ads from Google Maven.
From your app directory, build a demo using Google's test app ID:

```bash
export SURFACE_ANDROID_APP_ID=dev.example.ads SURFACE_ANDROID_LABEL=Ads
export SURFACE_ADMOB_APP_ID=ca-app-pub-3940256099942544~3347511713
SURFACE_ANDROID_FORCE_SOURCE=1 surface build . ../ads.apk --platform android
```

## iOS

On an Apple silicon Mac with Xcode, prepare the [iOS toolchain and embedded PHP](https://github.com/SurfacePHP/surface/tree/9c2695659ae323d52fa704114f91596a7b000a27/platform/apple)
for `aarch64-apple-ios-sim`. From your app directory:

```bash
export SURFACE_ADMOB_APP_ID=ca-app-pub-3940256099942544~1458002511
export SURFACE_APPLE_APP_ID=dev.example.ads
bash "$SURFACE_SOURCE_ROOT/platform/apple/build-app.sh" aarch64-apple-ios-sim "$PWD"
```

The builder downloads and verifies the Google Mobile Ads and User Messaging
Platform frameworks.

## PHP

Resolve applicable consent choices before initialization. The plugin does
not display a consent form. Use the normal project autoloader and event loop.

```php
use Surface\AdMob\AdMob;

$error = static fn (Throwable $e) => error_log($e->getMessage());
AdMob::initialize()->then(static function () use ($error) {
    AdMob::banner()->then(static fn () => error_log('Banner loaded'), $error);
}, $error);
```

Reserve 50 points/dp at the bottom for the 320×50 overlay. Call
`AdMob::hideBanner()` to remove it. Android removes it when the host stops.
Call `AdMob::interstitial()` at a natural break or `AdMob::rewarded()` from
an opt-in button. Both requests resolve on dismissal:

```php
AdMob::rewarded()->then(static function (array $result) {
    if ($result['earned']) {
        // Credit $result['amount'] of $result['type'] here.
    }
}, $error);
```

Omitting the unit ID always requests a Google demo ad. For production,
replace the build-time app ID (`~`) and pass each platform's own ad unit ID
(`/`) to `banner`, `interstitial` or `rewarded`.
