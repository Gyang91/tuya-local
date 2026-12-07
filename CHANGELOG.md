# Changelog

## [2026.11.2-fork.1](https://github.com/Gyang91/tuya-local/compare/v2026.11.1-fork.1...v2026.11.2-fork.1) (2026-12-07)


### Features

* **devices:** add Mowe Slim range hood ([a1e4f40](https://github.com/Gyang91/tuya-local/commit/a1e4f407fc158c764f594fe418a482a7bb31f2e5)), closes [#6348](https://github.com/Gyang91/tuya-local/issues/6348)
* **qlima_sc7035s_air_conditioner:** support Singer SNT26-09IV models ([0ad41d6](https://github.com/Gyang91/tuya-local/commit/0ad41d61ebb2f602817302df405244c98f430b8d)), closes [#6311](https://github.com/Gyang91/tuya-local/issues/6311)
* **translations:** standardize fireplace climate entities ([f4b6a89](https://github.com/Gyang91/tuya-local/commit/f4b6a895e1ed7a2903bbe977317fa8a6e75b25c7))
* **zedar_k1200_litterbox:** provide dp 104 as an event ([48e594e](https://github.com/Gyang91/tuya-local/commit/48e594e1439f32d47b500abb6710903c661579a8))


### Bug Fixes

* **lsc_smart_ceiling_light:** leave lights available ([9f3493f](https://github.com/Gyang91/tuya-local/commit/9f3493f0a76384c6d2b1297bab41ac5c8cb550b8))
* **media_player:** iterate a copy of the dps_map so we can pop items off ([08fbdc0](https://github.com/Gyang91/tuya-local/commit/08fbdc076158b1572ebd310edcc3baf989b1aad4)), closes [#6129](https://github.com/Gyang91/tuya-local/issues/6129)
* **migration:** import errno.ENOENT before use ([636336f](https://github.com/Gyang91/tuya-local/commit/636336ff103dab1ea8f5d0e79a16e113f6e291ec))
* **stadlerform_lukas_dehumidifier:** remove stray quote ([afc013a](https://github.com/Gyang91/tuya-local/commit/afc013a29039bb1642884e6d6cae61a8add7f92d)), closes [#4198](https://github.com/Gyang91/tuya-local/issues/4198)
* **translations:** fix missing colon in English translations ([4b1b39a](https://github.com/Gyang91/tuya-local/commit/4b1b39abeb5fc108c7347d49209e5af8de144795))
* **workflow:** run labelling on target repo ([2c3cf19](https://github.com/Gyang91/tuya-local/commit/2c3cf195c68a6cbf862a692d0c076d1a8585b6c5))


### Miscellaneous

* release 2026.11.2-fork.1 ([f616c0f](https://github.com/Gyang91/tuya-local/commit/f616c0fbbc70394ac6c0e31d172fb0a30ad76f71))

## [2026.11.1-fork.1](https://github.com/Gyang91/tuya-local/compare/v2026.11.0-fork.5...v2026.11.1-fork.1) (2026-11-25)


### Miscellaneous

* release 2026.11.1-fork.1 ([36f416a](https://github.com/Gyang91/tuya-local/commit/36f416a00b337c2da7799a21c5d4e6c770a4305e))

## [2026.11.0-fork.5](https://github.com/Gyang91/tuya-local/compare/v2026.11.0-fork.4...v2026.11.0-fork.5) (2026-11-24)


### Bug Fixes

* **devices:** map unknown ME201W status values to fault ([#14](https://github.com/Gyang91/tuya-local/issues/14)) ([baead14](https://github.com/Gyang91/tuya-local/commit/baead14f1af18868eca29f84aff8b64506d68715))

## [2026.11.0-fork.4](https://github.com/Gyang91/tuya-local/compare/v2026.11.0-fork.3...v2026.11.0-fork.4) (2026-11-12)


### Bug Fixes

* **device:** end the restart delay when the device stops ([69709d2](https://github.com/Gyang91/tuya-local/commit/69709d22b856b1a39ab9dbf270c013d5677153dc))

## [2026.11.0-fork.3](https://github.com/Gyang91/tuya-local/compare/v2026.11.0-fork.2...v2026.11.0-fork.3) (2026-11-12)


### Bug Fixes

* **device:** keep the receive loop running ([fedc908](https://github.com/Gyang91/tuya-local/commit/fedc908ac531da9b4e0ae3664521367c175d98dd)), closes [#9](https://github.com/Gyang91/tuya-local/issues/9)

## [2026.11.0-fork.2](https://github.com/Gyang91/tuya-local/compare/v2026.11.0...v2026.11.0-fork.2) (2026-11-12)


### Bug Fixes

* **device:** request each forced dp only once ([a335b29](https://github.com/Gyang91/tuya-local/commit/a335b2936a6826a67d72854adb783318037c78fa))
* **release:** keep the -fork.N version suffix ([537e1c3](https://github.com/Gyang91/tuya-local/commit/537e1c31507a35e845825f9f80b2b2554db6bd4f))


### Miscellaneous

* release 2026.11.0-fork.1 ([b11d8b1](https://github.com/Gyang91/tuya-local/commit/b11d8b1f51a90fbbb1ede9cf7787ced1119754dd))

## [2026.11.0](https://github.com/Gyang91/tuya-local/compare/v2026.11.0-fork.1...v2026.11.0) (2026-11-12)


### Bug Fixes

* **device:** request each forced dp only once ([a335b29](https://github.com/Gyang91/tuya-local/commit/a335b2936a6826a67d72854adb783318037c78fa))

## [2026.11.0-fork.1](https://github.com/Gyang91/tuya-local/compare/v2026.11.0-fork.0...v2026.11.0-fork.1) (2026-11-12)


### Miscellaneous

* release 2026.11.0-fork.1 ([b11d8b1](https://github.com/Gyang91/tuya-local/commit/b11d8b1f51a90fbbb1ede9cf7787ced1119754dd))
