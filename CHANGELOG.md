# Changelog

## [1.5.2] - 2026-11-29

### Fixed

- Updated dependencies, including denial of service issue in PDF parsing library.

## [1.5.1] - 2026-10-14

### Fixed

- Updated dependencies, including security improvements in the PDF parsing library.

## [1.5.0] - 2026-09-21

### Added

- Support for Nextcloud 35.

## [1.4.2] - 2026-09-01

### Fixed

- The PDF parser was errornously not contained in the 1.4.1 release. It is now included again.
- Instead of also handling internal PHP errors, no errors were handled at all anymore. This is now fixed.

## [1.4.1] - 2026-08-12

### Fixed

- Corrected the app version in `info.xml` so existing 1.3.6 installations can upgrade to the Nextcloud 34-compatible release.
- Ported the admin settings frontend to Vue for compatibility with the Nextcloud 34 Full Text Search settings page (#41).
- Correctly handle internal PHP errors while indexing (#43).

## [1.4.0] - 2026-06-14

### Added

- Support for Nextcloud 34.

### Changed

- Updated pdfparser dependency to 2.12.5 (#35)

## [1.3.6] - 2026-03-26

### Fixed

- Unchanged re-release of 1.3.4 with fixed archive creation pipeline.

## [1.3.5] - 2026-03-07

### Fixed

- Unchanged re-release of 1.3.4 due to failed experiments with immutable Github release.

## [1.3.4] - 2026-03-07

### Added

- Declare support for Nextcloud 33.

## [1.3.3] - 2026-01-08

### Fixed

- Security update of PDF parsing library.

## [1.3.2] - 2025-12-28

### Fixed

- Repair broken database migration.

## [1.3.1] - 2025-12-28

### Fixed

- MySQL: Also convert existing indexed documents to lowercase.

## [1.3.0] - 2025-12-28

### Changed

- MySQL: Always store lowercase content in order to enable case-insensitive search after updates (#12).

### Fixed

- Paginate search results (#20).
- Correctly create index on MySQL (#29).

## [1.2.1] - 2025-10-23

### Fixed

- Declare compatibility with Nextcloud 32 (#22).

## [1.2.0] - 2025-09-11

### Changed

- Enforce configured encodings strictly, rejecting documents matching none of them. This makes it possible to reject binary documents from being indexed (#15).

### Fixed

- Delete documents from DB when they are deleted from Nextcloud (#19).
- Actually use PostgreSQL fulltext index, fixing slow search query performance (#14, #16). Thanks to [@joergsch](https://github.com/joergsch)!

## [1.1.0] - 2025-08-13

### Added

- Admin settings, including allowed encodings and excerpt length
- Encoding detection, making it possible to index documents in non-UTF-8 encoding.
