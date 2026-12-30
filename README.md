# CoreServices

**What an app on GalapagOS asks the system.**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**English** · [한국어](docs/locales/README_ko.md)

> CoreServices is part of GalapagOS, an independent implementation. It is not affiliated with, endorsed
> by or sponsored by Apple Inc. See [Trademarks](#trademarks).

## What it is

Which app opens this file, whether this certificate is good, whether there is a network, which devices there
are. This repository is for the frameworks that answer such questions, and for the services behind them.

[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS) is where the parts are put together and the
version of each is pinned.

## Status

Nothing is written yet. It is written with the first macOS apps that have windows. IOKit comes first, because the drawing needs it.

## What it holds

| Part | What it does |
|---|---|
| LaunchServices, UniformTypeIdentifiers | the installed apps, starting them, and which app opens which kind of file |
| Security | certificates, signatures and the keychain |
| SystemConfiguration | the state of the network and its settings |
| mDNSResponder | looking up names |
| IOKit | finding and opening devices, from the app's side |

## What it starts from

| Part | Source |
|---|---|
| Security, SystemConfiguration (configd), mDNSResponder, IOKit (IOKitUser) | Apple's published sources, at pinned versions with small patches. The sources are fetched and are not in this repository |
| LaunchServices, UniformTypeIdentifiers | written here |

## Where it ends

- **Each framework builds and is tested by itself**, in a folder of its own.
- **The answers about the network come from the computer outside**, through DSX: its state and its names.
- **CFNetwork is in Foundation's repository**, where `URLSession` is. It calls Security and SystemConfiguration through their public interface.
- **The desktop's contract about apps is LaunchServices:** the installed apps, starting one, and the kinds of files.

## Contributing

Work happens on the `develop` branch, and `main` gets it through a pull request. Open a pull request
against `develop`, with one logical change per commit and a test for every behaviour change.

## License

[Apache-2.0](LICENSE) for what is written here. Each patch has the licence of the file it changes, which for most
of Apple's sources is the Apple Public Source License 2.0. The fetched sources keep their own.

## Trademarks

Apple and macOS are trademarks of Apple Inc., registered in the U.S. and other countries.
They are used here only to say what CoreServices is compatible with.
