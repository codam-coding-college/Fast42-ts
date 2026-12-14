## [3.2.1](https://github.com/codam-coding-college/Fast42-ts/compare/v3.2.0...v3.2.1) (2026-12-14)


### Bug Fixes

* **deps:** update cross-spawn to 7.1.0 ([efe2e03](https://github.com/codam-coding-college/Fast42-ts/commit/efe2e03a4c81505a29b9368da7e76efd7caa6408))

# [3.2.0](https://github.com/codam-coding-college/Fast42-ts/compare/v3.1.1...v3.2.0) (2026-11-03)


### Bug Fixes

* return the original 401/403 instead of rejecting when re-authentication fails ([acadff0](https://github.com/codam-coding-college/Fast42-ts/commit/acadff0bf078ae3876c4fce33f9d7b513bb2ff80))


### Features

* add CDN downloading functionality ([15942c0](https://github.com/codam-coding-college/Fast42-ts/commit/15942c0fdb8549918e0ceca6d316551be95840fd))

## [3.1.1](https://github.com/codam-coding-college/Fast42-ts/compare/v3.1.0...v3.1.1) (2026-07-30)


### Bug Fixes

* fix permanent 401 errors when making an API request within the last few seconds of an API token's lifetime ([40ea88d](https://github.com/codam-coding-college/Fast42-ts/commit/40ea88d69464c8c678b85c527353db8629835c73))

# [3.1.0](https://github.com/codam-coding-college/Fast42-ts/compare/v3.0.0...v3.1.0) (2026-07-13)


### Features

* add Intra v3 API support ([#54](https://github.com/codam-coding-college/Fast42-ts/issues/54)) ([7acdc93](https://github.com/codam-coding-college/Fast42-ts/commit/7acdc9331607db5a4ddc762523a4c8295344b3aa))

# [3.0.0](https://github.com/codam-coding-college/Fast42-ts/compare/v2.2.0...v3.0.0) (2026-06-24)


### Features

* auto retry rate limit ([#53](https://github.com/codam-coding-college/Fast42-ts/issues/53)) ([fb335c6](https://github.com/codam-coding-college/Fast42-ts/commit/fb335c6ce5288df5eab7797134f7512c17493f48))
* use native fetch instead of node-fetch ([a878ea2](https://github.com/codam-coding-college/Fast42-ts/commit/a878ea22d3ab97ad489eae532c19e069a5517133))


### BREAKING CHANGES

* node-fetch has been removed. Consumers must run on Node.js 18 or newer, and the exported Response type is now the native (undici) Response rather than node-fetch's. The methods this library uses are identical, but code relying on node-fetch-specific Response behavior (e.g. body as a Node stream) may need adjusting.
