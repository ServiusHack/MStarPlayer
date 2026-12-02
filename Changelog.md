# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

* Support Plugin V4 API which allows selecting a playlist entry by index.
  **Note:** The CD Player volume will use the new `mstarPlayerVolumeChanged` instead of `mstarTrackVolumeChanged` like in previous API versions.
* Audio file can be edited from the jingle player as well.
* Support per-player offsets for MTC.

### Changed

* Test Tone Generator window can be resized.
* Translated more text to German.

### Fixed

* The dialogs to edit or remove files of a track work again.
* Actually call `mstarPlayerVolumeChanged` for plugins.
* Crash when loading a project with audio configuration that can't be applied.
* Small jingle player remains controlable.
* Previous project is no longer overwritten when saving a new project.
* Crash when reducing the number of output channels.

## [1.3.0] - 2026-02-07

### Changed

* **Breaking Change**: Respect `XDG_CONFIG_HOME` on Linux.
* Official version built with ASIO support.

## [1.2.0] - 2025-04-15

### Added

* Output channels can be activated and deactivated with one button click
* Show *about* dialog with version number.
* Support panning of stereo tracks.

### Fixed

* Fixed crash when playing, pausing or stopping a player with at least one empty track.

## [1.1.111] - 2022-10-12
