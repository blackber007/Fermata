# About Fermata Media Player

## Overview

**Fermata Media Player** is a free, open-source multimedia player for Android that provides a comprehensive solution for audio, video, and IPTV playback. The application is designed with a focus on simplicity, flexibility, and powerful features while maintaining an intuitive user interface.

### Key Highlights

- **License**: GNU General Public License v3.0 (GPL-3.0)
- **Platform**: Android (API 29+, Android 10+)
- **Current Version**: 2.0.0 (Build 255)
- **Primary Language**: Java
- **Availability**: [Google Play Store](https://play.google.com/store/apps/details?id=me.aap.fermata)
- **Package**: me.aap.fermata

## Project Philosophy

Fermata is built around the concept of folder-based media organization, making it ideal for users who prefer to organize their media files in directory structures rather than relying solely on metadata-based libraries. The player remembers playback positions for each folder, making it perfect for audiobooks, podcasts, and organized music collections.

## Core Features

### Media Playback
- **Multi-format Support**: Plays audio and video files in various formats
- **Folder-based Organization**: Navigate and play media organized in folders
- **Playlist Support**: CUE and M3U playlist formats
- **Position Memory**: Remembers the last played track and position for each folder
- **Favorites & Bookmarks**: Mark favorite tracks and create bookmarks

### IPTV Capabilities
- **IPTV Addon**: Full support for streaming TV channels
- **XMLTV EPG**: Electronic Program Guide support
- **Catchup Support**: Watch previously aired programs

### Audio Enhancement
- **Equalizer**: Adjustable frequency bands for audio customization
- **Bass Boost**: Enhanced low-frequency response
- **Volume Boost**: Amplify audio beyond system limits
- **Virtualizer**: Spatial audio effects
- **Per-track/Folder Configuration**: Individual audio settings for tracks and folders
- **Playback Speed Control**: Adjust playback speed for individual tracks and folders

### Platform Support
- **Android Auto**: Full integration for in-car entertainment
- **Android TV**: Optimized interface for television displays
- **TV Home Screen Integration**: Favorites and playlists on Android TV home screen

### Customization
- **Customizable Titles and Subtitles**: Personalize media information display
- **Multiple Media Engines**: Choose between MediaPlayer, ExoPlayer, and VLC
- **Video Features**: Subtitle and audio stream support (VLC Engine)

## Architecture

### Build System
- **Build Tool**: Gradle 8.13.1
- **SDK Versions**:
  - Minimum: API 29 (Android 10)
  - Target: API 36
  - Compile: API 36
- **NDK Version**: 29.0.14206865
- **Java Version**: Java 17
- **Supported ABIs**: arm64-v8a, armeabi-v7a, x86_64

### Modular Architecture

Fermata uses Android's Dynamic Feature Modules for a plugin-based architecture. This allows features to be:
- Loaded on-demand
- Developed independently
- Optionally installed based on user needs

### Available Modules

The project includes the following dynamic feature modules:

1. **cast**: Casting support for streaming to external devices
2. **chat**: Communication features (likely for sharing or social features)
3. **exoplayer**: Google's ExoPlayer media engine integration
4. **felex**: Custom feature extension
5. **gdrive**: Google Drive integration for cloud storage (requires Google Services)
6. **mlkit**: Machine Learning Kit integration
7. **sftp**: SFTP protocol support for network file access
8. **smb**: SMB/CIFS protocol support for network shares
9. **tv**: IPTV addon with EPG support
10. **vlc**: VLC media engine integration
11. **web**: Web-based features
12. **whisper**: Speech recognition/transcription features

### Addon System

Fermata implements a sophisticated addon system where features can be registered dynamically. Addons include:

- **Translate**: Translation capabilities
- **SubGen**: Subtitle generation (depends on ExoPlayer and Translate)
- **TV**: IPTV functionality

Each addon is defined with:
- Module name
- Main class
- Icon resource
- Settings availability
- Dependencies on other addons
- Enable/disable state
- Display order

### Product Flavors

The application is built in two main variants:

1. **Mobile Flavor**: Standard Android phones and tablets
   - Package: `me.aap.fermata`
   - Optimized for touch interfaces
   
2. **Auto Flavor**: Android Auto integration
   - Package: `me.aap.fermata.auto`
   - Car-optimized interface
   - Includes Android Auto support library
   - Xposed API integration for enhanced features

### Dependencies

Key technology stack includes:

- **AndroidX Libraries**: Core, Media, AppCompat, ConstraintLayout
- **Material Design**: Material Components for UI
- **Google Play Services**: Feature delivery, asset delivery, app updates
- **Android Car App**: Android Auto integration
- **Media3 (ExoPlayer)**: Advanced media playback
- **Firebase**: Analytics and crash reporting (optional)

## Localization

Fermata supports 18 languages:
- English (en)
- Russian (ru)
- Italian (it)
- Turkish (tr)
- German (de)
- Portuguese (pt)
- Vietnamese (vi)
- Polish (pl)
- Croatian (hr)
- Japanese (ja)
- Chinese Traditional (zh_TW)
- Korean (ko)
- French (fr)
- Romanian (ro)
- Arabic (ar)
- Spanish (es)
- Khmer (km)

## Building the Project

### Prerequisites
- Android SDK (API 36)
- Android Studio or Android SDK Command-line tools
- Git with submodule support
- Environment variable: `ANDROID_SDK_ROOT`

### Clone with Submodules
```bash
git clone --recurse-submodules https://github.com/AndreyPavlenko/Fermata.git
cd Fermata
```

### Build Commands

**Build AAB (Android App Bundle):**
```bash
./gradlew bundleAutoRelease -PAPP_ID_SFX=.type.your.pkg.sfx.here
```

**Build APK:**
```bash
./gradlew assembleAutoRelease -PAPP_ID_SFX=.type.your.pkg.sfx.here
```

**Docker Build:**
```bash
docker run -ti --name Fermata andreypavlenko/fermata
```

### Build Features

- **ProGuard**: Code obfuscation and optimization enabled for release builds
- **Code Signing**: Automatic keystore generation if not provided
- **Multi-ABI Support**: Builds for multiple CPU architectures
- **Desugaring**: Core library desugaring for backward compatibility
- **Google Services**: Optional integration (NO_GS environment variable to disable)

## Technical Capabilities

### Media Engine Flexibility

Users can choose between three different media engines:

1. **MediaPlayer**: Android's built-in media framework
   - Lightweight and fast
   - Good compatibility
   - Basic features

2. **ExoPlayer** (Media3): Google's advanced media player
   - HLS and DASH streaming support
   - Cronet network stack integration
   - Transformer support for media processing
   - Better format support than MediaPlayer

3. **VLC**: VideoLAN's powerful multimedia engine
   - Extensive codec support
   - Advanced video features
   - Multiple audio stream support
   - Subtitle rendering

### Network Protocol Support

Through various modules, Fermata supports:
- **SFTP**: Secure File Transfer Protocol
- **SMB/CIFS**: Windows network shares
- **HTTP/HTTPS**: Web streaming
- **HLS**: HTTP Live Streaming
- **DASH**: Dynamic Adaptive Streaming over HTTP

## Project Structure

```
Fermata/
├── fermata/           # Main application module
│   ├── src/
│   │   ├── auto/      # Android Auto specific code
│   │   └── mobile/    # Mobile specific code
│   └── lib/           # Native libraries
├── modules/           # Dynamic feature modules
│   ├── cast/
│   ├── exoplayer/
│   ├── tv/
│   ├── vlc/
│   └── ...
├── depends/           # Dependencies (submodules)
│   └── utils/         # Utility library
├── docker/            # Docker build configuration
├── gradle/            # Gradle wrapper
└── res/               # Resource files

```

## Development Practices

### Code Quality
- **Testing**: JUnit for unit tests, Espresso for UI tests
- **Code Style**: ProGuard rules for production optimization
- **Version Control**: Git with submodules for dependency management

### Build Variants
- **Debug**: Includes debugging symbols, separate package identifier
- **Release**: Optimized with ProGuard, signed for distribution

### Resource Management
- Vector drawables with support library
- Multi-resolution support
- RTL (Right-to-Left) layout support
- Filtered resources per language

## Use Cases

### Perfect For:

1. **Audiobook Listeners**: Remembers position in each book folder
2. **Podcast Enthusiasts**: Folder organization with position memory
3. **Music Collectors**: For those who organize music in folders
4. **Car Entertainment**: Full Android Auto integration
5. **IPTV Users**: Watch live TV and recorded programs
6. **Network Media**: Access media from NAS or network shares
7. **TV Users**: Android TV optimized interface
8. **Multilingual Users**: Support for 18 languages

## Community and Support

### Donation Options
The developer accepts donations through:
- PayPal
- CloudTips
- Yandex Money

### Source Code
- Repository structure uses Git submodules
- Depends on a separate utilities library
- Open for contributions under GPL-3.0

## Future Extensibility

The modular architecture and addon system make it easy to:
- Add new media engines
- Integrate new network protocols
- Implement new audio/video effects
- Add cloud storage providers
- Extend with custom features

## Summary

Fermata Media Player represents a comprehensive, flexible, and user-friendly multimedia solution for Android. Its combination of powerful features, modular architecture, and focus on folder-based organization makes it unique in the Android media player landscape. Whether for music, audiobooks, podcasts, video, or IPTV, Fermata provides the tools needed for an excellent media consumption experience.
