# Changelog

## [1.0.3](https://github.com/clappingmonkey/zuul-mcp/compare/v1.0.2...v1.0.3) (2026-12-29)


### Bug Fixes

* **client:** decompress gzip-stored build logs ([#180](https://github.com/clappingmonkey/zuul-mcp/issues/180)) ([6b930b8](https://github.com/clappingmonkey/zuul-mcp/commit/6b930b8240c01789fb95077248890314f7d67f32))

## [1.0.2](https://github.com/clappingmonkey/zuul-mcp/compare/v1.0.1...v1.0.2) (2026-12-29)


### Bug Fixes

* **client:** send the Zuul token to logs on the Zuul origin ([#179](https://github.com/clappingmonkey/zuul-mcp/issues/179)) ([911bf44](https://github.com/clappingmonkey/zuul-mcp/commit/911bf445d2feb0be0611fb570883f54df1a190e5))
* **deps:** update module github.com/mark3labs/mcp-go to v1.7.0 ([#166](https://github.com/clappingmonkey/zuul-mcp/issues/166)) ([f028987](https://github.com/clappingmonkey/zuul-mcp/commit/f028987123544fcba3770b46b1b846c8e5016902))
* **deps:** update module github.com/mark3labs/mcp-go to v1.8.0 ([#168](https://github.com/clappingmonkey/zuul-mcp/issues/168)) ([e0d7227](https://github.com/clappingmonkey/zuul-mcp/commit/e0d72278fe7cb51dbe1e3d9095635fd9896957fb))
* **deps:** update module github.com/mark3labs/mcp-go to v1.9.0 ([#174](https://github.com/clappingmonkey/zuul-mcp/issues/174)) ([9c7a7a7](https://github.com/clappingmonkey/zuul-mcp/commit/9c7a7a7bd126b0f6f9cdc67a6ec41eef327fb1f1))

## [1.0.1](https://github.com/clappingmonkey/zuul-mcp/compare/v1.0.0...v1.0.1) (2026-11-22)


### Documentation

* show the real -version output of a release build ([#157](https://github.com/clappingmonkey/zuul-mcp/issues/157)) ([c5b7ba1](https://github.com/clappingmonkey/zuul-mcp/commit/c5b7ba169278428a9ee71d76738c840d5dd38c66))

## [1.0.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.14.1...v1.0.0) (2026-11-21)


### ⚠ BREAKING CHANGES

* **server:** annotate tools, hide write tools without a token, add read-only mode ([#147](https://github.com/clappingmonkey/zuul-mcp/issues/147))
* **security:** harden log fetching, HTTP transports and configuration ([#146](https://github.com/clappingmonkey/zuul-mcp/issues/146))
* **api:** align client, models and tools with the real Zuul REST API ([#145](https://github.com/clappingmonkey/zuul-mcp/issues/145))

### Features

* **cli:** graceful shutdown, structured logging and secret files ([#148](https://github.com/clappingmonkey/zuul-mcp/issues/148)) ([0259c92](https://github.com/clappingmonkey/zuul-mcp/commit/0259c9224e17bc08f1bdd6049de7ff1503a626b6))
* **server:** annotate tools, hide write tools without a token, add read-only mode ([#147](https://github.com/clappingmonkey/zuul-mcp/issues/147)) ([9c27e8c](https://github.com/clappingmonkey/zuul-mcp/commit/9c27e8c2138094a15d11ed1f6813bad43296e52c))


### Bug Fixes

* **api:** align client, models and tools with the real Zuul REST API ([#145](https://github.com/clappingmonkey/zuul-mcp/issues/145)) ([0a1cee9](https://github.com/clappingmonkey/zuul-mcp/commit/0a1cee95fabe2eb1702c2aa69d6f3e783dd324b8))
* **ci:** request only app permissions the release installation grants ([#156](https://github.com/clappingmonkey/zuul-mcp/issues/156)) ([6e96d90](https://github.com/clappingmonkey/zuul-mcp/commit/6e96d904a4e0a83ce4982d47c1d168d8614c2292))
* **deps:** update module github.com/mark3labs/mcp-go to v1.1.0 ([#111](https://github.com/clappingmonkey/zuul-mcp/issues/111)) ([2ddb5e5](https://github.com/clappingmonkey/zuul-mcp/commit/2ddb5e5ec352865648b706542db0c8028f6a8d11))
* **deps:** update module github.com/mark3labs/mcp-go to v1.1.1 ([#115](https://github.com/clappingmonkey/zuul-mcp/issues/115)) ([6901826](https://github.com/clappingmonkey/zuul-mcp/commit/690182633f081f4f11f8a0c9378207faedfae97b))
* **deps:** update module github.com/mark3labs/mcp-go to v1.2.0 ([#126](https://github.com/clappingmonkey/zuul-mcp/issues/126)) ([3b6044f](https://github.com/clappingmonkey/zuul-mcp/commit/3b6044fdf0f743308e79c6fcd66f5152d569ec70))
* **deps:** update module github.com/mark3labs/mcp-go to v1.2.1 ([#127](https://github.com/clappingmonkey/zuul-mcp/issues/127)) ([5c98fbd](https://github.com/clappingmonkey/zuul-mcp/commit/5c98fbd925cc89db931d865e3722d94b5e507058))
* **deps:** update module github.com/mark3labs/mcp-go to v1.3.0 ([#131](https://github.com/clappingmonkey/zuul-mcp/issues/131)) ([7da7d5b](https://github.com/clappingmonkey/zuul-mcp/commit/7da7d5bb30db47ad714de581117a3a05bc740a50))
* **deps:** update module github.com/mark3labs/mcp-go to v1.4.0 ([#135](https://github.com/clappingmonkey/zuul-mcp/issues/135)) ([f03868e](https://github.com/clappingmonkey/zuul-mcp/commit/f03868ec650093383abe73fa3098c00593e16e60))
* **deps:** update module github.com/mark3labs/mcp-go to v1.5.0 ([#137](https://github.com/clappingmonkey/zuul-mcp/issues/137)) ([ddb9bda](https://github.com/clappingmonkey/zuul-mcp/commit/ddb9bdaf8cbdf71f8abe0621b1c75e3298baa668))
* **deps:** update module github.com/mark3labs/mcp-go to v1.6.0 ([#150](https://github.com/clappingmonkey/zuul-mcp/issues/150)) ([c63adc7](https://github.com/clappingmonkey/zuul-mcp/commit/c63adc7c341ceb6b422017d24bc393d2add12730))
* **security:** harden log fetching, HTTP transports and configuration ([#146](https://github.com/clappingmonkey/zuul-mcp/issues/146)) ([a331945](https://github.com/clappingmonkey/zuul-mcp/commit/a33194560c0489d29d71630d97c2f8586f78ac36))
* **server:** stop silently dropping read filters and page config errors ([#152](https://github.com/clappingmonkey/zuul-mcp/issues/152)) ([0d75266](https://github.com/clappingmonkey/zuul-mcp/commit/0d752664d4e0c02a92c263de937395b9e9874e9e))


### Documentation

* fix stale Go/dependency notes and document release verification and linting ([#154](https://github.com/clappingmonkey/zuul-mcp/issues/154)) ([cc72f02](https://github.com/clappingmonkey/zuul-mcp/commit/cc72f02e114c54eb28f24dd5bc76ec8dcc89c3fb))

## [0.14.1](https://github.com/clappingmonkey/zuul-mcp/compare/v0.14.0...v0.14.1) (2026-09-11)


### Bug Fixes

* **deps:** update go dependencies to v0.55.0 ([#66](https://github.com/clappingmonkey/zuul-mcp/issues/66)) ([d688443](https://github.com/clappingmonkey/zuul-mcp/commit/d688443482fdd73da2418fa4c1005e4e11a62b05))
* **deps:** update module github.com/mark3labs/mcp-go to v0.55.1 ([#71](https://github.com/clappingmonkey/zuul-mcp/issues/71)) ([04b1a85](https://github.com/clappingmonkey/zuul-mcp/commit/04b1a85e7b62bf675a3a44dae17dd322e6bc0366))
* **deps:** update module github.com/mark3labs/mcp-go to v0.56.0 ([#77](https://github.com/clappingmonkey/zuul-mcp/issues/77)) ([8ae9d83](https://github.com/clappingmonkey/zuul-mcp/commit/8ae9d83a8f22044967b4ac5ef9efd48c1a26810d))
* **deps:** update module github.com/mark3labs/mcp-go to v0.57.0 ([#83](https://github.com/clappingmonkey/zuul-mcp/issues/83)) ([4dd219e](https://github.com/clappingmonkey/zuul-mcp/commit/4dd219ee5aa67bb4d6310474fa71aa22e82a2150))
* **deps:** update module github.com/mark3labs/mcp-go to v0.58.0 ([#97](https://github.com/clappingmonkey/zuul-mcp/issues/97)) ([d253fa9](https://github.com/clappingmonkey/zuul-mcp/commit/d253fa9ecfdacf1b432bfb868eb6c05a146d858e))
* **deps:** update module github.com/mark3labs/mcp-go to v1 ([#104](https://github.com/clappingmonkey/zuul-mcp/issues/104)) ([c15246c](https://github.com/clappingmonkey/zuul-mcp/commit/c15246cf5d4d85626ea1b2e10a67d0ea59c87333))

## [0.14.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.13.0...v0.14.0) (2026-06-15)


### Features

* add get_change_status MCP tool ([#62](https://github.com/clappingmonkey/zuul-mcp/issues/62)) ([4dd012d](https://github.com/clappingmonkey/zuul-mcp/commit/4dd012dc0f58c6e6e67c2a7edb42bd37a1176e78))
* add list_system_events MCP tool ([#63](https://github.com/clappingmonkey/zuul-mcp/issues/63)) ([f20d29c](https://github.com/clappingmonkey/zuul-mcp/commit/f20d29ce74c026ab68e8be1bb35f7b14270184d9))


### Documentation

* update README for 29 MCP tools ([#65](https://github.com/clappingmonkey/zuul-mcp/issues/65)) ([73fad96](https://github.com/clappingmonkey/zuul-mcp/commit/73fad964ad9826d15da9347e1a70bfbc0166d455))

## [0.13.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.12.2...v0.13.0) (2026-06-15)


### Features

* add get_autohold MCP tool ([#61](https://github.com/clappingmonkey/zuul-mcp/issues/61)) ([441157b](https://github.com/clappingmonkey/zuul-mcp/commit/441157b80fb15e22fd7ed2ec6ceda323c460287c))
* add list_components MCP tool ([#60](https://github.com/clappingmonkey/zuul-mcp/issues/60)) ([5f1afef](https://github.com/clappingmonkey/zuul-mcp/commit/5f1afef944add76a3499918e2749cc8a4f62d76c))


### Documentation

* add Glama score badge ([054ac3c](https://github.com/clappingmonkey/zuul-mcp/commit/054ac3cca645eed0853ddb0176a1a9029f7b8c29))

## [0.12.2](https://github.com/clappingmonkey/zuul-mcp/compare/v0.12.1...v0.12.2) (2026-05-31)


### Bug Fixes

* **deps:** update go dependencies ([#49](https://github.com/clappingmonkey/zuul-mcp/issues/49)) ([b3cd1df](https://github.com/clappingmonkey/zuul-mcp/commit/b3cd1df5dde55b4b6a5e7635cee8bec0adda20b4))


### Documentation

* update dependency workflow after go_deps.from_file() migration ([#51](https://github.com/clappingmonkey/zuul-mcp/issues/51)) ([c54e961](https://github.com/clappingmonkey/zuul-mcp/commit/c54e961b68ba5870b87560335c49db61efe7b90c))

## [0.12.1](https://github.com/clappingmonkey/zuul-mcp/compare/v0.12.0...v0.12.1) (2026-05-31)


### Bug Fixes

* use boolean true for platformCommit instead of string 'enabled' ([0f27ba9](https://github.com/clappingmonkey/zuul-mcp/commit/0f27ba94588468312f245433985f759c1f7e7ab5))

## [0.12.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.11.0...v0.12.0) (2026-05-30)


### Features

* add custom regex manager to bump Go SDK version in MODULE.bazel ([80214a6](https://github.com/clappingmonkey/zuul-mcp/commit/80214a6b2e5f015dc422648ac9bd51efe6f12757))


### Bug Fixes

* add RENOVATE_REPOSITORIES using github.repository context ([5eb6ae8](https://github.com/clappingmonkey/zuul-mcp/commit/5eb6ae84c5d4d5d6d8e0fa99e3d672cc80423a26))
* pin renovatebot/github-action to v46.1.14 and use full image ([19dbac0](https://github.com/clappingmonkey/zuul-mcp/commit/19dbac00b16bef6a6ee0c790981054198e2a32e3))
* simplify renovate-approve workflow using event context for label check ([683ba4b](https://github.com/clappingmonkey/zuul-mcp/commit/683ba4b77d32a0baaa9e5a36b6d3abd0c0b2c10a))
* use correct renovatebot/github-action version (v46) ([cdac459](https://github.com/clappingmonkey/zuul-mcp/commit/cdac459676e04d8f5f008424ffd2d07978f179a3))
* use RENOVATE_ALLOWED_UNSAFE_EXECUTIONS for Bazel lock file regen ([6a3cd6d](https://github.com/clappingmonkey/zuul-mcp/commit/6a3cd6dd169c409e24580e97d52d01289d8c1824))
* use secrets for app ID and remove renovate-version full ([2577aec](https://github.com/clappingmonkey/zuul-mcp/commit/2577aec9fe6fec344a02d05a7c74f7ecae5c083c))

## [0.11.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.10.0...v0.11.0) (2026-05-22)


### Features

* add Homebrew tap automation to release workflow ([#33](https://github.com/clappingmonkey/zuul-mcp/issues/33)) ([b1983da](https://github.com/clappingmonkey/zuul-mcp/commit/b1983da6c5118138cee6f588bbe53468e6d2e212))

## [0.10.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.9.1...v0.10.0) (2026-05-12)


### Features

* add enqueue, dequeue, and promote MCP tools ([#29](https://github.com/clappingmonkey/zuul-mcp/issues/29)) ([921c140](https://github.com/clappingmonkey/zuul-mcp/commit/921c140c350a1c90d73234ade227a131e50fd8a9))

## [0.9.1](https://github.com/clappingmonkey/zuul-mcp/compare/v0.9.0...v0.9.1) (2026-05-12)


### Documentation

* update README with new tools ([#27](https://github.com/clappingmonkey/zuul-mcp/issues/27)) ([9646117](https://github.com/clappingmonkey/zuul-mcp/commit/9646117a7859df31cba12357f8f0f8ed08d4b3c3))

## [0.9.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.8.0...v0.9.0) (2026-05-12)


### Features

* add get_job_variants MCP tool ([#25](https://github.com/clappingmonkey/zuul-mcp/issues/25)) ([eb24f31](https://github.com/clappingmonkey/zuul-mcp/commit/eb24f318cdeb67459ca69536af1304af6899d6c0))

## [0.8.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.7.0...v0.8.0) (2026-05-12)


### Features

* add list_semaphores MCP tool ([#22](https://github.com/clappingmonkey/zuul-mcp/issues/22)) ([c8f0603](https://github.com/clappingmonkey/zuul-mcp/commit/c8f0603e58697570be7f41f3d1eb1f7a47e5d9ac))

## [0.7.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.6.0...v0.7.0) (2026-05-12)


### Features

* add list_connections MCP tool ([#20](https://github.com/clappingmonkey/zuul-mcp/issues/20)) ([8ca7147](https://github.com/clappingmonkey/zuul-mcp/commit/8ca7147983e0fcf06fcc00bf6cf19177991ea4be))

## [0.6.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.5.0...v0.6.0) (2026-05-12)


### Features

* add list_labels MCP tool ([#19](https://github.com/clappingmonkey/zuul-mcp/issues/19)) ([0b26804](https://github.com/clappingmonkey/zuul-mcp/commit/0b268046be45996d070b29f85347b35c45282b3d))

## [0.5.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.4.0...v0.5.0) (2026-05-12)


### Features

* add list_nodes MCP tool ([#17](https://github.com/clappingmonkey/zuul-mcp/issues/17)) ([7c5773d](https://github.com/clappingmonkey/zuul-mcp/commit/7c5773db3a2bfc567060c2bb02953ff16eb7429b))

## [0.4.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.3.0...v0.4.0) (2026-05-12)


### Features

* add get_buildset MCP tool ([#15](https://github.com/clappingmonkey/zuul-mcp/issues/15)) ([3eeda20](https://github.com/clappingmonkey/zuul-mcp/commit/3eeda209c4ebb371e414e9fc4b2fbfd7e9e8848b))

## [0.3.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.2.2...v0.3.0) (2026-03-18)


### Features

* add --env-file flag for loading configuration from file ([#12](https://github.com/clappingmonkey/zuul-mcp/issues/12)) ([cdd6584](https://github.com/clappingmonkey/zuul-mcp/commit/cdd6584902e555df3c890da9a842da59d1fe7383))

## [0.2.2](https://github.com/clappingmonkey/zuul-mcp/compare/v0.2.1...v0.2.2) (2026-03-17)


### Bug Fixes

* **models:** correct Build and Buildset to match Zuul API response fo… ([#10](https://github.com/clappingmonkey/zuul-mcp/issues/10)) ([232efe0](https://github.com/clappingmonkey/zuul-mcp/commit/232efe0d3e69c103b94305a68f969b22497d150c))

## [0.2.1](https://github.com/clappingmonkey/zuul-mcp/compare/v0.2.0...v0.2.1) (2026-03-17)


### Documentation

* add version badge, CLI options, and stamped build instructions ([#8](https://github.com/clappingmonkey/zuul-mcp/issues/8)) ([8e49657](https://github.com/clappingmonkey/zuul-mcp/commit/8e496574e862d896535a906a4f369729548b5ecd))

## [0.2.0](https://github.com/clappingmonkey/zuul-mcp/compare/v0.1.0...v0.2.0) (2026-03-17)


### Features

* add get_build_logs tool to fetch job output logs ([#3](https://github.com/clappingmonkey/zuul-mcp/issues/3)) ([f174309](https://github.com/clappingmonkey/zuul-mcp/commit/f174309731a1d25f943273bc504a875df65c7de7))


### Bug Fixes

* handle Zuul timestamps without timezone suffix ([#2](https://github.com/clappingmonkey/zuul-mcp/issues/2)) ([823c8d8](https://github.com/clappingmonkey/zuul-mcp/commit/823c8d85317f1514d381c17bd8d5a98e42dd1c2a))
