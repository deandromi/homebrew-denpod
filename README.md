# Homebrew Tap for DenPod

Official Homebrew tap for [DenPod](https://github.com/deandromi/DenPod), the companion app for DenPod custom iPod Classic (6th and 7th generation) firmware.

## Install

```sh
brew install --cask deandromi/denpod/denpod
```

Because DenPod is free and open-source without a paid Apple Developer ID certificate, macOS quarantines the app after download. Clear the quarantine attribute once before opening it:

```sh
xattr -dr com.apple.quarantine /Applications/DenPod.app
```

## Upgrade

```sh
brew upgrade --cask deandromi/denpod/denpod
```

## Requirements

- macOS 26 Tahoe or newer
