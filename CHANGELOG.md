# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- Send the bot's speech to the avatar as Daily app messages instead of a custom audio track, so each reply starts about a second sooner

## [0.0.4] - 2025-12-11

### Changed
- Upgrade `pipecat-ai` dependency to `0.0.97`

## [0.0.3] - 2025-10-15

### Fixed
- Add required `pipecat-ai[daily]` as dependency

## [0.0.2] - 2025-10-15

### Fixed
- Pin `pipecat-ai` dependency to `0.0.89` to address breaking changes

## [0.0.1] - 2025-10-09

### Added
- Initial release of Beyond Presence integration for Pipecat
- `BeyVideoService` for real-time avatar video generation
- Support for Daily transport with custom audio track routing
- Automatic audio resampling to 24kHz for avatar synthesis
- Interruption handling for natural conversation flow
- Metrics support with TTFB tracking

### Documentation
- README with installation and usage instructions
- Foundational example demonstrating complete pipeline setup
