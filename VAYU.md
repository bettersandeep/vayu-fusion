# Vayu fork

Vayu-fusion is a customized fork of [datazip-inc/olake-fusion](https://github.com/datazip-inc/olake-fusion)
(Apache Amoro). This document tracks what the fork adds on top of upstream.

**Upstream base:** olake-fusion `v0.1.3`

## Custom features

- **Resilient table explorer** - the AMS catalog sweep skips an unreadable or unrepresentable
  database (e.g. hyphenated names that fail Iceberg namespace validation) instead of aborting, so
  one bad database in a shared catalog can no longer stop self-optimizing for every other one.
- **Source-built image** - build the Amoro dist from source in the Docker builder stage.
- **Sentry log4j2 appender** - capture ERROR events from AMS and the Spark optimizer.

## Versioning

- Release tags: `vayu-<X.Y.Z>+olake<upstream-base>` (e.g. `vayu-0.1.0+olake0.1.3`).
- Image tags map `+` → `-`.
- The cross-component set that deploys together is pinned in `vayu-release.yaml` (vayu-helm repo),
  tagged `vayu-platform-<X.Y.Z>`.

## Branch model & contributing

- `upstream` / `master` - pristine upstream mirror; merge base for syncs. Never commit here.
- `vayu-main` - protected integration/release branch. **Direct pushes are blocked**; changes land
  via pull requests.
- `feature/*` - branch off `vayu-main`, PR back in, updating `VAYU.md` and `CHANGELOG.md`.
- Sync upstream by merging `upstream` into `vayu-main` (never rebase the release branch).
