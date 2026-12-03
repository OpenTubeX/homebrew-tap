# OpenTubeX Homebrew tap

OpenTubeX for macOS 13 or newer on Apple Silicon and Intel, installed with
[Homebrew](https://brew.sh). The casks install the official release into
Applications.

## Install

```sh
brew install --cask opentubex/tap/opentubex
```

Homebrew adds the tap and picks the build for your Mac. OpenTubeX is ad-hoc
signed but not notarized, so if macOS blocks the first launch, allow it in
**System Settings → Privacy & Security**.

To update OpenTubeX:

```sh
brew update
brew upgrade --cask opentubex
```

To remove it, run `brew uninstall --cask opentubex` and then
`brew untap opentubex/tap`. Your settings and data stay unless you add `--zap`
to the uninstall command.

## Channels

| Cask                | Contents                                                 |
| ------------------- | -------------------------------------------------------- |
| `opentubex`         | The latest release                                       |
| `opentubex@nightly` | The latest nightly, or the latest release if it is newer |

Both casks install `OpenTubeX.app` and use the same data, so install only one.
To switch, uninstall one and install the other. Zapping either cask deletes the
shared data.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
packages, it sends this repository an `opentubex-release` or `opentubex-nightly`
dispatch with the tag. The **Update casks** workflow then:

1. checks the release's macOS ZIPs against their SHA-256 digests;
2. updates the version and checksums in `Casks/opentubex.rb` for releases and in
   `Casks/opentubex@nightly.rb` for releases and nightlies. The nightly cask
   never moves to an older version;
3. runs `brew style`, installs each changed cask, and checks the app's code
   integrity and Electron runtime on Apple Silicon and Intel;
4. commits the tested casks to `main` in one GitHub-signed commit, unless `main`
   changed in the meantime.

You can also run the workflow manually. Without a `releaseTag` it uses the
latest release:

```sh
gh workflow run update.yml --repo OpenTubeX/homebrew-tap -f releaseTag=v0.37.3-nightly-2677
```

## Maintainer setup

- The workflows only use the automatic `GITHUB_TOKEN` and need no other secrets.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.

## Tests

The **Test cask** workflow installs and removes both casks on Apple Silicon and
Intel on every push and pull request. To run the updater tests:

```sh
python3 -m unittest discover -s tests
```
