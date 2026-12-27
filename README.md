3rdparty
---
[![azure](https://dev.azure.com/bunjee/3rdparty/_apis/build/status/omega-gg.3rdparty)](https://dev.azure.com/bunjee/3rdparty/_build)
[![build](https://github.com/omega-gg/3rdparty/actions/workflows/build.yml/badge.svg)](https://github.com/omega-gg/3rdparty/actions/workflows/build.yml)

3rdparty is the [Sky kit](https://omega.gg/Sky) dependencies repository.<br>

## Platforms

- Windows XP and later.
- macOS 64 bit.
- Linux 32 bit and 64 bit.
- iOS 64 bit.
- Android 32 bit and 64 bit.

## Generate

You can generate third party libraries with:

    sh generate.sh <win32 | win64 | macOS | iOS | linux | android> [build | clean]

- The "build" option loads dependencies from their original repository.
