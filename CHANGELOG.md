# Changelog

## [4.1.0](https://github.com/le0u0/just-do-it/compare/v4.0.1...v4.1.0) (2026-11-30)


### Features

* add Cursor plugin support ([66b5cc2](https://github.com/le0u0/just-do-it/commit/66b5cc210570db36fd012e945f19937b5fddcf09))
* add Cursor support and split host dispatch ([9e838d2](https://github.com/le0u0/just-do-it/commit/9e838d20b48e676c60c7a6d621f6ceba104b808e))


### Bug Fixes

* complete Cursor pipeline dispatch ([ca4cded](https://github.com/le0u0/just-do-it/commit/ca4cdede54436dee84cb802570e753dd889d0bae))
* use assigned worktrees for Cursor dispatch ([209ef4c](https://github.com/le0u0/just-do-it/commit/209ef4cedfd5427f97b28b9e3fde45df375881e2))

## [4.0.1](https://github.com/le0u0/just-do-it/compare/v4.0.0...v4.0.1) (2026-11-27)


### Bug Fixes

* enforce repo identity in storage resolution and strip HTML spans from markdown ([cfa3c55](https://github.com/le0u0/just-do-it/commit/cfa3c55bcc6512d932008a7c9901de1e83c20b1c))
* enforce repo identity in storage resolution and strip HTML spans from markdown ([d772089](https://github.com/le0u0/just-do-it/commit/d772089a26f1f73ef86ecddf9ac18dba2308cd17))

## [4.0.0](https://github.com/le0u0/just-do-it/compare/v3.0.0...v4.0.0) (2026-11-26)


### ⚠ BREAKING CHANGES

* **workflow:** Use to-plan in place of go-plan.
* **spec:** Use to-spec in place of go-research. Migrate saved research.md and research.html to spec.md and spec.html. Mark a completed spec Status: ready after validating its sources.

### Features

* **reports:** standardize ticket report templates ([c90ec34](https://github.com/le0u0/just-do-it/commit/c90ec344a9192afa1d52f3597f97da35582133fa))
* **spec:** replace research with ticket specs ([39b8f40](https://github.com/le0u0/just-do-it/commit/39b8f404e49b23255cf0f090c4612a909fbcb9e5))
* **workflow:** add spec modes and reviewed implementation plans ([acef605](https://github.com/le0u0/just-do-it/commit/acef605333d16d23d1de29b04965a47bca2aa698))
* **workflow:** refine ticket execution and review ([3b849c6](https://github.com/le0u0/just-do-it/commit/3b849c63f3fee0b5330ecf2c71586bd82c56dba3))

## [3.0.0](https://github.com/le0u0/just-do-it/compare/v2.7.0...v3.0.0) (2026-11-20)


### ⚠ BREAKING CHANGES

* replace justaway mode with independent skill storage, go-setup, go-flow, and to-test-doc

### Features

* configure test retries and streamline workflow ([356e327](https://github.com/le0u0/just-do-it/commit/356e327809cd6a28a198c2371ce5b10ef8414c92))
* move ut, e2e, and review md to agent-view and default dev-view to html ([0c661be](https://github.com/le0u0/just-do-it/commit/0c661beb14567c23b15cca2d5199b64bce55a4c2))
* replace justaway mode with independent skill storage, go-setup, go-flow, and to-test-doc ([5301ec5](https://github.com/le0u0/just-do-it/commit/5301ec5024daa724bbb7c3c3d14e2348019a74b2))
* unify plan Goal bullets, add Reuse step line, and use release-please changelog versioning ([30f35f0](https://github.com/le0u0/just-do-it/commit/30f35f009cc8c9edec2b7d326cf4bd2b18a32795))


### Bug Fixes

* address plugin workflow review findings ([539eecc](https://github.com/le0u0/just-do-it/commit/539eecc2b36786db9e7c68000b64eb1c841f1798))
* report failures, require comments, follow triage, and add task changelog ([37360f2](https://github.com/le0u0/just-do-it/commit/37360f215152a6aace84105b9e5c43bb11e671ca))
* restore automatic QA report PDF export ([2500350](https://github.com/le0u0/just-do-it/commit/25003504fcf10afcf7041b974497524c859318d4))

## [2.7.0](https://github.com/le0u0/just-do-it/compare/v2.6.2...v2.7.0) (2026-11-19)


### Features

* streamline delegated ticket workflows ([c52c0ed](https://github.com/le0u0/just-do-it/commit/c52c0edfd5dd01fe5fd13c4d59040a88dd0bf51d))
* streamline delegated ticket workflows ([a638df3](https://github.com/le0u0/just-do-it/commit/a638df38a600e27d2b638607e444d1fbd56e5e8f))


### Bug Fixes

* preserve workflow evidence and changes ([94c0298](https://github.com/le0u0/just-do-it/commit/94c029833179791b3e59c2997418944ce2073571))

## [2.6.2](https://github.com/le0u0/just-do-it/compare/v2.6.1...v2.6.2) (2026-11-18)


### Bug Fixes

* enforce grill gate, handoffs, to-triage, and to-handoff ([c65614a](https://github.com/le0u0/just-do-it/commit/c65614afc9a4d09294028d2a61a11f35933b021f))
* enforce grill gate, handoffs, unit/E2E rules, and rename to-triage/to-handoff ([89dcd76](https://github.com/le0u0/just-do-it/commit/89dcd761a931be76d4be3f248f094f6afca57d67))
* enforce unit/E2E coverage, triage routing, and agent reuse ([b59b59f](https://github.com/le0u0/just-do-it/commit/b59b59f1c7e72b2409a686853c940f5aad2cd8cd))

## [2.6.1](https://github.com/le0u0/just-do-it/compare/v2.6.0...v2.6.1) (2026-11-17)


### Bug Fixes

* **justaway,go-review:** fix Antigravity MCP dispatch, report output, announcements, and local review skills ([e86a1fc](https://github.com/le0u0/just-do-it/commit/e86a1fc37966df4b7343329412cb0ce9a88e30a8))
* **justaway,go-review:** fix Antigravity MCP dispatch, report output, announcements, and local review skills ([616434c](https://github.com/le0u0/just-do-it/commit/616434c89bb5360f3e5ca223a31095f7eb650c52))

## [2.6.0](https://github.com/le0u0/just-do-it/compare/v2.5.0...v2.6.0) (2026-11-17)


### Features

* add backend handoff skill ([67b77d8](https://github.com/le0u0/just-do-it/commit/67b77d83a1612be81a2bf5fd31c9ac42dab3aab5))
* add backend handoff skill ([d7cc716](https://github.com/le0u0/just-do-it/commit/d7cc716e7f1cc9649d3a06462c7ee59b3d99438a))

## [2.5.0](https://github.com/le0u0/just-do-it/compare/v2.4.0...v2.5.0) (2026-11-16)


### Features

* add Codex plugin support ([e2c9a5a](https://github.com/le0u0/just-do-it/commit/e2c9a5a6b72e177543a3180d0ba30d12139c8182))
* add Codex plugin support ([d79bbc3](https://github.com/le0u0/just-do-it/commit/d79bbc326b8a9f9bb75f6dfdd24c53592b05705c))

## [2.4.0](https://github.com/le0u0/just-do-it/compare/v2.3.0...v2.4.0) (2026-11-16)


### Features

* add Antigravity plugin support and host model tier mapping ([f2af1de](https://github.com/le0u0/just-do-it/commit/f2af1de5abc23d9b980c28525f4a4db42b80c4e4))
* add Antigravity plugin support and host model tier mapping ([70afe75](https://github.com/le0u0/just-do-it/commit/70afe755d3700ecea8672d7357163beaa7513565))

## [2.3.0](https://github.com/le0u0/just-do-it/compare/v2.2.0...v2.3.0) (2026-11-16)


### Features

* export QA reports as PDF ([4896a38](https://github.com/le0u0/just-do-it/commit/4896a38be82ed257dd472e78dc8981a387a49adb))
* harden workflow skills, hooks, and QA guide/HTML reports ([1c9aeca](https://github.com/le0u0/just-do-it/commit/1c9aecaaaec06a3d5c74955982668e482c751906))
* improve QA guide and HTML reports ([b631a2d](https://github.com/le0u0/just-do-it/commit/b631a2d64f74618d03641406cbc79da4df71d73f))
* plain-word test guide format for non-technical support staff ([0c415da](https://github.com/le0u0/just-do-it/commit/0c415da0b47cde78322134cefb1db28d09e21d4a))
* preserve QA test results by ID and align to-test-md inputs ([e6b16c4](https://github.com/le0u0/just-do-it/commit/e6b16c4cb10fa5568793a824233e87cbb94be13e))


### Bug Fixes

* harden hooks config dir, review delta, per-step commits and QA template state ([1c9f8b6](https://github.com/le0u0/just-do-it/commit/1c9f8b6c620647a8d70d5ea90f421bf4604df85f))
* justaway saves plan.md and checklist.md before asking approval ([e4ac487](https://github.com/le0u0/just-do-it/commit/e4ac487f295beb0a4268fc84b77f861391fb55f9))
* to-pr always saves pr file to branch folder, never the repo ([43eb13a](https://github.com/le0u0/just-do-it/commit/43eb13af4f5190c62562f39d9f253ead34b2839f))
* to-test-html no longer loads Impeccable ([b72ed86](https://github.com/le0u0/just-do-it/commit/b72ed865ffb96906046bacd60ceb5be327733b7e))

## [2.2.0](https://github.com/le0u0/just-do-it/compare/v2.1.0...v2.2.0) (2026-11-13)


### Features

* tighten skills after QA log: typecheck, scope, guard drops ([6a2a809](https://github.com/le0u0/just-do-it/commit/6a2a8095cf258603dd2b68db86bad233e2a27616))
* tighten skills after QA log: typecheck, scope, per-base pr file ([17192ed](https://github.com/le0u0/just-do-it/commit/17192ed700ef4197bd0af8d15aa435afc82eb2af))


### Bug Fixes

* go-review verifier names guards and keeps unconfirmed findings ([b1fc3aa](https://github.com/le0u0/just-do-it/commit/b1fc3aad6e05d0d52f42059b16087e5c63697ed0))

## [2.1.0](https://github.com/le0u0/just-do-it/compare/v2.0.0...v2.1.0) (2026-11-07)


### Features

* multi-agent go-review with tiers, verifier and cheap re-review ([33f719f](https://github.com/le0u0/just-do-it/commit/33f719f2ed522e95cb2d6c78ce24d1f058c8f2c4))
* multi-agent go-review with tiers, verifier and triage fetch ([492958b](https://github.com/le0u0/just-do-it/commit/492958b17597aa7018ff90e2850fa7d4365c122c))


### Bug Fixes

* close review gaps found by dogfooding go-review ([4bc6397](https://github.com/le0u0/just-do-it/commit/4bc6397bf8af16a73321a213e5b12030874b190f))

## [2.0.0](https://github.com/le0u0/just-do-it/compare/v1.3.0...v2.0.0) (2026-11-05)


### ⚠ BREAKING CHANGES

* `/start-manager on|off` is now `/justaway on|off`.
* skill names changed, and `/manager on|off` is now `/start-manager on|off`. Skills no longer write plan.md, review.md or triage.md; only the manager saves them.

### Features

* add spec guardrails and red/green evidence to dev-tdd ([1cf5882](https://github.com/le0u0/just-do-it/commit/1cf5882756823d61d5631ebd9a770806081572c3))


### Bug Fixes

* confirm the production change landed before the green run and the commit ([36ae635](https://github.com/le0u0/just-do-it/commit/36ae6350c7fa39493cb8517eedc722a0fe96b7b4))
* make QA template language and Pass/Fail buttons segmented, open links in a new tab ([87f6d19](https://github.com/le0u0/just-do-it/commit/87f6d198427e9f716934fdc442988a86a9d1d227))
* run the spec only after the edit is confirmed, never chained with ; ([74649d7](https://github.com/le0u0/just-do-it/commit/74649d7202100a223f4652d80ded83865116734a))


### Code Refactoring

* rename skills to go-/dev-/start-/to- and make the manager own docs ([4fdf23a](https://github.com/le0u0/just-do-it/commit/4fdf23a05a37e4ce62d791b6d82fae4b0bd1f81d))
* rename start-manager to justaway ([22cd036](https://github.com/le0u0/just-do-it/commit/22cd036e256258e4291e30cda44c75e7e67ef1b7))

## [1.3.0](https://github.com/le0u0/just-do-it/compare/v1.2.0...v1.3.0) (2026-11-05)


### Features

* use playwright-cli in e2e exploration, debugging and runs ([92c4406](https://github.com/le0u0/just-do-it/commit/92c44068521f1ab3ab1138aeb8594b24ac04fb07))


### Bug Fixes

* gate e2e explore through the test on --debug=cli support ([8cff7f1](https://github.com/le0u0/just-do-it/commit/8cff7f1b95022b9d14d1337d0d97a4381476a8a0))

## [1.2.0](https://github.com/le0u0/just-do-it/compare/v1.1.0...v1.2.0) (2026-11-03)


### Features

* show [JUSTDOIT] in status line while manager mode is on ([3d4fe5b](https://github.com/le0u0/just-do-it/commit/3d4fe5b303efa980f347c60a469a9981712af15f))
* show [JUSTDOIT] in status line while manager mode is on ([f8d1630](https://github.com/le0u0/just-do-it/commit/f8d1630f3206f1b6ce98b513ddfcef94e3d81237))

## [1.1.0](https://github.com/le0u0/just-do-it/compare/v1.0.0...v1.1.0) (2026-11-02)


### Features

* merge think into plan and replace agent files with manager-set roles ([458ab36](https://github.com/le0u0/just-do-it/commit/458ab36752c779e1b91da152dbb371cb7a7e36fb))
* merge think into plan, manager-set agent roles, Markdown testing guide with optional HTML ([367a7b6](https://github.com/le0u0/just-do-it/commit/367a7b6b6aa28957d151b432eeb8b29bd2295992))
* testing-guide builds a single bilingual HTML QA page ([5948d9d](https://github.com/le0u0/just-do-it/commit/5948d9da9bed9e8b517e7fc5b7a67eecf9380463))
* tighten plan steps, follow-up commits, review tests and PR opening ([804d11b](https://github.com/le0u0/just-do-it/commit/804d11b4586acb504442576bab99f75bc464fe09))


### Bug Fixes

* testing-guide writes Markdown first, HTML only on request ([e768cd5](https://github.com/le0u0/just-do-it/commit/e768cd5917ca7491dc7a75df36f99e411ff040bb))

## 1.0.0 (2026-10-27)


### Features

* migrate agent-workflow plugin as just-do-it ([dc6fef2](https://github.com/le0u0/just-do-it/commit/dc6fef2b9cc00b759a0c7e016a66fd52f149cf97))
* migrate agent-workflow plugin from le0u0/plugins ([e7a3ff4](https://github.com/le0u0/just-do-it/commit/e7a3ff4b339f9e95d0fe8aef9b502bb82dd833c6))
* rename plugin to just-do-it, reset version to 1.0.0 ([d796456](https://github.com/le0u0/just-do-it/commit/d7964565476a419ca28ebf699f829bd8f79b3351))
