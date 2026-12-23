# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

* Support for save states in Web frontend

### Changed

* Bumped emukit dependency to 0.10.24
* Bumped vcpkg revision used by the SDL frontend to 2025.10.17
* Faster and more resilient CI builds through caching of native dependencies
* Locked Rust, Web frontend and CI tool dependency versions for reproducible builds

### Fixed

* `8XY5` and `8XY7` reported a borrow on equal values, and the `classic` engine saturated the subtraction instead of wrapping it
* `VF` was written before the result in the arithmetic and shift instructions, so the result overwrote the flag when `X` was `F`
* The shift flag now comes from the register that is shifted, which is `VY` unless the shifting quirk is on
* `FX0A` now completes when the key is released rather than when it goes down
* `EX9E` and `EXA1` mask the register to a key number instead of indexing past the key array
* Web frontend builds in GitHub Actions after a new release of a build dependency rejected the cache location of the build containers
* SDL frontend builds in GitHub Actions after cached native dependencies were reused across incompatible build containers and dependency revisions
* Web frontend builds after a new release of a bundler dependency broke the parsing of the package manifest

## [0.4.2] - 2023-02-13

### Changed

* Bumped emukit dependency

### Fixed

* Frequency decimal places issue

## [0.4.1] - 2022-11-21

### Fixed

* Gitlab CI/CD issues

## [0.4.0] - 2022-11-21

### Added

* Support for [EmuKit](https://github.com/joamag/emukit) 🎉

## [0.3.6] - 2022-06-27

### Fixed

* Window sizing issue for the canvas

## [0.3.5] - 2022-06-27

### Added

* Added support for NPM

### Fixed

* Issue with crates.io deployment

## [0.3.4] - 2022-06-27

### Added

* Support for control of CHIP-8 quirks in Neo engine
* Initial support for crates.io

## [0.3.3] - 2022-06-23

### Added

* Better display of panic like errors

### Fixed

* Upload ROM button issue in Safari mobile
* Panic error testing improved to catch more complex scenarios

## [0.3.2] - 2022-06-22

### Changed

* Improved loading speed and page score

### Fixed

* Issue related with flickering on page loading

## [0.3.1] - 2022-06-22

### Added

* Support for on screen keyboard

### Changed

* Improved loading speed

### Fixed

* Toast centering issue

## [0.3.0] - 2022-06-21

### Changed

* Started using [parcel](https://parceljs.org) for bundling resources

## [0.2.0] - 2022-06-21

### Added

* Support for WASM (Web) version 🎉
* Drag and Drop support in Web version
* Support for background selection in SDL example
* Support for the `beep()` sound in Web
* Proportional support for fullscreen

## [0.1.0] - 2022-06-19

### Added

* Initial working version 🙌
