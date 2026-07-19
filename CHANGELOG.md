# Changelog

All notable vayu-fork changes are documented here. Format based on
[Keep a Changelog](https://keepachangelog.com/); versions follow `vayu-<X.Y.Z>+olake<base>`.

## [vayu-0.1.0+olake0.1.3] - 2026-07-19

First tagged release of the vayu-fusion fork (based on upstream olake-fusion `v0.1.3`).

### Added
- Sentry log4j2 appender for ERROR events in AMS and the Spark optimizer.
- Source-built Amoro dist in the Docker builder stage.

### Changed
- Table explorer skips unreadable/unrepresentable databases instead of failing the whole catalog sweep.
