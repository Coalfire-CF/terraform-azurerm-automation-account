# Changelog

## [3.0.0](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/compare/v2.0.0...v3.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* **deps:** terraform-azurerm-diagnostics v3 renames diagnostic setting resources and setting names. Existing deployments destroy and recreate their diagnostic settings on apply, with a short gap in log streaming. Requires Terraform >= 1.16.6 and azurerm ~> 5.10.

### Miscellaneous

* **deps:** bump terraform-azurerm-diagnostics to 3.0.0 ([#112](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/112)) ([edea3cc](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/edea3ccd73164669d4773b3b346079e11bbad413))
* **deps:** bump the org-actions group across 1 directory with 7 updates ([#117](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/117)) ([be7869d](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/be7869dbf653be83b9895b289fa69e0f003e1609))
* **deps:** bump the org-actions group with 7 updates ([#118](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/118)) ([a0bbdd1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a0bbdd1e4c3a860291c958364da0797638073517))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/375)) ([#113](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/113)) ([ad4d6a1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/ad4d6a18305b185595efa86cb27ad90348b25fdd))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/compare/v1.1.3...v2.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* tags replaces global_tags and regional_tags. Public network access and local auth default to false. A diagnostic setting is created. Requires Terraform 1.16.6 and azurerm 5.10.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#111](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/111)) ([1ce3456](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/1ce345694f002a5a133a1ae943aa7566ba8e1933))


### Miscellaneous

* **deps:** bump the org-actions group with 7 updates ([#109](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/109)) ([a600253](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a600253c43a7aa720730f36d0f369e46ce574bf6))

## [1.1.3](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/compare/v1.1.2...v1.1.3) (2026-10-20)


### Miscellaneous

* add dependabot refresh caller ([#105](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/105)) ([ba2a34e](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/ba2a34ec201b628aedba51929a5fe0d60851a97a))
* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([7830810](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/7830810c19448e4918b6b040c24fab2e357da8e6))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#61](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/61)) ([ed958c1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/ed958c1fdcc22347e61e2fb9e05b906a1579af63))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#69](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/69)) ([b8f6ce7](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/b8f6ce73c49b288adb00004843e500c6445dade1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#77](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/77)) ([e153b5d](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/e153b5d53926678044353434ad6611c1bc66ffd0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#82](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/82)) ([9d849c1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/9d849c1b45304e0db99f0ce6dbb9ff3d75fec831))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#91](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/91)) ([1a9950f](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/1a9950fca87fd4e81928612bb894ae18303e9e6a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#59](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/59)) ([57b84ba](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/57b84bab90d8386de9cdf00b9feadc158db3c6a1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#65](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/65)) ([ed93fdd](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/ed93fddbcf102295b4299f17a2883fc9f5eb29eb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#67](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/67)) ([d5ae311](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d5ae31114c2362b6454f671e10a7403549581a0e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#74](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/74)) ([260019c](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/260019cc28027b49c9438188855c1ecf6dc1414c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#81](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/81)) ([f550992](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/f550992c18de8d9a5c9777439112a45569bf1cd2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#88](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/88)) ([5079e9b](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/5079e9b318cd7b0b38098e57986b716a7f6c6671))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#55](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/55)) ([4af14b0](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/4af14b0e63c818bc1ff23e47a12336ab5f4e0581))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#66](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/66)) ([009760a](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/009760a87df4da1768f6c65579c8a0aa05227877))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#68](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/68)) ([be6cf01](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/be6cf01e02cee00b3e4d9ef6b58c548734adbfae))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#76](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/76)) ([9511029](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/95110293651a192509c9801c99a705895f32a9da))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#84](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/84)) ([0ae8d8c](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/0ae8d8cdafc912553937afbeb04412add81052b0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#90](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/90)) ([748fdb1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/748fdb1c06b42d5a1c92d6c7af6f7a4961e6bb3a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#56](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/56)) ([d118d29](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d118d29730991eaf25a5e5cfb7d4dad7209de0d0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#62](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/62)) ([fd31090](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/fd3109079518446031a981881317412190c09ae3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#70](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/70)) ([f5dd098](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/f5dd0980fdc87c731ebd2b57b7cc0842cfc0d0a3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#75](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/75)) ([2825292](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/282529273a27470bcb0080a2fa4d9279d4265d7c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#80](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/80)) ([dbcc7f7](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/dbcc7f7091445a2e18db3c51c7c215d5e2d169d0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#87](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/87)) ([5fed8f5](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/5fed8f5ea5cf3cf3af9c325d92ef0ca0625a024f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#57](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/57)) ([1c70f79](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/1c70f797552e2f6dc82ff4cf27e47b77148a5166))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#63](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/63)) ([d691f69](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d691f69620bfe13f353b459660299291c78a5479))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#71](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/71)) ([626121d](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/626121dc6fd71f20f85385a0fe4a1196425fc2e7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#78](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/78)) ([9c8d2dc](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/9c8d2dc55cdb21a3a1580a0a38dc6d9282d70709))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#83](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/83)) ([f2133e0](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/f2133e05ecdf85dffaaf43ade9c6d7d2d0c6bbba))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#89](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/89)) ([27a6a62](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/27a6a62a72ae3b0c46ef933a515b426896f2e4bd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#64](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/64)) ([b3b9374](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/b3b9374caf82f7c78abd7dc5f7cdbebc2280991b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#72](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/72)) ([76c1c73](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/76c1c7396f0199d49f672dc4286414b5f19d5538))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#73](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/73)) ([b98670f](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/b98670fc8efecb2b18fb9d94b06963e675efe9ab))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#79](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/79)) ([defa07b](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/defa07bc132fdcb1689c650d09ef2278fa8420b3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#86](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/86)) ([14739b5](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/14739b5fcf6cc145f642db32264336c5614e4133))
* **deps:** bump the org-actions group with 7 updates ([#108](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/108)) ([2497d3f](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/2497d3f8a3adfea6c27bced9f72740157666cff8))
* **docs:** generate README from _header.md and _footer.md ([#97](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/97)) ([bd304f6](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/bd304f6a8bdf98425e9de51b90a639cb0c070b93))

## [1.1.2](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/compare/v1.1.1...v1.1.2) (2026-07-03)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide — ADR-0017, Actions[#130](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/130)) ([#44](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/44)) ([4badd93](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/4badd93b8a8ab12572ae5ff40f4b72fb304d0e6e))


### Miscellaneous

* **ci:** re-pin org workflows to Actions v0.8.1 + dependabot auto-merge ([#49](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/49)) ([86c35d1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/86c35d1f34f48faf622f339d017500df3d8e1837))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#50](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/50)) ([74501d1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/74501d1aedd04d1800488ede8f8b8fb196d7e042))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#54](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/54)) ([3adb228](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/3adb228338e0bbbb9da734d39c011d15361ee709))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#53](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/53)) ([85d0d6a](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/85d0d6ab2dba4e5e572df5af8fadb65eb32fe823))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([#51](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/51)) ([49ea135](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/49ea1356afb5b011604db6969abb1e1772a8c401))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#52](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/52)) ([86c446b](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/86c446bfd09884ae361174f4942b3989eca5f47a))

## [1.1.1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/compare/v1.1.0...v1.1.1) (2026-04-08)


### Bug Fixes

* add LICENSE file ([bd095ac](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/bd095ace3a9ccc9ac1adfd073f23bbad13db0cc8))
* remove License.md ([#14](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/14)) ([112e216](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/112e216444e857e26c75abd4407d4fc21f9848dd))
* tf validate workflow ([a519f16](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a519f16f683e5ce89665b865f67f5926282085b7))
* tf validate workflow ([fff25aa](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/fff25aad8435c65ff3219c8f214a24c9af72496d))
* update license year to 2026 ([#16](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/16)) ([3dda2ff](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/3dda2ff113422265ff36484a050d452578d20e05))
* use correct CoalForge team slug ([f9067cd](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/f9067cdc9c01a107d85619589f10afc98ed97484))


### Miscellaneous

* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([d1d7d3a](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d1d7d3a62fdc0927b585e07d64218e70b2dd4836))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([d072384](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d072384818836dfc628ecc8704dacd822c7c031f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([7d88831](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/7d88831dc2a100743491fdd6a7b1c98bfc5cc422))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([3314f94](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/3314f94b64b5b092d6f8687ddc092abf44f366df))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([c8b9b2e](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/c8b9b2e18c5a886995346432b621e6812c22a293))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([a536e5e](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a536e5e1dbfd30f36d3004bb32a8a77d7ea75011))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([7aaa87f](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/7aaa87f84e60289fedff5f2a0bc6df571520a3be))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.2 ([64bbc30](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/64bbc30d908707535ebf22f087683b3b500480ab))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.2 to 0.2.4 ([d9d4e44](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d9d4e44dd867c996ba1b436e7448c488eeffc9d6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.0 ([a7fdb19](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a7fdb1913bfbd9bc918cfdb04f9b598b67f69613))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.0 to 0.3.1 ([d785b3a](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d785b3a7fd5eee1e0ed6b1606aa441611990ce2a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([0a345c6](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/0a345c673707258d0b89429b20fb6e1266a81efd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.1 ([735d91b](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/735d91b41fcbea67e090f2bf22c5808842ee54c7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([3dbf74f](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/3dbf74f6d206e3ddde1ff9c8a981c83182a1aa8d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([98da861](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/98da861862f31e2967960756699145ee8e02a79e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([1a2614b](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/1a2614b537612df6f59f8a138deb7ca2a9bfa11f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([194b945](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/194b9457d72631dc9ecc285eafbe72618a36b41c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([5044589](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/5044589b15299d8b230c27e4021b51f458cbc9b4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.1 ([5d1520c](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/5d1520cd1c956d0a4d0344ad492f0cea69e856b9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([02ea028](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/02ea028ff6ab52457d79c00f902699e90ad35b98))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([a4175cc](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a4175cc6cd472a6b2e9c67c916650ae866c097a3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([0c702e1](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/0c702e15bab22c2b330b2893e29fb1b3cf7469d5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([5cdcd1c](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/5cdcd1c381894283f2b6ea24ef87c0faa4a20dd3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([0ec0811](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/0ec08113aab7478b281ef9c74d52612caf438fff))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([0ee613d](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/0ee613dfc4409a5e5dc2193270311c88143920bb))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([50c9405](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/50c94058c136e020662715d86f9e8938aa5d53b2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([f731e67](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/f731e67519db7cd9691220fbbb0885b5d6d52c78))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.0 ([6a99920](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/6a99920c5162a846a2660ccc7f74a2c7749bfd6f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.0 to 0.3.1 ([d1ac966](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/d1ac96698201cb15ffa59c5c62241a2981412165))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([5cead2a](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/5cead2ac1f098d38189f19a11aa946cdfe53e3d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.1 ([85587ff](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/85587ffceb3d6926522ded04408394ce482367af))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([f0bce66](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/f0bce66887d21d4f7e9e305f406bb19d7a071aeb))
* mass update push by coalforge ([8751a2f](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/8751a2f88d24065873b1430ee4086fa2cb1d3a2d))
* migrate org-terraform-fmt.yml to shared workflow ([27ffa44](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/27ffa4482b358893b220fcd4a7c16fcfb993b5d5))
* migrate org-terraform-fmt.yml to shared workflow ([a9e4ffd](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/a9e4ffdf2e0a7c2d4473d4d2773d464b5916b9cf))
* update CODEOWNERS ([fc86ce6](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/fc86ce6732f38bb11236684f7663311d4c75d37e))
* update CODEOWNERS ([62fb822](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/62fb8227ef8070f5ea2c0ab1a511f35c41c968c4))
* update org-release.yml to v0.2.1 ([#19](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/issues/19)) ([3126592](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/312659236ffc1addad64cee0bb689fa10a328d55))
* update PR template ([c42b236](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/c42b23658c1b4bec498a1e459680b20a4463136d))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/compare/v1.0.0...v1.1.0) (2025-11-07)


### Features

* initialize dependabot (coalforge) ([2ac6308](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/2ac6308c3d5ecf9e20e05edaf85a2b9e78fe281e))
* initialize dependabot (coalforge) ([ebe6ea8](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/ebe6ea8c355c62d3b97ffc17ea9032e436149f10))
* initialize release-please (coalforge) ([afdee37](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/afdee371fdc223f13052e7ce21bfc0729d3b0649))
* initialize release-please (coalforge) ([bd27560](https://github.com/Coalfire-CF/terraform-azurerm-automation-account/commit/bd275608a32802c9edaf89edbf01410adec8b10d))
