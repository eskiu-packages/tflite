# Changelog

All notable changes to this package are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). The notes of versions up to 0.1.6 are in the
[releases](https://github.com/eskiu-packages/tflite/releases).

## [Unreleased]

### Fixed

- Windows: a model in a folder with accents opens.
- Errors of interpreters on several threads are no longer mixed.
- A failed allocation no longer leaves the data of the call before it.
