# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · numbers: [SemVer](https://semver.org/).
The three repositories ([rust](https://github.com/XERELE-MDK/ledger-mru-rust), [flutter](https://github.com/XERELE-MDK/ledger-mru-flutter), [mobile](https://github.com/XERELE-MDK/ledger-mru-mobile)) move forward with **the same number**.

> Git history starts at **1.1.3**. Earlier versions are listed for the record: their code was not kept, so they have no tag and no downloads.

## [Unreleased]

### Added
- **Internet permission**, used only to download exchange rates for the new currency accounts of ledger-mru-flutter. Nothing from the ledger is sent. CI and `tools/build_apks.sh` now allow this permission and no other ([doc](docs/privacy/FUNCTIONALITY.md)).
- The save dialog takes the file type from the app (`text/csv` for the new CSV export of ledger-mru-flutter).
- New launcher **icon**: open ledger with a bar chart and the Gamunitz badge, PNG adaptive icon and a separate monochrome layer for themed icons ([doc](docs/icon/FUNCTIONALITY.md)).
### Changed
- Documentation and README are now in English.

## [1.2.0] — 2026-11-25

Ships [ledger-mru-flutter 1.2.0](https://github.com/XERELE-MDK/ledger-mru-flutter/releases/tag/v1.2.0): opening balances.
Version codes: 2006 (arm64-v8a), 1006 (armeabi-v7a), 4006 (x86_64), 6 (universal).

### Added
- Signing with a dedicated key, when `android/key.properties` exists.
- Documentation, automated builds, GPL-3.0 licence.

## [1.1.3] — 2026-11-25

Ships [ledger-mru-flutter 1.1.3](https://github.com/XERELE-MDK/ledger-mru-flutter/releases/tag/v1.1.3): empty book, demo in the phone's language.
Version codes: 2005 (arm64-v8a), 1005 (armeabi-v7a), 4005 (x86_64), 5 (universal).

[1.2.0]: https://github.com/XERELE-MDK/ledger-mru-mobile/releases/tag/v1.2.0
[1.1.3]: https://github.com/XERELE-MDK/ledger-mru-mobile/releases/tag/v1.1.3
