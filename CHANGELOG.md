## [3.0.9](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.8...v3.0.9) (2026-12-24)

### Bug Fixes

* **deps:** update dependency @vectorize-io/hindsight-coding-agents to ^0.10.0 ([#44](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/44)) ([1c8042d](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/1c8042d6446581f0a27dcd59e0840d62a3579112))

## [3.0.8](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.7...v3.0.8) (2026-12-16)


### Bug Fixes

* **deps:** update dependency @vectorize-io/hindsight-coding-agents to ^0.9.0 ([#37](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/37)) ([9a8a058](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/9a8a0585769f5dc5ba6058dbb5e7ad158e0e3127))

## [3.0.7](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.6...v3.0.7) (2026-10-12)


### Bug Fixes

* **ci:** run the Claude agent as chronova-agent[bot] and allow it in dependency review ([#22](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/22)) ([30699e5](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/30699e5a85f38511a54adbcc830d53a1c3c8bce9))

## [3.0.6](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.5...v3.0.6) (2026-10-10)


### Bug Fixes

* **ci:** stop double 👀 reaction on [@claude](https://github.com/claude) comments ([#21](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/21)) ([b0e71fe](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/b0e71fe9dbfddd6e40c9076c2ba672921d54e012))

## [3.0.5](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.4...v3.0.5) (2026-10-02)


### Bug Fixes

* **deps:** update dependency @vectorize-io/hindsight-coding-agents to ^0.8.0 ([#17](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/17)) ([efc2d9f](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/efc2d9f7033a9dc96556370da6e9762bcdbd5658))

## [3.0.4](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.3...v3.0.4) (2026-09-25)


### Bug Fixes

* **deps:** update dependency @vectorize-io/hindsight-coding-agents to ^0.7.0 ([#15](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/15)) ([66139dd](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/66139dd38733ee7d5e67a26efb61dc94bd2ff61d))

## [3.0.3](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.2...v3.0.3) (2026-09-12)


### Bug Fixes

* do not fail pack/publish when husky is unavailable ([2ab6a44](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/2ab6a44dbd616739bae3233f0e9fad934b1e44dd))

## [3.0.2](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.1...v3.0.2) (2026-09-12)


### Bug Fixes

* **ci:** quote command descriptions containing a colon ([d1e8077](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/d1e8077e501eafd6ada7a2f135ea0de3e5fda5bc))

## [3.0.1](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v3.0.0...v3.0.1) (2026-09-12)


### Bug Fixes

* **ci:** bind the head SHA with real jq, not gh api --jq ([bdada52](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/bdada5228d47ad11096240472f05245761c68c1f))

# [3.0.0](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v2.0.0...v3.0.0) (2026-09-12)


* feat!: retarget the plugin at the Antigravity desktop app ([1e42b46](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/1e42b46709f54de34ed231119e8c97bc2fb5e540))


### BREAKING CHANGES

* the install targets change. The MCP server moves from
~/.gemini/config/mcp_config.json to ~/.gemini/antigravity/mcp_config.json
(the old file is still cleaned on uninstall, and --shared-mcp writes it
again), and the companion skill moves from ~/.gemini/config/skills into the
plugin bundle at ~/.gemini/config/plugins/hindsight. Re-run the installer
after upgrading. Two things 2.0 wrote are outside what this version knows
about and need removing by hand: the "statusLine" key in
~/.gemini/antigravity-cli/settings.json, and
~/.gemini/config/skills/hindsight-coding-agent. The status-line entry point
and the hindsight-antigravity-statusline bin are gone. Nothing about memory
itself changes: same runtime, same harness id, same bank, same tools.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_016D9QvuboXvWZwHBYBZG5tS

# [2.0.0](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v1.0.1...v2.0.0) (2026-09-12)


* feat!: rewrite as an Antigravity packaging of hindsight-coding-agents ([365ffa5](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/365ffa53c2be56f972080273f9d9067734739fd3))


### Bug Fixes

* **test:** stop the MCP suite from ending a green run red ([adc9729](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/adc972904af97c32a97a5170ca0e44554facbd0d))


### BREAKING CHANGES

* memory now comes from @vectorize-io/hindsight-coding-agents.
Configuration moves to the single file ~/.hindsight/coding-agent.json;
.hindsight.json, hindsight.config.json, ~/.hindsight/config and the
HINDSIGHT_BANK_SCOPE / HINDSIGHT_BANK_ID / mental-model settings are no
longer read. Banks default to one per repository (coding-agent::{gitProject})
shared with every other coding agent; { "bankIdTemplate": "{harness}::{gitProject}" }
keeps per-agent naming. The MCP tools change: hindsight_recall,
hindsight_retain, hindsight_status and every *_mental_model tool are replaced
by hindsight_search_knowledge_pages, hindsight_read_knowledge_page,
hindsight_list_knowledge_pages, hindsight_reflect, hindsight_ingest_document,
hindsight_capture_initiative, hindsight_diagnose and hindsight_sync_status.
bin/install.js now merges into ~/.gemini/config/* instead of copying a plugin
directory into ~/.gemini/config/plugins/hindsight.

Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_01FuvFobjt9L2awFYNugmj38

## [1.0.1](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/compare/v1.0.0...v1.0.1) (2026-09-07)


### Bug Fixes

* **issue-4:** upgrade toolchain to typescript 6 and @types/node 26 ([7c5018a](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/7c5018a66bf0670323a7fbaae7378966b49058c2)), closes [#4](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/4) [#4](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/issues/4)

# 1.0.0 (2026-09-07)


### Features

* initial release of @chronova/hindsight-antigravity-plugin with bank scoping and full workflow suite ([4ddbd5f](https://github.com/nx-solutions-ug/hindsight-antigravity-plugin/commit/4ddbd5f7cdb671d24d290f5944f073b436510271))
