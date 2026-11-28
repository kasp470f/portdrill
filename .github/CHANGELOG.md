# Changelog

## Unreleased

### Added

### Fixed
- ([`3eff2d5`](https://github.com/kasp470f/portdrill/commit/3eff2d59b9f95279004b373560a6917af3b5fd2d)) fix: clear a rule's error once it has been resolved - @kasp470f ([#73](https://github.com/kasp470f/portdrill/pull/73))

## v0.4.4 - (2026-11-26)

### Added
- ([`69c4432`](https://github.com/kasp470f/portdrill/commit/69c4432c42776c148909487b21f5c4bfa25a8702)) feat: connect a rule when PortDrill starts - @kasp470f ([#72](https://github.com/kasp470f/portdrill/pull/72))
## v0.4.3 - (2026-11-26)

### Added
- ([`b982a6c`](https://github.com/kasp470f/portdrill/commit/b982a6c76f10e406a5f3548c6c0cd0bcf3b4e530)) feat: auto-reconnect a tunnel when it drops - @kasp470f ([#71](https://github.com/kasp470f/portdrill/pull/71))
## v0.4.2 - (2026-11-20)

### Added
- ([`4e52225`](https://github.com/kasp470f/portdrill/commit/4e522258ac240945bf360185a077f36d5bca2682)) feat: coloured type badges and badge-only hidden forwards - @kasp470f ([#70](https://github.com/kasp470f/portdrill/pull/70))
## v0.4.1 - (2026-11-17)

### Fixed
- ([`d62b446`](https://github.com/kasp470f/portdrill/commit/d62b44634d945c2c7a3735edb7d80922ccf3c114)) fix: line the rule list up with the header's side margins - @kasp470f ([#69](https://github.com/kasp470f/portdrill/pull/69))
## v0.4.0 - (2026-11-17)

### Added
- ([`27b939a`](https://github.com/kasp470f/portdrill/commit/27b939a061ecfa093220c3d59f344b02c6a16a04)) feat: redesigned UI (compact list, chip tree, groups, new dialogs and error states) - @kasp470f ([#68](https://github.com/kasp470f/portdrill/pull/68))

### Fixed
- ([`1871cac`](https://github.com/kasp470f/portdrill/commit/1871caccbf3380be0d3607ffb557dcceb5067037)) fix: prevent duplicate ssh process when toggling during connect - @kasp470f ([#67](https://github.com/kasp470f/portdrill/pull/67))
## v0.3.2 - (2026-08-31)

### Added
- ([`716eb04`](https://github.com/kasp470f/portdrill/commit/716eb0488e10a373693bd8dc24e87bb832a0bd99)) feat: add host key inspection and clearing functionality - @kasp470f
## v0.3.1 - (2026-08-20)

### Added
- ([`a52f8a2`](https://github.com/kasp470f/portdrill/commit/a52f8a2af4382ba59fbd403c7f9e6d0f44c8285f)) feat: enhance SSH connection error handling and capture stderr output - @kasp470f ([#61](https://github.com/kasp470f/portdrill/pull/61))

### Fixed
- ([`125a93d`](https://github.com/kasp470f/portdrill/commit/125a93d176f5a83c243612af47142f8e74b2c91d)) fix: improve UX for RuleCard and StatusDot components - @kasp470f ([#62](https://github.com/kasp470f/portdrill/pull/62))
## v0.2.15 - (2026-08-17)

### Added
- ([`a183793`](https://github.com/kasp470f/portdrill/commit/a18379329e43ff27ca6f2f829a9f74fb3d47c75b)) feat: implement "Copy as SSH command" functionality - @kasp470f ([#59](https://github.com/kasp470f/portdrill/pull/59))

### Fixed
- ([`15cc715`](https://github.com/kasp470f/portdrill/commit/15cc71533a45c0479512836592cb53e99a1e047c)) fix: close menu on outside click to improve user experience - @kasp470f ([#60](https://github.com/kasp470f/portdrill/pull/60))
- ([`43bd7a7`](https://github.com/kasp470f/portdrill/commit/43bd7a7827f2bc9b49ec7bf87a0fcb070ed0b9b4)) fix: Improve drag handle visibility and enhance drag-and-drop intuitiveness - @kasp470f ([#53](https://github.com/kasp470f/portdrill/pull/53))
## v0.2.14 - (2026-08-12)

### Added
- ([`1ceb323`](https://github.com/kasp470f/portdrill/commit/1ceb3237c85b98a62c459ebe10a53e927187be45)) feat: implement macOS dock visibility control in the application - @kasp470f ([#51](https://github.com/kasp470f/portdrill/pull/51))
- ([`7d0204b`](https://github.com/kasp470f/portdrill/commit/7d0204b4699c1993c1a2547da35ea8db5f201622)) chore: remove debug logs and enhance tokenization in SSH command parser - @kasp470f ([#48](https://github.com/kasp470f/portdrill/pull/48))

### Fixed
- ([`44c0226`](https://github.com/kasp470f/portdrill/commit/44c02261ccf216283897437d2c3a6345ceade302)) fix: reduce width of type badge in RuleCard component for improved UX - @kasp470f ([#52](https://github.com/kasp470f/portdrill/pull/52))
- ([`d2bc787`](https://github.com/kasp470f/portdrill/commit/d2bc78792c2e8702bb7441b105369b9e66edae84)) fix: move drag handle inside the rule card - @kasp470f ([#46](https://github.com/kasp470f/portdrill/pull/46))
## v0.2.13 - (2026-08-12)

### Added
- ([`73cd974`](https://github.com/kasp470f/portdrill/commit/73cd9745590832a5d7460ea9a626a99e0da8ebb7)) feat: duplicate rule from kebab menu - @kasp470f ([#43](https://github.com/kasp470f/portdrill/pull/43))
- ([`13816e8`](https://github.com/kasp470f/portdrill/commit/13816e8077ec2bf60b7ee7870c3e2632733dfa75)) feat: drag to reorder rules - @kasp470f ([#41](https://github.com/kasp470f/portdrill/pull/41))

### Fixed
- ([`20226fc`](https://github.com/kasp470f/portdrill/commit/20226fcf9a5c80a5f93fa88af506660fddd9e3dc)) fix: prevent scroll reset when toggling a rule - @kasp470f ([#42](https://github.com/kasp470f/portdrill/pull/42))
## v0.2.12 - (2026-08-12)

### Fixed
- ([`1718c90`](https://github.com/kasp470f/portdrill/commit/1718c90fc08ffeb2925435abb7a09b71fb2fde6f)) fix: hide console window when spawning ssh on Windows - @kasp470f ([#39](https://github.com/kasp470f/portdrill/pull/39))
## v0.2.11 - (2026-08-11)

### Added
- ([`25c82a8`](https://github.com/kasp470f/portdrill/commit/25c82a8032cb8170dabb8c3a89fb8410b250407f)) feat: include changelog and contributors in release body - @kasp470f ([#28](https://github.com/kasp470f/portdrill/pull/28))
- ([`4018f63`](https://github.com/kasp470f/portdrill/commit/4018f63240506ff72b6cb57afcc1467d8fd61f51)) feat: import rule from SSH command - @kasp470f ([#27](https://github.com/kasp470f/portdrill/pull/27))

### Fixed
- ([`55c24c1`](https://github.com/kasp470f/portdrill/commit/55c24c1efadb4c2c5b2ad7b9c4b9724708ff7fb5)) fix: enhance SSH command parser to handle new line characters in tokens - @kasp470f ([#38](https://github.com/kasp470f/portdrill/pull/38))
- ([`5949eb4`](https://github.com/kasp470f/portdrill/commit/5949eb4ae6082602e2e500d1ce6a686b0a4d6ad7)) fix: improve scrollbar UX and structure in RuleList component - @kasp470f ([#37](https://github.com/kasp470f/portdrill/pull/37))
## v0.2.9 - (2026-08-11)

### Fixed
- ([`061a43c`](https://github.com/kasp470f/portdrill/commit/061a43c03ac4f9197da8a96e9374c345ad913844)) fix: resolve overflow issues in RuleList component and adjust styles - @kasp470f ([#26](https://github.com/kasp470f/portdrill/pull/26))
## v0.2.8 - (2026-08-09)

### Added
- ([`f6dc4bc`](https://github.com/kasp470f/portdrill/commit/f6dc4bc46e6ea3c2f15b84a70f644623beb290ca)) changelog: improve entry insertion logic to handle line endings and prevent duplicates - @kasp470f ([#13](https://github.com/kasp470f/portdrill/pull/13))
- ([`583d0a0`](https://github.com/kasp470f/portdrill/commit/583d0a038902a964bf5ce7fb8f52ba55bc7f62e1)) feat: enhance scrollbar styles - @kasp470f ([#14](https://github.com/kasp470f/portdrill/pull/14))

### Fixed
- ([`545bf34`](https://github.com/kasp470f/portdrill/commit/545bf34ff2e9c53b4c5543eb22b734aec9de4d4b)) fix: removed the old changelog workflow - @kasp470f ([#21](https://github.com/kasp470f/portdrill/pull/21))
- ([`8177e26`](https://github.com/kasp470f/portdrill/commit/8177e26443359614a40b4e5e9014baee565c12af)) fix: correct regex construction to avoid syntax error - @kasp470f ([#19](https://github.com/kasp470f/portdrill/pull/19))
- ([`a83ca36`](https://github.com/kasp470f/portdrill/commit/a83ca366ecf8ad3272971a821624406648356766)) fix: Improve entry insertion logic and remove duplicate entries - @kasp470f ([#12](https://github.com/kasp470f/portdrill/pull/12))
## v0.2.5 - (2026-08-09)

### Added
- ([`6447736`](https://github.com/kasp470f/portdrill/commit/644773694a4077edc1eab8066b52b92d9c6da1b8)) feat: single instance + visible update errors - @kasp470f ([#11](https://github.com/kasp470f/portdrill/pull/11))

## v0.2.2 - (2026-08-09)

### Added
- ([`69520a9`](https://github.com/kasp470f/portdrill/commit/69520a98940bd5928a0461e9599808f28b740ce6)) feat: check for updates from system tray - @kasp470f ([#10](https://github.com/kasp470f/portdrill/pull/10))

## v0.2.1 - (2026-08-08)

### Fixed
- ([`714522d`](https://github.com/kasp470f/portdrill/commit/714522d8eca6c56647a2812f412deeb7056fb77c)) fix: Update version and activate updater plugin in Tauri config - @kasp470f ([#9](https://github.com/kasp470f/portdrill/pull/9))
- Fixed the deploy workflow.

## v0.2.0 - (2026-08-08)

### Added
- ([`aadd976`](https://github.com/kasp470f/portdrill/commit/aadd9769b293722fefc2fd42a38f7d7bc9b51ec7)) feat: auto-updater with version display - @kasp470f ([#8](https://github.com/kasp470f/portdrill/pull/8))
- ([`4338e4d`](https://github.com/kasp470f/portdrill/commit/4338e4dda0fcc019fc814b5c97d7346ca2620f6b)) feat: added scss and made some ux changes to help improve layout - @kasp470f ([#7](https://github.com/kasp470f/portdrill/pull/7))
- ([`ab3d4cf`](https://github.com/kasp470f/portdrill/commit/ab3d4cffe235eb54451f25b42d5299f77f58f8c7)) feat: add app icon to header and create module declaration for PNG files - @kasp470f ([#6](https://github.com/kasp470f/portdrill/pull/6))
- ([`69baac6`](https://github.com/kasp470f/portdrill/commit/69baac6d966d3b83092bd4eb8637ada5b318e232)) feat: slight improvement to UI - @kasp470f ([#5](https://github.com/kasp470f/portdrill/pull/5))
