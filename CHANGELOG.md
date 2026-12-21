## [8.21.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.21.2...v8.21.3) (2026-12-21)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.78.2 ([#876](https://github.com/ChristophWurst/nextcloud_sentry/issues/876)) ([1547fd4](https://github.com/ChristophWurst/nextcloud_sentry/commit/1547fd48c4e73a99521ed46196ddff48f3feca11))



## [8.21.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.21.1...v8.21.2) (2026-12-02)


### Bug Fixes

* read release version from OC.config instead of legacy oc_config global ([8b92412](https://github.com/ChristophWurst/nextcloud_sentry/commit/8b9241229e398ac73e109da19f46a2322926cbac))



## [8.21.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.21.0...v8.21.1) (2026-11-30)


### Bug Fixes

* **deps:** update dependency nyholm/psr7 to ^1.8.3 ([#868](https://github.com/ChristophWurst/nextcloud_sentry/issues/868)) ([56efd80](https://github.com/ChristophWurst/nextcloud_sentry/commit/56efd8090e1b7d43d3b7849dfa6ee0425eac6eff))



# [8.21.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.20.0...v8.21.0) (2026-11-09)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.76.2 ([#855](https://github.com/ChristophWurst/nextcloud_sentry/issues/855)) ([9d0e0de](https://github.com/ChristophWurst/nextcloud_sentry/commit/9d0e0debba20cdcfee3dc7c50ced98401a9eacca))
* **deps:** update dependency sentry/sentry to ^4.34.0 ([#856](https://github.com/ChristophWurst/nextcloud_sentry/issues/856)) ([10268d6](https://github.com/ChristophWurst/nextcloud_sentry/commit/10268d63ba233262288e216d78c96532f7e16ccb))
* only use the public Sentry DSN ([#859](https://github.com/ChristophWurst/nextcloud_sentry/issues/859)) ([901ae48](https://github.com/ChristophWurst/nextcloud_sentry/commit/901ae48e5d579cd749cfb4ff6ed96168869ddb48)), closes [#55](https://github.com/ChristophWurst/nextcloud_sentry/issues/55)
* use ContainerInterface::get() in GuzzleTest instead of removed query() ([0589f6f](https://github.com/ChristophWurst/nextcloud_sentry/commit/0589f6fa74cff91c3131107d87374461cf2f968f))


### Features

* tag app version on Sentry reports ([64d1b83](https://github.com/ChristophWurst/nextcloud_sentry/commit/64d1b83fd81b5ba12475b8b6aceaf0b042190698))



# [8.20.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.19.1...v8.20.0) (2026-08-26)


### Features

* **deps:** add Nextcloud 35 support ([1aefc23](https://github.com/ChristophWurst/nextcloud_sentry/commit/1aefc233df4e3ba647096a1a23c8dfd012899c5a))



## [8.19.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.19.0...v8.19.1) (2026-08-11)


### Bug Fixes

* **deps:** bump guzzlehttp/psr7 to 2.13.0 to fix class collision with server ([cf1f82d](https://github.com/ChristophWurst/nextcloud_sentry/commit/cf1f82d3abb2ac2b18be6a59f1c4563446b82f90)), closes [#830](https://github.com/ChristophWurst/nextcloud_sentry/issues/830)



# [8.19.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.6...v8.19.0) (2026-08-10)


### Features

* **deps:** add Nextcloud 35 support ([827eee4](https://github.com/ChristophWurst/nextcloud_sentry/commit/827eee404b458c5b7f219eb414c02f2bb025ec48))



## [8.18.6](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.5...v8.18.6) (2026-05-11)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.52.0 ([#821](https://github.com/ChristophWurst/nextcloud_sentry/issues/821)) ([c3e829a](https://github.com/ChristophWurst/nextcloud_sentry/commit/c3e829a2e34930302f595c5358bc24e07fc9993b))



## [8.18.5](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.4...v8.18.5) (2026-05-04)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.51.0 ([#818](https://github.com/ChristophWurst/nextcloud_sentry/issues/818)) ([fdeca36](https://github.com/ChristophWurst/nextcloud_sentry/commit/fdeca368b00994d414249061f6920f5c0680d7b8))



## [8.18.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.3...v8.18.4) (2026-04-27)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.6.0 ([#814](https://github.com/ChristophWurst/nextcloud_sentry/issues/814)) ([d348a61](https://github.com/ChristophWurst/nextcloud_sentry/commit/d348a61a4d58be53dac39c605f918f3519f5fff8))
* **deps:** update dependency @sentry/browser to ^10.50.0 ([#815](https://github.com/ChristophWurst/nextcloud_sentry/issues/815)) ([aed64be](https://github.com/ChristophWurst/nextcloud_sentry/commit/aed64be56f8c12958aa166259ab8880c4533251b))
* **deps:** update dependency sentry/sentry to ^4.25.0 ([#816](https://github.com/ChristophWurst/nextcloud_sentry/issues/816)) ([d0302c0](https://github.com/ChristophWurst/nextcloud_sentry/commit/d0302c0b717c4637891d2a86fd32eed847142aed))



## [8.18.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.2...v8.18.3) (2026-04-10)


### Bug Fixes

* don't send http request body by default ([517a2ad](https://github.com/ChristophWurst/nextcloud_sentry/commit/517a2ad77e288b20840621a2e09df5c9cda20e95))



## [8.18.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.1...v8.18.2) (2026-03-30)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.46.0 ([#798](https://github.com/ChristophWurst/nextcloud_sentry/issues/798)) ([c324cca](https://github.com/ChristophWurst/nextcloud_sentry/commit/c324cca44bda4560b8b6fdb890d7a065d6a86bf3))



## [8.18.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.18.0...v8.18.1) (2026-03-20)


### Bug Fixes

* **deps:** bump ajv ([124ca4f](https://github.com/ChristophWurst/nextcloud_sentry/commit/124ca4fb98a7457fcce090876c00e1c3a3f660ac))



# [8.18.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.17.1...v8.18.0) (2026-03-12)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.43.0 ([#781](https://github.com/ChristophWurst/nextcloud_sentry/issues/781)) ([40cd2c8](https://github.com/ChristophWurst/nextcloud_sentry/commit/40cd2c8e54a7030584ca522f95cc2c61f339fe30))
* **deps:** update dependency sentry/sentry to ^4.21.0 ([#784](https://github.com/ChristophWurst/nextcloud_sentry/issues/784)) ([9fe5f46](https://github.com/ChristophWurst/nextcloud_sentry/commit/9fe5f467b108a16a24895d1e8eea083958f8bf7b))


### Features

* support Nextcloud 34, drop 31 (eol) ([6d5f433](https://github.com/ChristophWurst/nextcloud_sentry/commit/6d5f4337a30bc84afe948686107f18bd0c6214e0))



## [8.17.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.17.0...v8.17.1) (2026-01-19)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.34.0 ([#779](https://github.com/ChristophWurst/nextcloud_sentry/issues/779)) ([f6739f2](https://github.com/ChristophWurst/nextcloud_sentry/commit/f6739f22e6b30e95e4976d9940b23fca5219bd64))



# [8.17.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.13...v8.17.0) (2026-01-16)


### Features

* **deps:** add PHP8.5 support ([302a56c](https://github.com/ChristophWurst/nextcloud_sentry/commit/302a56c6e10a7092e52ece6cf479927c41010039))



## [8.16.13](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.12...v8.16.13) (2026-01-15)


### Bug Fixes

* remove conflicting guzzlehttp promises package ([4e00e5d](https://github.com/ChristophWurst/nextcloud_sentry/commit/4e00e5da068663ac6bfa1506ce173e775f13c19f))



## [8.16.12](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.11...v8.16.12) (2025-12-29)


### Bug Fixes

* **deps:** update dependency php-http/curl-client to ^2.4.0 ([#775](https://github.com/ChristophWurst/nextcloud_sentry/issues/775)) ([dbf5620](https://github.com/ChristophWurst/nextcloud_sentry/commit/dbf56204cf6cc8ad48be0bb90be904e67a6ddf6e))



## [8.16.11](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.10...v8.16.11) (2025-12-22)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.32.1 ([#774](https://github.com/ChristophWurst/nextcloud_sentry/issues/774)) ([de92370](https://github.com/ChristophWurst/nextcloud_sentry/commit/de92370a78c1635e1a47238157cb61c7b0d4018b))



## [8.16.10](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.9...v8.16.10) (2025-12-15)


### Bug Fixes

* **deps:** update dependency @nextcloud/logger to ^3.0.3 ([#771](https://github.com/ChristophWurst/nextcloud_sentry/issues/771)) ([496a797](https://github.com/ChristophWurst/nextcloud_sentry/commit/496a7978f6bea9ed16514ebe99b834e26d33adfd))



## [8.16.9](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.8...v8.16.9) (2025-12-08)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.29.0 ([#769](https://github.com/ChristophWurst/nextcloud_sentry/issues/769)) ([db7e98e](https://github.com/ChristophWurst/nextcloud_sentry/commit/db7e98e6afd22662481bcacd5899588a2bf4a471))



## [8.16.8](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.7...v8.16.8) (2025-12-05)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.28.0 ([#767](https://github.com/ChristophWurst/nextcloud_sentry/issues/767)) ([59a028e](https://github.com/ChristophWurst/nextcloud_sentry/commit/59a028e21adf29b2e755fd680e2c62d8db80802a))
* **deps:** update dependency sentry/sentry to ^4.19.1 ([#768](https://github.com/ChristophWurst/nextcloud_sentry/issues/768)) ([3456394](https://github.com/ChristophWurst/nextcloud_sentry/commit/3456394d18288bc1ae19f91a87aa5842c7a9c8d3))



## [8.16.7](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.6...v8.16.7) (2025-12-01)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.27.0 ([#766](https://github.com/ChristophWurst/nextcloud_sentry/issues/766)) ([0b940b1](https://github.com/ChristophWurst/nextcloud_sentry/commit/0b940b1d8c41d9095b2b2327122fc4b2f792913f))



## [8.16.6](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.5...v8.16.6) (2025-11-24)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.26.0 ([#764](https://github.com/ChristophWurst/nextcloud_sentry/issues/764)) ([f7aa395](https://github.com/ChristophWurst/nextcloud_sentry/commit/f7aa3954661bbb4195b933d027be79414b6a6d5d))



## [8.16.5](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.4...v8.16.5) (2025-11-17)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.25.0 ([#762](https://github.com/ChristophWurst/nextcloud_sentry/issues/762)) ([6979bc8](https://github.com/ChristophWurst/nextcloud_sentry/commit/6979bc87541f7db1d73a17c6a4a26d1e841d4e4b))
* **deps:** update dependency sentry/sentry to ^4.18.1 ([#761](https://github.com/ChristophWurst/nextcloud_sentry/issues/761)) ([8abcbd4](https://github.com/ChristophWurst/nextcloud_sentry/commit/8abcbd4342e73dd34dd0034c68148ea6e479e926))



## [8.16.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.3...v8.16.4) (2025-11-10)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.23.0 ([#759](https://github.com/ChristophWurst/nextcloud_sentry/issues/759)) ([f05cc1c](https://github.com/ChristophWurst/nextcloud_sentry/commit/f05cc1ce026cee45efe5fce70a18514b12025ad6))
* **deps:** update dependency sentry/sentry to ^4.18.0 ([#760](https://github.com/ChristophWurst/nextcloud_sentry/issues/760)) ([a7df266](https://github.com/ChristophWurst/nextcloud_sentry/commit/a7df266be91441b27ed23897e63d730518dffe8f))



## [8.16.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.2...v8.16.3) (2025-10-27)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^10.22.0 ([#757](https://github.com/ChristophWurst/nextcloud_sentry/issues/757)) ([33cec8c](https://github.com/ChristophWurst/nextcloud_sentry/commit/33cec8c4da1eb8b8d83c23832190bcecbb2fad04))
* **deps:** update dependency sentry/sentry to ^4.17.1 ([#758](https://github.com/ChristophWurst/nextcloud_sentry/issues/758)) ([311e735](https://github.com/ChristophWurst/nextcloud_sentry/commit/311e73559ca08850fa71bcbe51e01e3c6f290c01))



## [8.16.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.1...v8.16.2) (2025-10-16)


### Bug Fixes

* **deps:** update dependency @sentry/browser to v10 ([2124db1](https://github.com/ChristophWurst/nextcloud_sentry/commit/2124db1c56937e409415ee0e7cc6fa6de50499fa))



## [8.16.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.16.0...v8.16.1) (2025-10-13)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.5.3 ([#755](https://github.com/ChristophWurst/nextcloud_sentry/issues/755)) ([3e5be23](https://github.com/ChristophWurst/nextcloud_sentry/commit/3e5be23d282e6585e78bfcbc4962a8553303c069))



# [8.16.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.15...v8.16.0) (2025-09-23)


### Bug Fixes

* **deps:** drop Nextcloud 30 support (EOL) ([21afe7a](https://github.com/ChristophWurst/nextcloud_sentry/commit/21afe7aaf80da1d86c1f25e19346859e69b1b03c))
* **deps:** update dependency @nextcloud/initial-state to v3 ([e321fcd](https://github.com/ChristophWurst/nextcloud_sentry/commit/e321fcdfdb6711fa121cc51b32916ea0258c4aff))
* **deps:** update dependency sentry/sentry to ^4.16.0 ([#746](https://github.com/ChristophWurst/nextcloud_sentry/issues/746)) ([f8bb095](https://github.com/ChristophWurst/nextcloud_sentry/commit/f8bb095df92c33e3dce6cbe259b8d25a23750d7f))


### Features

* capture whole error objects ([da595c0](https://github.com/ChristophWurst/nextcloud_sentry/commit/da595c00def81a20d68e0786d3069d2a2090c21b))
* **deps:** add Nextcloud 33 support, adjust CI ([c91bc03](https://github.com/ChristophWurst/nextcloud_sentry/commit/c91bc03d8807d4bf5153e839a6542694c645edba))



## [8.15.15](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.14...v8.15.15) (2025-08-25)


### Bug Fixes

* **deps:** update dependency sentry/sentry to ^4.15.0 ([#745](https://github.com/ChristophWurst/nextcloud_sentry/issues/745)) ([cd0dc3f](https://github.com/ChristophWurst/nextcloud_sentry/commit/cd0dc3f9936287aee02e321bed035532f4c5301c))



## [8.15.14](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.13...v8.15.14) (2025-08-18)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.46.0 ([#741](https://github.com/ChristophWurst/nextcloud_sentry/issues/741)) ([f8ed258](https://github.com/ChristophWurst/nextcloud_sentry/commit/f8ed25878bd12e2f8fae69357aa9a58f467a3c0e))



## [8.15.13](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.12...v8.15.13) (2025-08-11)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.45.0 ([#739](https://github.com/ChristophWurst/nextcloud_sentry/issues/739)) ([af71a1b](https://github.com/ChristophWurst/nextcloud_sentry/commit/af71a1bcf56cdc3ba38e55c9b49e0631133de52c))



## [8.15.12](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.11...v8.15.12) (2025-07-28)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.42.0 ([#737](https://github.com/ChristophWurst/nextcloud_sentry/issues/737)) ([87548d1](https://github.com/ChristophWurst/nextcloud_sentry/commit/87548d1205cf6f4bb9d14e725e91646cb650944c))
* **deps:** update dependency sentry/sentry to ^4.14.2 ([#736](https://github.com/ChristophWurst/nextcloud_sentry/issues/736)) ([0e19429](https://github.com/ChristophWurst/nextcloud_sentry/commit/0e19429cb5bfca35ee5e0bce9e986e7aa8293478))



## [8.15.11](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.10...v8.15.11) (2025-07-21)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.40.0 ([#735](https://github.com/ChristophWurst/nextcloud_sentry/issues/735)) ([4f7322c](https://github.com/ChristophWurst/nextcloud_sentry/commit/4f7322c6cdac14f310c628f47bf043470c0d5ad1))



## [8.15.10](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.9...v8.15.10) (2025-07-14)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.5.2 ([#731](https://github.com/ChristophWurst/nextcloud_sentry/issues/731)) ([62211ce](https://github.com/ChristophWurst/nextcloud_sentry/commit/62211ceb335bcab76403ef1ff2b13c1e7d7a756b))
* **deps:** update dependency @sentry/browser to ^9.38.0 ([#733](https://github.com/ChristophWurst/nextcloud_sentry/issues/733)) ([b1e04e1](https://github.com/ChristophWurst/nextcloud_sentry/commit/b1e04e15644353f0d798c4a8696122ef2efc2b24))



## [8.15.9](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.8...v8.15.9) (2025-07-07)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.35.0 ([#729](https://github.com/ChristophWurst/nextcloud_sentry/issues/729)) ([3923b15](https://github.com/ChristophWurst/nextcloud_sentry/commit/3923b157618ce988230081228ad80dffdfdad954))



## [8.15.8](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.7...v8.15.8) (2025-06-30)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.33.0 ([#728](https://github.com/ChristophWurst/nextcloud_sentry/issues/728)) ([0ca0205](https://github.com/ChristophWurst/nextcloud_sentry/commit/0ca0205dd3378638cc2538401fe8eeff9f02aa4a))
* **deps:** update dependency sentry/sentry to ^4.14.1 ([#727](https://github.com/ChristophWurst/nextcloud_sentry/issues/727)) ([9397d51](https://github.com/ChristophWurst/nextcloud_sentry/commit/9397d5195ead70964347ca8091bf7dbc606cd8f8))



## [8.15.7](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.6...v8.15.7) (2025-06-23)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.30.0 ([#725](https://github.com/ChristophWurst/nextcloud_sentry/issues/725)) ([f481afd](https://github.com/ChristophWurst/nextcloud_sentry/commit/f481afdd3605890b3c4cfae9d30655e32c9af279))
* **deps:** update dependency sentry/sentry to ^4.14.0 ([#726](https://github.com/ChristophWurst/nextcloud_sentry/issues/726)) ([2bdbe7b](https://github.com/ChristophWurst/nextcloud_sentry/commit/2bdbe7ba605fa05cf1cd736c7dd65a91726ece6a))



## [8.15.6](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.5...v8.15.6) (2025-06-16)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.29.0 ([#722](https://github.com/ChristophWurst/nextcloud_sentry/issues/722)) ([31c992d](https://github.com/ChristophWurst/nextcloud_sentry/commit/31c992d5a410ad461a87da522d69e691b14a56f4))
* **deps:** update dependency sentry/sentry to ^4.13.0 ([#723](https://github.com/ChristophWurst/nextcloud_sentry/issues/723)) ([0ae6bff](https://github.com/ChristophWurst/nextcloud_sentry/commit/0ae6bffee422171353a4cea2e02beb0e2c4fbd89))



## [8.15.5](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.4...v8.15.5) (2025-06-02)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.5.1 ([#720](https://github.com/ChristophWurst/nextcloud_sentry/issues/720)) ([9b4ed44](https://github.com/ChristophWurst/nextcloud_sentry/commit/9b4ed44c24caf5e510bf184766387870404266d0))
* **deps:** update dependency @sentry/browser to ^9.24.0 ([#721](https://github.com/ChristophWurst/nextcloud_sentry/issues/721)) ([27777e3](https://github.com/ChristophWurst/nextcloud_sentry/commit/27777e372cab03ede87315bcf73f2cd6ddfefbeb))



## [8.15.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.3...v8.15.4) (2025-05-19)


### Bug Fixes

* **deps:** update dependency sentry/sentry to ^4.11.1 ([#717](https://github.com/ChristophWurst/nextcloud_sentry/issues/717)) ([3633e45](https://github.com/ChristophWurst/nextcloud_sentry/commit/3633e45a555f541e6aed91dc39f41d8f813aaa20))



## [8.15.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.2...v8.15.3) (2025-05-05)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.15.0 ([#715](https://github.com/ChristophWurst/nextcloud_sentry/issues/715)) ([4307a0a](https://github.com/ChristophWurst/nextcloud_sentry/commit/4307a0a9d63a9fc043491b632b168024a0ec1338))



## [8.15.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.1...v8.15.2) (2025-04-30)


### Bug Fixes

* **deps:** drop Nextcloud 29 support ([d3d2392](https://github.com/ChristophWurst/nextcloud_sentry/commit/d3d2392c9674e290f040caaba6e85123e4ea49d5))



## [8.15.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.15.0...v8.15.1) (2025-04-28)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^9.14.0 ([#713](https://github.com/ChristophWurst/nextcloud_sentry/issues/713)) ([faac87c](https://github.com/ChristophWurst/nextcloud_sentry/commit/faac87c982d243002090a4fc0c29e4b8118c53d7))
* **deps:** update dependency sentry/sentry to ^4.11.0 ([#714](https://github.com/ChristophWurst/nextcloud_sentry/issues/714)) ([6a5664e](https://github.com/ChristophWurst/nextcloud_sentry/commit/6a5664ef568e6c2258a186ef41a5f95c401ffb6a))



# [8.15.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.14.1...v8.15.0) (2025-04-10)


### Features

* **performance:** track HTTP status codes ([100fea1](https://github.com/ChristophWurst/nextcloud_sentry/commit/100fea13decedef556265ac4dab1d24750402b6a))



## [8.14.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.14.0...v8.14.1) (2025-04-10)


### Bug Fixes

* **deps:** update dependency @sentry/browser to v9 ([6fe7b36](https://github.com/ChristophWurst/nextcloud_sentry/commit/6fe7b3657d67d018c1602a25fc09fb0a62529490))
* **deps:** update dependency sentry/sentry to v4 ([3951951](https://github.com/ChristophWurst/nextcloud_sentry/commit/395195112a1f76b7e6e7a8ef41b28b478c21faff))



# [8.14.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.13.0...v8.14.0) (2025-03-13)


### Features

* **deps:** Support Nextcloud 29-32, PHP8.0-8.4 ([3abc280](https://github.com/ChristophWurst/nextcloud_sentry/commit/3abc2803d5d257e47cbdafc755fea23f542e0451))



# [8.13.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.12.4...v8.13.0) (2025-01-20)


### Features

* Transactions for DAV ([519fe30](https://github.com/ChristophWurst/nextcloud_sentry/commit/519fe309d423d2aba7214a6dddcbeb200ec6f186))



## [8.12.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.12.3...v8.12.4) (2025-01-13)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.120.3 ([#698](https://github.com/ChristophWurst/nextcloud_sentry/issues/698)) ([748ba69](https://github.com/ChristophWurst/nextcloud_sentry/commit/748ba692d7493705cba53ad7010d2f912aefd390))



## [8.12.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.12.2...v8.12.3) (2024-11-18)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.120.0 ([#696](https://github.com/ChristophWurst/nextcloud_sentry/issues/696)) ([8654ce2](https://github.com/ChristophWurst/nextcloud_sentry/commit/8654ce2219f2d57f2fa9f7e5770dbbe4c3260e69))



## [8.12.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.12.1...v8.12.2) (2024-11-04)


### Bug Fixes

* **deps:** update dependency php-http/curl-client to ^2.3.3 ([#694](https://github.com/ChristophWurst/nextcloud_sentry/issues/694)) ([5a6145c](https://github.com/ChristophWurst/nextcloud_sentry/commit/5a6145c33806ea2062488c06c9e1779f91098538))



## [8.12.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.12.0...v8.12.1) (2024-10-28)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.119.2 ([#691](https://github.com/ChristophWurst/nextcloud_sentry/issues/691)) ([d3b2dec](https://github.com/ChristophWurst/nextcloud_sentry/commit/d3b2dec29a8bd48d38b6ff1f388452b472eda196))



# [8.12.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.11.0...v8.12.0) (2024-10-25)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.4.0 ([8afa3b6](https://github.com/ChristophWurst/nextcloud_sentry/commit/8afa3b63b26e0056b36d150f190100bfe70908ad))
* **deps:** update dependency @nextcloud/logger to v3 ([91d076b](https://github.com/ChristophWurst/nextcloud_sentry/commit/91d076b73916e517a7673d74526e8f5504162453))
* **deps:** update dependency @sentry/browser to v7.119.1 [security] ([#687](https://github.com/ChristophWurst/nextcloud_sentry/issues/687)) ([5770142](https://github.com/ChristophWurst/nextcloud_sentry/commit/5770142f03e075cf745e059b87965a409b7df3d8))
* **deps:** update dependency nyholm/psr7 to ^1.8.2 ([#686](https://github.com/ChristophWurst/nextcloud_sentry/issues/686)) ([bf3cec4](https://github.com/ChristophWurst/nextcloud_sentry/commit/bf3cec427c88c29389aaa1c487f6505e8422561b))
* Do not ship psr/log ([239096f](https://github.com/ChristophWurst/nextcloud_sentry/commit/239096ff044b5581380dfcd4728f175188d31fde))


### Features

* **deps:** Add Nextcloud 31 support ([a8075a4](https://github.com/ChristophWurst/nextcloud_sentry/commit/a8075a4de02ec9ba4f61b1122f0a9dd12459f6e9))



# [8.11.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.10.1...v8.11.0) (2024-08-29)


### Features

* **environment:** Add support for environment config parameter ([d9fc314](https://github.com/ChristophWurst/nextcloud_sentry/commit/d9fc3141cac8112ce84e7d23ca99d15fb4643256))



## [8.10.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.10.0...v8.10.1) (2024-07-18)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.3.0 ([fc9c703](https://github.com/ChristophWurst/nextcloud_sentry/commit/fc9c7038d5aaf6bedc39168e126eaebc3f76ece0))



# [8.10.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.9...v8.10.0) (2024-07-17)


### Bug Fixes

* **deps:** update dependency @nextcloud/initial-state to ^2.2.0 ([5429a22](https://github.com/ChristophWurst/nextcloud_sentry/commit/5429a227e03c5214e21fc75567ceeeca70171566))
* **deps:** update dependency @sentry/browser to ^7.118.0 ([d357504](https://github.com/ChristophWurst/nextcloud_sentry/commit/d3575042ff4aa0615d5189d6df7199347a058032))


### Features

* **deps:** Support Nextcloud 30, drop 24-27 ([ae22cbe](https://github.com/ChristophWurst/nextcloud_sentry/commit/ae22cbe68b1cd59d51e19c9ee293b7e0fac4be45))



## [8.9.9](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.8...v8.9.9) (2024-03-25)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.108.0 ([4bad952](https://github.com/ChristophWurst/nextcloud_sentry/commit/4bad952dc7370c66bb5fb0b98e46f7d38a162b99))



## [8.9.8](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.7...v8.9.8) (2024-03-18)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.107.0 ([af6d319](https://github.com/ChristophWurst/nextcloud_sentry/commit/af6d3199c03ce73b8cc6a2eeee0f847e81de149e))



## [8.9.7](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.6...v8.9.7) (2024-03-11)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.106.0 ([f01285d](https://github.com/ChristophWurst/nextcloud_sentry/commit/f01285dd351f58384e01dd3d8f199cdd529062af))



## [8.9.6](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.5...v8.9.6) (2024-03-04)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.104.0 ([d6388f7](https://github.com/ChristophWurst/nextcloud_sentry/commit/d6388f782c32350cba7d5c98e8626b85f0e80eca))
* **deps:** update dependency php-http/curl-client to ^2.3.2 ([363098b](https://github.com/ChristophWurst/nextcloud_sentry/commit/363098befba38b836c0c34a2939f004fc8a67722))



## [8.9.5](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.4...v8.9.5) (2024-02-26)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.102.1 ([4f38ab3](https://github.com/ChristophWurst/nextcloud_sentry/commit/4f38ab302ad8fff609fe3e962f0c062f4d46053b))



## [8.9.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.3...v8.9.4) (2024-02-12)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.100.1 ([16338d5](https://github.com/ChristophWurst/nextcloud_sentry/commit/16338d59f979cd2fa90596392f238434872d034e))



## [8.9.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.2...v8.9.3) (2024-01-22)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.94.1 ([d8492b9](https://github.com/ChristophWurst/nextcloud_sentry/commit/d8492b94c1ea504df8bfeea72f6049e8d109b654))



## [8.9.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.1...v8.9.2) (2024-01-15)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.93.0 ([44364b4](https://github.com/ChristophWurst/nextcloud_sentry/commit/44364b4a8e3d025c75475ca0adedd2af4e7b74d0))



## [8.9.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.9.0...v8.9.1) (2024-01-08)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.92.0 ([d12742f](https://github.com/ChristophWurst/nextcloud_sentry/commit/d12742f673dd0305b7425829872c9170f2acf973))



# [8.9.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.11...v8.9.0) (2024-01-02)


### Bug Fixes

* **config:** cast config returned by getSystemValue to float as the function return type expects ([7f241f8](https://github.com/ChristophWurst/nextcloud_sentry/commit/7f241f8771fecbc4f0695a23f648f918864c81c1))
* **deps:** downgrade guzzlehttp/promises to keep compatibility with 3rdparty ([ab69095](https://github.com/ChristophWurst/nextcloud_sentry/commit/ab69095932eceec500e8271cc60250509a7a7331))
* **deps:** update dependency @nextcloud/auth to ^2.2.1 ([710efdd](https://github.com/ChristophWurst/nextcloud_sentry/commit/710efdd208e85974fd4a7ebaa22f0f5845253e91))
* **deps:** update dependency @nextcloud/logger to ^2.7.0 ([b5c75bb](https://github.com/ChristophWurst/nextcloud_sentry/commit/b5c75bb85a7948d867a23df4ebe17da62282a83e))
* **deps:** update dependency @sentry/browser to ^7.66.0 ([3135ee2](https://github.com/ChristophWurst/nextcloud_sentry/commit/3135ee2f5d5d1b01a6b2e9ea1494d5a402cd69a3))
* **deps:** update dependency @sentry/browser to ^7.68.0 ([875496a](https://github.com/ChristophWurst/nextcloud_sentry/commit/875496a0e7002f163d24ef9e86dc84066c89fcd9))
* **deps:** update dependency @sentry/browser to ^7.69.0 ([0f96c6e](https://github.com/ChristophWurst/nextcloud_sentry/commit/0f96c6ef737645877dcb7e60f55518328aee4588))
* **deps:** update dependency @sentry/browser to ^7.70.0 ([44b0cdf](https://github.com/ChristophWurst/nextcloud_sentry/commit/44b0cdf2048db7b219963acb5756bb6bbf33ca2c))
* **deps:** update dependency @sentry/browser to ^7.72.0 ([3a4e443](https://github.com/ChristophWurst/nextcloud_sentry/commit/3a4e443cc6e901a9679d129a5d481a94b476700b))
* **deps:** update dependency @sentry/browser to ^7.73.0 ([e7c74fc](https://github.com/ChristophWurst/nextcloud_sentry/commit/e7c74fc35cc2facd119b7773f2b590a6a74573db))
* **deps:** update dependency @sentry/browser to ^7.74.0 ([16ddbb4](https://github.com/ChristophWurst/nextcloud_sentry/commit/16ddbb4e7d14de12722d6d89525535eef8438622))
* **deps:** update dependency @sentry/browser to ^7.74.1 ([e6718da](https://github.com/ChristophWurst/nextcloud_sentry/commit/e6718da8af1ce32d6f8f00aeaa1dd7de82115337))
* **deps:** update dependency @sentry/browser to ^7.76.0 ([0e6586e](https://github.com/ChristophWurst/nextcloud_sentry/commit/0e6586e85f042ef8b691237e06c261864096cc82))
* **deps:** update dependency @sentry/browser to ^7.77.0 ([10fd0bc](https://github.com/ChristophWurst/nextcloud_sentry/commit/10fd0bc8d4dcc03cb7491fc068b5fb0051ec8a74))
* **deps:** update dependency @sentry/browser to ^7.80.0 ([1c00a10](https://github.com/ChristophWurst/nextcloud_sentry/commit/1c00a10992501339accda8b3db13d883eb994d29))
* **deps:** update dependency @sentry/browser to ^7.80.1 ([21eb279](https://github.com/ChristophWurst/nextcloud_sentry/commit/21eb279363c8f1eb0fecb8b4d7b74ca1b5dc04a4))
* **deps:** update dependency @sentry/browser to ^7.91.0 ([53f8d09](https://github.com/ChristophWurst/nextcloud_sentry/commit/53f8d09d5179b7057ebb50ed6bc7fdd10f59320e))
* **deps:** update dependency guzzlehttp/promises to ^1.5.3 ([2a616f5](https://github.com/ChristophWurst/nextcloud_sentry/commit/2a616f5ff8c1ad34c2e311520f0ed5a8bbebae8c))
* **deps:** update dependency nyholm/psr7 to ^1.8.1 ([fc4e024](https://github.com/ChristophWurst/nextcloud_sentry/commit/fc4e024e7b0065ceb93fba2f271d9d8224ce8261))
* **deps:** update dependency php-http/curl-client to ^2.3.1 ([230dd86](https://github.com/ChristophWurst/nextcloud_sentry/commit/230dd864c0b08c3b42328e7f2ae34444dcddf6ac))
* **deps:** update dependency sentry/sentry to ^3.22.0 ([0fce7a6](https://github.com/ChristophWurst/nextcloud_sentry/commit/0fce7a6523ccce3bb3183a97aec9215a0d3ab537))
* **deps:** update dependency sentry/sentry to ^3.22.1 ([8a572ae](https://github.com/ChristophWurst/nextcloud_sentry/commit/8a572ae7d3d160d81df697336eded895fb91fa78))


### Features

* Add profiles_sample_rate ([1238dfa](https://github.com/ChristophWurst/nextcloud_sentry/commit/1238dfa5e901a6de6599a7e2daa8c26d93fa23c4))
* **deps:** Add Nextcloud 29 support ([b6b9e18](https://github.com/ChristophWurst/nextcloud_sentry/commit/b6b9e18064e6b04818a1abc1330144b06b3ec32d))
* **deps:** Add PHP8.3 support ([5921c3c](https://github.com/ChristophWurst/nextcloud_sentry/commit/5921c3c4d30bdffa029ccb24230daf00f221e8ec))



## [8.8.11](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.10...v8.8.11) (2023-08-21)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.64.0 ([4dab3f9](https://github.com/ChristophWurst/nextcloud_sentry/commit/4dab3f9e9269745ca93fc6714e61745fa6b91a46))



## [8.8.10](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.9...v8.8.10) (2023-08-14)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.63.0 ([5e80d5c](https://github.com/ChristophWurst/nextcloud_sentry/commit/5e80d5c1cc585c6cdd223e44bbc959404dd43645))



## [8.8.9](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.8...v8.8.9) (2023-08-07)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.61.1 ([b17f890](https://github.com/ChristophWurst/nextcloud_sentry/commit/b17f890670ad31d84a6096f6949c1280ef0d1575))
* **deps:** update dependency sentry/sentry to ^3.21.0 ([379f536](https://github.com/ChristophWurst/nextcloud_sentry/commit/379f5362cb128a52c6930a445918b5036aade061))



## [8.8.8](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.7...v8.8.8) (2023-07-31)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.60.1 ([6f0ad6c](https://github.com/ChristophWurst/nextcloud_sentry/commit/6f0ad6c90f1588044edde754b4c36ecb034feb0b))



## [8.8.7](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.6...v8.8.7) (2023-07-24)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.60.0 ([da4c5cd](https://github.com/ChristophWurst/nextcloud_sentry/commit/da4c5cdacb7a9eb633d208977551a9b1dcb7ecb2))



## [8.8.6](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.5...v8.8.6) (2023-07-17)


### Bug Fixes

* **deps:** update dependency @nextcloud/initial-state to ^2.1.0 ([0932c6f](https://github.com/ChristophWurst/nextcloud_sentry/commit/0932c6f696de785750710a44d11681f0cccd583c))
* **deps:** update dependency @sentry/browser to ^7.58.1 ([f8e190a](https://github.com/ChristophWurst/nextcloud_sentry/commit/f8e190a06081721ba7d7f0edd2b515865773deee))



## [8.8.5](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.4...v8.8.5) (2023-07-03)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.57.0 ([88a5766](https://github.com/ChristophWurst/nextcloud_sentry/commit/88a5766bf809c1e1c94880287d26b6aa5c485f97))
* **deps:** update dependency sentry/sentry to ^3.20.1 ([4edec02](https://github.com/ChristophWurst/nextcloud_sentry/commit/4edec023d13cf0b980beabf039ba081d33e869fb))



## [8.8.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.3...v8.8.4) (2023-06-26)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.56.0 ([7dd0db3](https://github.com/ChristophWurst/nextcloud_sentry/commit/7dd0db33b986d0b2fd9d844b9973589497c25b87))



## [8.8.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.2...v8.8.3) (2023-06-19)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.55.2 ([c5f6ee8](https://github.com/ChristophWurst/nextcloud_sentry/commit/c5f6ee82bcd386288972bbd1d4c3785810125127))



## [8.8.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.1...v8.8.2) (2023-06-05)


### Bug Fixes

* **deps:** Downgrade psr/log to a compatible version ([235355b](https://github.com/ChristophWurst/nextcloud_sentry/commit/235355b3a7f4187f3bf6f352d1b09747b9b4d2c8))
* **deps:** update dependency @sentry/browser to ^7.54.0 ([f661df4](https://github.com/ChristophWurst/nextcloud_sentry/commit/f661df4823a9a15bde56afe3133e3e3712d0b55c))
* **deps:** update dependency sentry/sentry to ^3.19.1 ([d650d43](https://github.com/ChristophWurst/nextcloud_sentry/commit/d650d433d2a83e4506ed2fedd79dc25887600166))



## [8.8.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.8.0...v8.8.1) (2023-05-29)


### Bug Fixes

* **deps:** update dependency @nextcloud/auth to ^2.1.0 ([3519544](https://github.com/ChristophWurst/nextcloud_sentry/commit/3519544c5eea7bc1e014bf689f069cd7059fcb4b))



# [8.8.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.7.2...v8.8.0) (2023-05-24)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.48.0 ([487cc5f](https://github.com/ChristophWurst/nextcloud_sentry/commit/487cc5fb92c84c1ba367654f463b83601eb1b4e0))
* **deps:** update dependency @sentry/browser to ^7.50.0 ([7caf89e](https://github.com/ChristophWurst/nextcloud_sentry/commit/7caf89e08e09035a487b70914a029a72ca936904))
* **deps:** update dependency @sentry/browser to ^7.51.2 ([ca5a592](https://github.com/ChristophWurst/nextcloud_sentry/commit/ca5a592dd7a6f0648e2dc0af102c227d46459503))
* **deps:** update dependency @sentry/browser to ^7.53.1 ([1e1a4a5](https://github.com/ChristophWurst/nextcloud_sentry/commit/1e1a4a54c3f50d01a3107b927f2e8afbcedc5735))
* **deps:** update dependency nyholm/psr7 to ^1.7.0 ([2abd993](https://github.com/ChristophWurst/nextcloud_sentry/commit/2abd993a0e48d6adc19d5d258cffca4168cae160))
* **deps:** update dependency nyholm/psr7 to ^1.8.0 ([0a391a3](https://github.com/ChristophWurst/nextcloud_sentry/commit/0a391a3bc2da7ebf40f559e653036170bc013b07))
* **deps:** update dependency nyholm/psr7 to v1.6.1 [security] ([afb735b](https://github.com/ChristophWurst/nextcloud_sentry/commit/afb735b3ac0d899a7c962c6caa35cd043a0eef0e))
* **deps:** update dependency php-http/curl-client to ^2.3.0 ([fb524f4](https://github.com/ChristophWurst/nextcloud_sentry/commit/fb524f4438505223c7275333087d873e499834b6))


### Features

* **deps:** Add Nextcloud 28 support ([91623b9](https://github.com/ChristophWurst/nextcloud_sentry/commit/91623b9399ecf8ec03935f1c1df9fe1746b2eed1))



## [8.7.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.7.1...v8.7.2) (2023-04-10)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.47.0 ([0ef0d10](https://github.com/ChristophWurst/nextcloud_sentry/commit/0ef0d10dbab1b2e49e291a01da5bd655a3b5f9e1))
* **deps:** update dependency nyholm/psr7 to ^1.6.0 ([75546e4](https://github.com/ChristophWurst/nextcloud_sentry/commit/75546e4a484ddf368081354633569e520c71d9b7))
* **deps:** update dependency sentry/sentry to ^3.17.0 ([60b04cc](https://github.com/ChristophWurst/nextcloud_sentry/commit/60b04cc088ce7d5ce2c8cddafe27cd6553bfef2c))



## [8.7.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.7.0...v8.7.1) (2023-03-27)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.45.0 ([7ec5444](https://github.com/ChristophWurst/nextcloud_sentry/commit/7ec5444be5ab2008a88c37d8e47172a2d5aaa112))



# [8.7.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.6...v8.7.0) (2023-03-17)


### Bug Fixes

* **deps:** update dependency @nextcloud/logger to ^2.5.0 ([5bb56d1](https://github.com/ChristophWurst/nextcloud_sentry/commit/5bb56d143ce262cd3bdf4923806c81d50ed1b0c7))
* **deps:** update dependency @sentry/browser to ^7.43.0 ([056c33d](https://github.com/ChristophWurst/nextcloud_sentry/commit/056c33dfd7ab92b63ebd70c14998431480cd3bd1))
* **deps:** update dependency sentry/sentry to ^3.16.0 ([cebd1ad](https://github.com/ChristophWurst/nextcloud_sentry/commit/cebd1ad2e9bb82977f20aca24233d963c60832be))


### Features

* Add extra tags to Sentry and modernize SentryReporterAdapter ([c72df01](https://github.com/ChristophWurst/nextcloud_sentry/commit/c72df01dc3035c8c66a2f470381dbdf5534f9d83))
* **deps:** Add Nextcloud 27 support ([d5e0704](https://github.com/ChristophWurst/nextcloud_sentry/commit/d5e070447db1de8a7bb7db2ccd0f28acf4f29af1))



## [8.6.6](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.5...v8.6.6) (2023-03-06)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.40 ([f6440d1](https://github.com/ChristophWurst/nextcloud_sentry/commit/f6440d1e99a7226549eabe099561f4eca9e1c83e))



## [8.6.5](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.4...v8.6.5) (2023-02-20)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.38 ([211b558](https://github.com/ChristophWurst/nextcloud_sentry/commit/211b558005483e57db3ea437bcb4dfa7a479c8d1))



## [8.6.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.3...v8.6.4) (2023-02-13)


### Bug Fixes

* **deps:** update dependency sentry/sentry to ^3.13.0 ([1e3d3de](https://github.com/ChristophWurst/nextcloud_sentry/commit/1e3d3dea44198873636c19ce1bf0605f36ba9231))
* **deps:** update dependency sentry/sentry to ^3.13.1 ([fcc020c](https://github.com/ChristophWurst/nextcloud_sentry/commit/fcc020c71da0cce93ceb849dbfbe4cc9670ced09))



## [8.6.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.2...v8.6.3) (2023-02-10)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.37 ([b960f9b](https://github.com/ChristophWurst/nextcloud_sentry/commit/b960f9b64243d6b6fc2319c03af393b2c58afcc4))



## [8.6.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.1...v8.6.2) (2023-02-03)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.36 ([ac27ed3](https://github.com/ChristophWurst/nextcloud_sentry/commit/ac27ed37914add9526ffaaea1ee3edb89debb97d))



## [8.6.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.6.0...v8.6.1) (2023-02-02)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.35 ([204c812](https://github.com/ChristophWurst/nextcloud_sentry/commit/204c812b69c9c0c35d1ef48fa1a75d49de65e46a))



# [8.6.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.5.0...v8.6.0) (2023-01-30)


### Features

* **performance:** Add performance monitoring ([b7c122d](https://github.com/ChristophWurst/nextcloud_sentry/commit/b7c122d90b3cb1d5bfa28cedf90938cba45c9604))



# [8.5.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.4.0...v8.5.0) (2023-01-27)


### Features

* **deps:** Add PHP8.2 support ([d3f2112](https://github.com/ChristophWurst/nextcloud_sentry/commit/d3f21124cdec94be0b756c68e6004953d5416e51))



# [8.4.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.3.4...v8.4.0) (2023-01-26)


### Bug Fixes

* **deps:** update dependency php-http/curl-client to ^2.2.1 ([debb504](https://github.com/ChristophWurst/nextcloud_sentry/commit/debb5043e71641d8b6357f96d8a1f53c7fb5a3ae))


### Features

* **deps:** Drop PHP7.4 support (EOL) ([b6a55f5](https://github.com/ChristophWurst/nextcloud_sentry/commit/b6a55f50d6950e7af4975e42a6be9ba6fd6e7306))



## [8.3.4](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.3.3...v8.3.4) (2023-01-25)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.33 ([a8dd6a4](https://github.com/ChristophWurst/nextcloud_sentry/commit/a8dd6a441fd4c202b5405fab998122444a023a3c))



## [8.3.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.3.2...v8.3.3) (2023-01-24)


### Bug Fixes

* **deps:** update dependency @sentry/browser to ^7.32 ([a6bdf5a](https://github.com/ChristophWurst/nextcloud_sentry/commit/a6bdf5a806f301ad8a1222be6861a44a5354edb1))
* **deps:** update dependency nyholm/psr7 to ^1.5.1 ([2cc78c2](https://github.com/ChristophWurst/nextcloud_sentry/commit/2cc78c2be1b5ecf7c7f0df2592b48c014239ea59))
* **deps:** update dependency sentry/sentry to ^3.12.1 ([57a9522](https://github.com/ChristophWurst/nextcloud_sentry/commit/57a9522984a9b98493ea594998f29a09fef15fd8))


### Performance Improvements

* **php:** Use static closures ([e002b86](https://github.com/ChristophWurst/nextcloud_sentry/commit/e002b86c244d4db7fe444c082cfc3d5633d960d9))



## [8.3.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.3.1...v8.3.2) (2022-12-19)


### Bug Fixes

* Automated releases app ID ([92d2cc5](https://github.com/ChristophWurst/nextcloud_sentry/commit/92d2cc51be9b3dac0f9e9983f22e4fa6ff4b54e0))
* Bump version in package lock too ([6d01fa9](https://github.com/ChristophWurst/nextcloud_sentry/commit/6d01fa9df15e5441659aa706a48511680f165fb4))



## [8.3.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.3.0...v8.3.1) (2022-12-19)


### Bug Fixes

* Fix error breadcrump type for warnings, info and debug ([ebb5382](https://github.com/ChristophWurst/nextcloud_sentry/commit/ebb5382cccc4c2eab13599ec56fd19206d588229))



# [8.3.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.1.1...v8.3.0) (2022-12-19)


### Bug Fixes

* Automated releases ([c313aa5](https://github.com/ChristophWurst/nextcloud_sentry/commit/c313aa5802486347f44d578013fc3cf4ec4333f0))
* Catch Throwable instead of Exception ([fcaff49](https://github.com/ChristophWurst/nextcloud_sentry/commit/fcaff49911a3b4db4baf4dcfaae7229731fc790c))
* Remove app store publishing until info.xml bump is done ([35b0c36](https://github.com/ChristophWurst/nextcloud_sentry/commit/35b0c3691a95d592c79d38326d63a9ff031d40ae))


### Features

* Full release automation ([f951e66](https://github.com/ChristophWurst/nextcloud_sentry/commit/f951e66e758957c22b67dd912032ab728ef862df))



## [8.1.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.1.0...v8.1.1) (2022-12-16)


### Bug Fixes

* critical whitespace (jk) ([288577e](https://github.com/ChristophWurst/nextcloud_sentry/commit/288577e67696f1c832f11407ed9f8cd738b0628d))
* Fetch full commit history for release changelog ([becfe1e](https://github.com/ChristophWurst/nextcloud_sentry/commit/becfe1ecee22b24d6126bb73d21cd49aed54618e))
* missing github token for release automation ([039db91](https://github.com/ChristophWurst/nextcloud_sentry/commit/039db91222008b6c5df53b1f2d5cd0f58142ebe4))
* release automation permissions ([c604a70](https://github.com/ChristophWurst/nextcloud_sentry/commit/c604a70e00db97ae11a9cfaffd0f5e8a2df0ab60))
* Set PAT in checkout action ([52e3050](https://github.com/ChristophWurst/nextcloud_sentry/commit/52e3050e7d5e71397878d3caa1abaee71418a9e0))
* unused imports ([f54127c](https://github.com/ChristophWurst/nextcloud_sentry/commit/f54127c99d6f0d0ff3430066226f8a8621e0fafe))



# [8.1.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v8.0.0...v8.1.0) (2022-12-16)


### Bug Fixes

* **cli:** Add return code ([dbcfe06](https://github.com/ChristophWurst/nextcloud_sentry/commit/dbcfe06c825073a95bf8e8f8e8781e5b1aca3136))


### Features

* Update Nextcloud and PHP supported versions ([911a7eb](https://github.com/ChristophWurst/nextcloud_sentry/commit/911a7eb0c0e2064a6b46cd008c596d86b0440b24))



# [8.0.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v7.0.0...v8.0.0) (2021-07-02)



# [7.0.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.2.2...v7.0.0) (2020-08-26)



## [6.2.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.2.1...v6.2.2) (2020-03-19)



## [6.2.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.2.0...v6.2.1) (2020-02-10)



# [6.2.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.1.1...v6.2.0) (2020-02-03)



## [6.1.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.1.0...v6.1.1) (2020-01-10)


### Reverts

* Revert "Bump sentry/sdk from 2.0.4 to 2.1.0" ([06d561f](https://github.com/ChristophWurst/nextcloud_sentry/commit/06d561f461298b1abe9e5b5c352e74f3969a9638))



# [6.1.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.0.3...v6.1.0) (2020-01-10)



## [6.0.3](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.0.2...v6.0.3) (2020-01-07)



## [6.0.2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.0.1...v6.0.2) (2019-12-12)



## [6.0.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v6.0.0...v6.0.1) (2019-12-10)



# [6.0.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v5.2.0...v6.0.0) (2019-12-04)



# [5.2.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v5.1.0...v5.2.0) (2019-12-04)



# [5.1.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v5.0.0...v5.1.0) (2019-08-26)



# [3.4.0-beta1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v3.3.0...v3.4.0-beta1) (2018-11-08)



# [3.3.0-beta1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v3.2.0...v3.3.0-beta1) (2018-08-20)



# [3.2.0-beta1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v3.1.0...v3.2.0-beta1) (2018-08-08)



# [3.1.0-beta1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v3.0.0...v3.1.0-beta1) (2018-08-07)



# [3.0.0-beta1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v2.0.1...v3.0.0-beta1) (2018-08-02)



## [2.0.1](https://github.com/ChristophWurst/nextcloud_sentry/compare/v2.0.0...v2.0.1) (2018-05-16)



# [2.0.0](https://github.com/ChristophWurst/nextcloud_sentry/compare/v2.0.0-beta2...v2.0.0) (2018-05-15)



# [2.0.0-beta2](https://github.com/ChristophWurst/nextcloud_sentry/compare/v2.0.0-beta1...v2.0.0-beta2) (2018-05-14)



# 1.0.0 (2017-11-27)



