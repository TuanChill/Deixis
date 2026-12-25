# Changelog

## [0.1.1](https://github.com/EschatiaLabs/Deixis/compare/v0.1.0...v0.1.1) (2026-12-25)


### Bug Fixes

* **demo:** handle crlf event stream line endings ([#70](https://github.com/EschatiaLabs/Deixis/issues/70)) ([ff98675](https://github.com/EschatiaLabs/Deixis/commit/ff98675725b0d9ceda5799bb16e9efe3bb8db5ce))
* **demo:** ignore load updates from a model build that is no longer selected ([#92](https://github.com/EschatiaLabs/Deixis/issues/92)) ([d99c415](https://github.com/EschatiaLabs/Deixis/commit/d99c41594b1b0c8aa37221b201f2fcb06439b707))
* **demo:** localize assistive navigation labels ([#71](https://github.com/EschatiaLabs/Deixis/issues/71)) ([701512b](https://github.com/EschatiaLabs/Deixis/commit/701512bfbe7b55ea5899e66a6bf1ece04bc07f09))
* **demo:** make Live screenshot loading ordered and failure-aware ([#51](https://github.com/EschatiaLabs/Deixis/issues/51)) ([0b0b535](https://github.com/EschatiaLabs/Deixis/commit/0b0b53582d2f4d7b6d1d7d2d2270d822927397c7))
* **demo:** preserve multiline answer stream payloads ([#86](https://github.com/EschatiaLabs/Deixis/issues/86)) ([45ba833](https://github.com/EschatiaLabs/Deixis/commit/45ba833008feb0b8fbb909b8c6900ad63d777e23))
* **demo:** reset live retry history when the request changes ([#93](https://github.com/EschatiaLabs/Deixis/issues/93)) ([46ee432](https://github.com/EschatiaLabs/Deixis/commit/46ee4324bd4a55bb190a2168f34ed13f4cec3ea2))
* **demo:** show image-loading errors separately from model failures ([#74](https://github.com/EschatiaLabs/Deixis/issues/74)) ([f05dec6](https://github.com/EschatiaLabs/Deixis/commit/f05dec639c7f85ef60b5fd5c216a660326704d88))
* **demo:** sync the document language with the selected locale ([#84](https://github.com/EschatiaLabs/Deixis/issues/84)) ([0274b8a](https://github.com/EschatiaLabs/Deixis/commit/0274b8afb28115694ee417116c29be484fff750a))
* **harness:** count missing subset predictions as incorrect ([#82](https://github.com/EschatiaLabs/Deixis/issues/82)) ([66f5958](https://github.com/EschatiaLabs/Deixis/commit/66f5958c17c4edf0e42cd150b7070338d254031e))

## 0.1.0 (2026-12-13)


### Bug Fixes

* **data:** make ruff check pass for the data/ lane ([#29](https://github.com/EschatiaLabs/Deixis/issues/29)) ([023e440](https://github.com/EschatiaLabs/Deixis/commit/023e44020d45473e4c6891b1cf90f46c48ad0b32)), closes [#25](https://github.com/EschatiaLabs/Deixis/issues/25)
* **harness:** pin huggingface-hub and make the venusbench image test offline ([#32](https://github.com/EschatiaLabs/Deixis/issues/32)) ([95bdb50](https://github.com/EschatiaLabs/Deixis/commit/95bdb50a0f2cebf3c1548028b9e18d5baee95254))
* **parity:** reject boolean prediction coordinates ([#22](https://github.com/EschatiaLabs/Deixis/issues/22)) ([593cda0](https://github.com/EschatiaLabs/Deixis/commit/593cda0d7a59d5949deebb4618f69530f7a6c9be))
