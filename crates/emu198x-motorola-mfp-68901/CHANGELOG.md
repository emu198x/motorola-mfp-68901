# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/emu198x/motorola-mfp-68901/compare/emu198x-motorola-mfp-68901-v0.1.1...emu198x-motorola-mfp-68901-v0.1.2) - 2026-12-29

### Performance

- run the 68901 through many clocks at once

## [0.1.1] - 2026-12-02

### Changed

- Released from its own repository, [emu198x/motorola-mfp-68901](https://github.com/emu198x/motorola-mfp-68901), with its history. No change to the code since 0.1.0.

## 0.1.0

### Added

- The MC68901 MFP: eight GPIO lines with edge interrupts, timers A–D in
  delay, event-count and pulse-width modes, the 16-channel vectored interrupt
  controller with software end-of-interrupt, and the USART at register level
  clocked from timer D's output.
- First release, at 0.1.0, under the `emu198x-motorola-mfp-68901` name. Until now the crate was
  `motorola-mfp-68901`, versioned with the Emu198x suite and unpublished.
