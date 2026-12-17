## [2.7.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.7.2...v2.7.3) (2026-12-17)


### Bug Fixes

* allow cross-account KPIs to transfer when migrating ([58f4172](https://github.com/newrelic/nr-labs-pathpoint/commit/58f41722a0d934249c671cf64259ce8c564065c0))
* allow Metric KPIs to transfer when migrating ([573fa37](https://github.com/newrelic/nr-labs-pathpoint/commit/573fa37c3cf58a5cc3ddf72ef1e4b8d606b88985))

## [2.7.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.7.1...v2.7.2) (2026-10-06)


### Bug Fixes

* handle different errors when migrating ([6ee1d11](https://github.com/newrelic/nr-labs-pathpoint/commit/6ee1d11e132c52db078b6dbbe11b4945f6184dcd))
* updated copy; other minor fixes ([2d0ee53](https://github.com/newrelic/nr-labs-pathpoint/commit/2d0ee539af7a7765983142f3f6b3774be827595f))

## [2.7.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.7.0...v2.7.1) (2026-09-30)


### Bug Fixes

* hiding migrate option; fixing links ([92795ea](https://github.com/newrelic/nr-labs-pathpoint/commit/92795eabeb33000d7a922ac51c0afd00a40568a1))

# [2.7.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.18...v2.7.0) (2026-09-30)


### Bug Fixes

* add warning for cross-account kpis when trying to migrate ([29c947c](https://github.com/newrelic/nr-labs-pathpoint/commit/29c947c96da3d47c45ba140aef9d7c8a0b0f417f))
* additional changes to the export flow process ([a1620b1](https://github.com/newrelic/nr-labs-pathpoint/commit/a1620b1c0a0a87edaf8bfa68fd6135fdb9b734c0))
* change inline message to display in export flow modal ([b71d5f3](https://github.com/newrelic/nr-labs-pathpoint/commit/b71d5f32e300978dbc3247c3ae0326996dd6e413))
* check if flow created before redirecting to migrated flow ([1bfd3e1](https://github.com/newrelic/nr-labs-pathpoint/commit/1bfd3e12b47faf0555c28a0c6805458b43ba3f99))
* check if migrated flows have been deleted ([359dc78](https://github.com/newrelic/nr-labs-pathpoint/commit/359dc78a50677c0057c492f9e478aac49ca9f88f))
* content updates for the migrate and export flow ([2207344](https://github.com/newrelic/nr-labs-pathpoint/commit/22073447c78ccaee80857ed1fd2a2f2649bbfe6c))
* ensure accountId where flow-migrations is stored matches flow ([5352688](https://github.com/newrelic/nr-labs-pathpoint/commit/5352688cd2cb3aa3ded464cbe00096619496faac))
* get and set correct account when redirecting to migrated flows ([c78118c](https://github.com/newrelic/nr-labs-pathpoint/commit/c78118c2403acf47201893bc220b6ac56345d3e6))
* graphql fixes ([8000b1a](https://github.com/newrelic/nr-labs-pathpoint/commit/8000b1af775465e6db92a081cd06b9b5ccbd05cf))
* handle unsupported KPIs when migrating ([7b76718](https://github.com/newrelic/nr-labs-pathpoint/commit/7b767188b078c7dc41a75167931a7570156a3ac3))
* remove modal for migrate; other minor fixes ([44d1fbe](https://github.com/newrelic/nr-labs-pathpoint/commit/44d1fbe6615643589ac3e6fddb58145e5817f88e))
* set accountid when migrating ([23d22ae](https://github.com/newrelic/nr-labs-pathpoint/commit/23d22ae5b3ad73b95d085545dfbce383210afba5))
* update copy in migrate flow dialog ([9adf39a](https://github.com/newrelic/nr-labs-pathpoint/commit/9adf39a293f815d343ec5e7c624c885378e26571))
* updated export and migrate functionality ([cc81f76](https://github.com/newrelic/nr-labs-pathpoint/commit/cc81f7682a6247c418a54a9d8833b783b4a50e5b))


### Features

* add terraform support for migrate ([b44c296](https://github.com/newrelic/nr-labs-pathpoint/commit/b44c296df5bd080a8d214f720c18055fb31aa103))
* export flow ([c8a25ec](https://github.com/newrelic/nr-labs-pathpoint/commit/c8a25ec6be67d294469b4850d1af253f2e06e1fc))

## [2.6.18](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.17...v2.6.18) (2026-08-18)


### Bug Fixes

* typo fix in readme ([623323d](https://github.com/newrelic/nr-labs-pathpoint/commit/623323dfb11e909fc56b0f755d343d1412ceb28f))

## [2.6.17](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.16...v2.6.17) (2026-07-29)


### Bug Fixes

* repolinter permissions update ([8f29be4](https://github.com/newrelic/nr-labs-pathpoint/commit/8f29be4b9d622eb0b3cb1580bd75904f4c198dd9))

## [2.6.16](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.15...v2.6.16) (2026-07-29)


### Bug Fixes

* simplified uuid generation ([d4b6d8a](https://github.com/newrelic/nr-labs-pathpoint/commit/d4b6d8a39e2e71b3e72b8fad36b0ef5ec6327691))

## [2.6.15](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.14...v2.6.15) (2026-06-04)


### Bug Fixes

* revert closedAt null filter ([c55bdd9](https://github.com/newrelic/nr-labs-pathpoint/commit/c55bdd9e54cb55b0556d395c39de7d193e1adc0b))

## [2.6.14](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.13...v2.6.14) (2026-06-03)


### Bug Fixes

* filter null closedAt violations from time bands ([7e5638f](https://github.com/newrelic/nr-labs-pathpoint/commit/7e5638f2d4aa86f9be604cb37aaaeb44314ee6c2))

## [2.6.13](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.12...v2.6.13) (2026-05-08)


### Bug Fixes

* missing aler violations in playback ([79204aa](https://github.com/newrelic/nr-labs-pathpoint/commit/79204aad66e807a7d5e02ce31b1c0ecb0be0cda7))

## [2.6.12](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.11...v2.6.12) (2026-05-07)


### Bug Fixes

* data not loading when pasting urls in ([02d8f7c](https://github.com/newrelic/nr-labs-pathpoint/commit/02d8f7ca01e7a50d73e198bbe24c6d82a343f9c7))

## [2.6.11](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.10...v2.6.11) (2026-05-07)


### Bug Fixes

* multiple workload issues ([3322527](https://github.com/newrelic/nr-labs-pathpoint/commit/332252756dc7969e82bf8b360670537ee5234f10))

## [2.6.10](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.9...v2.6.10) (2026-05-05)


### Bug Fixes

* workload statuses in playback ([56367da](https://github.com/newrelic/nr-labs-pathpoint/commit/56367dac120f6283c8e927131438c422b1076072))

## [2.6.9](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.8...v2.6.9) (2026-05-02)


### Bug Fixes

* eslint issue ([66630fc](https://github.com/newrelic/nr-labs-pathpoint/commit/66630fca9e5618a9bbcce6d78323165e48df267c))
* replace npm ci with npm install in github workflows ([2fa3031](https://github.com/newrelic/nr-labs-pathpoint/commit/2fa3031a73339140653cd196242e7ab5c5eb0f73))
* update nr-labs-components to remove nr1 dependency ([bd94b8c](https://github.com/newrelic/nr-labs-pathpoint/commit/bd94b8c61a165c1651f994d65dce54445a5369a7))
* workload missing unknown in playback ([259891a](https://github.com/newrelic/nr-labs-pathpoint/commit/259891a7c741ba2acd1d05603be254f715a760fc))

## [2.6.8](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.7...v2.6.8) (2026-02-20)


### Bug Fixes

* issue with editing existing value ([5c08158](https://github.com/newrelic/nr-labs-pathpoint/commit/5c0815891fcc964e6da47cfc1e2a3cb802302016))
* update nr-labs-components to enable freeform keys and values in filter bar ([1ff606c](https://github.com/newrelic/nr-labs-pathpoint/commit/1ff606caa07cdb920965c45b7fbc2379bec3d151))

## [2.6.7](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.6...v2.6.7) (2026-02-06)


### Bug Fixes

* batch fetching entity statuses ([bbbafae](https://github.com/newrelic/nr-labs-pathpoint/commit/bbbafaef935f532b0b4e246ef988c07f78699ef1))

## [2.6.6](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.5...v2.6.6) (2026-02-05)


### Bug Fixes

* improved logging of error; includes signals count on complex query errors ([2d8843c](https://github.com/newrelic/nr-labs-pathpoint/commit/2d8843cc5e36dca1076e973cda3272da522d92a9))

## [2.6.5](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.4...v2.6.5) (2026-02-02)


### Bug Fixes

* remove flow limits check ([fd5040f](https://github.com/newrelic/nr-labs-pathpoint/commit/fd5040f36ba3bd16c3e50a9ba38587cc03e5cce0))

## [2.6.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.3...v2.6.4) (2026-01-28)


### Bug Fixes

* updated debugging in usesignalsmanager hook ([05ebd2a](https://github.com/newrelic/nr-labs-pathpoint/commit/05ebd2a53381347060ff8cacf7f43c80268b0ad9))

## [2.6.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.2...v2.6.3) (2026-01-26)


### Bug Fixes

* replace usenerdgraphquery with NerdGraphQuery in useSignalsManager ([1b45170](https://github.com/newrelic/nr-labs-pathpoint/commit/1b451705c92f584847cd664544aa6ad734c3290b))

## [2.6.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.1...v2.6.2) (2026-01-23)


### Bug Fixes

* additional debugging logging ([f043e45](https://github.com/newrelic/nr-labs-pathpoint/commit/f043e45102637cf29ca7c432b70758633dca1741))

## [2.6.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.6.0...v2.6.1) (2026-01-20)


### Bug Fixes

* cleaned up issues with fetching data ([dc75ea6](https://github.com/newrelic/nr-labs-pathpoint/commit/dc75ea6ffb3329f123d785535d4b5a89319a6833))

# [2.6.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.5.4...v2.6.0) (2026-01-20)


### Features

* new use signals manager hook to handle data fetching for flows ([09c59e4](https://github.com/newrelic/nr-labs-pathpoint/commit/09c59e4bf838f6d968ab3a7f1ad9cec42c50becd))

## [2.5.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.5.3...v2.5.4) (2026-01-05)


### Bug Fixes

* export flow download; json chart height ([3c1ba41](https://github.com/newrelic/nr-labs-pathpoint/commit/3c1ba41afa94b196754ff8db5ccd0e22673948d2))

## [2.5.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.5.2...v2.5.3) (2025-10-10)


### Bug Fixes

* content getting cut off in modal ([d969761](https://github.com/newrelic/nr-labs-pathpoint/commit/d96976157bc6c61938ee040b06b502b4c502e6bf))

## [2.5.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.5.1...v2.5.2) (2025-10-09)


### Bug Fixes

* replace dropdown with segmented control in step settings modal ([b54e821](https://github.com/newrelic/nr-labs-pathpoint/commit/b54e821836efeddcc6ea64c40c22178875eaef5f))

## [2.5.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.5.0...v2.5.1) (2025-10-03)


### Bug Fixes

* set max entities by type in signal selection ([444a929](https://github.com/newrelic/nr-labs-pathpoint/commit/444a929f7dfdf1a9638a5880f9c30cacb7820f72))

# [2.5.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.4.5...v2.5.0) (2025-10-01)


### Bug Fixes

* add tooltip and other fixes for add this filter button ([d5f19db](https://github.com/newrelic/nr-labs-pathpoint/commit/d5f19db486237905ca44561ab7fc102bcd1e1b9a))
* added check for signals in optional chaining ([cc6c256](https://github.com/newrelic/nr-labs-pathpoint/commit/cc6c256d9ffe6c5c491d48028063f29f87959103))
* adding queries check in step in edit mode ([87989f0](https://github.com/newrelic/nr-labs-pathpoint/commit/87989f0623f479fae6ea622200951f501ca5f375))
* another copilot suggestion ([7e54eda](https://github.com/newrelic/nr-labs-pathpoint/commit/7e54edad60aeb9863ff4219569498af1499d8494))
* copilot recommended fixes ([44414ba](https://github.com/newrelic/nr-labs-pathpoint/commit/44414baeab4ae816be5bd6d27aea426666db5287))
* copilot suggestions ([f30f2bc](https://github.com/newrelic/nr-labs-pathpoint/commit/f30f2bc8189aee6a76dca7b99888ed355c72fa7e))
* copilot suggestions ([71f1c1e](https://github.com/newrelic/nr-labs-pathpoint/commit/71f1c1e40eeca5f88851b9d912d883db1ea58a0f))
* copilot suggestions ([84f9bdc](https://github.com/newrelic/nr-labs-pathpoint/commit/84f9bdccccff6f91c428bbcc868a7c17ca3ac8d2))
* first fetch on dynamic signals being added ([e125002](https://github.com/newrelic/nr-labs-pathpoint/commit/e125002dad0a5759418b1e90bfb94d7844b73556))
* handle including/excluding dynamic signals in step status ([df2bb85](https://github.com/newrelic/nr-labs-pathpoint/commit/df2bb85dddc56946d786949a6262315b1e65f3cd))
* include dynamic queries when importing ([0d07cc4](https://github.com/newrelic/nr-labs-pathpoint/commit/0d07cc4b23c8e8392cee72aa3369702b3f9d2952))
* minor fixes for dynamic signals ([d0db5d5](https://github.com/newrelic/nr-labs-pathpoint/commit/d0db5d5f73008e557383c0ac78d5b1e4e4ed5df1))
* move entity types and policy ids into its own dropdown ([321600c](https://github.com/newrelic/nr-labs-pathpoint/commit/321600cfbcec69727b0f15e5cc44c8f5dffa9e75))
* no signals msg on steps with inactive signals ([5e627c8](https://github.com/newrelic/nr-labs-pathpoint/commit/5e627c8a12bcc1f5dc269874b9dd02bcb2a7f628))
* playback for dynamic signals ([4607eb6](https://github.com/newrelic/nr-labs-pathpoint/commit/4607eb65a61119cbc2c5d876c849fec045ee374c))
* preview for dynamic signals on step settings update ([88f4df9](https://github.com/newrelic/nr-labs-pathpoint/commit/88f4df9c3c0041d72e62090e77b81edf2782c113))
* replace StageNotifyModal with StageIssueModal; add too many dynamic signals logic ([a1460e9](https://github.com/newrelic/nr-labs-pathpoint/commit/a1460e927ebc835e751b910c85174a4b3409c8d9))
* signals missing on refresh issue ([dd5c7b1](https://github.com/newrelic/nr-labs-pathpoint/commit/dd5c7b1144563b69b59476374603c2fd5bcb1ff8))
* sort tag names and other minor fixes in dynamic signal selections ([71228ce](https://github.com/newrelic/nr-labs-pathpoint/commit/71228cebae3dcfd7b4bed77bace428b7dbc0a0dc))


### Features

* dynamic signals ([ffd94c4](https://github.com/newrelic/nr-labs-pathpoint/commit/ffd94c474bb9ef91f19b758ecaabf21569358e69))
* releasing dynamic signals ([be9e979](https://github.com/newrelic/nr-labs-pathpoint/commit/be9e979933a42e11430639b32f6ee7bd3f0a7dcb))

## [2.4.5](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.4.4...v2.4.5) (2025-10-01)


### Bug Fixes

* refine stacked mode critical/unhealthy toggle filters ([c4b8e5f](https://github.com/newrelic/nr-labs-pathpoint/commit/c4b8e5f0cd1b728f85dd734886458e449c898797))
* stages toggles bug/filter excluded steps from display ([a494f6e](https://github.com/newrelic/nr-labs-pathpoint/commit/a494f6e00ace51dda94bb8d87adedf70ac848f61))

## [2.4.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.4.3...v2.4.4) (2025-09-19)


### Bug Fixes

* no flows alignment ([a4262a5](https://github.com/newrelic/nr-labs-pathpoint/commit/a4262a5ae4b9db98ede264eefb066643f42d030a))

## [2.4.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.4.2...v2.4.3) (2025-09-12)


### Bug Fixes

* add null check for kpi value ([7902dbf](https://github.com/newrelic/nr-labs-pathpoint/commit/7902dbfa66a4b5e82cd68908b41a50b5d02d80f5))
* kpi values when object is returned ([e23f82a](https://github.com/newrelic/nr-labs-pathpoint/commit/e23f82a8a321698373a538f73822a954b83c433a))

## [2.4.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.4.1...v2.4.2) (2025-09-04)


### Bug Fixes

* add max width for stage ([a5ed8a6](https://github.com/newrelic/nr-labs-pathpoint/commit/a5ed8a69870e52c2a9a525f67662514d53703f27))

## [2.4.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.4.0...v2.4.1) (2025-09-04)


### Bug Fixes

* copilot recommendations ([c5ec3b0](https://github.com/newrelic/nr-labs-pathpoint/commit/c5ec3b080ca1b424d994d8f59e15f28089799876))
* get parent origin for link in sidebar ([1530a90](https://github.com/newrelic/nr-labs-pathpoint/commit/1530a902afdfb4391501f910b43da52fa32da940))

# [2.4.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.27...v2.4.0) (2025-07-29)


### Features

* update stages to handle dynamic entities ([680e579](https://github.com/newrelic/nr-labs-pathpoint/commit/680e57992454fb60fd0ae42406a12b981489ca5e))

## [2.3.27](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.26...v2.3.27) (2025-07-29)


### Bug Fixes

* adding a query tree for use in step ([60af2d8](https://github.com/newrelic/nr-labs-pathpoint/commit/60af2d8ab44741e192ea10f46c047c298c34970a))
* adding check for setter fn in step ([b48ef91](https://github.com/newrelic/nr-labs-pathpoint/commit/b48ef91ef0a108dd9ad36d360a1298a7b673fba8))
* memo issues in step; setting up for dynamic entities ([f459275](https://github.com/newrelic/nr-labs-pathpoint/commit/f4592756888fb08802f6b090afbe28b5fc45a435))


### Performance Improvements

* minor fixes ([26e4119](https://github.com/newrelic/nr-labs-pathpoint/commit/26e4119f5988d8d7abe9d47d5ef5c3fa5bc44e06))
* minor fixes to step ([90fb8f5](https://github.com/newrelic/nr-labs-pathpoint/commit/90fb8f54fb9a599930e49d1fa16ce8dde092d932))
* removing memo from signal listing components ([1948e39](https://github.com/newrelic/nr-labs-pathpoint/commit/1948e39603a4011fbc67b6538c70f1c22c5ca289))

## [2.3.26](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.25...v2.3.26) (2025-07-28)


### Bug Fixes

* optional chaining for search in flow list ([37e35ab](https://github.com/newrelic/nr-labs-pathpoint/commit/37e35ab9b1f626da88a26df18ca0b63f721e49f0))
* optional chaining in map ([3a82d4c](https://github.com/newrelic/nr-labs-pathpoint/commit/3a82d4c7b4bbffdccdbd3ef0e277f97f5ebf23dd))

## [2.3.25](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.24...v2.3.25) (2025-07-17)


### Bug Fixes

* correct eu determination for inc link ([b6e41d6](https://github.com/newrelic/nr-labs-pathpoint/commit/b6e41d64930a04a163686e7aad020278e263c863))

## [2.3.24](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.23...v2.3.24) (2025-07-17)


### Bug Fixes

* add eu support to alert signal incident uri ([011d5a2](https://github.com/newrelic/nr-labs-pathpoint/commit/011d5a26e8cf1b5f69f13835394dece8f9d7b3f3))

## [2.3.23](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.22...v2.3.23) (2025-07-16)


### Bug Fixes

* set min-width for stage ([f620dea](https://github.com/newrelic/nr-labs-pathpoint/commit/f620dea290337401e5c4294f1e9dcd9b2c013c4e))

## [2.3.22](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.21...v2.3.22) (2025-05-21)


### Bug Fixes

* add debugging output for alert conditions ([3f5e207](https://github.com/newrelic/nr-labs-pathpoint/commit/3f5e2072a16c4b32b89741e9c94892f7b5eb6b7c))

## [2.3.21](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.20...v2.3.21) (2025-05-21)


### Bug Fixes

* step panel enhancements ([14e6b19](https://github.com/newrelic/nr-labs-pathpoint/commit/14e6b19d380717d62e64d73bf1d223023c83ab8e))

## [2.3.20](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.19...v2.3.20) (2025-04-25)


### Bug Fixes

* add time range hover to playback bands ([5d43af6](https://github.com/newrelic/nr-labs-pathpoint/commit/5d43af6eb0f3eaeeb8ee72dfdbc978b3b6a6ded1))

## [2.3.19](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.18...v2.3.19) (2025-04-25)


### Bug Fixes

* default level status to healthy when all steps excluded ([daaa4f5](https://github.com/newrelic/nr-labs-pathpoint/commit/daaa4f5b832416556757e5b3661f7e1acd93f89b))

## [2.3.18](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.17...v2.3.18) (2025-04-23)


### Bug Fixes

* kpis sync with time picker in playback mode ([36f0855](https://github.com/newrelic/nr-labs-pathpoint/commit/36f08550226406a0331087a5dfd03884d0642344))

## [2.3.17](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.16...v2.3.17) (2025-04-22)


### Bug Fixes

* step settings tooltips display onHover ([57e1de2](https://github.com/newrelic/nr-labs-pathpoint/commit/57e1de2c77529277ce90a5096239ca061fefd850))

## [2.3.16](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.15...v2.3.16) (2025-04-22)


### Bug Fixes

* allow steps to be excluded from level health calculation ([972d264](https://github.com/newrelic/nr-labs-pathpoint/commit/972d2649ae42d720998226b6d6fa1960c64ab5c4))

## [2.3.15](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.14...v2.3.15) (2025-04-21)


### Bug Fixes

* show all healthy/unknown signals on step expand [default] ([eb67469](https://github.com/newrelic/nr-labs-pathpoint/commit/eb674690c6ad5cad489358b77b69ed69a72abcf2))

## [2.3.14](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.13...v2.3.14) (2025-04-07)


### Bug Fixes

* expand all toggle overrides step level hide behavior ([d779cf4](https://github.com/newrelic/nr-labs-pathpoint/commit/d779cf40d84cf00c0d0dd8bebea166b36bb8c5da))

## [2.3.13](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.12...v2.3.13) (2025-04-04)


### Bug Fixes

* allow nrql editor to accept new lines/tabs ([3c14dd9](https://github.com/newrelic/nr-labs-pathpoint/commit/3c14dd9044926e37c6ca73219ac9b3ae10ce2ec9))

## [2.3.12](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.11...v2.3.12) (2025-04-03)


### Bug Fixes

* flow level toggle to override default step wrap behavior within levels ([a6b0c35](https://github.com/newrelic/nr-labs-pathpoint/commit/a6b0c35af6c8a7973f066bef2e344b380264a9b4))

## [2.3.11](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.10...v2.3.11) (2025-04-02)


### Bug Fixes

* added switch to hide all signals in edit mode for a given flow ([f7be524](https://github.com/newrelic/nr-labs-pathpoint/commit/f7be5249039128897d872c45f5894d18a2caa72e))
* allow signal toggle per step when global collapse enabled ([3b2d39b](https://github.com/newrelic/nr-labs-pathpoint/commit/3b2d39b0a2d4f9b94a511f249add03491e1b35f1))

## [2.3.10](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.9...v2.3.10) (2025-04-01)


### Bug Fixes

* blank kpi title ([0de0945](https://github.com/newrelic/nr-labs-pathpoint/commit/0de0945c75f9d2d12d0604a237e9140e3dc0ed97))

## [2.3.9](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.8...v2.3.9) (2025-04-01)


### Bug Fixes

* add tooltip to missing signals names ([0a93c0b](https://github.com/newrelic/nr-labs-pathpoint/commit/0a93c0b73d379ff38ea764f76bcf010b54ccfb52))

## [2.3.8](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.7...v2.3.8) (2025-03-28)


### Bug Fixes

* clear placeholder/default text on EditInPlace refs ([83d1ce1](https://github.com/newrelic/nr-labs-pathpoint/commit/83d1ce1074f81902b541cdb0e94ff362d64f261f))

## [2.3.7](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.6...v2.3.7) (2025-03-26)


### Bug Fixes

* add metadata to flow settings modal ([e8d79cf](https://github.com/newrelic/nr-labs-pathpoint/commit/e8d79cf7a6f7208dd289cba78296226fd252de1c))

## [2.3.6](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.5...v2.3.6) (2025-03-26)


### Bug Fixes

* add compare with percent change element to KPIs ([077d8b9](https://github.com/newrelic/nr-labs-pathpoint/commit/077d8b9803c2bf46bdeb274d9305593b235e406d))

## [2.3.5](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.4...v2.3.5) (2025-03-25)


### Bug Fixes

* add healthy/unknown signal toggle to inline view ([b38a59c](https://github.com/newrelic/nr-labs-pathpoint/commit/b38a59c179a532f116b7354d4f34bdcd7f133915))

## [2.3.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.3...v2.3.4) (2025-03-24)


### Bug Fixes

* additional urlState values for permalink generation ([ae0a101](https://github.com/newrelic/nr-labs-pathpoint/commit/ae0a101578a3f2764a1a6b1f929d4571a97b0948))

## [2.3.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.2...v2.3.3) (2025-03-06)


### Bug Fixes

* refresh interval select not showing in flow settings ([5774b02](https://github.com/newrelic/nr-labs-pathpoint/commit/5774b02e8aea5c6223b0f87cfa48c4ef0197c849))

## [2.3.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.1...v2.3.2) (2025-03-06)


### Bug Fixes

* multiple workload issues in sidebar ([82273b9](https://github.com/newrelic/nr-labs-pathpoint/commit/82273b9b877b52986e744d0287b544347558fab8))

## [2.3.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.3.0...v2.3.1) (2025-03-05)


### Bug Fixes

* add default param for isWorkload fn ([30f548d](https://github.com/newrelic/nr-labs-pathpoint/commit/30f548daa72be51c6242be5a9f9a02771a78b44a))

# [2.3.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.21...v2.3.0) (2025-03-04)


### Features

* refactor workload status calculation and display of incidents ([d6cfcee](https://github.com/newrelic/nr-labs-pathpoint/commit/d6cfceeeceb4632f6d3bc8f1c125c1ac58d1551c))

## [2.2.21](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.20...v2.2.21) (2025-02-28)


### Bug Fixes

* add debug mode support when fetching entity statuses in stages ([a2621cb](https://github.com/newrelic/nr-labs-pathpoint/commit/a2621cbcd3eeb012ea092c985fb5471a34d8811e))

## [2.2.20](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.19...v2.2.20) (2025-02-21)


### Bug Fixes

* additing optional check to previous workload fix ([eb1bb7b](https://github.com/newrelic/nr-labs-pathpoint/commit/eb1bb7b315859a3c07530290c3796dd2eefb7372))

## [2.2.19](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.18...v2.2.19) (2025-02-19)


### Bug Fixes

* workloads not displaying status in playback ([e80d141](https://github.com/newrelic/nr-labs-pathpoint/commit/e80d1415a0c5f2cdb1263e25c22ac2c75470715c))

## [2.2.18](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.17...v2.2.18) (2025-02-13)


### Bug Fixes

* remove duplicate json stringify ([6b5f6b1](https://github.com/newrelic/nr-labs-pathpoint/commit/6b5f6b1b775e61a97c4515b8ee51bf6f536707f5))

## [2.2.17](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.16...v2.2.17) (2025-02-12)


### Bug Fixes

* add export flow modal ([6a41b8f](https://github.com/newrelic/nr-labs-pathpoint/commit/6a41b8f270e73a157cd26937ed84338b41753d6b))

## [2.2.16](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.15...v2.2.16) (2025-02-12)


### Bug Fixes

* nrql editor and other kpi modal issues ([7623dbe](https://github.com/newrelic/nr-labs-pathpoint/commit/7623dbe76f2033b293ff496dd24ff16f2892a057))

## [2.2.15](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.14...v2.2.15) (2025-02-07)


### Bug Fixes

* preview not working issue ([f21115b](https://github.com/newrelic/nr-labs-pathpoint/commit/f21115b0abd4da118a7ede3cae45fa1ad5594b5a))

## [2.2.14](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.13...v2.2.14) (2025-02-07)


### Bug Fixes

* new modal component; update components to use new modal ([e773db0](https://github.com/newrelic/nr-labs-pathpoint/commit/e773db09f426a6261dc8696c6f03c99a8191aa11))

## [2.2.13](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.12...v2.2.13) (2025-02-06)


### Bug Fixes

* missing incidents in tooltip on playback ([4e9a93e](https://github.com/newrelic/nr-labs-pathpoint/commit/4e9a93e5fc48e825c12bbd6faee43d619efee36a))

## [2.2.12](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.11...v2.2.12) (2025-02-06)


### Bug Fixes

* get signal tooltip to use data from context ([62da725](https://github.com/newrelic/nr-labs-pathpoint/commit/62da725434ca1ec26f7f75baf6d49c6d959749b0))

## [2.2.11](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.10...v2.2.11) (2025-01-17)


### Bug Fixes

* force transition when switching modes ([1a07c0b](https://github.com/newrelic/nr-labs-pathpoint/commit/1a07c0b0506729ed4718350b22fc39385e70004b))

## [2.2.10](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.9...v2.2.10) (2025-01-10)


### Bug Fixes

* migrating to React 18 ([b79fdfe](https://github.com/newrelic/nr-labs-pathpoint/commit/b79fdfe70f536c0c7564e756f81582ec1bc70f9e))

## [2.2.9](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.8...v2.2.9) (2024-12-20)


### Bug Fixes

* consolidate loading end when fetching entities statuses ([5a30480](https://github.com/newrelic/nr-labs-pathpoint/commit/5a304808fa94d6fdf67eeda9004441bf63a34515))
* retry on entities status error ([5a2b5a4](https://github.com/newrelic/nr-labs-pathpoint/commit/5a2b5a4695b71c71bcae44c3770500106fda5b4a))

## [2.2.8](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.7...v2.2.8) (2024-12-19)


### Bug Fixes

* remove async fn returned in useeffect ([663c8cc](https://github.com/newrelic/nr-labs-pathpoint/commit/663c8ccbe1471d2adfe788082c4d3af352dc9102))

## [2.2.7](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.6...v2.2.7) (2024-12-18)


### Bug Fixes

* issue with unloading resize observer; also includes loading indicator for playback ([10429be](https://github.com/newrelic/nr-labs-pathpoint/commit/10429beb2152436874aa09180dc07be5396f70a9))

## [2.2.6](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.5...v2.2.6) (2024-12-18)


### Bug Fixes

* add loading indicators ([d7b84e8](https://github.com/newrelic/nr-labs-pathpoint/commit/d7b84e8d1989697acf591b9adae15b7f9cf23eb7))

## [2.2.5](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.4...v2.2.5) (2024-12-16)


### Bug Fixes

* playback timewindow remains after exit ([ef22d93](https://github.com/newrelic/nr-labs-pathpoint/commit/ef22d93f4818adf1e970677b9acafd527f9b9e3b))

## [2.2.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.3...v2.2.4) (2024-12-16)


### Bug Fixes

* display time period in sidebar when in playback ([ff37774](https://github.com/newrelic/nr-labs-pathpoint/commit/ff377746c1dc1c8747cea899767c2175f5d913f0))

## [2.2.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.2...v2.2.3) (2024-12-16)


### Bug Fixes

* disable checking for open incidents for playback in sidebar ([2ad4dba](https://github.com/newrelic/nr-labs-pathpoint/commit/2ad4dbae7cf11727c4c6f0ad69b8c933b90fdf27))

## [2.2.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.1...v2.2.2) (2024-12-12)


### Bug Fixes

* missing color for high issue; also change verbiage for link ([c242e76](https://github.com/newrelic/nr-labs-pathpoint/commit/c242e7619c7770c3b2ef32d90477075337fb0b46))
* text color for high status alerts ([dd37609](https://github.com/newrelic/nr-labs-pathpoint/commit/dd37609aca2a4f06cb2a4026e5d46e2671a03514))

## [2.2.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.2.0...v2.2.1) (2024-12-12)


### Bug Fixes

* issue in playback with no entities or alerts ([9ebc2f7](https://github.com/newrelic/nr-labs-pathpoint/commit/9ebc2f7c647f8c1c126aa21890f55364c88ca962))
* playback mode uses updated alerts statuses method ([8171230](https://github.com/newrelic/nr-labs-pathpoint/commit/8171230cebbc72b0c66c1501ce6b3b0b634eaf12))

# [2.2.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.22...v2.2.0) (2024-12-05)


### Features

* updated alert condition querying ([45e6347](https://github.com/newrelic/nr-labs-pathpoint/commit/45e63472617f2f73301eba0a6a791652a0ffe0ff))

## [2.1.22](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.21...v2.1.22) (2024-11-18)


### Bug Fixes

* bump version ([f7fbf77](https://github.com/newrelic/nr-labs-pathpoint/commit/f7fbf77bce63f7b4c734ddfe78848e96f5440005))

## [2.1.21](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.20...v2.1.21) (2024-11-18)


### Bug Fixes

* bump version ([a2ef4da](https://github.com/newrelic/nr-labs-pathpoint/commit/a2ef4da0b8a3b895c3c3e9db985cfb362fcce179))

## [2.1.20](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.19...v2.1.20) (2024-11-15)


### Bug Fixes

* display message when alerting service level has no incidents ([109296f](https://github.com/newrelic/nr-labs-pathpoint/commit/109296f5e7eccf24837d7f2afb285058ee13d597))

## [2.1.19](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.18...v2.1.19) (2024-11-15)


### Bug Fixes

* step settings weight not updated on changes ([0d9f59f](https://github.com/newrelic/nr-labs-pathpoint/commit/0d9f59f06d7bb19624299ce334c1be6795b0dca2))

## [2.1.18](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.17...v2.1.18) (2024-11-15)


### Bug Fixes

* replace edit-in-place component to support i18n ([4e174b6](https://github.com/newrelic/nr-labs-pathpoint/commit/4e174b63fc1e6733f820bec3e30006c591b4c461))

## [2.1.17](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.16...v2.1.17) (2024-11-14)


### Bug Fixes

* couple minor issues in step settings modal ([1c00e4b](https://github.com/newrelic/nr-labs-pathpoint/commit/1c00e4b771a004d25d815f697b238f071db57e23))

## [2.1.16](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.15...v2.1.16) (2024-11-14)


### Bug Fixes

* add link icon for stages with links ([f178bea](https://github.com/newrelic/nr-labs-pathpoint/commit/f178bea951d93b2a6516cd0090ed07cf5778bfbe))

## [2.1.15](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.14...v2.1.15) (2024-11-14)


### Bug Fixes

* update button in signal detail sidebar ([fb6c58f](https://github.com/newrelic/nr-labs-pathpoint/commit/fb6c58f1c961c503110bf584be28d8a80f163b5a))

## [2.1.14](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.13...v2.1.14) (2024-11-11)


### Bug Fixes

* add step detail sidebar component ([6048e72](https://github.com/newrelic/nr-labs-pathpoint/commit/6048e7227179eb6d45a6872a62236b0af1b2e5fd))
* replace step tooltip with step sidebar; expand and collapse steps ([9a96ffa](https://github.com/newrelic/nr-labs-pathpoint/commit/9a96ffa5f1cccf26f5a48e59d74f831d7248d668))
* update signal tooltip to be compliant with project code style ([7b89d12](https://github.com/newrelic/nr-labs-pathpoint/commit/7b89d12c53ebac7081393aeecadd4f55d4b112d1))

## [2.1.13](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.12...v2.1.13) (2024-11-05)


### Bug Fixes

* rename updates.json to messages.json ([b5383a3](https://github.com/newrelic/nr-labs-pathpoint/commit/b5383a3b47c650c1ea98d7410e38ea0dbc66590a))

## [2.1.12](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.11...v2.1.12) (2024-11-04)


### Bug Fixes

* TESTING - remove space in readme ([1e7f164](https://github.com/newrelic/nr-labs-pathpoint/commit/1e7f164f6b206104c66861e47f4d92ca83fde9ea))

## [2.1.11](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.10...v2.1.11) (2024-11-01)


### Bug Fixes

* signal included type string -> bool ([b102444](https://github.com/newrelic/nr-labs-pathpoint/commit/b1024448352f3ca52aea505165e7327035e36877))

## [2.1.10](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.9...v2.1.10) (2024-11-01)


### Bug Fixes

* add messages component ([4da9961](https://github.com/newrelic/nr-labs-pathpoint/commit/4da9961f7672e7ec2ea671f5e00a13dc01930b4f))

## [2.1.9](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.8...v2.1.9) (2024-10-31)


### Bug Fixes

* minor css updates ([348cff2](https://github.com/newrelic/nr-labs-pathpoint/commit/348cff21bc887da8e4d1ef06756d5fa0cbbd6aac))
* minor step optimizations ([9d9a736](https://github.com/newrelic/nr-labs-pathpoint/commit/9d9a7368f955dafff74be08b3b4a47f1b10cf997))
* step status weight settings; enhanced tooltip ([58b4499](https://github.com/newrelic/nr-labs-pathpoint/commit/58b44990cafd2ddd7c0cd532285b3b81d0f881ca))

## [2.1.8](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.7...v2.1.8) (2024-10-23)


### Bug Fixes

* missing alerts in incidents list sidebar when in playback ([9b38c43](https://github.com/newrelic/nr-labs-pathpoint/commit/9b38c43689b6e23499ab0c22b38458bced48e2f6))

## [2.1.7](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.6...v2.1.7) (2024-10-22)


### Bug Fixes

* add link to stage & consolidate settings ([eff2969](https://github.com/newrelic/nr-labs-pathpoint/commit/eff2969a79d677beee3e61f0c03d13cf515f9307))
* enhanced signal tooltip ([b82746d](https://github.com/newrelic/nr-labs-pathpoint/commit/b82746d435b1c1f6cb45e698eb8df132f84303e7))
* optimization updates ([d603bba](https://github.com/newrelic/nr-labs-pathpoint/commit/d603bbacd0dd8cee0ee95b5e8fbcf6f1514704a8))
* rename dash->link ([9c9fd8e](https://github.com/newrelic/nr-labs-pathpoint/commit/9c9fd8e9b8b032b6137ec5bb5972e59b4cd12c88))

## [2.1.6](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.5...v2.1.6) (2024-10-21)


### Bug Fixes

* ability to search entities and conditions in signal selection ([75bd9fe](https://github.com/newrelic/nr-labs-pathpoint/commit/75bd9fed5b63464b19caf9e520be02c28a68ecae))

## [2.1.5](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.4...v2.1.5) (2024-10-04)


### Bug Fixes

* log JSON as string in debug mode ([663c1c8](https://github.com/newrelic/nr-labs-pathpoint/commit/663c1c8d17f748617c164f34083393a41048d4e0))

## [2.1.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.3...v2.1.4) (2024-10-04)


### Bug Fixes

* add open source verbiage in help modal ([d8c4585](https://github.com/newrelic/nr-labs-pathpoint/commit/d8c4585d0c7da6c8df6bc452f3ea1fc0508bb8ac))

## [2.1.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.2...v2.1.3) (2024-10-04)


### Bug Fixes

* flow creation default account to flow list account picker ([506c052](https://github.com/newrelic/nr-labs-pathpoint/commit/506c05228f5c750b8d7d644c5c86b8dd799496b5))
* inline message styling ([96adf1a](https://github.com/newrelic/nr-labs-pathpoint/commit/96adf1adbf9a94e04fd123ccfb8c1b013688efe3))
* move accountName to index.js ([ef6f8eb](https://github.com/newrelic/nr-labs-pathpoint/commit/ef6f8ebf836d5226ccbefb14e0fd2b9533793617))
* move useEffect to parent index ([add710c](https://github.com/newrelic/nr-labs-pathpoint/commit/add710c98d7568b6c17ed247b644f7c139f24a0f))
* remove unnecessary state check ([f46918a](https://github.com/newrelic/nr-labs-pathpoint/commit/f46918a6b1a4f7858c367ad443f661d4bd15679f))

## [2.1.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.1...v2.1.2) (2024-10-02)


### Bug Fixes

* signal table select all ([c599218](https://github.com/newrelic/nr-labs-pathpoint/commit/c59921805e18b6bfa0948cde5f1105a5ed32e3bf))

## [2.1.1](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.1.0...v2.1.1) (2024-10-02)


### Bug Fixes

* add user name as filter ([9aab4fc](https://github.com/newrelic/nr-labs-pathpoint/commit/9aab4fcfe118eb1a6ed0d985e4a9d064b88a1be3))

# [2.1.0](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.28...v2.1.0) (2024-10-02)


### Features

* v2.1 bundle; updated catalog details and screenshot ([579bf8a](https://github.com/newrelic/nr-labs-pathpoint/commit/579bf8aeefdabc8fb739431f1d898e08827e86d6))

## [2.0.28](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.27...v2.0.28) (2024-10-02)


### Bug Fixes

* add debug mode; update help modal version and fix issue ([cb27048](https://github.com/newrelic/nr-labs-pathpoint/commit/cb27048c781c43a06b8c1e80a1d5b2e090044f5a))

## [2.0.27](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.26...v2.0.27) (2024-10-01)


### Bug Fixes

* batch fetch alert condition status ([a1cbe1b](https://github.com/newrelic/nr-labs-pathpoint/commit/a1cbe1b2ce4f8c13442edf4dc30b6ddfdc456a14))

## [2.0.26](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.25...v2.0.26) (2024-09-24)


### Bug Fixes

* add polling for kpis ([26a2da4](https://github.com/newrelic/nr-labs-pathpoint/commit/26a2da4ffe413d6a9aed84581d66d08f3e0e12b1))

## [2.0.25](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.24...v2.0.25) (2024-09-23)


### Bug Fixes

* timeouts linger after unloading stages ([02d5bda](https://github.com/newrelic/nr-labs-pathpoint/commit/02d5bdabd17e20f99de724b3b05aeef0d543ab0d))

## [2.0.24](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.23...v2.0.24) (2024-09-17)


### Bug Fixes

* move level button to bottom of stage ([063b14f](https://github.com/newrelic/nr-labs-pathpoint/commit/063b14f35b36aa80314206bcac62f811c51f17fc))

## [2.0.23](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.22...v2.0.23) (2024-09-17)


### Bug Fixes

* add help modal ([48077ea](https://github.com/newrelic/nr-labs-pathpoint/commit/48077ea41b6dc304f25023ffa94de563ff273866))

## [2.0.22](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.21...v2.0.22) (2024-09-17)


### Bug Fixes

* remove workload button in signal selection ([e9eba29](https://github.com/newrelic/nr-labs-pathpoint/commit/e9eba29568dcb525efa596df8f23b00ada235a5f))

## [2.0.21](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.20...v2.0.21) (2024-09-17)


### Bug Fixes

* missing signal statuses for alerts ([f74f91b](https://github.com/newrelic/nr-labs-pathpoint/commit/f74f91b466bfef2fd40e7b9efceb52806010d496))

## [2.0.20](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.19...v2.0.20) (2024-09-13)


### Bug Fixes

* update nr-labs-component to use updated nrqleditor ([8bccd72](https://github.com/newrelic/nr-labs-pathpoint/commit/8bccd722276c05eafb50bc53c7096d2566e893f7))

## [2.0.19](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.18...v2.0.19) (2024-09-06)


### Bug Fixes

* close playback when entering edit mode ([5aa44be](https://github.com/newrelic/nr-labs-pathpoint/commit/5aa44bea4128a9ad6e5b460325e5c762752bc022))

## [2.0.18](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.17...v2.0.18) (2024-09-06)


### Bug Fixes

* display playback time window in place of current status ([ff05f9e](https://github.com/newrelic/nr-labs-pathpoint/commit/ff05f9e695174133f4d345b4c41947b0f055b12d))

## [2.0.17](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.16...v2.0.17) (2024-09-05)


### Bug Fixes

* couple timepicker issues ([7e5157a](https://github.com/newrelic/nr-labs-pathpoint/commit/7e5157aa5ee107ae55d4bd329ae32650305bf3ff))

## [2.0.16](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.15...v2.0.16) (2024-09-05)


### Bug Fixes

* fetches alerts using lazy loading; also fetches previously missing conditions ([9216e48](https://github.com/newrelic/nr-labs-pathpoint/commit/9216e4886ba42b77215fc4b079bda34fb0a5df7f))

## [2.0.15](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.14...v2.0.15) (2024-08-28)


### Bug Fixes

* sig selection lazy loading not loading past initial ([538b676](https://github.com/newrelic/nr-labs-pathpoint/commit/538b676cf001258a08d3341d986dcb555effac68))

## [2.0.14](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.13...v2.0.14) (2024-08-15)


### Bug Fixes

* preview not working for empty flow ([6b83c63](https://github.com/newrelic/nr-labs-pathpoint/commit/6b83c63dd2885bb3e3f504e6510a3b098ebd1523))

## [2.0.13](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.12...v2.0.13) (2024-08-13)


### Bug Fixes

* playback mode not updating statuses when playing ([29d4bea](https://github.com/newrelic/nr-labs-pathpoint/commit/29d4bead29679509cf168932fcb4fc42077c9b0b))

## [2.0.12](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.11...v2.0.12) (2024-08-09)


### Bug Fixes

* remove opening of product-tour on initial load ([c1ab1f8](https://github.com/newrelic/nr-labs-pathpoint/commit/c1ab1f82e3268094286afb891eed9c4db1cfcc36))

## [2.0.11](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.10...v2.0.11) (2024-08-08)


### Bug Fixes

* cancel timeout on refetch and playback ([41471d2](https://github.com/newrelic/nr-labs-pathpoint/commit/41471d2a24f72b02ddc6e2ec9ab18a9279c71454))

## [2.0.10](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.9...v2.0.10) (2024-08-08)


### Bug Fixes

* error on initial load of flows ([d1f5bff](https://github.com/newrelic/nr-labs-pathpoint/commit/d1f5bffee1cf96b1a345da21b4f4e69bb7942c08))

## [2.0.9](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.8...v2.0.9) (2024-08-06)


### Bug Fixes

* exiting playback did not update data in flow ([7d24001](https://github.com/newrelic/nr-labs-pathpoint/commit/7d240011c9fdd00160df48a6dd97d8b8ab0b6ba0))
* playback head would not sync on resize ([363f450](https://github.com/newrelic/nr-labs-pathpoint/commit/363f450df2b6f192235482b1b37f25cf936f44da))

## [2.0.8](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.7...v2.0.8) (2024-08-01)


### Bug Fixes

* add 30 min to polling intervals ([3eac1ea](https://github.com/newrelic/nr-labs-pathpoint/commit/3eac1eab49a218177fb9c22aeb3d11bc7fec6bee))

## [2.0.7](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.6...v2.0.7) (2024-08-01)


### Bug Fixes

* update time-range-picker to allow end date selection for custom time ([30a8c6f](https://github.com/newrelic/nr-labs-pathpoint/commit/30a8c6f6a0e4164aa504ad08bbdd3709db29fce2))

## [2.0.6](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.5...v2.0.6) (2024-07-24)


### Bug Fixes

* poll for latest statuses ([6f72df2](https://github.com/newrelic/nr-labs-pathpoint/commit/6f72df2efe4e30e643c49897e735a5d219537c47))

## [2.0.5](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.4...v2.0.5) (2024-07-22)


### Bug Fixes

* missing violations for workloads ([d429d3f](https://github.com/newrelic/nr-labs-pathpoint/commit/d429d3f9d1dbb3a196dea8a541a722cb98f4af9c))

## [2.0.4](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.3...v2.0.4) (2024-07-16)


### Bug Fixes

* dummy commit to trigger build - take 2 ([25033b1](https://github.com/newrelic/nr-labs-pathpoint/commit/25033b1aa81fbf19e50738d93f99d1061a486e95))

## [2.0.3](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.2...v2.0.3) (2024-07-16)


### Bug Fixes

* dummy commit to trigger build ([3c3673f](https://github.com/newrelic/nr-labs-pathpoint/commit/3c3673f77fa31c9ffd7c54e784d4531ce5140607))

## [2.0.2](https://github.com/newrelic/nr-labs-pathpoint/compare/v2.0.1...v2.0.2) (2024-07-16)


### Bug Fixes

* update catalog ([2db02a8](https://github.com/newrelic/nr-labs-pathpoint/commit/2db02a8d3d767e05498603806924cbf1814e5a6e))
* update repo urls ([e342b72](https://github.com/newrelic/nr-labs-pathpoint/commit/e342b72675a9ae2df1c2f15135252617407f5dfc))

## [2.0.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v2.0.0...v2.0.1) (2024-07-15)


### Bug Fixes

* update uuid for catalog ([429e741](https://github.com/newrelic/nr-labs-hedgehog/commit/429e7417e0192b1a076ca65e1d0900a2b2f0822d))

# [2.0.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.80.5...v2.0.0) (2024-07-15)


### Features

* updating catalog and app name ([f7db62f](https://github.com/newrelic/nr-labs-hedgehog/commit/f7db62f06f8bfcd36900ff3192bd4781c7ba5f06))


### BREAKING CHANGES

* updating to v2

## [1.80.5](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.80.4...v1.80.5) (2024-07-13)


### Bug Fixes

* fallback for missing entity data ([f335238](https://github.com/newrelic/nr-labs-hedgehog/commit/f3352383fda00a2035a5b525e2d029ed807fdf8c))
* fetch entity type with statuses ([da88a70](https://github.com/newrelic/nr-labs-hedgehog/commit/da88a704037ae54e7c205e1b42f104b2052e5c09))

## [1.80.4](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.80.3...v1.80.4) (2024-07-13)


### Bug Fixes

* missing statuses for alert conditions when no incidents ([21cb250](https://github.com/newrelic/nr-labs-hedgehog/commit/21cb250a4a2083ca439f866f936b0e38f1a50b8c))
* remove unused state variables passed to signal selection ([4f54379](https://github.com/newrelic/nr-labs-hedgehog/commit/4f54379c47d72b6fca9455f42dd262be6086c2bb))
* signals not in sync between nerdlets when in edit mode ([d3da994](https://github.com/newrelic/nr-labs-hedgehog/commit/d3da9949a4b511186b2181906b118641ec6548d9))
* stage name getting set to default ([ff7c339](https://github.com/newrelic/nr-labs-hedgehog/commit/ff7c339d53fe328b871a7f3167cc3cafad08e051))
* test branch protection ([11195ae](https://github.com/newrelic/nr-labs-hedgehog/commit/11195ae36db538d2836ca6d50780df7e32f0c017))
* testing branch protection - removed ([5e54215](https://github.com/newrelic/nr-labs-hedgehog/commit/5e542158822c5c5cb5af400db0320e147b0fb6c4))
* testing branch protection - removed another ([20a8da4](https://github.com/newrelic/nr-labs-hedgehog/commit/20a8da482d64c325bab3f146098428cca3292018))
* testing branch protection gh token ([f359cc3](https://github.com/newrelic/nr-labs-hedgehog/commit/f359cc347fedbad858c8a0608e2de049e6ef05d6))
* testing without local branch protection ([3799564](https://github.com/newrelic/nr-labs-hedgehog/commit/3799564219807478a6ae3e850f8edff173fbf95c))
* unable to read types error ([3860a71](https://github.com/newrelic/nr-labs-hedgehog/commit/3860a71369bc7ba04d3828637458a97a524211fb))

## [1.80.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.80.2...v1.80.3) (2024-07-10)


### Bug Fixes

* delete flow bug ([90991ec](https://github.com/newrelic/nr-labs-hedgehog/commit/90991ecced5cb55f176397220ee765e5704c1825))

## [1.80.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.80.1...v1.80.2) (2024-07-09)


### Bug Fixes

* issue with updated flow loader ([cacd098](https://github.com/newrelic/nr-labs-hedgehog/commit/cacd09834fe3c0b8218f90d4070ed4ee63c1a883))

## [1.80.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.80.0...v1.80.1) (2024-07-04)


### Bug Fixes

* add tooltip for step names ([8738533](https://github.com/newrelic/nr-labs-hedgehog/commit/8738533482dd9ee7ddd2a3d013e1b1ea89636446))

# [1.80.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.79.0...v1.80.0) (2024-07-03)


### Features

* error page when access denied to flows ([a28c4e0](https://github.com/newrelic/nr-labs-hedgehog/commit/a28c4e0390b94b0c82fbc6235569b26025b8a9ef))

# [1.79.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.78.0...v1.79.0) (2024-07-02)


### Bug Fixes

* issues with custom time in playback ([20c68b4](https://github.com/newrelic/nr-labs-hedgehog/commit/20c68b4c761398626954bfec5bdb3f442c428bb3))


### Features

* remove platform timepicker ([fddcb3e](https://github.com/newrelic/nr-labs-hedgehog/commit/fddcb3eff396ebebb746e881f025c86abc2210dd))

# [1.78.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.77.0...v1.78.0) (2024-06-28)


### Bug Fixes

* playback statuses after resizing ([998f02e](https://github.com/newrelic/nr-labs-hedgehog/commit/998f02e54736de39911f27fe67f4d70b660f416b))


### Features

* update sidebar to support time window ([6a8d581](https://github.com/newrelic/nr-labs-hedgehog/commit/6a8d581536b2ec14a5e65e242c38c0a1b6723d82))
* update sidebar to use status data from stage ([5d59e9b](https://github.com/newrelic/nr-labs-hedgehog/commit/5d59e9beaa01024ddde634ac448f94a4280ebc4c))

# [1.77.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.76.3...v1.77.0) (2024-06-24)


### Features

* update nerdpack name and icon ([3772238](https://github.com/newrelic/nr-labs-hedgehog/commit/3772238e512d8dc619fc040c252acc881171c371))

## [1.76.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.76.2...v1.76.3) (2024-06-18)


### Bug Fixes

* multiple playback fixes and other fixes ([1d02207](https://github.com/newrelic/nr-labs-hedgehog/commit/1d02207fd2466985c78e6c427087d7576c7b40bb))

## [1.76.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.76.1...v1.76.2) (2024-06-18)


### Bug Fixes

* multiple issues in signal selection ([f7cc496](https://github.com/newrelic/nr-labs-hedgehog/commit/f7cc4968deae4a9dd4e578a14cd42a70c926de32))

## [1.76.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.76.0...v1.76.1) (2024-06-18)


### Bug Fixes

* update height of signal section in stacked mode ([172d7d6](https://github.com/newrelic/nr-labs-hedgehog/commit/172d7d6a9d17bdda9c385791cc3633a400a82627))

# [1.76.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.75.5...v1.76.0) (2024-06-18)


### Features

* playback mode ([e76877e](https://github.com/newrelic/nr-labs-hedgehog/commit/e76877e0d025cfa17ab90d8ba23cb97d80adee2c))
* playback seek hint text ([6f8b59f](https://github.com/newrelic/nr-labs-hedgehog/commit/6f8b59fa0e3d96d67304a322f78143bfc32bb140))

## [1.75.5](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.75.4...v1.75.5) (2024-05-28)


### Bug Fixes

* empty state when loading signals during selection ([9d63eb4](https://github.com/newrelic/nr-labs-hedgehog/commit/9d63eb40be3d365f3d5ad2b8787baf4914e23ffa))

## [1.75.4](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.75.3...v1.75.4) (2024-05-28)


### Bug Fixes

* remove limit check before fetching alerts in signal selection ([d99ed26](https://github.com/newrelic/nr-labs-hedgehog/commit/d99ed26af38f6daf500b7efb33b19acde9d19245))

## [1.75.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.75.2...v1.75.3) (2024-05-22)


### Bug Fixes

* audit log write bug ([6599507](https://github.com/newrelic/nr-labs-hedgehog/commit/659950738c65d076a700c817ebb69874f0724878)), closes [#275](https://github.com/newrelic/nr-labs-hedgehog/issues/275)
* handle null logs ([5022dd9](https://github.com/newrelic/nr-labs-hedgehog/commit/5022dd99b74b727f65ced22cb15ee13e001657f4)), closes [#253](https://github.com/newrelic/nr-labs-hedgehog/issues/253)

## [1.75.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.75.1...v1.75.2) (2024-05-21)


### Bug Fixes

* entity link bug ([04f83e4](https://github.com/newrelic/nr-labs-hedgehog/commit/04f83e4f3d351070510eec8bf4c50986ba25b167)), closes [#270](https://github.com/newrelic/nr-labs-hedgehog/issues/270)
* entity link overwrite ([7ffc1e8](https://github.com/newrelic/nr-labs-hedgehog/commit/7ffc1e8a3363ce7afcfe9268d269b8493d30c78a))
* incident state handling & no incidents ([2d31913](https://github.com/newrelic/nr-labs-hedgehog/commit/2d31913a3f6e77ab93ea29eca26fa5f7eb9a3f54)), closes [#268](https://github.com/newrelic/nr-labs-hedgehog/issues/268)

## [1.75.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.75.0...v1.75.1) (2024-05-17)


### Bug Fixes

* alert links to open in new window ([c807f4a](https://github.com/newrelic/nr-labs-hedgehog/commit/c807f4a13a741bb67b33325938a55fa53a221be1))

# [1.75.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.74.0...v1.75.0) (2024-05-16)


### Bug Fixes

* correct open alerts query ([817ad24](https://github.com/newrelic/nr-labs-hedgehog/commit/817ad249ba2dbb32b896397f23cdecae61bf49bd))
* limit and ordering on incident query ([ab5544b](https://github.com/newrelic/nr-labs-hedgehog/commit/ab5544b44dc82880dd1254f2c30de41d3f1f6200))


### Features

* fix alert signal status lookup ([d6afe41](https://github.com/newrelic/nr-labs-hedgehog/commit/d6afe412b8e5dc9bb0f90263ab02b2437848ce37))
* update button label for clarity ([6864bae](https://github.com/newrelic/nr-labs-hedgehog/commit/6864baef0fe3c3e065a629a561bec6009b5dc33b))

# [1.74.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.7...v1.74.0) (2024-05-14)


### Features

* change max steps per row ([d795c5c](https://github.com/newrelic/nr-labs-hedgehog/commit/d795c5cf0f2df546cb49b0d77c9b4a453f92d342))
* increase the default stage column width ([cf16b3f](https://github.com/newrelic/nr-labs-hedgehog/commit/cf16b3f08417af092755ac244f3b7a1f1aa988dc))

## [1.73.7](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.6...v1.73.7) (2024-05-06)


### Bug Fixes

* set default shape for stage when new one added to flow ([4bfd91f](https://github.com/newrelic/nr-labs-hedgehog/commit/4bfd91fa0cc510e72d6e2c543c15f536b117b21c))

## [1.73.6](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.5...v1.73.6) (2024-05-03)


### Bug Fixes

* open entity/conditions in new tab in signal detail sidebar ([8a88a5f](https://github.com/newrelic/nr-labs-hedgehog/commit/8a88a5fa7f422f78af4f3119c6eed93f93f24b54))

## [1.73.5](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.4...v1.73.5) (2024-05-03)


### Bug Fixes

* open empty flows in edit mode by default ([0bdb6ca](https://github.com/newrelic/nr-labs-hedgehog/commit/0bdb6ca122a2b7c493d86725bd4283bcf32ec9c7))

## [1.73.4](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.3...v1.73.4) (2024-05-03)


### Bug Fixes

* alerts not completely loading in signal selection; also displays policy now ([a28ad2d](https://github.com/newrelic/nr-labs-hedgehog/commit/a28ad2d87d1b4a77eba95217f186dc65a4be1295))

## [1.73.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.2...v1.73.3) (2024-04-30)


### Bug Fixes

* text overflow in missing signals modal ([03abe75](https://github.com/newrelic/nr-labs-hedgehog/commit/03abe754501fe6a0c3214cbc1128a11b00f2d115))

## [1.73.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.1...v1.73.2) (2024-04-30)


### Bug Fixes

* use badge to display entity/alert count ([891ba3b](https://github.com/newrelic/nr-labs-hedgehog/commit/891ba3bba0734e15a466d9c46a28c002ae9f3294))

## [1.73.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.73.0...v1.73.1) (2024-04-11)


### Bug Fixes

* blank flow image not showing ([cac9b1e](https://github.com/newrelic/nr-labs-hedgehog/commit/cac9b1e42868c4de575e440789cf578cdebc9579))

# [1.73.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.72.3...v1.73.0) (2024-04-10)


### Features

* updates for creating stages, levels, and steps, when they are empty ([24e6bc5](https://github.com/newrelic/nr-labs-hedgehog/commit/24e6bc57de8c15250de7ceafcf4521439fdde8eb))

## [1.72.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.72.2...v1.72.3) (2024-04-10)


### Bug Fixes

* kick build one more time ([589579c](https://github.com/newrelic/nr-labs-hedgehog/commit/589579cff015e506707277341f01e030fdb754c3))

## [1.72.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.72.1...v1.72.2) (2024-04-10)


### Bug Fixes

* kick build ([54b3d3a](https://github.com/newrelic/nr-labs-hedgehog/commit/54b3d3ac69ebaa24593638e1a51570f39481836a))

## [1.72.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.72.0...v1.72.1) (2024-04-10)


### Bug Fixes

* kick build ([f389d8e](https://github.com/newrelic/nr-labs-hedgehog/commit/f389d8e5cfc2348d1cae6b8ff2b3bdb5c1ed18f0))

# [1.72.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.71.0...v1.72.0) (2024-04-09)


### Features

* updated level and step creation process ([ac2fe81](https://github.com/newrelic/nr-labs-hedgehog/commit/ac2fe8136c587a82f76627ed04eada213333cfe3))

# [1.71.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.70.3...v1.71.0) (2024-04-08)


### Features

* loading indicator in signal sidebar ([023109b](https://github.com/newrelic/nr-labs-hedgehog/commit/023109b3790940249c16745884ba4f29e3a82ae6))

## [1.70.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.70.2...v1.70.3) (2024-04-08)


### Bug Fixes

* issue with adding signals in new steps ([809934a](https://github.com/newrelic/nr-labs-hedgehog/commit/809934ad508ffa749e39ff81de9b8df2e97c472d))

## [1.70.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.70.1...v1.70.2) (2024-04-02)


### Bug Fixes

* entities not showing in flow when added in signal selection ([eb4a778](https://github.com/newrelic/nr-labs-hedgehog/commit/eb4a7780c6e7b70d396f46cf29b858f4446ca1cd))

## [1.70.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.70.0...v1.70.1) (2024-04-01)


### Bug Fixes

* pass signal status as prop to sidebar ([d3362fa](https://github.com/newrelic/nr-labs-hedgehog/commit/d3362faf083fc36c70475a0da76e2f6914f21242))
* set correct max incidents shown value ([cecca64](https://github.com/newrelic/nr-labs-hedgehog/commit/cecca64f4f8cf41563a7dfb4c5a73e9ea76314f5))
* updated subtitle for signal sidebar; clear incidents list on load ([b4c2910](https://github.com/newrelic/nr-labs-hedgehog/commit/b4c2910e7ead021b2fff48b5c97a0633adba42a1))

# [1.70.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.69.0...v1.70.0) (2024-04-01)


### Bug Fixes

* issue with table repeating entities ([a54d584](https://github.com/newrelic/nr-labs-hedgehog/commit/a54d584a11ea5e742f3bda1fcbb11d5d66149fc2))


### Features

* updated filter bar in signal selection ([cf16540](https://github.com/newrelic/nr-labs-hedgehog/commit/cf165406f83184b6234d6c9b03f43a324ce3f212))

# [1.69.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.68.2...v1.69.0) (2024-03-28)


### Features

* lazy loading of entities in signal selection ([97ef360](https://github.com/newrelic/nr-labs-hedgehog/commit/97ef3603e9332ed1bfb36f0b50e0ae9237682f12))

## [1.68.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.68.1...v1.68.2) (2024-03-28)


### Bug Fixes

* errors caught - remove duplicate line + set border thickness for warning instead of success status ([d756511](https://github.com/newrelic/nr-labs-hedgehog/commit/d7565116491911aae0bdcea1b5d1449d0445b372))

## [1.68.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.68.0...v1.68.1) (2024-03-27)


### Bug Fixes

* click behavior for inline and stacked view modes ([47fe73f](https://github.com/newrelic/nr-labs-hedgehog/commit/47fe73f3f6920367116614f5fc93647139c7f9aa))

# [1.68.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.67.3...v1.68.0) (2024-03-27)


### Bug Fixes

* missing search functionality for displayname ([103957e](https://github.com/newrelic/nr-labs-hedgehog/commit/103957ea4f0577d1255e86946cc2ca2492198956))


### Features

* replace domain and types with human readable names in signal selection ([db12d3e](https://github.com/newrelic/nr-labs-hedgehog/commit/db12d3eb8d9badc9ce82da5430a295a232760e9c))

## [1.67.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.67.2...v1.67.3) (2024-03-27)


### Bug Fixes

* border styles for steps ([8a32806](https://github.com/newrelic/nr-labs-hedgehog/commit/8a328063421793b0271db829cc71074c819b60a7))

## [1.67.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.67.1...v1.67.2) (2024-03-26)


### Bug Fixes

* error in signal selection nerdlet ([c866226](https://github.com/newrelic/nr-labs-hedgehog/commit/c8662268f2de2f1a82efde16ce5b6738c81e9974))

## [1.67.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.67.0...v1.67.1) (2024-03-25)


### Bug Fixes

* issue with adding stage ([6a2d0a5](https://github.com/newrelic/nr-labs-hedgehog/commit/6a2d0a56cb46d44ac52d97faa386970b5674f671))

# [1.67.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.66.0...v1.67.0) (2024-03-25)


### Bug Fixes

* adding missing files ffrom commit for signals details sidebar ([571a66b](https://github.com/newrelic/nr-labs-hedgehog/commit/571a66b59ba4698f836ecbfa45457da4312a051d))
* import signal details sidebar ([64d1907](https://github.com/newrelic/nr-labs-hedgehog/commit/64d19071f62645f1c10efec8dd6d816e9d01d4e7))
* prevent onclose callback from getting called on init ([1963f69](https://github.com/newrelic/nr-labs-hedgehog/commit/1963f695d19c68b305e61923ccc0f62f46d5a944))


### Features

* add support for onclick for iconslib ([33fdc96](https://github.com/newrelic/nr-labs-hedgehog/commit/33fdc9626446a8b4d621eae2205a4bde5fb492bc))
* datetime functions ([6c8b073](https://github.com/newrelic/nr-labs-hedgehog/commit/6c8b0730edc04354ea09e2e2eab50f8bc89c5af3))
* handle clicking on step ([93012b3](https://github.com/newrelic/nr-labs-hedgehog/commit/93012b3392ca85ef02b0be944ecebb3cb1edba70))
* handle signal selection ([6a1ea35](https://github.com/newrelic/nr-labs-hedgehog/commit/6a1ea353c8a0223ca54c9bcf04ac133b997e014d))
* highlight levels on selected steps/signals ([e42f294](https://github.com/newrelic/nr-labs-hedgehog/commit/e42f294ae8dd081736df074d42ddea5c2510b491))
* open signal detail sidebar on click; refactors selections context; add info icon to stages ([a023964](https://github.com/newrelic/nr-labs-hedgehog/commit/a023964674e52f025b7b65bc3f879313022652c2))
* signal detail sidebar component ([0ecabb0](https://github.com/newrelic/nr-labs-hedgehog/commit/0ecabb0d430b5e08f975f41c045d542e5c027cf3))

# [1.66.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.65.0...v1.66.0) (2024-03-18)


### Features

* display missing signals; also includes refactor of too many signals and no access signals ([cbe27c9](https://github.com/newrelic/nr-labs-hedgehog/commit/cbe27c9b4cf6e697feeb8b8103deb9ac362d7144))

# [1.65.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.64.0...v1.65.0) (2024-03-12)


### Features

* add tooltips for signal icons in hexagon grid ([64a6fc0](https://github.com/newrelic/nr-labs-hedgehog/commit/64a6fc0c7b6aba95019ec3e34e293c9d2dc8c180))

# [1.64.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.63.0...v1.64.0) (2024-03-12)


### Bug Fixes

* corrected value for max entities per step ([70dbeb3](https://github.com/newrelic/nr-labs-hedgehog/commit/70dbeb3d5b16fa8b6325200f66ede75bc9b357a2))


### Features

* too many signals notification ([4dcec9e](https://github.com/newrelic/nr-labs-hedgehog/commit/4dcec9e37a50eb223c3b353d556a4882e7282bbd))

# [1.63.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.62.0...v1.63.0) (2024-03-08)


### Features

* no access guids ([dfaacd6](https://github.com/newrelic/nr-labs-hedgehog/commit/dfaacd6d3a8f8d7666dd19bf7b72e77496be3d96))

# [1.62.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.61.3...v1.62.0) (2024-03-06)


### Bug Fixes

* missing display name for forwardref component ([09ec2f8](https://github.com/newrelic/nr-labs-hedgehog/commit/09ec2f804ed12a27920bbd5ce22c52d2338255b4))


### Features

* flow current status badge and refresh ([d2331c4](https://github.com/newrelic/nr-labs-hedgehog/commit/d2331c4d19b3921ebafd62ffd31f54bef8093303))

## [1.61.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.61.2...v1.61.3) (2024-02-16)


### Bug Fixes

* update product tour to work with updated flow ([6fa7abe](https://github.com/newrelic/nr-labs-hedgehog/commit/6fa7abec11422b722b8792db25c1a204062fddec))

## [1.61.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.61.1...v1.61.2) (2024-02-14)


### Bug Fixes

* remove empty levels correctly when signal expand options selected ([cad5c41](https://github.com/newrelic/nr-labs-hedgehog/commit/cad5c41f0d2d03e9dded2294560fd889c61a44e6))
* signal expansion option for hiding healthy signals ([c11aacf](https://github.com/newrelic/nr-labs-hedgehog/commit/c11aacfd7c6489f9f26d697a9b9fbd6a418b3b29))

## [1.61.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.61.0...v1.61.1) (2024-02-13)


### Bug Fixes

* store guids as values not objects in selections context ([b466609](https://github.com/newrelic/nr-labs-hedgehog/commit/b46660986a7cf65e63cdc5b6a609193a50f4ea97))

# [1.61.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.60.0...v1.61.0) (2024-02-09)


### Bug Fixes

* adjust margins for entity & alert grid layouts ([aa558ca](https://github.com/newrelic/nr-labs-hedgehog/commit/aa558ca49d84dda1b9d6da9679ef33700c051a17))
* adjust marings and paddings to elimintate unnecessary scrolls ([6e14493](https://github.com/newrelic/nr-labs-hedgehog/commit/6e1449374f8f688f60a5beac67962e3d62550642))
* adjust repeating-linear-gradient values ([4ab308c](https://github.com/newrelic/nr-labs-hedgehog/commit/4ab308cdda8044f872991b553eab04ec0e974051))
* grid layout for rendering entities and alerts in inline mode with collapsed step ([5cc6652](https://github.com/newrelic/nr-labs-hedgehog/commit/5cc66520e2ad588854eb37ed113cafc7b9144006))
* inline mode width for signal lists inside steps ([eb81ed1](https://github.com/newrelic/nr-labs-hedgehog/commit/eb81ed17710b4fefc0077eec840c41b434649492))
* modre style adjustment in stages ([43db22d](https://github.com/newrelic/nr-labs-hedgehog/commit/43db22db39144060b8190f789c9bd17562eea895))


### Features

* add logic for inline mode view ([03d8905](https://github.com/newrelic/nr-labs-hedgehog/commit/03d89059e3bee4b06fc71160adc681fc1c50f999))
* create status icon grid layout to present entity and alert statuses separately ([879cede](https://github.com/newrelic/nr-labs-hedgehog/commit/879cede114272a088c6ed68c7897f5651d82b279))

# [1.60.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.59.0...v1.60.0) (2024-02-06)


### Bug Fixes

* sidebar overflow and onclose ([15e3b46](https://github.com/newrelic/nr-labs-hedgehog/commit/15e3b46b7598335192f1a202fb5289fa546681b8))


### Features

* audit log ([4c27200](https://github.com/newrelic/nr-labs-hedgehog/commit/4c2720095a7e0c4742ee2152c9f2d229d3c50446))

# [1.59.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.58.0...v1.59.0) (2024-02-06)


### Features

* batched updates ([08744ff](https://github.com/newrelic/nr-labs-hedgehog/commit/08744ff22452fe403f92065cca39ced3e73a9f1a))

# [1.58.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.57.1...v1.58.0) (2024-02-02)


### Features

* updated action buttons ([ad264c5](https://github.com/newrelic/nr-labs-hedgehog/commit/ad264c5ba6128d216c8c20c05d9b2a3671dbdeda))

## [1.57.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.57.0...v1.57.1) (2024-01-31)


### Bug Fixes

* set default value for selections context ([e4f6dd9](https://github.com/newrelic/nr-labs-hedgehog/commit/e4f6dd99556187baaf538bea2c20384a468c1c92))

# [1.57.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.56.0...v1.57.0) (2024-01-25)


### Bug Fixes

* mode and current flow id getting reset ([3bbeec6](https://github.com/newrelic/nr-labs-hedgehog/commit/3bbeec68f06c5e991cbc2d5847fea205651e544b))


### Features

* place flow in edit mode on create ([060d6b6](https://github.com/newrelic/nr-labs-hedgehog/commit/060d6b669a14b3a9ed9b92d7ab00f0991e3c6783))
* use url state ([a620e91](https://github.com/newrelic/nr-labs-hedgehog/commit/a620e91730e11de6503ef446c838ca17db77149f))

# [1.56.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.55.0...v1.56.0) (2024-01-25)


### Bug Fixes

* updating signalExpandOption state changes ([f704cf9](https://github.com/newrelic/nr-labs-hedgehog/commit/f704cf9c899f434fd368a3f1045e42c1ef0f5d12))


### Features

* update stacked mode view ([cfb8c07](https://github.com/newrelic/nr-labs-hedgehog/commit/cfb8c0753800fb11274ca813a9f4999d15a84ea8))

# [1.55.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.54.0...v1.55.0) (2024-01-24)


### Bug Fixes

* incorrect params ([102225f](https://github.com/newrelic/nr-labs-hedgehog/commit/102225f09b9705f83a1673b5d265b860f5d8eb1a))


### Features

* import flow ([cf36cdd](https://github.com/newrelic/nr-labs-hedgehog/commit/cf36cddbcbfcf29d7a1ac338fc276c6e168a0385))

# [1.54.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.53.0...v1.54.0) (2024-01-23)


### Features

* create blank flow nerdlet ([eceb021](https://github.com/newrelic/nr-labs-hedgehog/commit/eceb02191f115fdc8b5595ec87770e505c545ad5))

# [1.53.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.52.0...v1.53.0) (2024-01-19)


### Features

* add constant array for nrql days (i.e. yesterday, monday, tuesday, ... ([3cffc13](https://github.com/newrelic/nr-labs-hedgehog/commit/3cffc137cc33d0f7ea195823bd7d9aa3ca43b360))
* add helper for removing 'since' and 'until' clauses ([eff94ca](https://github.com/newrelic/nr-labs-hedgehog/commit/eff94ca1b40273f2dd601569b35b0987f586d569))
* update nrl queries with new since/until rimes from the time picker ([7780c7c](https://github.com/newrelic/nr-labs-hedgehog/commit/7780c7c38b22f2385952ca15283c62b57b783125))

# [1.52.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.51.1...v1.52.0) (2024-01-18)


### Features

* selections context ([72a3c18](https://github.com/newrelic/nr-labs-hedgehog/commit/72a3c18816c59c98ce6c5969663ac9cf37243533))

## [1.51.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.51.0...v1.51.1) (2024-01-18)


### Bug Fixes

* signal selection issues ([672881a](https://github.com/newrelic/nr-labs-hedgehog/commit/672881a254bfc52e43e1247568dbc084467a7177))

# [1.51.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.50.0...v1.51.0) (2024-01-17)


### Bug Fixes

* pass accountId and user to flow writer ([ea0fb79](https://github.com/newrelic/nr-labs-hedgehog/commit/ea0fb79d760ab1ec8ed0cf1be4077420980db82f))
* right align flow header actions ([ddea5ca](https://github.com/newrelic/nr-labs-hedgehog/commit/ddea5cae1b1433f3dd0126151d762866c5a206bd))


### Features

* signals context with signals details ([5d8b4a3](https://github.com/newrelic/nr-labs-hedgehog/commit/5d8b4a364de2100e5f9d9e1ef8dd366eb70a1ca4))

# [1.50.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.49.0...v1.50.0) (2024-01-16)


### Features

* add actionControlButton for flow settings modal ([ec17cb6](https://github.com/newrelic/nr-labs-hedgehog/commit/ec17cb64b0307772f18cc8774d683d9ba249465a))
* add flow refresh interval constant ([eef8fda](https://github.com/newrelic/nr-labs-hedgehog/commit/eef8fda940a0055080a12827ca33c80d965dde73))
* add flow settings modal component ([67e9c7d](https://github.com/newrelic/nr-labs-hedgehog/commit/67e9c7d4746988ec192c3ca55cda1a0d6956e2a2))
* add hook to obtain account name ([36e44cf](https://github.com/newrelic/nr-labs-hedgehog/commit/36e44cff7f58eb18b0eb69e3d6bf6b80a75a2f8e))

# [1.49.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.48.0...v1.49.0) (2024-01-12)


### Bug Fixes

* issue with signal selection nerdlet not closing on save ([2b1b957](https://github.com/newrelic/nr-labs-hedgehog/commit/2b1b9577893e2a4a3ca82e4f41cb75c44d1b0407))
* remove unused function ([aff75ed](https://github.com/newrelic/nr-labs-hedgehog/commit/aff75ed1f376776c865de651658bb5efa65c5227))


### Features

* add accounts to app context ([40a1931](https://github.com/newrelic/nr-labs-hedgehog/commit/40a1931f87c9ed6c81a20aa8555014c99046ff2c))
* app context ([cf06a0a](https://github.com/newrelic/nr-labs-hedgehog/commit/cf06a0a13dbcf5c2079b441c1d22a1391a254a7f))
* export flow ([cfcd2f1](https://github.com/newrelic/nr-labs-hedgehog/commit/cfcd2f15728730adf1d2c2b0bc36d035f3f9868c))

# [1.48.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.47.0...v1.48.0) (2024-01-11)


### Bug Fixes

* set default values to handle undefined values being passed ([6a1abd8](https://github.com/newrelic/nr-labs-hedgehog/commit/6a1abd8d40911ab6e2bfc01863983f285bf0250a))


### Features

* updated signal statuses calculation ([012aca5](https://github.com/newrelic/nr-labs-hedgehog/commit/012aca53a37913ca93d7ac5d78c3836b8d51cd2b))

# [1.47.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.46.0...v1.47.0) (2024-01-11)


### Bug Fixes

* distinguish between zero and empty string ([7e54646](https://github.com/newrelic/nr-labs-hedgehog/commit/7e54646de031cf2b46c35f8129419f554c08d0e2))


### Features

* add function to format date/time for kpi hover ([d50c6ac](https://github.com/newrelic/nr-labs-hedgehog/commit/d50c6acc8b2c5223bb93536b2f827e132c13ce69))

# [1.46.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.45.0...v1.46.0) (2023-12-29)


### Features

* signal selection nerdlet ([56dcaae](https://github.com/newrelic/nr-labs-hedgehog/commit/56dcaae82757222356d2ad60fd965dfd71f0573f))

# [1.45.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.44.1...v1.45.0) (2023-12-25)


### Features

* add kpi hover for additional kpi info ([326e096](https://github.com/newrelic/nr-labs-hedgehog/commit/326e09675eab5b8585bf5af9153658e2f8924e1d))
* get metadata for kpi nrql queries ([02eca99](https://github.com/newrelic/nr-labs-hedgehog/commit/02eca993c7ba8ecb524b8ab4701fd0e220277a71))

## [1.44.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.44.0...v1.44.1) (2023-12-12)


### Bug Fixes

* resolves [#123](https://github.com/newrelic/nr-labs-hedgehog/issues/123) - flowlist dropdown does not change flows ([4442f11](https://github.com/newrelic/nr-labs-hedgehog/commit/4442f110ec61e03c210206356674b014dd3f55f8))

# [1.44.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.43.0...v1.44.0) (2023-11-07)


### Bug Fixes

* issues with stage updates not displaying ([5960d72](https://github.com/newrelic/nr-labs-hedgehog/commit/5960d7290f661d8e616acc20914331f8ad2097b9))


### Features

* using reducer for data updates ([112ae26](https://github.com/newrelic/nr-labs-hedgehog/commit/112ae2681b90ff0c71bc5b76826cf8b8d2767a11))

# [1.43.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.42.4...v1.43.0) (2023-11-01)


### Features

* use contexts for data handling ([65b76b5](https://github.com/newrelic/nr-labs-hedgehog/commit/65b76b5c5be659d16dd53751dc7270c402923b17))

## [1.42.4](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.42.3...v1.42.4) (2023-10-17)


### Bug Fixes

* stage shape getting overwritten ([6206331](https://github.com/newrelic/nr-labs-hedgehog/commit/6206331746b87e81bb79cc1b48f97ccb1dc7ff2f))

## [1.42.3](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.42.2...v1.42.3) (2023-10-17)


### Bug Fixes

* calculating statuses issue ([e02e380](https://github.com/newrelic/nr-labs-hedgehog/commit/e02e380dc1cd0d5e4f5f118933fe4f69a958493c))

## [1.42.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.42.1...v1.42.2) (2023-10-17)


### Bug Fixes

* add IDs to stage components ([75cf2c5](https://github.com/newrelic/nr-labs-hedgehog/commit/75cf2c55792ce5f8a7986bfb4aace8761776afe6))
* issues with adding step and stage ([58e2f35](https://github.com/newrelic/nr-labs-hedgehog/commit/58e2f357dc53ba72a7599d5586b0701ee8131fe9))

## [1.42.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.42.0...v1.42.1) (2023-10-11)


### Bug Fixes

* handle deleted service levels ([be0af2e](https://github.com/newrelic/nr-labs-hedgehog/commit/be0af2ef46f42edb6b479ea702d31d95d7c85505))

# [1.42.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.41.0...v1.42.0) (2023-10-11)


### Features

* flow list updates ([ec0aca9](https://github.com/newrelic/nr-labs-hedgehog/commit/ec0aca9216641610339211809ffe3782fc82152e))

# [1.41.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.40.0...v1.41.0) (2023-10-09)


### Features

* get started page ([783159d](https://github.com/newrelic/nr-labs-hedgehog/commit/783159d6b329a5c52bc435d5c9a55ac2675e1b04))

# [1.40.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.39.1...v1.40.0) (2023-10-06)


### Bug Fixes

* adding newline to eof for json files ([8b6605f](https://github.com/newrelic/nr-labs-hedgehog/commit/8b6605f2a9d88572aa8a2dd65c105ddc83c10fd4))
* remove console log ([9f3abaf](https://github.com/newrelic/nr-labs-hedgehog/commit/9f3abafe968960d15715e900f8b4d17188a75857))


### Features

* adding refs for flow and flowlist ([04eb69d](https://github.com/newrelic/nr-labs-hedgehog/commit/04eb69d96ba44ce82f37cdec272767742b65aa6c))
* product tour nerdlet ([3ddfb83](https://github.com/newrelic/nr-labs-hedgehog/commit/3ddfb836a29126f6629460384dd3f2877864e9d0))

## [1.39.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.39.0...v1.39.1) (2023-09-26)


### Bug Fixes

* handle empty steps in levels ui ([1c77999](https://github.com/newrelic/nr-labs-hedgehog/commit/1c779994e66f725d25d13e9eec077f063823f40f))
* remove useref in levels ([b36458e](https://github.com/newrelic/nr-labs-hedgehog/commit/b36458e4d2bf53bd80113c3bb074bdb7218d5794))

# [1.39.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.38.0...v1.39.0) (2023-09-25)


### Bug Fixes

* add collapsible text on kpi modal frame to display query instructions and sample queries ([988858a](https://github.com/newrelic/nr-labs-hedgehog/commit/988858a151235533ffc0253e922afa79d3e0bc19))
* eslint error ([6d11a4f](https://github.com/newrelic/nr-labs-hedgehog/commit/6d11a4fbca2b05854256f6aa29eeefc8130b2e85))
* stop kpi value from wrapping to next line ([4e0e385](https://github.com/newrelic/nr-labs-hedgehog/commit/4e0e385d8ece753a9124f09316c563d308586920))


### Features

* add kpi alias, billboard and nrql editor instructions, query editor prompt ([d5ec436](https://github.com/newrelic/nr-labs-hedgehog/commit/d5ec43684d5a374ecde240696a500a78f75da720))
* add nrql syntax color to kpi-modal nrql samples ([89f02b3](https://github.com/newrelic/nr-labs-hedgehog/commit/89f02b30cf0224f3cbc8be74180de893dad56e0f))
* use kpi alias in billboard if it's added ([1a259f3](https://github.com/newrelic/nr-labs-hedgehog/commit/1a259f3fb38c6f7a69ce605d6dd0b6ea2475cf60))

# [1.38.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.37.1...v1.38.0) (2023-09-22)


### Bug Fixes

* add newline to end of file ([67ee889](https://github.com/newrelic/nr-labs-hedgehog/commit/67ee889ab777d69b9e54deb40fd213c3ec8ccebc))


### Features

* sidebar component ([fafe61f](https://github.com/newrelic/nr-labs-hedgehog/commit/fafe61fde8bbdaf2284d06cc585a9009105e43b4))

## [1.37.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.37.0...v1.37.1) (2023-09-22)


### Bug Fixes

* update ui for levels ([255ed7d](https://github.com/newrelic/nr-labs-hedgehog/commit/255ed7dc1cf22a177ee86e4ae91c39454224d26b))

# [1.37.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.36.0...v1.37.0) (2023-08-26)


### Features

* add segmented control for stacked/inline buttons to flow header ([0c04da6](https://github.com/newrelic/nr-labs-hedgehog/commit/0c04da6ed9d7ddc3720e404f2a6e82e679360870))

# [1.36.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.35.2...v1.36.0) (2023-08-24)


### Features

* display save status on save ([afb5dae](https://github.com/newrelic/nr-labs-hedgehog/commit/afb5dae4b4aa37db40d8ef39896edd219691904a))

## [1.35.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.35.1...v1.35.2) (2023-08-16)


### Bug Fixes

* rename step groups to level ([16a123c](https://github.com/newrelic/nr-labs-hedgehog/commit/16a123c44d0bb75acbf41c47466ec1086db76aeb))

## [1.35.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.35.0...v1.35.1) (2023-08-16)


### Bug Fixes

* eslint errors ([a83e48e](https://github.com/newrelic/nr-labs-hedgehog/commit/a83e48e2d2ae1f71a94fb2bf8e8f39454130afcb))

# [1.35.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.34.0...v1.35.0) (2023-08-15)


### Bug Fixes

* adding optional chanining as fail-safe ([1229f3e](https://github.com/newrelic/nr-labs-hedgehog/commit/1229f3ebe50ad9cac4e4a758ba68e00fb6209ba0))


### Features

* use fetch user hook to get current user details ([ddaf101](https://github.com/newrelic/nr-labs-hedgehog/commit/ddaf1010cec6df9f0a5b8ccce4d93e0ed2147ae5))
* use flow writer hook to add audit trail on create and update flows ([394dcd8](https://github.com/newrelic/nr-labs-hedgehog/commit/394dcd836c2c6ab7ddd2c6a58bd234cd1af5eb91))

# [1.34.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.33.0...v1.34.0) (2023-08-11)


### Features

* add kpi bar title tooltip ([0b5e10d](https://github.com/newrelic/nr-labs-hedgehog/commit/0b5e10db0639b8f2ab143329a44325ea29c89ecf))
* add tooltip to kpi-bar title ([64e8083](https://github.com/newrelic/nr-labs-hedgehog/commit/64e8083a962a36fd2fcfcdb21044eb4080558b4f))

# [1.33.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.32.0...v1.33.0) (2023-07-27)


### Bug Fixes

* eslint errors ([f37b5cb](https://github.com/newrelic/nr-labs-hedgehog/commit/f37b5cb692e7e1928affd29cb6c37c249ebd01a3))


### Features

* display edit-mode banner ([47bf150](https://github.com/newrelic/nr-labs-hedgehog/commit/47bf150a7ecb4e3a25d09084330be3672e65bf82))

# [1.32.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.31.0...v1.32.0) (2023-07-26)


### Features

* add kpi drag-n-drop ([780abd1](https://github.com/newrelic/nr-labs-hedgehog/commit/780abd1fe29874055b13c7a940261ec48d1a8392))

# [1.31.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.30.1...v1.31.0) (2023-07-26)


### Features

* drag and drop for steps ([1c216c4](https://github.com/newrelic/nr-labs-hedgehog/commit/1c216c4dc8893311ae43d7ddb948e689e049af03))

## [1.30.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.30.0...v1.30.1) (2023-07-23)


### Bug Fixes

* flows UI when inserting/removing flows from list ([84f5740](https://github.com/newrelic/nr-labs-hedgehog/commit/84f5740c048a22678def200e16967edc3685f9ea))

# [1.30.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.29.0...v1.30.0) (2023-07-15)


### Features

* drag and drop for step groups ([a3ab458](https://github.com/newrelic/nr-labs-hedgehog/commit/a3ab4587f69028aa265d42ab7b4aec4da6b54944))

# [1.29.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.28.0...v1.29.0) (2023-07-13)


### Features

* drag and drop for stages ([f52eb9c](https://github.com/newrelic/nr-labs-hedgehog/commit/f52eb9cfb31da433260ee13adff3a056d19eb011))

# [1.28.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.27.0...v1.28.0) (2023-07-13)


### Bug Fixes

* design updates ([15d571b](https://github.com/newrelic/nr-labs-hedgehog/commit/15d571bb478ad5267e21eea8be0d30e6f939712b))
* guids not sent array of guids to edit step modal; style updates for signal ([c221651](https://github.com/newrelic/nr-labs-hedgehog/commit/c2216518b7ce928a88c27a1c5badb4c3ea322d17))
* replace text with constant ([4c6bd0d](https://github.com/newrelic/nr-labs-hedgehog/commit/4c6bd0d84c24add51375b234bebfcc7ac1ce02b7))


### Features

* add and delete signals ([bec6ff0](https://github.com/newrelic/nr-labs-hedgehog/commit/bec6ff07c7ab00675b725e6cf7f3ba781bb67e62))

# [1.27.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.26.0...v1.27.0) (2023-07-11)


### Features

* display spinner while flows are being loaded ([6420d46](https://github.com/newrelic/nr-labs-hedgehog/commit/6420d46a66c92c414dfeaef333d7ff7f90e9d74a))

# [1.26.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.25.0...v1.26.0) (2023-07-09)


### Bug Fixes

* eslint errors ([6965ed5](https://github.com/newrelic/nr-labs-hedgehog/commit/6965ed5797b34405f3f319d64fdb047e9e9117cb))


### Features

* add action control buttons + additional props to Flow component ([86507ad](https://github.com/newrelic/nr-labs-hedgehog/commit/86507ad829c807e0ca897242b79f0009481c43ed))
* add logic for selecting / deleting a flow + style updates ([aa1bf3f](https://github.com/newrelic/nr-labs-hedgehog/commit/aa1bf3f71689709aaf7df5e3f9771a0d24adb28f))
* load newly created flow  after clicking the 'create new flow' button and set mode to edit ([ca25ac7](https://github.com/newrelic/nr-labs-hedgehog/commit/ca25ac7fd1f6ea1d72ebf0af3c3413269b132a60))

# [1.25.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.24.0...v1.25.0) (2023-06-23)


### Features

* add flow list dropdown ([0b89b8a](https://github.com/newrelic/nr-labs-hedgehog/commit/0b89b8afe3722f8048cfad5538caa39fa6495cfb))
* add flow list dropdown source and styles to components files ([158c591](https://github.com/newrelic/nr-labs-hedgehog/commit/158c59155cfcc93354394b4bab057b9080f124db))

# [1.24.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.23.2...v1.24.0) (2023-06-23)


### Features

* delete step group ([9a00454](https://github.com/newrelic/nr-labs-hedgehog/commit/9a004543663a7247619e807ae9a7194872401337))
* edit step name and delete step functionality ([9655e18](https://github.com/newrelic/nr-labs-hedgehog/commit/9655e1803ca8c839d0658800242edb5629288300))
* renaming delete stage modal to delete confirm modal to support other types ([9173307](https://github.com/newrelic/nr-labs-hedgehog/commit/91733078f04144d3f530e99cd856b00dd5464079))

## [1.23.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.23.1...v1.23.2) (2023-06-23)


### Bug Fixes

* center flow header in kiosk mode ([b357444](https://github.com/newrelic/nr-labs-hedgehog/commit/b357444beb94d26ae07bda1c8985222a99c4a8b5))

## [1.23.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.23.0...v1.23.1) (2023-06-23)


### Bug Fixes

* change initial input text to placeholder; disable add step button till step name is typed out ([52d89e3](https://github.com/newrelic/nr-labs-hedgehog/commit/52d89e345fb8790e432dc17e7341a3f365d024c4))
* place steps in separate rows when in edit mode ([84af77d](https://github.com/newrelic/nr-labs-hedgehog/commit/84af77d6a26eb78d8fc63eac5f10665ed0d7fd87))

# [1.23.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.22.0...v1.23.0) (2023-06-22)


### Bug Fixes

* eslint updates; updated stage shape icon names; missing icon in edit flow ([cd103ea](https://github.com/newrelic/nr-labs-hedgehog/commit/cd103eaf4401e9f31ddf96483239b8b4607d4192))


### Features

* add pathpoint logo to icons library ([71621e2](https://github.com/newrelic/nr-labs-hedgehog/commit/71621e28c2a6419b6073313d164911bfc9ce007e))

# [1.22.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.21.0...v1.22.0) (2023-06-22)


### Features

* add step ([4cc1f50](https://github.com/newrelic/nr-labs-hedgehog/commit/4cc1f501a62dcf5c9df595f496a55cc0b884af16))

# [1.21.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.20.1...v1.21.0) (2023-06-22)


### Features

* add kpi-bar slider ([63d7861](https://github.com/newrelic/nr-labs-hedgehog/commit/63d7861f906d47c6e627f5745ca50c8b0d7e92c9))

## [1.20.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.20.0...v1.20.1) (2023-06-22)


### Bug Fixes

* css class name clash ([461c980](https://github.com/newrelic/nr-labs-hedgehog/commit/461c980746cc76deffbe2a1ec56ffc375dd9b7b4))
* stage shape indexes ([c4146ea](https://github.com/newrelic/nr-labs-hedgehog/commit/c4146eac6e0aebe7e31c13884fc2a6cc3a9d58da))

# [1.20.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.19.0...v1.20.0) (2023-06-21)


### Bug Fixes

* add dependency array for usecallback ([a31aed5](https://github.com/newrelic/nr-labs-hedgehog/commit/a31aed593221d3c747e36bbcb76ae8fb705866ad))


### Features

* edit stage shape ([477b6a9](https://github.com/newrelic/nr-labs-hedgehog/commit/477b6a9d4f54bf9e6126f3300e02094965cb769d))

# [1.19.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.18.2...v1.19.0) (2023-06-21)


### Features

* delete stage ([1addf49](https://github.com/newrelic/nr-labs-hedgehog/commit/1addf493d785af63b6d377d9a9020b5ae3a525a3))

## [1.18.2](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.18.1...v1.18.2) (2023-06-20)


### Bug Fixes

* set correct button type in image upload modal ([95776b8](https://github.com/newrelic/nr-labs-hedgehog/commit/95776b8e6429ccd8069e8739cbfe4dd5739ed84b))

## [1.18.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.18.0...v1.18.1) (2023-06-19)


### Bug Fixes

* min width for stage ([4208f00](https://github.com/newrelic/nr-labs-hedgehog/commit/4208f00faa02201b62fc473312d2d71ff60253c8))

# [1.18.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.17.0...v1.18.0) (2023-06-19)


### Features

* move flow header to its own component ([d1c90c7](https://github.com/newrelic/nr-labs-hedgehog/commit/d1c90c7f9f13074aefc84d1ee4b3f5f470115443))

# [1.17.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.16.0...v1.17.0) (2023-06-16)


### Bug Fixes

* action buttons to support modes ([d33410a](https://github.com/newrelic/nr-labs-hedgehog/commit/d33410abc507c551781f98063737c332eb13e605))
* add dependency to memo function ([a98a673](https://github.com/newrelic/nr-labs-hedgehog/commit/a98a673a7fb37e5bcbb0ded501a5aef3bee23b13))
* eslint error and remove commnets ([2b2f734](https://github.com/newrelic/nr-labs-hedgehog/commit/2b2f734c71ce8d1ba9014f57321bbc679cc25c72))
* eslint errors ([38d95e0](https://github.com/newrelic/nr-labs-hedgehog/commit/38d95e0e3d6a14d25d8642f8529ee26894986647))
* method name conflict ([01233e0](https://github.com/newrelic/nr-labs-hedgehog/commit/01233e0b03e2b46c74db49ed9f559500132f7cc4))
* use flow object to obtain id ([f2098eb](https://github.com/newrelic/nr-labs-hedgehog/commit/f2098eba028c858f2649fbda7c13bcace1687c52))


### Features

* add flow list and search ([7562442](https://github.com/newrelic/nr-labs-hedgehog/commit/756244281cde63fad8c61090d8e5a060e8becd6f))
* use flow list component in home ([816fa3f](https://github.com/newrelic/nr-labs-hedgehog/commit/816fa3f1f7c6a19fa8c667ef278e895f1a3b128c))

# [1.16.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.15.0...v1.16.0) (2023-06-15)


### Features

* edit stage; and new stages component ([6abdb50](https://github.com/newrelic/nr-labs-hedgehog/commit/6abdb5022470abb1fd17012b10e261592fc5045b))

# [1.15.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.14.0...v1.15.0) (2023-06-02)


### Bug Fixes

* minor updates to how objects are checked for emptiness ([d23d014](https://github.com/newrelic/nr-labs-hedgehog/commit/d23d014362495df0961abeb094358addfcce9579))


### Features

* created flowUpdateHandler callback ([4c83c65](https://github.com/newrelic/nr-labs-hedgehog/commit/4c83c65b78663aa7d94e7998545060388eafe18f))
* edit mode for flow ([1c5becd](https://github.com/newrelic/nr-labs-hedgehog/commit/1c5becdbc9608898b4a15124182b23dc7280edbd))
* set up newFlowHandler callback ([3d99599](https://github.com/newrelic/nr-labs-hedgehog/commit/3d995990a35102909a64043f8e63f24e242e61af))

# [1.14.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.13.0...v1.14.0) (2023-06-02)


### Features

* flow component ([6400dc0](https://github.com/newrelic/nr-labs-hedgehog/commit/6400dc0a6997314722b5db6d3fdd77bc40d1d847))

# [1.13.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.12.1...v1.13.0) (2023-06-02)


### Features

* useFlowLoader hook (replaces useFetchFlows hook) ([f2ac4c0](https://github.com/newrelic/nr-labs-hedgehog/commit/f2ac4c062e818631d6f535e16be021c259a485de))

## [1.12.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.12.0...v1.12.1) (2023-06-01)


### Bug Fixes

* adding checks for results ([dce561c](https://github.com/newrelic/nr-labs-hedgehog/commit/dce561c5020f11200f2eeb976df688f0229c6ee2))

# [1.12.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.11.0...v1.12.0) (2023-06-01)


### Features

* uuid util ([fb053f0](https://github.com/newrelic/nr-labs-hedgehog/commit/fb053f0fcfe9ba6dec9b56f457a7795c6b2c77e9))

# [1.11.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.10.0...v1.11.0) (2023-05-31)


### Features

* add kpi bar component ([d7df53c](https://github.com/newrelic/nr-labs-hedgehog/commit/d7df53c18ed4c3752436b0f7ac5883e4ce671649))
* add kpi-bar ([7bfe9c7](https://github.com/newrelic/nr-labs-hedgehog/commit/7bfe9c70568cad088d34bfbffa62d2bb42938f0f))

# [1.10.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.9.0...v1.10.0) (2023-05-26)


### Bug Fixes

* add dependencies ([69a4f40](https://github.com/newrelic/nr-labs-hedgehog/commit/69a4f400a174fb99de94de72a50a433e0ebd4117))
* eslint errors ([a3561a7](https://github.com/newrelic/nr-labs-hedgehog/commit/a3561a7825cc1310aaf1d0ce9ab162827e438049))
* eslint errors ([5f5c5b0](https://github.com/newrelic/nr-labs-hedgehog/commit/5f5c5b06c950a950bcc260269a360c42e0b2cefd))
* typo ([9bcf278](https://github.com/newrelic/nr-labs-hedgehog/commit/9bcf278e3747f76ee82ca1c62d22ebc67c385be8))


### Features

* add kpi modal component ([696627d](https://github.com/newrelic/nr-labs-hedgehog/commit/696627da836a618acea96705ce0fa29bf0e5f462))
* add modal kpi component ([c387ac1](https://github.com/newrelic/nr-labs-hedgehog/commit/c387ac19b7340f5b6101dfded3bc8711db783142))

# [1.9.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.8.1...v1.9.0) (2023-05-25)


### Features

* stage component ([4fad7db](https://github.com/newrelic/nr-labs-hedgehog/commit/4fad7dba4d4f599da81f1c214a30abb4dfc9f296))

## [1.8.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.8.0...v1.8.1) (2023-05-25)


### Bug Fixes

* refactor to prep for stage ([1ee25a5](https://github.com/newrelic/nr-labs-hedgehog/commit/1ee25a50a3b3baa09b01d78d413eaea3bcb88e37))
* use locally defined constant ([3a59d7a](https://github.com/newrelic/nr-labs-hedgehog/commit/3a59d7a652de972c856ae59e81157a60670b0963))

# [1.8.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.7.0...v1.8.0) (2023-05-24)


### Features

* step group component ([6098a12](https://github.com/newrelic/nr-labs-hedgehog/commit/6098a120de342c6b34601f610f79a593e2a979fe))

# [1.7.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.6.0...v1.7.0) (2023-05-18)


### Features

* step component ([efae155](https://github.com/newrelic/nr-labs-hedgehog/commit/efae155f032a8e6fb7a759456227e66fd28a2186))

# [1.6.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.5.0...v1.6.0) (2023-05-16)


### Bug Fixes

* null actor kyes ([b091568](https://github.com/newrelic/nr-labs-hedgehog/commit/b09156854d2448b51f12c03de308e8bb2280f9eb))


### Features

* useFetchKpiValues hook ([1749fbd](https://github.com/newrelic/nr-labs-hedgehog/commit/1749fbd7ed1c65df2040c225e881797ea54e3b3a))

# [1.5.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.4.1...v1.5.0) (2023-05-12)


### Bug Fixes

* cleaning up useFetchServiceLevels hook ([3a9f3a3](https://github.com/newrelic/nr-labs-hedgehog/commit/3a9f3a31212d1840f16fea6dc2ca713e1a59331b))


### Features

* useFetchServiceLevels hook ([e099a39](https://github.com/newrelic/nr-labs-hedgehog/commit/e099a398dd5cc259b77e264f739f5559d94aa47e))

## [1.4.1](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.4.0...v1.4.1) (2023-05-08)


### Bug Fixes

* warning status for service levels; add type to signal ([bb38697](https://github.com/newrelic/nr-labs-hedgehog/commit/bb386970aa096de291db3587b60aea4c787c8253))

# [1.4.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.3.0...v1.4.0) (2023-05-04)


### Features

* signals list component ([064bb09](https://github.com/newrelic/nr-labs-hedgehog/commit/064bb0974be70c8a2bbf6be6233192c2761e4a78))

# [1.3.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.2.0...v1.3.0) (2023-05-04)


### Features

* signal component ([7296233](https://github.com/newrelic/nr-labs-hedgehog/commit/7296233a7fb3741bd5a42ce832984bc6b363c5d2))

# [1.2.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.1.0...v1.2.0) (2023-05-03)


### Features

* edit step modal ([60823ac](https://github.com/newrelic/nr-labs-hedgehog/commit/60823ac3b0498d919031c569f40c82c19d159203))

# [1.1.0](https://github.com/newrelic/nr-labs-hedgehog/compare/v1.0.0...v1.1.0) (2023-03-29)


### Features

* adding an icons library component ([983e0bb](https://github.com/newrelic/nr-labs-hedgehog/commit/983e0bb305cdcdb418dc9dc67fd3482a6dd3b1bd))

# 1.0.0 (2023-03-28)


### Bug Fixes

* adding required files ([3d29a73](https://github.com/newrelic/nr-labs-hedgehog/commit/3d29a73cfa140eb7805f7e2ad17b4244b7d93c13))


### Features

* set up and adding noflows component ([2fc08f1](https://github.com/newrelic/nr-labs-hedgehog/commit/2fc08f1cc071eea421279c0fe7cb6352fd4004df))
