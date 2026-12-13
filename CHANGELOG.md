# Changelog

## [0.13.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.12.0...v0.13.0) (2026-12-13)


### Features

* regenerate from puntjes-openapi v2.9.0 ([#42](https://github.com/PuntjesApp/puntjes-delphi/issues/42)) ([1d6b04c](https://github.com/PuntjesApp/puntjes-delphi/commit/1d6b04c24e8817f007b9a36baf28fa2687d75ba8))

## [0.12.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.11.0...v0.12.0) (2026-12-02)


### Features

* regenerate from puntjes-openapi v2.8.0 ([#40](https://github.com/PuntjesApp/puntjes-delphi/issues/40)) ([456afc7](https://github.com/PuntjesApp/puntjes-delphi/commit/456afc739427473ec20a619af195b4ca3d77100f))

## [0.11.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.10.0...v0.11.0) (2026-11-28)


### Features

* regenerate from puntjes-openapi v2.7.0 ([#37](https://github.com/PuntjesApp/puntjes-delphi/issues/37)) ([0ee8725](https://github.com/PuntjesApp/puntjes-delphi/commit/0ee872549bc337651ed13ae9ee9111a729b947fb))

## [0.10.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.9.0...v0.10.0) (2026-11-11)


### Features

* regenerate from puntjes-openapi v2.6.0 ([#34](https://github.com/PuntjesApp/puntjes-delphi/issues/34)) ([a7d9924](https://github.com/PuntjesApp/puntjes-delphi/commit/a7d99241910c28ce7ea34d95a1082dee9a088fac))

## [0.9.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.8.1...v0.9.0) (2026-11-06)


### Features

* regenerate from puntjes-openapi v2.5.0 ([#30](https://github.com/PuntjesApp/puntjes-delphi/issues/30)) ([ecd0a14](https://github.com/PuntjesApp/puntjes-delphi/commit/ecd0a147b9408816402c6a27d5827928c18a73b2))

## [0.8.1](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.8.0...v0.8.1) (2026-11-02)


### Bug Fixes

* regenerate from puntjes-openapi v2.4.1 ([#27](https://github.com/PuntjesApp/puntjes-delphi/issues/27)) ([104b8f3](https://github.com/PuntjesApp/puntjes-delphi/commit/104b8f3b19dd0ac14b86e702af729e1c5b4f6ab7))

## [0.8.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.7.0...v0.8.0) (2026-10-30)


### Features

* regenerate from puntjes-openapi v2.4.0 ([#25](https://github.com/PuntjesApp/puntjes-delphi/issues/25)) ([a16e7cf](https://github.com/PuntjesApp/puntjes-delphi/commit/a16e7cfb3c8054c9febeeea1e4db765804b795db))

## [0.7.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.6.0...v0.7.0) (2026-10-26)


### Features

* regenerate from puntjes-openapi v2.3.0 ([#22](https://github.com/PuntjesApp/puntjes-delphi/issues/22)) ([869bfc8](https://github.com/PuntjesApp/puntjes-delphi/commit/869bfc839813a9faa62ffe39ca09179a8041534c))

## [0.6.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.5.0...v0.6.0) (2026-10-26)


### ⚠ BREAKING CHANGES

* every enum type and value has a new name. For example TEnumPuntjes3 is now TCreateProductDataStatus, TUpdateProductDataStatus, TUpsertProductDataStatus or TListProductsStatus, and ep3Active is createProductDataStatusActive. The values follow the order of the spec.

### Features

* name each enum after its field or parameter ([#19](https://github.com/PuntjesApp/puntjes-delphi/issues/19)) ([6193fe8](https://github.com/PuntjesApp/puntjes-delphi/commit/6193fe8985318af67de9203ab4610a2dfbc338b7))

## [0.5.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.4.0...v0.5.0) (2026-10-18)


### ⚠ BREAKING CHANGES

* make optional request bodies optional and decode each answer into its own record ([#11](https://github.com/PuntjesApp/puntjes-delphi/issues/11))

### Bug Fixes

* make optional request bodies optional and decode each answer into its own record ([#11](https://github.com/PuntjesApp/puntjes-delphi/issues/11)) ([6004ce6](https://github.com/PuntjesApp/puntjes-delphi/commit/6004ce64f713e8e7a6b23fcc6785445b298d1baa))

## [0.4.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.3.0...v0.4.0) (2026-10-18)


### ⚠ BREAKING CHANGES

* `VerifyRedemption` now takes a body, so a call with only the code no longer compiles. Before: `puntjes.VerifyRedemption(code)`. After: `puntjes.VerifyRedemption(code, payload)`, with `var payload: TVerifyRedemptionData`. Leave its fields unset to send no branch and no idempotency key. The next patch release brings back `VerifyRedemption(code)`, which sends no body ([#8](https://github.com/PuntjesApp/puntjes-delphi/issues/8))
* `TDtoPuntjes72` is now `TDtoPuntjes73`. No method returns it, and numbered types can change in any release ([#8](https://github.com/PuntjesApp/puntjes-delphi/issues/8))

### Features

* regenerate from puntjes-openapi v2.2.0 ([#8](https://github.com/PuntjesApp/puntjes-delphi/issues/8)) ([94740f4](https://github.com/PuntjesApp/puntjes-delphi/commit/94740f4af86a4e04edf81340a485adde09b7bfbc))

## [0.3.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.2.0...v0.3.0) (2026-10-15)


### Features

* regenerate from puntjes-openapi v2.1.0 ([#6](https://github.com/PuntjesApp/puntjes-delphi/issues/6)) ([dadb5f7](https://github.com/PuntjesApp/puntjes-delphi/commit/dadb5f73d25a84e9b494f38aff0b79f64fb72614))

## [0.2.0](https://github.com/PuntjesApp/puntjes-delphi/compare/v0.1.0...v0.2.0) (2026-10-12)


### ⚠ BREAKING CHANGES

* regenerate from puntjes-openapi v2.0.0 ([#4](https://github.com/PuntjesApp/puntjes-delphi/issues/4))

### Features

* regenerate from puntjes-openapi v2.0.0 ([#4](https://github.com/PuntjesApp/puntjes-delphi/issues/4)) ([21932c3](https://github.com/PuntjesApp/puntjes-delphi/commit/21932c39b80d82fe4380a8f899ea45be68be834d))

## 0.1.0 (2026-10-11)


### Features

* experimental Delphi units generated by mORMot 2 ([#1](https://github.com/PuntjesApp/puntjes-delphi/issues/1)) ([cc575d8](https://github.com/PuntjesApp/puntjes-delphi/commit/cc575d81290d5b6a897658312931e2027db9dd9d))
