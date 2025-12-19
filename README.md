## Fermata Media Player
[<img alt="Get it on Google Play" height="60" src="https://play.google.com/intl/en_us/badges/images/generic/en_badge_web_generic.png">](https://play.google.com/store/apps/details?id=me.aap.fermata)

## About
Fermata Media Player is a free, open source audio, video and TV player with a simple and intuitive interface. It is focused on playing media files organized in folders and playlists.

Supported features:

* Play media files organized in folders
* IPTV addon with support for XMLTV EPG and Catchup
* Remembers the last played track and position for each folder
* Support for favorites and playlists
* Support for CUE and M3U playlists
* Support for bookmarks
* Audio effects: Equalizer, Bass/Volume Boost and Virtualizer
* Configure audio effects for individual tracks and folders
* Configure playback speed for individual tracks and folders
* Customizable titles and subtitles
* Support for Android Auto
* Support for Android TV
* Show favorites and playlists on Android TV home screen
* Pluggable media engines: MediaPlayer, ExoPlayer and VLC
* Video player with support for subtitles and audio streams (VLC Engine only)

## What are the Fermata Apps?

The Fermata project includes multiple app variants and components:

### Main Applications

#### 1. Fermata Mobile (Standard App)
The primary media player application for Android smartphones and tablets. This is the standard version available on Google Play Store with full media playback capabilities, library management, and TV support.

**Package ID:** `me.aap.fermata`

#### 2. Fermata Auto (Android Auto Variant)
An enhanced version that includes all mobile features plus specialized Android Auto integration services for in-car entertainment systems.

**Package ID:** `me.aap.fermata.auto`

### Android Auto Services (included in Auto variant)

The Auto variant includes three specialized services for Android Auto integration:

1. **CarService** - Main Android Auto projection service that provides the primary media player interface in compatible head units
2. **MirrorService** - Allows screen mirroring of Android apps to Android Auto compatible displays
3. **MirrorServiceFS** - Full-screen mirroring service for Android Automotive OS that uses the Car App Library navigation template

### Addon Modules

The project includes several optional addon modules that extend functionality:

* **cast** - Chromecast and casting support
* **chat** - ChatGPT integration for voice interactions
* **exoplayer** - ExoPlayer media engine support
* **felex** - Language learning features
* **gdrive** - Google Drive integration
* **mlkit** - ML Kit integration for enhanced features
* **sftp** - SFTP protocol support for remote media
* **smb** - SMB/CIFS network share support
* **tv** - IPTV addon with EPG and catchup support
* **vlc** - VLC media engine with advanced codec support
* **web** - YouTube and web media support
* **whisper** - Whisper speech recognition integration

## Building the project
* Download and install the latest Android SDK or Android Studio from https://developer.android.com/studio/
* Set the environment variable ANDROID_SDK_ROOT pointing to the SDK directory
```bash
export ANDROID_SDK_ROOT=<path to android SDK>
```

### Clone the repository
```bash
git clone --recurse-submodules https://github.com/AndreyPavlenko/Fermata.git
cd Fermata
```

### Build AAB
```bash
./gradlew bundleAutoRelease -PAPP_ID_SFX=.type.your.pkg.sfx.here
find $PWD -name *.aab
```

### Build APK
```bash
./gradlew bundleAutoRelease -PAPP_ID_SFX=.type.your.pkg.sfx.here
find $PWD -name *.apk
```

### Building in docker
```bash
docker run -ti --name Fermata andreypavlenko/fermata
```
Enter the requested key alias and password, when prompted.
Build the required package using the above commands.
To copy the built package to the host machine, open a new terminal and run:
```bash
docker cp Fermata:/home/mobiledevops/Fermata/fermata/build/outputs/bundle/autoRelease/ .
```


## Donation
If you like the application, please consider making a donation:

[PayPal](https://www.paypal.com/donate/?hosted_button_id=NP5Q3YDSCJ98N)

[CloudTips](https://pay.cloudtips.ru/p/a03a73da)

[Yandex Money](https://money.yandex.ru/to/410014661137336)
