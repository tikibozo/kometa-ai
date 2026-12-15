# Changelog

## [0.5.12](https://github.com/tikibozo/kometa-ai/compare/v0.5.11...v0.5.12) (2026-12-15)


### Bug Fixes

* exit promptly on SIGTERM while waiting for the next run ([#52](https://github.com/tikibozo/kometa-ai/issues/52)) ([2528ad4](https://github.com/tikibozo/kometa-ai/commit/2528ad45c24012c21d2695cf495e5e2841041a44))

## [0.5.11](https://github.com/tikibozo/kometa-ai/compare/v0.5.10...v0.5.11) (2026-10-18)


### Bug Fixes

* **deps:** update python docker tag to v3.15 ([#48](https://github.com/tikibozo/kometa-ai/issues/48)) ([c053fda](https://github.com/tikibozo/kometa-ai/commit/c053fdac0cd11067dccc16a63886bf7d5d6d4a91))

## [0.5.10](https://github.com/tikibozo/kometa-ai/compare/v0.5.9...v0.5.10) (2026-09-25)


### Bug Fixes

* re-evaluate metadata changes in every collection, not just the first ([#45](https://github.com/tikibozo/kometa-ai/issues/45)) ([cadf836](https://github.com/tikibozo/kometa-ai/commit/cadf836bff0f5d7739ff0f6e3026f3f1138ccd9f))

## [0.5.9](https://github.com/tikibozo/kometa-ai/compare/v0.5.8...v0.5.9) (2026-08-21)


### Bug Fixes

* **docker:** apt-get upgrade + drop pip in the final stage ([#40](https://github.com/tikibozo/kometa-ai/issues/40)) ([27568e5](https://github.com/tikibozo/kometa-ai/commit/27568e5849f3ef09a78bac31a1eca4b4ef97e7d9))

## [0.5.8](https://github.com/tikibozo/kometa-ai/compare/v0.5.7...v0.5.8) (2026-08-21)


### Bug Fixes

* drop +/- signs from report summary table counts ([#41](https://github.com/tikibozo/kometa-ai/issues/41)) ([34f07fe](https://github.com/tikibozo/kometa-ai/commit/34f07fee3f22d87af2586e86ffc2af1779ee96ae))

## [0.5.7](https://github.com/tikibozo/kometa-ai/compare/v0.5.6...v0.5.7) (2026-08-02)


### Bug Fixes

* additional logging improvements ([4d2c4e2](https://github.com/tikibozo/kometa-ai/commit/4d2c4e2196f9a8d6a715752e2125fa7b313972f8))

## [0.5.6](https://github.com/tikibozo/kometa-ai/compare/v0.5.5...v0.5.6) (2026-08-02)


### Bug Fixes

* additional logging improvements ([95dfd16](https://github.com/tikibozo/kometa-ai/commit/95dfd16ad9e5bada36c4aa8156559ef36f8cd7c7))

## [0.5.5](https://github.com/tikibozo/kometa-ai/compare/v0.5.4...v0.5.5) (2026-08-02)


### Bug Fixes

* additional logging improvements ([f767ff8](https://github.com/tikibozo/kometa-ai/commit/f767ff866abfc1f8c0c883b62a721c94b09b99de))

## [0.5.4](https://github.com/tikibozo/kometa-ai/compare/v0.5.3...v0.5.4) (2026-08-02)


### Bug Fixes

* additional logging improvements ([fee7fe0](https://github.com/tikibozo/kometa-ai/commit/fee7fe0a888d3558cf18de334fe14a24c26626f1))

## [0.5.3](https://github.com/tikibozo/kometa-ai/compare/v0.5.2...v0.5.3) (2026-08-02)


### Bug Fixes

* additional logging improvements ([dfdbdc0](https://github.com/tikibozo/kometa-ai/commit/dfdbdc0311cfd7d8fb537f1e0878a11f70af5e4e))

## [0.5.2](https://github.com/tikibozo/kometa-ai/compare/v0.5.1...v0.5.2) (2026-08-02)


### Bug Fixes

* additional logging improvements ([#33](https://github.com/tikibozo/kometa-ai/issues/33)) ([8dd83f8](https://github.com/tikibozo/kometa-ai/commit/8dd83f897a3976cab1d5b9fc200161c14b77b7c0))

## [0.5.1](https://github.com/tikibozo/kometa-ai/compare/v0.5.0...v0.5.1) (2026-08-01)


### Bug Fixes

* quiet routine operational logging (INFO -&gt; DEBUG) ([#30](https://github.com/tikibozo/kometa-ai/issues/30)) ([aaef462](https://github.com/tikibozo/kometa-ai/commit/aaef4623b0fe0c7378b629e45dbdc37aa59763c1))

## [0.5.0](https://github.com/tikibozo/kometa-ai/compare/v0.4.3...v0.5.0) (2026-08-01)


### Features

* report per-collection completeness + run budget/quota status ([#28](https://github.com/tikibozo/kometa-ai/issues/28)) ([95d6829](https://github.com/tikibozo/kometa-ai/commit/95d682960234116d9aba1edf1783edd63016d889))

## [0.4.3](https://github.com/tikibozo/kometa-ai/compare/v0.4.2...v0.4.3) (2026-08-01)


### Bug Fixes

* make --dry-run/--collection one-shot; dry-run skips the run lock ([#26](https://github.com/tikibozo/kometa-ai/issues/26)) ([3b7214f](https://github.com/tikibozo/kometa-ai/commit/3b7214f5f357b630e1c498bd56a8ca749bc0c7e4))

## [0.4.2](https://github.com/tikibozo/kometa-ai/compare/v0.4.1...v0.4.2) (2026-07-27)


### Bug Fixes

* accurate change count + HTML status email ([#24](https://github.com/tikibozo/kometa-ai/issues/24)) ([09fa508](https://github.com/tikibozo/kometa-ai/commit/09fa508365dbce7da822ff3130152e52fbc7fa4f))

## [0.4.1](https://github.com/tikibozo/kometa-ai/compare/v0.4.0...v0.4.1) (2026-07-14)


### Bug Fixes

* **deps:** update python docker tag to v3.14 ([#20](https://github.com/tikibozo/kometa-ai/issues/20)) ([21464f2](https://github.com/tikibozo/kometa-ai/commit/21464f27ad72c141bf9f5ef79ec2203dda239a4f))

## [0.4.0](https://github.com/tikibozo/kometa-ai/compare/v0.3.0...v0.4.0) (2026-07-07)


### Features

* pace backfill with candidate prefilter, per-run budget, prompt caching ([#17](https://github.com/tikibozo/kometa-ai/issues/17)) ([d18f293](https://github.com/tikibozo/kometa-ai/commit/d18f2933e5940b277769b78b6a9d190c3c1f5e8c))

## [0.3.0](https://github.com/tikibozo/kometa-ai/compare/v0.2.6...v0.3.0) (2026-07-07)


### Features

* re-evaluate a collection when its prompt changes ([#14](https://github.com/tikibozo/kometa-ai/issues/14)) ([1d4bbf9](https://github.com/tikibozo/kometa-ai/commit/1d4bbf94f6912a3e0fea25e57a3c41a90fc8b314))


### Bug Fixes

* prevent concurrent runs from clobbering Radarr tags ([#15](https://github.com/tikibozo/kometa-ai/issues/15)) ([4aa27c7](https://github.com/tikibozo/kometa-ai/commit/4aa27c73cb7ce617e11d4e5a025fd4fa3b6d64d9))

## [0.2.6](https://github.com/tikibozo/kometa-ai/compare/v0.2.5...v0.2.6) (2026-07-07)


### Bug Fixes

* stop the run gracefully when Claude hits a usage limit ([#12](https://github.com/tikibozo/kometa-ai/issues/12)) ([2513873](https://github.com/tikibozo/kometa-ai/commit/2513873d2ee1eadb196f4acf280a15234826c63a))

## [0.2.5](https://github.com/tikibozo/kometa-ai/compare/v0.2.4...v0.2.5) (2026-07-06)


### Documentation

* document CLAUDE_CODE_OAUTH_TOKEN auth for the cli backend ([5546d25](https://github.com/tikibozo/kometa-ai/commit/5546d25f322dccf9d73aa048ecf93b79af5aa0a9))

## [0.2.4](https://github.com/tikibozo/kometa-ai/compare/v0.2.3...v0.2.4) (2026-07-06)


### Bug Fixes

* strip YAML quoting from parsed collection names ([#9](https://github.com/tikibozo/kometa-ai/issues/9)) ([c6dd38b](https://github.com/tikibozo/kometa-ai/commit/c6dd38b969a32556e5ac95413b1f7ee4401ccfc8))

## [0.2.3](https://github.com/tikibozo/kometa-ai/compare/v0.2.2...v0.2.3) (2026-07-06)


### Bug Fixes

* tolerate a read-only kometa-config mount in the entrypoint ([#7](https://github.com/tikibozo/kometa-ai/issues/7)) ([58a2ade](https://github.com/tikibozo/kometa-ai/commit/58a2ade4684f9b6727b8e0a7caf087c55eb45f72))

## [0.2.2](https://github.com/tikibozo/kometa-ai/compare/v0.2.1...v0.2.2) (2026-07-06)


### Bug Fixes

* entrypoint installs the Claude CLI on demand for CLAUDE_BACKEND=cli ([#5](https://github.com/tikibozo/kometa-ai/issues/5)) ([d58ac52](https://github.com/tikibozo/kometa-ai/commit/d58ac523ca1dd0cddcb064695a36337031b2fe34))

## [0.2.1](https://github.com/tikibozo/kometa-ai/compare/v0.2.0...v0.2.1) (2026-07-06)


### Bug Fixes

* **deps:** move base image off EOL bullseye to python:3.12-slim ([694d02b](https://github.com/tikibozo/kometa-ai/commit/694d02b45c4d00e0ad3f89a5f327f299dfc94037))

## [0.2.0](https://github.com/tikibozo/kometa-ai/compare/v0.1.0...v0.2.0) (2026-07-06)


### Features

* fix decision oscillation, add subscription backend and metadata enrichment ([#1](https://github.com/tikibozo/kometa-ai/issues/1)) ([971ffc7](https://github.com/tikibozo/kometa-ai/commit/971ffc7d2683dd84870d44e6a25b5d92d6ec6d92))
