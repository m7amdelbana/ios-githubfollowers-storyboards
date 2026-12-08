# GitHub Followers (Storyboards and VIPER)

Search for a GitHub user and browse their followers. This version uses storyboards, XIBs and the VIPER architecture, with no third-party libraries.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![iOS](https://img.shields.io/badge/iOS-13.2%2B-000000) ![Architecture](https://img.shields.io/badge/Architecture-VIPER-4285F4)

## Features

- Search by username
- Follower grid with paging and live filtering
- English and Arabic
- Reusable alert, loading and empty screens

## Architecture

Every screen is a VIPER module with the same five parts:

```text
Modules/Followers/
  Contract/     Protocols between the layers
  View/         Controller, storyboard and cell
  Presenter/    Screen logic
  Interactor/   Loads data through the repository
  Router/       Builds the module and navigates
```

Networking uses `URLSession` behind protocols, with typed endpoints in `Network/Services`.

## Getting started

```bash
git clone https://github.com/m7amdelbana/ios-githubfollowers-storyboards.git
cd ios-githubfollowers-storyboards
open "GitHubFollowers.xcodeproj"
```

Pick a simulator and press **⌘R**. To run on a device, choose your own team under **Signing & Capabilities**. The app uses the public [GitHub REST API](https://docs.github.com/rest) and needs no token. GitHub limits how many requests you can make per hour without signing in.

## See also

- [ios-githubfollowers](https://github.com/m7amdelbana/ios-githubfollowers): the same idea with a programmatic UI, plus profiles and favorites
- [viper-module](https://github.com/m7amdelbana/viper-module): an empty VIPER module to copy

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
