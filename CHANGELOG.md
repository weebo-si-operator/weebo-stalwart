# Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## [v0.6.1](https://github.com/weebo-si-operator/weebo-stalwart/compare/25932a722bc61ff44a384da77d10fa0f99970ac8..v0.6.1) - 2026-12-15
#### Bug Fixes
- (**image**) core-runtime of 2026-12-14, glibc findings accepted - ([25932a7](https://github.com/weebo-si-operator/weebo-stalwart/commit/25932a722bc61ff44a384da77d10fa0f99970ac8)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.6.0](https://github.com/weebo-si-operator/weebo-stalwart/compare/8ae7e9b7f84ba96f6f6982fa990d94738c631326..v0.6.0) - 2026-12-07
#### Features
- UntestedStalwartSchema advisory, AccountOutranksKey, native multi-arch publish - ([2244f2f](https://github.com/weebo-si-operator/weebo-stalwart/commit/2244f2f509d358a8368657344908cd25956f0e4a)) - Max Batleforc, Claude Opus 5.5
- support Stalwart 1.x - ([fcb8f3f](https://github.com/weebo-si-operator/weebo-stalwart/commit/fcb8f3f47c29db03569e77837438b1150c153787)) - Nils Höller, Claude Opus 5.5
#### Bug Fixes
- (**deps**) in-range bump - ([bd42460](https://github.com/weebo-si-operator/weebo-stalwart/commit/bd424601afaba9d5a5907b0cb0ee9db90d6a99c4)) - Max Batleforc, Claude Opus 5.5
- (**image**) core-runtime digest with pam-libs 1.7.2-4.2 (CVE-2026-137898) - ([eb1e186](https://github.com/weebo-si-operator/weebo-stalwart/commit/eb1e18654a5fa17136edfc31e23aad10df338855)) - Max Batleforc, Claude Opus 5.5
#### Documentation
- D21 under kit v0.38.0 secret ownership - ([9b582ba](https://github.com/weebo-si-operator/weebo-stalwart/commit/9b582ba3aac90d273bf0a4f5899f6264385ba54b)) - Max Batleforc, Claude Opus 5.5
#### Build system
- ![BREAKING](https://img.shields.io/badge/BREAKING-red) (**deps**) move to weebo-operator-kit v0.38.0 - ([cafbad4](https://github.com/weebo-si-operator/weebo-stalwart/commit/cafbad4b8342dab090201b048ae46f88c20b4151)) - Max Batleforc, Claude Opus 5.5
#### Miscellaneous Chores
- (**deps**) update yanked pin-project-lite and sha2 - ([0bf5897](https://github.com/weebo-si-operator/weebo-stalwart/commit/0bf58977f8add145d0c5676b217c6b666902d8b0)) - Max Batleforc, Claude Opus 5.5
- (**deps**) weebo-operator-kit v0.34.0 (allow-list patterns per dimension) - ([b2cb594](https://github.com/weebo-si-operator/weebo-stalwart/commit/b2cb59463a859e1d5752c18498c417b9d44ecf68)) - Max Batleforc, Claude Fable 5.2
- (**deps**) drop unused dependencies, clear cargo warnings - ([a78545e](https://github.com/weebo-si-operator/weebo-stalwart/commit/a78545e9d344fcdaffa9c9806124509fca769f95)) - Max Batleforc, Claude Opus 5.5
- (**deps**) weebo-operator-kit v0.33.0 (kube 5, k8s-openapi 0.29) - ([63556c4](https://github.com/weebo-si-operator/weebo-stalwart/commit/63556c4f43e414d8b970013d6d8ad783b4d63c50)) - Max Batleforc, Claude Opus 5.5
- (**deps**) mise upgrade - ([8ae7e9b](https://github.com/weebo-si-operator/weebo-stalwart/commit/8ae7e9b7f84ba96f6f6982fa990d94738c631326)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.5.0](https://github.com/weebo-si-operator/weebo-stalwart/compare/edb3d735ba1b861e8aea7773bc0e1b61c18b212f..v0.5.0) - 2026-11-14
#### Features
- (**chart**) networkPolicy.kind CiliumNetworkPolicy (kit v0.32.0) - ([e5a3b00](https://github.com/weebo-si-operator/weebo-stalwart/commit/e5a3b00a0f3d382ac212dcc303f9178ebdceb4d8)) - Max Batleforc, Claude Opus 5.5
#### Bug Fixes
- (**image**) core-runtime base with libgcc 16.2.1-3.2 - ([edb3d73](https://github.com/weebo-si-operator/weebo-stalwart/commit/edb3d735ba1b861e8aea7773bc0e1b61c18b212f)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.4.0](https://github.com/weebo-si-operator/weebo-stalwart/compare/27a0d4ec5763a633c0ea75d1069191b138fbb015..v0.4.0) - 2026-11-06
#### Features
- (**vault**) additional mounts in other Vault namespaces (kit v0.29.0) - ([27a0d4e](https://github.com/weebo-si-operator/weebo-stalwart/commit/27a0d4ec5763a633c0ea75d1069191b138fbb015)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.3](https://github.com/weebo-si-operator/weebo-stalwart/compare/e8fd2cf245e9243355e109efaba21ab3055756d8..v0.3.3) - 2026-11-06
#### Continuous Integration
- accept CVE-2026-84243 (glibc of the core runtime) until 2026-12-06 - ([e8fd2cf](https://github.com/weebo-si-operator/weebo-stalwart/commit/e8fd2cf245e9243355e109efaba21ab3055756d8)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.2](https://github.com/weebo-si-operator/weebo-stalwart/compare/43d5dc58240442a61ecd2f8b59df11ab85588509..v0.3.2) - 2026-11-06
#### Miscellaneous Chores
- (**deps**) weebo-operator-kit v0.28.1 - ([43d5dc5](https://github.com/weebo-si-operator/weebo-stalwart/commit/43d5dc58240442a61ecd2f8b59df11ab85588509)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.1](https://github.com/batleforc/weebo-stalwart/compare/880bb897754375d620604e665f7d01007c9288be..v0.3.1) - 2026-11-06
#### Bug Fixes
- (**deps**) async-executor 1.14.1, zod 4.6.7 - ([db3b794](https://github.com/batleforc/weebo-stalwart/commit/db3b794ed5ba13a1b4503962e0ca95afc730a704)) - Max Batleforc, Claude Opus 5.5
#### Continuous Integration
- move to the weebo-si-operator GitHub org - ([880bb89](https://github.com/batleforc/weebo-stalwart/commit/880bb897754375d620604e665f7d01007c9288be)) - Max Batleforc, Claude Opus 5.5

- - -

## [v0.3.0](https://github.com/weebo-si-operator/weebo-stalwart/compare/4d3609abc59f56100c5837782fa12dc4191fe5ac..v0.3.0) - 2026-10-22
#### Features
- kit v0.24.0, mail domains, submission host and Vault drawn in the CRD IDE (#5) - ([4d3609a](https://github.com/weebo-si-operator/weebo-stalwart/commit/4d3609abc59f56100c5837782fa12dc4191fe5ac)) - Maxime, Claude Opus 5.5 (1M context)

- - -

## [v0.2.0](https://github.com/weebo-si-operator/weebo-stalwart/compare/e664915b1b96d33955c3da94972158eb85470cd3..v0.2.0) - 2026-10-22
#### Features
- kit v0.23.0, the CRD IDE in the docs (#4) - ([e664915](https://github.com/weebo-si-operator/weebo-stalwart/commit/e664915b1b96d33955c3da94972158eb85470cd3)) - Maxime, Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context)

- - -

## [v0.1.2](https://github.com/weebo-si-operator/weebo-stalwart/compare/049effd0e2c0dc70e923759d45319afec4f3d50b..v0.1.2) - 2026-10-21
#### Bug Fixes
- weebo-good-practice review: house lints, bounded I/O, typed errors (#3) - ([049effd](https://github.com/weebo-si-operator/weebo-stalwart/commit/049effd0e2c0dc70e923759d45319afec4f3d50b)) - Maxime, Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context)

- - -

## [v0.1.1](https://github.com/weebo-si-operator/weebo-stalwart/compare/3b9a71b8468e8773df4ebe052a62081ab7262e0e..v0.1.1) - 2026-10-21
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.22.1 (#2) - ([3b9a71b](https://github.com/weebo-si-operator/weebo-stalwart/commit/3b9a71b8468e8773df4ebe052a62081ab7262e0e)) - Maxime, Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context), Claude Opus 5.5 (1M context)

- - -

## [v0.1.0](https://github.com/weebo-si-operator/weebo-stalwart/compare/b5d4b8b99ddad1a435d55cd9a1412dc147ed3a16..v0.1.0) - 2026-10-19
#### Features
- weebo-stalwart, the Stalwart operator (RFC 0001, phases 1 and 2) - ([b5d4b8b](https://github.com/weebo-si-operator/weebo-stalwart/commit/b5d4b8b99ddad1a435d55cd9a1412dc147ed3a16)) - Max Batleforc, Claude Opus 5.5 (1M context)
#### Refactoring
- (**controller**) one shared watch per kind (kit v0.20.0) - ([0f7bbf6](https://github.com/weebo-si-operator/weebo-stalwart/commit/0f7bbf6bfcb358fbd3978d8c062733d6283aeccf)) - Max Batleforc, Claude Opus 5.5 (1M context)
#### Miscellaneous Chores
- (**kit**) weebo-operator-kit v0.21.0 (#1) - ([1f5712e](https://github.com/weebo-si-operator/weebo-stalwart/commit/1f5712ebf5c83c710a9e33c104198b2e7011b8ff)) - Maxime, Claude Opus 5.5 (1M context)
- (**kit**) weebo-operator-kit v0.20.0 - ([ac9ef8a](https://github.com/weebo-si-operator/weebo-stalwart/commit/ac9ef8a305dbf061690fd929bf57bf796c4a05dc)) - Max Batleforc, Claude Opus 5.5 (1M context)
- (**kit**) weebo-operator-kit v0.19.1, nested CRD fields in the reference - ([c38767b](https://github.com/weebo-si-operator/weebo-stalwart/commit/c38767b69510baaaa67ea060c89d5cac2edc3ea4)) - Max Batleforc, Claude Opus 5.5 (1M context)
- (**kit**) weebo-operator-kit v0.18.2, 4 tokio workers by default - ([a19ef29](https://github.com/weebo-si-operator/weebo-stalwart/commit/a19ef296d0de40869190b278db34d71bee24b92e)) - Max Batleforc, Claude Opus 5.5 (1M context)

- - -

Changelog generated by [cocogitto](https://github.com/cocogitto/cocogitto).