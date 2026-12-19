# Changelog

## [0.3.1](https://github.com/Yornik/go-practice-web/compare/v0.3.0...v0.3.1) (2026-12-19)


### Bug Fixes

* **deps:** update go to 1.27.4 ([#12](https://github.com/Yornik/go-practice-web/issues/12)) ([47cb8ee](https://github.com/Yornik/go-practice-web/commit/47cb8ee7ba0b054712b8045869011da1f9ed1787))
* **deps:** update go to 1.27.5 ([#30](https://github.com/Yornik/go-practice-web/issues/30)) ([a21a4d1](https://github.com/Yornik/go-practice-web/commit/a21a4d1a19f9f625582b12a37ba7cfd4af457a96))
* **deps:** update module github.com/dlclark/regexp2/v2 to v2.14.0 ([#21](https://github.com/Yornik/go-practice-web/issues/21)) ([5decc06](https://github.com/Yornik/go-practice-web/commit/5decc0628e3315736d3146cb95d7fd96e79c3232))
* **deps:** update module github.com/dustin/go-humanize to v1.1.0 ([#22](https://github.com/Yornik/go-practice-web/issues/22)) ([6f4dcfe](https://github.com/Yornik/go-practice-web/commit/6f4dcfe6f4d3c114aed11a59f189b4070bdc4034))
* **deps:** update module github.com/fxamacker/cbor/v2 to v2.10.0 ([#23](https://github.com/Yornik/go-practice-web/issues/23)) ([e696bb1](https://github.com/Yornik/go-practice-web/commit/e696bb1ad4f5be493bdca06eafcc4ffcfada2ffd))
* **deps:** update module github.com/ncruces/go-strftime to v1.2.0 ([#24](https://github.com/Yornik/go-practice-web/issues/24)) ([5948602](https://github.com/Yornik/go-practice-web/commit/594860218c3f72066bf9a01ccc0a2d3c17bf01a8))
* **deps:** update module github.com/ncruces/go-strftime to v1.2.2 ([#32](https://github.com/Yornik/go-practice-web/issues/32)) ([d4f3f9d](https://github.com/Yornik/go-practice-web/commit/d4f3f9d5bfd2f5a8b0b5d95a1626b5054419c33a))
* **deps:** update module github.com/philhofer/fwd to v1.2.1 ([#13](https://github.com/Yornik/go-practice-web/issues/13)) ([3d6538b](https://github.com/Yornik/go-practice-web/commit/3d6538bf7fc955349b788b5a1d01640c8b943a92))
* **deps:** update module github.com/phpdave11/gofpdi to v1.0.16 ([#16](https://github.com/Yornik/go-practice-web/issues/16)) ([cc4f13e](https://github.com/Yornik/go-practice-web/commit/cc4f13e200c335001b5d2531793f9526f5e41f3a))
* **deps:** update module github.com/pkg/errors to v0.9.1 ([#25](https://github.com/Yornik/go-practice-web/issues/25)) ([0a3b573](https://github.com/Yornik/go-practice-web/commit/0a3b57344b2aaf2b01d1ef8fa8e23d74f3e7c486))
* **deps:** update module github.com/signintech/gopdf to v0.38.4 ([#17](https://github.com/Yornik/go-practice-web/issues/17)) ([cc7b1d5](https://github.com/Yornik/go-practice-web/commit/cc7b1d5f56c5557259d87041dc76760a86f49f6f))
* **deps:** update module github.com/tinylib/msgp to v1.6.5 ([#18](https://github.com/Yornik/go-practice-web/issues/18)) ([7f274bd](https://github.com/Yornik/go-practice-web/commit/7f274bd1453f0742b6e12f27c7e97d7c79a09f83))
* **deps:** update module github.com/yuin/goldmark to v1.8.7 ([#19](https://github.com/Yornik/go-practice-web/issues/19)) ([1fa5f6b](https://github.com/Yornik/go-practice-web/commit/1fa5f6b0ad01e177a94b8ae2127e801493fadcf0))
* **deps:** update module github.com/yuin/goldmark to v1.8.8 ([#33](https://github.com/Yornik/go-practice-web/issues/33)) ([91253bb](https://github.com/Yornik/go-practice-web/commit/91253bb731b0d39355b8b31df508a149e6269832))
* **deps:** update the course to a051dbf ([#29](https://github.com/Yornik/go-practice-web/issues/29)) ([58fc3f2](https://github.com/Yornik/go-practice-web/commit/58fc3f2eb13ae17e394f1eb5f1e687d55b8e7825))

## [0.3.0](https://github.com/Yornik/go-practice-web/compare/v0.2.0...v0.3.0) (2026-10-22)


### Features

* redesign the site as the Vesper Labs training portal ([1c41b31](https://github.com/Yornik/go-practice-web/commit/1c41b3117661a163db8f8a94bf009f447cb2ac82))

## [0.2.0](https://github.com/Yornik/go-practice-web/compare/v0.1.1...v0.2.0) (2026-10-22)


### Features

* migrate stored slugs and certificate kinds to the course of 50 ([6c5afbd](https://github.com/Yornik/go-practice-web/commit/6c5afbddc0932b4159b7b70561819f779fd4027a))
* read certificates through the course renames and fit 10 tiers in the PDF ([2892324](https://github.com/Yornik/go-practice-web/commit/28923240455c1dabac80e18d3155db9ea68358a9))
* read tier names and renamed exercise slugs from the course ([68d1ecb](https://github.com/Yornik/go-practice-web/commit/68d1ecbfe40662729f230b12b38c5437eec5db48))
* serve the course of 50 exercises in 10 tiers ([684f310](https://github.com/Yornik/go-practice-web/commit/684f31076c96aeb26a912b5901d3e4059dd522c5))
* serve the course of 50 with old links, earlier certificates and course counts ([3f6f208](https://github.com/Yornik/go-practice-web/commit/3f6f20880383b5cd852b607150b80b1bdcfec86e))


### Bug Fixes

* back up the database before a migration and redirect old slugs with 302 ([a812d4b](https://github.com/Yornik/go-practice-web/commit/a812d4bd023723ab6dec469724ae7e817eda2a52))
* move code kept under an old slug to the renamed exercise ([4ec83e6](https://github.com/Yornik/go-practice-web/commit/4ec83e677ec2e7a78929e1d50818cb40526924b7))
* point explanations at the first exercise that teaches the concept ([52198e9](https://github.com/Yornik/go-practice-web/commit/52198e9ff333c123318c55e0216452f893a65938))
* say what a certificate of the first course was issued as ([5cb32b1](https://github.com/Yornik/go-practice-web/commit/5cb32b1f7eff6d9ad07af6bc29d6642664d6c9c4))
* serve the course with the 12-linefilter and 29-grep fixes ([f74d9a6](https://github.com/Yornik/go-practice-web/commit/f74d9a671cef65efb4425634e82f5f9e958cc0f4))
* serve the course with the 12-linefilter and 29-grep fixes ([511aa8d](https://github.com/Yornik/go-practice-web/commit/511aa8dc0f5731c4fbd92bfcc9df305b5f66659d))
* tell learners the runner is updating when it lacks an exercise ([61fc023](https://github.com/Yornik/go-practice-web/commit/61fc023c616d9cedb9fee1d05062297e9cf42042))

## [0.1.1](https://github.com/Yornik/go-practice-web/compare/v0.1.0...v0.1.1) (2026-10-21)


### Bug Fixes

* keep site CSS out of the editor's suggest list and find widget ([ae60a52](https://github.com/Yornik/go-practice-web/commit/ae60a5256b4920ff0562959c60ade75f635c832a))
* keep site CSS out of the editor's suggest list and find widget ([c560f73](https://github.com/Yornik/go-practice-web/commit/c560f730b943f65dab494bb3dbf4ac3fce182670))
* rename the remaining site classes that Monaco also uses ([1b1c1fc](https://github.com/Yornik/go-practice-web/commit/1b1c1fca687f0139183c617806097148fc0d0431))

## 0.1.0 (2026-10-17)


### Features

* Go Practice web IDE with passkey accounts, a sandboxed runner and certificates ([6dfc87e](https://github.com/Yornik/go-practice-web/commit/6dfc87ea31ba423df864fbd466ac6fd99238f303))
* release with Release Please ([5f0e598](https://github.com/Yornik/go-practice-web/commit/5f0e598ee68736be51ac1e10dcbe4d3a507caaa6))
* require a verified email before the course ([a3c4744](https://github.com/Yornik/go-practice-web/commit/a3c47441d4eda81ebd935468bbf8f610299af524))
