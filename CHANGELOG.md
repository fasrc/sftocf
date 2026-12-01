# Changelog

All notable changes to `sftocf` are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.3] - 2026-12-01

### Changed
- `RedashDataPipeline.collect_sf_data_for_lab`'s `path` argument is now
  optional (`path=False`), for groups that don't store allocation paths.
  Without a path it matches on lab and volume alone, raising `ValueError` if
  more than one Starfish entry matches.
- The `allocation_activate` receiver now skips allocations with no
  `Subdirectory` attribute, and no longer sets one from Starfish data.

### Fixed
- The `allocation_activate` receiver no longer adds a second `Subdirectory`
  attribute to an allocation. It used the Starfish path as a `get_or_create`
  lookup, so a path that differed from the stored one (e.g. a sibling
  allocation's on the same volume) created a duplicate, which breaks
  ColdFront's `Allocation.path`.
- The `allocation_activate` receiver no longer writes another allocation's
  usage onto a newly activated one. Given a path, `collect_sf_data_for_lab`
  now only uses Starfish data at exactly that path (as the nightly pipeline
  does) instead of the lab's only entry on the volume. When nothing matches,
  for example a directory Starfish hasn't indexed yet, the update is skipped
  and logged.

## [1.0.2] - 2026-11-24

### Fixed
- Fixed `StarfishClient.set_zone_user_param` sending a PATCH with the raw
  value to a URL with a trailing slash; it now PUTs `{'value': ...}` to the
  correct (non-trailing-slash) endpoint.

## [1.0.1] - 2026-11-24

### Added
- `starfish_zone_created` signal, sent from `update_zones` when a new per-project
  Starfish zone is created, so organization-specific logic (e.g. an institution's
  own Globus-UUID push) can live in a separate plugin instead of in sftocf itself.
- `starfish_set_zone_userparam` signal, a generic hook for setting a zone's
  `zone_user_param`, with a receiver that forwards to `StarfishClient`.
- `starfish_update_volume_information` signal and receiver, updating a
  Resource's capacity/usage attributes from Starfish.
- kwargs support on tasks' management command calls.

### Changed
- Renamed `StarfishClient.update_zone_user_param` to `set_zone_user_param`.
- `update_zones` no longer hard-depends on `coldfront.core.department`
  (an institution-specific concept); it degrades gracefully and skips
  department-level zone management when that app isn't installed.
- Removed an unnecessary conditional from the REST pipeline.

### Fixed
- Fixed an `allocation_attribute_type` reference in `import_allocation_filepaths`.
- Fixed the "missing users detected" log message so it only fires when there
  are actually missing users.

## [1.0.0] - 2026-11-19

First tagged release. Packages the recent internal refactor of the
Starfish REST/Redash integration:

### Changed
- Split the former monolithic `utils.py` into separate `client`, `conf`,
  `receivers`, and `pipelines` modules.
- Renamed `StarfishServer` to `StarfishClient`.
- Replaced the ad hoc JSON-file cache of API results with
  `django.core.cache`-backed caching for both lab usage data and zone
  lookups.
- Deduplicated `collect_sf_user_data` / `collect_sf_usage_data` logic.
- Added a timeout to async Starfish queries.
- Improved logging around data collection.

### Fixed
- Fixed a stale `STORAGE_RESOURCES` reference that could return stale
  results.

[Unreleased]: https://github.com/fasrc/sftocf/compare/v1.0.3...HEAD
[1.0.3]: https://github.com/fasrc/sftocf/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/fasrc/sftocf/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/fasrc/sftocf/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/fasrc/sftocf/releases/tag/v1.0.0
