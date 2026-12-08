# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of Channels (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-25

### Added

- First version, never tested with a real Channels: Channels DVR Server
  (recordings in progress and upcoming, what records now, the next recording,
  free and used disk) and up to ten Channels apps (playback, title, mute,
  channel, channel name, channel up / down), on the local network, no account.

[Unreleased]: https://github.com/LM1LC3N7/gladys-channels-dvr/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-channels-dvr/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-channels-dvr/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-channels-dvr/releases/tag/v0.1.1
