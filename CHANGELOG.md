# Changelog

## [1.16.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.15.0...v1.16.0) (2026-12-27)


### Features

* Create sample "Category" knowledge panels for Open Pet Food Facts ([#662](https://github.com/openfoodfacts/openfoodfacts-web/issues/662)) ([2aa30a0](https://github.com/openfoodfacts/openfoodfacts-web/commit/2aa30a06b612bd8f94ab219e782ad2c365f6a23b))


### Bug Fixes

* **ci:** fallback to title prefix for reuse issues and raise Gemini CLI timeouts ([#1195](https://github.com/openfoodfacts/openfoodfacts-web/issues/1195)) ([be64c6f](https://github.com/openfoodfacts/openfoodfacts-web/commit/be64c6f53b846bbee8080a374972e51c9f7f3971))
* **reuses:** update InTolerApp website to intoler.app ([#1228](https://github.com/openfoodfacts/openfoodfacts-web/issues/1228)) ([da1de19](https://github.com/openfoodfacts/openfoodfacts-web/commit/da1de19b6be2af31952675850179c81d8bcdf6e3))
* use the existing FAQ label on issue forms ([#1153](https://github.com/openfoodfacts/openfoodfacts-web/issues/1153)) ([2b05983](https://github.com/openfoodfacts/openfoodfacts-web/commit/2b05983bf2ddf84500e6a561a819bf509d6d9909))

## [1.15.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.14.0...v1.15.0) (2026-12-08)


### Features

* **scan-parties:** add ongoing badge and update 2026 scan parties ([#1174](https://github.com/openfoodfacts/openfoodfacts-web/issues/1174)) ([4dbf470](https://github.com/openfoodfacts/openfoodfacts-web/commit/4dbf4705c4cd419226fe0c69101eea30fa1e36df))

## [1.14.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.13.0...v1.14.0) (2026-12-07)


### Features

* Knowledge panels translations ([#951](https://github.com/openfoodfacts/openfoodfacts-web/issues/951)) ([a08831c](https://github.com/openfoodfacts/openfoodfacts-web/commit/a08831ce1fe39a2865fa1048bb3c83b2d9a0d10e))
* **reuses:** retro-download reuse icons and add on-demand PR rebase workflow ([#1123](https://github.com/openfoodfacts/openfoodfacts-web/issues/1123)) ([ad42f21](https://github.com/openfoodfacts/openfoodfacts-web/commit/ad42f2107a4645f0ccf33469d142e14b3e823cb2))


### Bug Fixes

* **ci:** comment out stray ku/kmr keys in crowdin-html.yml ([#1124](https://github.com/openfoodfacts/openfoodfacts-web/issues/1124)) ([7349585](https://github.com/openfoodfacts/openfoodfacts-web/commit/73495852bc1c071124404cb7b9c95cf77ffc3989))
* **ci:** output head_sha and base_sha in reuse-pr-rebase workflow ([#1128](https://github.com/openfoodfacts/openfoodfacts-web/issues/1128)) ([977560e](https://github.com/openfoodfacts/openfoodfacts-web/commit/977560ea4d557726573619aca4a5e86df377bf04))
* **ci:** pin Python 3.11 in build-knowledge-panels workflow ([#1122](https://github.com/openfoodfacts/openfoodfacts-web/issues/1122)) ([6b08444](https://github.com/openfoodfacts/openfoodfacts-web/commit/6b0844429058c58fad44978f4ca8d4710cd831f0))
* **faq:** restore the forum and contact links in en, de and es ([#1142](https://github.com/openfoodfacts/openfoodfacts-web/issues/1142)) ([9acc941](https://github.com/openfoodfacts/openfoodfacts-web/commit/9acc941d02f05dd02c0b4edb08e462ae78711fda))
* **i18n:** update translations for pro index (fr, de, es, it) and fix Crowdin source ([#1148](https://github.com/openfoodfacts/openfoodfacts-web/issues/1148)) ([2a957e0](https://github.com/openfoodfacts/openfoodfacts-web/commit/2a957e08d320166937e77670cddce4cb7cd2a69b))
* make the traffic-lights table scroll on mobile ([#1146](https://github.com/openfoodfacts/openfoodfacts-web/issues/1146)) ([9962e44](https://github.com/openfoodfacts/openfoodfacts-web/commit/9962e44eb02bb42d9b3568e42dd0a7463fe2e04b))
* preserve reuse link and icon policy during regeneration ([#1147](https://github.com/openfoodfacts/openfoodfacts-web/issues/1147)) ([2f1679a](https://github.com/openfoodfacts/openfoodfacts-web/commit/2f1679a20dc6cc450bc2792ef4cdc86e5b2b8d03))
* report invalid field types in query YAML ([#1106](https://github.com/openfoodfacts/openfoodfacts-web/issues/1106)) ([a4a1c58](https://github.com/openfoodfacts/openfoodfacts-web/commit/a4a1c58655856dae9d7f3b0d8cc58d57b0b63f23))
* restore Dutch and Polish Discover page aliases ([#1151](https://github.com/openfoodfacts/openfoodfacts-web/issues/1151)) ([78cac5b](https://github.com/openfoodfacts/openfoodfacts-web/commit/78cac5bd418a285cfd1db11019595599f7448c94))
* **scan-parties:** remove confetti and simulator, use official Fondation de France logo ([#1173](https://github.com/openfoodfacts/openfoodfacts-web/issues/1173)) ([1a5a6a3](https://github.com/openfoodfacts/openfoodfacts-web/commit/1a5a6a3852750b1cf0f2a5d1b9f99d55a9e6c09d))

## [1.13.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.12.0...v1.13.0) (2026-11-25)


### Features

* add agentic workflow to check reuse ODbL compliance ([#1110](https://github.com/openfoodfacts/openfoodfacts-web/issues/1110)) ([a47aea5](https://github.com/openfoodfacts/openfoodfacts-web/commit/a47aea530dad668d61fafa694955db3ff5cfb5b6))
* **green-score:** redesign Green-Score page with translatable HTML Knowledge Panel ([#1114](https://github.com/openfoodfacts/openfoodfacts-web/issues/1114)) ([35c18f6](https://github.com/openfoodfacts/openfoodfacts-web/commit/35c18f661fcb78c74113e91a52afee2840d837e0))
* Icon cache + nofollow ([#1098](https://github.com/openfoodfacts/openfoodfacts-web/issues/1098)) ([91f364d](https://github.com/openfoodfacts/openfoodfacts-web/commit/91f364d2c7fc4fd7ce53a1ef0811a64241b474fc))


### Bug Fixes

* **ci:** prevent Crowdin concurrent operation limit in sync workflow ([#1112](https://github.com/openfoodfacts/openfoodfacts-web/issues/1112)) ([f1d035b](https://github.com/openfoodfacts/openfoodfacts-web/commit/f1d035b6340b9bf787e225c3b533e542f8e7e57c))
* trust workspace in Gemini CLI GitHub Actions workflows ([#1111](https://github.com/openfoodfacts/openfoodfacts-web/issues/1111)) ([f973f2c](https://github.com/openfoodfacts/openfoodfacts-web/commit/f973f2cfaa774ea3e7f4a21ca686fe52a9caa518))

## [1.12.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.11.0...v1.12.0) (2026-11-12)


### Features

* release o matic ([#1060](https://github.com/openfoodfacts/openfoodfacts-web/issues/1060)) ([c917c57](https://github.com/openfoodfacts/openfoodfacts-web/commit/c917c57d61b9cc6cde0d4f3e0483f7e7ee5546ed))


### Bug Fixes

* cherry picked fixes ([#1069](https://github.com/openfoodfacts/openfoodfacts-web/issues/1069)) ([12ef43b](https://github.com/openfoodfacts/openfoodfacts-web/commit/12ef43b7242e5bb7627d477de0730d7b6751c4aa))
* cherry picked fixes from a stale local branch ([#1067](https://github.com/openfoodfacts/openfoodfacts-web/issues/1067)) ([980a522](https://github.com/openfoodfacts/openfoodfacts-web/commit/980a5226fafa7d2fb8f2f4c8915884c4c8ed1ee3))
* cherry picks for scan parties ([#1070](https://github.com/openfoodfacts/openfoodfacts-web/issues/1070)) ([a56e0b8](https://github.com/openfoodfacts/openfoodfacts-web/commit/a56e0b8378a02a06c925a69f102d494a37409b8f))

## [1.11.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.10.0...v1.11.0) (2026-11-10)


### Features

* configure Copilot coding agent instructions ([#1029](https://github.com/openfoodfacts/openfoodfacts-web/issues/1029)) ([2f2f159](https://github.com/openfoodfacts/openfoodfacts-web/commit/2f2f159651c4a290f184fb5ac1f51e297b6aac00)), closes [#785](https://github.com/openfoodfacts/openfoodfacts-web/issues/785)
* discover and contribute ([#1032](https://github.com/openfoodfacts/openfoodfacts-web/issues/1032)) ([90ed137](https://github.com/openfoodfacts/openfoodfacts-web/commit/90ed13785373f2ee49740994739687b820e47a98))
* link the Open Prices known reuses from the reuses page ([#1009](https://github.com/openfoodfacts/openfoodfacts-web/issues/1009)) ([7d666e8](https://github.com/openfoodfacts/openfoodfacts-web/commit/7d666e8c9a0c17f6b37070187659438172f0668a)), closes [#1006](https://github.com/openfoodfacts/openfoodfacts-web/issues/1006)
* refresh index for pro platform ([1742899](https://github.com/openfoodfacts/openfoodfacts-web/commit/1742899c6cebcf87d0ef56a75568f94b78d6de26))


### Bug Fixes

* [Reuse] Add FoodBalance ([#1038](https://github.com/openfoodfacts/openfoodfacts-web/issues/1038)) ([46540ad](https://github.com/openfoodfacts/openfoodfacts-web/commit/46540ad506a45e301abcbd8aa1fa1433d12bec00))
* [Reuse] Add Semaforo Etichette ([#1036](https://github.com/openfoodfacts/openfoodfacts-web/issues/1036)) ([5a93f0a](https://github.com/openfoodfacts/openfoodfacts-web/commit/5a93f0a4261e5510291eea9b2da416661f6c9a5a)), closes [#1035](https://github.com/openfoodfacts/openfoodfacts-web/issues/1035)
* add mention of Green-Score to help-complete-products ([#172](https://github.com/openfoodfacts/openfoodfacts-web/issues/172)) ([#1010](https://github.com/openfoodfacts/openfoodfacts-web/issues/1010)) ([93e39b0](https://github.com/openfoodfacts/openfoodfacts-web/commit/93e39b062512d6bc8f581eb9c71ca84fd1f044be))
* Change PR title prefix from '[FAQ]' to 'chore(FAQ)' ([995bab6](https://github.com/openfoodfacts/openfoodfacts-web/commit/995bab6a5b6da5357a230baedf7a13e03bad6cfa))
* Change PR title prefix from '[Producer]' to 'chore(Producer)' ([f4b876f](https://github.com/openfoodfacts/openfoodfacts-web/commit/f4b876f4a862fe23fe382bc9f4545b8d30b9d3e4))
* Change PR title prefix from '[Query]' to 'chore(Query)' ([0bdb6bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/0bdb6bbd3e638f557b66cf5f74b9ea823f9ab6ec))
* Change PR title prefix from '[Reuse]' to 'fix: [Reuse]' ([95b84c7](https://github.com/openfoodfacts/openfoodfacts-web/commit/95b84c721954aacd79e04e1b3f91c15b2f9eedba))
* Change PR title prefix from 'feat' to 'chore' ([cf30d16](https://github.com/openfoodfacts/openfoodfacts-web/commit/cf30d162ba3bcbf00d67e6874dd2b3c6a83ec10c))
* Change PR title prefix from 'fix' to 'chore' ([83d60be](https://github.com/openfoodfacts/openfoodfacts-web/commit/83d60be45ae4bce12a9f6154364e0fd1c0b12fbb))
* Change PR title prefix from 'Scan Party' to 'chore(Scan Party)' ([1a91372](https://github.com/openfoodfacts/openfoodfacts-web/commit/1a9137286db94390539856c6675b60c81b4979c2))
* Change PR title prefix from feat to chore ([2446c66](https://github.com/openfoodfacts/openfoodfacts-web/commit/2446c663a9be2a92c43eed8f3b23564e0271bfe3))
* concurrency ([b7a8e2c](https://github.com/openfoodfacts/openfoodfacts-web/commit/b7a8e2cca19ba90ec838a838ca3f8495f04a8b1b))
* dark mode issue ([4666aef](https://github.com/openfoodfacts/openfoodfacts-web/commit/4666aef8e40e827d2eb78781b65caed6c42308ce))
* fixes for duplicate emojis ([55b19f1](https://github.com/openfoodfacts/openfoodfacts-web/commit/55b19f11a2385ebd01bca98434228318c39fe88a))
* legal fixes reported to us via email ([#1030](https://github.com/openfoodfacts/openfoodfacts-web/issues/1030)) ([36e2d23](https://github.com/openfoodfacts/openfoodfacts-web/commit/36e2d23e5499fe47559237d21c94275795cdcf01))
* more duplicate emojis ([49e250d](https://github.com/openfoodfacts/openfoodfacts-web/commit/49e250ddd6ca20a7c7d67b44fa8ee51281e865ca))
* more ecoscore to greenscore rename ([1d9e73e](https://github.com/openfoodfacts/openfoodfacts-web/commit/1d9e73e103d0753c8b315d929d796a8afc3bc18e))
* operation sodas ([95b00ad](https://github.com/openfoodfacts/openfoodfacts-web/commit/95b00ad096af546e134698af738f56eecffbd9e3))
* rename eco-score to green-score in the faq ([8e14c22](https://github.com/openfoodfacts/openfoodfacts-web/commit/8e14c222f09ec6a3b794407831880f7d66896b29))
* title format in publication PR workflow ([a844c85](https://github.com/openfoodfacts/openfoodfacts-web/commit/a844c85827b5cc393d0c145b5885f7a892bb23d8))
* translatability of generated pages ([#1056](https://github.com/openfoodfacts/openfoodfacts-web/issues/1056)) ([4145a4a](https://github.com/openfoodfacts/openfoodfacts-web/commit/4145a4aedd0bee28bd32e0d54fa4559e6c213243))
* Update commit title format in workflow YAML ([57d41a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/57d41a650b4a6f0c05d15b2d9a2b7046f188d753))

## [1.10.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.9.0...v1.10.0) (2026-10-20)


### Features

* Add developer newsletter signup to API page ([03953b3](https://github.com/openfoodfacts/openfoodfacts-web/commit/03953b300b319bd3b806bd7895247bb56650485a))

## [1.9.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.8.0...v1.9.0) (2026-10-15)


### Features

* europe landing page ([324d648](https://github.com/openfoodfacts/openfoodfacts-web/commit/324d6489de23153f8eb677215d81140e1274f56f))
* science citoyenne draft ([f2724c2](https://github.com/openfoodfacts/openfoodfacts-web/commit/f2724c2bca056b0eee8f43ed3061b1d0f92a62c6))


### Bug Fixes

* Delete data/reuses/chrome.yaml ([05e0c05](https://github.com/openfoodfacts/openfoodfacts-web/commit/05e0c05ab5e3270ff33fc3deccdd1e750c43ab32))

## [1.8.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.7.0...v1.8.0) (2026-10-08)


### Features

* producers page revamp ([c9c2c46](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9c2c46e8885462bae2f5a530fc84d03c69410cc))


### Bug Fixes

* point the dev page Slack button to #dev ([#1005](https://github.com/openfoodfacts/openfoodfacts-web/issues/1005)) ([702a4e0](https://github.com/openfoodfacts/openfoodfacts-web/commit/702a4e0989baca960e012b516939a07d3a43aee8))
* Revise Yuka description for clarity ([328eb90](https://github.com/openfoodfacts/openfoodfacts-web/commit/328eb906cc537de65307017f7125be197d13325d))

## [1.7.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.6.1...v1.7.0) (2026-10-02)


### Features

* add illustrations from design ([6917535](https://github.com/openfoodfacts/openfoodfacts-web/commit/69175356678fbe67cb9af9ad40f89de11c53afaf))
* add scan party automation ([13f6e8d](https://github.com/openfoodfacts/openfoodfacts-web/commit/13f6e8de8f22499e99428aa19b062d62e0dc8e1c))
* commit various scripts ([1254111](https://github.com/openfoodfacts/openfoodfacts-web/commit/12541119f574311b4b81b538970690e71f2eecf1))
* photos for impact image ([e6dfd71](https://github.com/openfoodfacts/openfoodfacts-web/commit/e6dfd713c36222c2eae5a7ea9d306523ce550ebc))
* pipeline for scientific publications ([00c51c5](https://github.com/openfoodfacts/openfoodfacts-web/commit/00c51c5a7b953a9d7a8cce01c0b1d0b276e2bc2f))
* press review and reuse automatic system ([059ff89](https://github.com/openfoodfacts/openfoodfacts-web/commit/059ff896281c94589575116549efb400b32be30c))


### Bug Fixes

* add mobile feature scripts and data ([31b1a2d](https://github.com/openfoodfacts/openfoodfacts-web/commit/31b1a2d3b9692cf13e456c96d633b3b5a2701f23))
* duplicate permissions ([6e5b9bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/6e5b9bb5c4278d614b668f4dae7bce57317c9b47))
* fixes to small national presspages ([c9a5982](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9a598299ae7510c53032a8a99e80bf802ddcaa3))
* old iphone page in French fix ([b404aa6](https://github.com/openfoodfacts/openfoodfacts-web/commit/b404aa6b1ecce4a468e0b81a59386777ca10e639))
* Update open-food-facts-mobile-app.html with scale-greenscore ([#948](https://github.com/openfoodfacts/openfoodfacts-web/issues/948)) ([38bfa17](https://github.com/openfoodfacts/openfoodfacts-web/commit/38bfa175577b4ac6329e0df5c8dbf3b9b2b7b907))
* update pagelist ([16f912a](https://github.com/openfoodfacts/openfoodfacts-web/commit/16f912a63c2b0baac53f874edd993d6b9ca204b1))
* update reuses ([899bb02](https://github.com/openfoodfacts/openfoodfacts-web/commit/899bb028d5c0f3abbb20c7e955970ec4845538c2))
* updates to reusers ([1c20f33](https://github.com/openfoodfacts/openfoodfacts-web/commit/1c20f33c662b16bcbc9ba7de44d0ecdfa09bc7c7))

## [1.6.1](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.6.0...v1.6.1) (2026-09-28)


### Bug Fixes

* cleanup presskit.html ([b993585](https://github.com/openfoodfacts/openfoodfacts-web/commit/b9935858ee6097768df8f3dd52da5d7ed000597c))

## [1.6.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.5.1...v1.6.0) (2026-09-28)


### Features

* science glowup + what's in my shampoo ([5b16f84](https://github.com/openfoodfacts/openfoodfacts-web/commit/5b16f84f1fa74d262fc1b75454693214041bfa4c))

## [1.5.1](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.5.0...v1.5.1) (2026-09-24)


### Bug Fixes

* permissions for .github/workflows/push.yml ([#969](https://github.com/openfoodfacts/openfoodfacts-web/issues/969)) ([66c1a75](https://github.com/openfoodfacts/openfoodfacts-web/commit/66c1a758e2f0cda56877a693e61756b1048ee275))
* permissions for release-please.yml ([#967](https://github.com/openfoodfacts/openfoodfacts-web/issues/967)) ([144f3b0](https://github.com/openfoodfacts/openfoodfacts-web/commit/144f3b08e52013d054d6c9650495f8066f5d0162))

## [1.5.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.4.1...v1.5.0) (2026-09-16)


### Features

* add symlinks for the Nutri-Score ([#958](https://github.com/openfoodfacts/openfoodfacts-web/issues/958)) ([1ffcc4f](https://github.com/openfoodfacts/openfoodfacts-web/commit/1ffcc4f427feb584ab1f23511c5391270fe586d4))
* hr cherrypick ([#954](https://github.com/openfoodfacts/openfoodfacts-web/issues/954)) ([f69f4b1](https://github.com/openfoodfacts/openfoodfacts-web/commit/f69f4b10aedf60434659eb20ba2bd547af0bee5e))
* scientific publications ([c28cad9](https://github.com/openfoodfacts/openfoodfacts-web/commit/c28cad959f3ccc36ed1f6740e6a2daf811bd1c8e))


### Bug Fixes

* developers ([356b72e](https://github.com/openfoodfacts/openfoodfacts-web/commit/356b72e217344bc36ab256d0cac0f1a393410127))
* facets, obsolete links and more ([#962](https://github.com/openfoodfacts/openfoodfacts-web/issues/962)) ([59ed04e](https://github.com/openfoodfacts/openfoodfacts-web/commit/59ed04e43577f1feca43214371ccfbfb941fa79a))
* fixes for the Playstore ([#955](https://github.com/openfoodfacts/openfoodfacts-web/issues/955)) ([4c7d412](https://github.com/openfoodfacts/openfoodfacts-web/commit/4c7d4125d94832cdfd9e02190ddc91a22b9a60ae))
* improve the Licence user journey ([#957](https://github.com/openfoodfacts/openfoodfacts-web/issues/957)) ([360508d](https://github.com/openfoodfacts/openfoodfacts-web/commit/360508dcdde9076ad7964830df98e6d19e0173ee))
* permissions for check_includes.yml ([#964](https://github.com/openfoodfacts/openfoodfacts-web/issues/964)) ([a68c9f6](https://github.com/openfoodfacts/openfoodfacts-web/commit/a68c9f6efdc4209945328d53d768a3ef9d541525))
* permissions for crowdin-per-language.yml ([#970](https://github.com/openfoodfacts/openfoodfacts-web/issues/970)) ([e54763d](https://github.com/openfoodfacts/openfoodfacts-web/commit/e54763db00e783021c9766bb3e6305106a8ce02b))
* permissions for crowdin-split.yml ([#966](https://github.com/openfoodfacts/openfoodfacts-web/issues/966)) ([568ac2f](https://github.com/openfoodfacts/openfoodfacts-web/commit/568ac2f0a04fed96278136f97d309dbb3ede86ab))
* permissions for crowdin.yml ([#965](https://github.com/openfoodfacts/openfoodfacts-web/issues/965)) ([71b9075](https://github.com/openfoodfacts/openfoodfacts-web/commit/71b90753929d93e6aa3fc92317eeec9e2ac3d980))
* permissions for merge-conflict-autolabel.yml ([#968](https://github.com/openfoodfacts/openfoodfacts-web/issues/968)) ([bf3ee39](https://github.com/openfoodfacts/openfoodfacts-web/commit/bf3ee3914b6878c07b7f5a466b79679941377890))
* **press:** repair broken includes, modernize logos, and restore app screenshots across translations ([dbf931b](https://github.com/openfoodfacts/openfoodfacts-web/commit/dbf931b090a924a27055173d08ffb79432761677))
* reuses updates ([1c96914](https://github.com/openfoodfacts/openfoodfacts-web/commit/1c96914b40dc34ce01c64943b02e2475449102b8))
* Update app promo text and ratings in HTML ([f371221](https://github.com/openfoodfacts/openfoodfacts-web/commit/f3712218badecd38467866e614a48b7c2914a505))
* Update Green-Score rating and download statistics ([3a8597f](https://github.com/openfoodfacts/openfoodfacts-web/commit/3a8597f708ef203d8833398a718c97984181c79b))
* Update open-food-facts-mobile-app.html ([108f02a](https://github.com/openfoodfacts/openfoodfacts-web/commit/108f02a30e5aa1ac2838184198a5922defa78b5e))
* Update open-food-facts-mobile-app.html ([2bbe076](https://github.com/openfoodfacts/openfoodfacts-web/commit/2bbe0763b883c061cc0d694b65ffe99874d66ff6))
* Update open-food-facts-mobile-app.html ([3402c5a](https://github.com/openfoodfacts/openfoodfacts-web/commit/3402c5ad0a81042cdcae863146501c38c1f3bde7))
* Update open-pet-food-facts-mobile-app.html ([6b40c68](https://github.com/openfoodfacts/openfoodfacts-web/commit/6b40c685722e07388eaaeba587e2c58098e3c814))
* Update open-products-facts-mobile-app.html ([a71cde5](https://github.com/openfoodfacts/openfoodfacts-web/commit/a71cde53956d7cb709c10bc7ce62368f9ebb7a61))

## [1.4.1](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.4.0...v1.4.1) (2026-08-14)


### Bug Fixes

* utm_medium typo in the English content pages ([#937](https://github.com/openfoodfacts/openfoodfacts-web/issues/937)) ([73d1aac](https://github.com/openfoodfacts/openfoodfacts-web/commit/73d1aac1f27398f4a67c1f8783490addb40d1018))

## [1.1.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.0.0...v1.1.0) (2026-06-23)


### Features

* [#719](https://github.com/openfoodfacts/openfoodfacts-web/issues/719) - Replaced .net with .org ([#836](https://github.com/openfoodfacts/openfoodfacts-web/issues/836)) ([cc0fa2c](https://github.com/openfoodfacts/openfoodfacts-web/commit/cc0fa2ccd8603bf892f82a68b9ba7c82e0db10de))
* Add call-to-action to join community ([#795](https://github.com/openfoodfacts/openfoodfacts-web/issues/795)) ([cf1537f](https://github.com/openfoodfacts/openfoodfacts-web/commit/cf1537f0b8b402d78809fd494faccb18e4b33649))
* Add NOVA groups knowledge panels for food processing classification ([#807](https://github.com/openfoodfacts/openfoodfacts-web/issues/807)) ([b0b7f8f](https://github.com/openfoodfacts/openfoodfacts-web/commit/b0b7f8f988634a46f506aafe40bacae996633fcc))
* Add Parquet format to data page ([#629](https://github.com/openfoodfacts/openfoodfacts-web/issues/629)) ([5d3c100](https://github.com/openfoodfacts/openfoodfacts-web/commit/5d3c10004ab0827b76492778abb29c0a79384578))
* add-new-social-networks to who-we-are.html ([#638](https://github.com/openfoodfacts/openfoodfacts-web/issues/638)) ([51f0f1f](https://github.com/openfoodfacts/openfoodfacts-web/commit/51f0f1fca654e82fb347f019f4608ed1e4947d7c))
* Added js script to calculate and send page height dynamically ([#748](https://github.com/openfoodfacts/openfoodfacts-web/issues/748)) ([dd44600](https://github.com/openfoodfacts/openfoodfacts-web/commit/dd446002fe8b53952bf4509a2e306f356114c86b))
* Cherry pick French Update new-nutriscore.html ([de10bd8](https://github.com/openfoodfacts/openfoodfacts-web/commit/de10bd8f99177cd1d6acdc827cc5c389fa9f2867))
* Cosmetic index ([#733](https://github.com/openfoodfacts/openfoodfacts-web/issues/733)) ([547fbeb](https://github.com/openfoodfacts/openfoodfacts-web/commit/547fbeb4d09c17e70b5782f66d8c6617b6937274))
* Create 1 sample "Ingredients" knowledge panels for Open Beauty Facts ([#660](https://github.com/openfoodfacts/openfoodfacts-web/issues/660)) ([8e6f6ef](https://github.com/openfoodfacts/openfoodfacts-web/commit/8e6f6ef6edf6e329012f73ab1ba0d5660f744a40))
* Create a new include with the features from the app press release ([#441](https://github.com/openfoodfacts/openfoodfacts-web/issues/441)) ([f878c87](https://github.com/openfoodfacts/openfoodfacts-web/commit/f878c87e19c07a91ed7fd4e6df44151565c7ac97))
* Create logo-opf.html ([5174ce5](https://github.com/openfoodfacts/openfoodfacts-web/commit/5174ce55f202632a04db70050209760d99836e04))
* Create logo-opff.html ([c995b83](https://github.com/openfoodfacts/openfoodfacts-web/commit/c995b83ba49a480aaf51dcb931c3fbad4f35c7d7))
* Create nutriscore-new-formula-presskit.html ([#551](https://github.com/openfoodfacts/openfoodfacts-web/issues/551)) ([0692a3a](https://github.com/openfoodfacts/openfoodfacts-web/commit/0692a3ab277dc1f0a4dcc3c61a40df3903c60119))
* Create PAGELIST.md ([05ed81e](https://github.com/openfoodfacts/openfoodfacts-web/commit/05ed81eda3bd5f9f57edc78a8aece842a58a8704))
* Create presskit-nutriscore-logos-de.html ([d476501](https://github.com/openfoodfacts/openfoodfacts-web/commit/d47650103fffc46e337a62d24103db26e684fe5d))
* Create presskit-nutriscore-logos-en.html ([c10913d](https://github.com/openfoodfacts/openfoodfacts-web/commit/c10913dbce30a6573a35b7aaf5c02cbba73675c6))
* Create presskit-nutriscore-logos-fr.html ([acfa248](https://github.com/openfoodfacts/openfoodfacts-web/commit/acfa24805887a348f8119a0c01308462784c0d3f))
* Create prompts.txt for knowledge panels draft generation ([#688](https://github.com/openfoodfacts/openfoodfacts-web/issues/688)) ([6038080](https://github.com/openfoodfacts/openfoodfacts-web/commit/60380800e23a839b06448b0ef52e4cbc098285a0))
* Create sample "Category" knowledge panels for Open Beauty Facts ([#661](https://github.com/openfoodfacts/openfoodfacts-web/issues/661)) ([cd04746](https://github.com/openfoodfacts/openfoodfacts-web/commit/cd04746ac3e3c141614d35b464ea3c48e54c6879))
* Create sample "Category" knowledge panels for Open Food Facts (en:easter eggs) ([#698](https://github.com/openfoodfacts/openfoodfacts-web/issues/698)) ([836b05d](https://github.com/openfoodfacts/openfoodfacts-web/commit/836b05dc66723dca36cb53e6bb0d2ebadfd0edb2))
* Create sample "Category" knowledge panels for Open Products Facts ([#663](https://github.com/openfoodfacts/openfoodfacts-web/issues/663)) ([30b6607](https://github.com/openfoodfacts/openfoodfacts-web/commit/30b6607ce3d5dad8c24c67bb9756f378e11c1890))
* Create sample "Ingredients" knowledge panels for Open Pet Food Facts ([#664](https://github.com/openfoodfacts/openfoodfacts-web/issues/664)) ([be38f19](https://github.com/openfoodfacts/openfoodfacts-web/commit/be38f1979b309f80e6de194050a8ad6218fd2eda))
* Create sample "Labels" knowledge panels for Open Food Facts ([#622](https://github.com/openfoodfacts/openfoodfacts-web/issues/622)) ([b9f329c](https://github.com/openfoodfacts/openfoodfacts-web/commit/b9f329c240c2c3e8dee29325c2e9d2934351f231))
* discover-cleanup-obf ([#611](https://github.com/openfoodfacts/openfoodfacts-web/issues/611)) ([e2d7458](https://github.com/openfoodfacts/openfoodfacts-web/commit/e2d745892ffb64d7d927c9206909fe5c4b865d15))
* fix knowledge panel outputs ([#754](https://github.com/openfoodfacts/openfoodfacts-web/issues/754)) ([2c5d991](https://github.com/openfoodfacts/openfoodfacts-web/commit/2c5d991d911585e3502e7eff8c30a3d8cc01453c))
* force release after green score pages merge ([#668](https://github.com/openfoodfacts/openfoodfacts-web/issues/668)) ([c1fa119](https://github.com/openfoodfacts/openfoodfacts-web/commit/c1fa119eced0481f84da478578d7845beeb3b002))
* Getting nutriscore-v2.html ready for release in France ([#643](https://github.com/openfoodfacts/openfoodfacts-web/issues/643)) ([1d83ad0](https://github.com/openfoodfacts/openfoodfacts-web/commit/1d83ad03ca513794a97254cffa04d2b5facfca28))
* Ingredient kickstart ([28cdfdd](https://github.com/openfoodfacts/openfoodfacts-web/commit/28cdfdd429f76f8fd7a04d66046b0feb1fe1b78a))
* Knowledge panels translations ([#738](https://github.com/openfoodfacts/openfoodfacts-web/issues/738)) ([a01663d](https://github.com/openfoodfacts/openfoodfacts-web/commit/a01663dbc80638c8b48a9c41e851c72c071ba127))
* Knowledge panels translations ([#741](https://github.com/openfoodfacts/openfoodfacts-web/issues/741)) ([00ef613](https://github.com/openfoodfacts/openfoodfacts-web/commit/00ef6135f37dc351192a8a247e0d351743aec6b8))
* Knowledge panels translations ([#742](https://github.com/openfoodfacts/openfoodfacts-web/issues/742)) ([5564ac4](https://github.com/openfoodfacts/openfoodfacts-web/commit/5564ac4550de742a53ac7ceb4f8d5fd2a70b3fbd))
* Knowledge panels translations ([#745](https://github.com/openfoodfacts/openfoodfacts-web/issues/745)) ([636fd0c](https://github.com/openfoodfacts/openfoodfacts-web/commit/636fd0c77d189a4c2d7773459bbe2be4c01dec09))
* Knowledge panels translations ([#746](https://github.com/openfoodfacts/openfoodfacts-web/issues/746)) ([e6cc764](https://github.com/openfoodfacts/openfoodfacts-web/commit/e6cc764f32a91fa4985cfa70123884cbcc79281b))
* Knowledge panels translations ([#752](https://github.com/openfoodfacts/openfoodfacts-web/issues/752)) ([b58975f](https://github.com/openfoodfacts/openfoodfacts-web/commit/b58975faa230f067ed3a8174348ff3ceee18fdab))
* Knowledge panels translations ([#757](https://github.com/openfoodfacts/openfoodfacts-web/issues/757)) ([7ccfde3](https://github.com/openfoodfacts/openfoodfacts-web/commit/7ccfde317b1f6c1d86da97deff387e2cae14e8a9))
* Knowledge panels translations ([#760](https://github.com/openfoodfacts/openfoodfacts-web/issues/760)) ([85372eb](https://github.com/openfoodfacts/openfoodfacts-web/commit/85372ebd24899f8b85fa057148af4e824e05baad))
* Knowledge panels translations ([#762](https://github.com/openfoodfacts/openfoodfacts-web/issues/762)) ([a303728](https://github.com/openfoodfacts/openfoodfacts-web/commit/a303728350e1adf55d352f4dcaf272e0a3523415))
* Knowledge panels translations ([#792](https://github.com/openfoodfacts/openfoodfacts-web/issues/792)) ([9617bcc](https://github.com/openfoodfacts/openfoodfacts-web/commit/9617bcc08c796093b4f9e3bb9bb991317ff12120))
* Knowledge panels translations ([#808](https://github.com/openfoodfacts/openfoodfacts-web/issues/808)) ([80232a7](https://github.com/openfoodfacts/openfoodfacts-web/commit/80232a73195dd2d75483cbdc7477e0207e244739))
* Knowledge panels translations ([#816](https://github.com/openfoodfacts/openfoodfacts-web/issues/816)) ([1c5a2e1](https://github.com/openfoodfacts/openfoodfacts-web/commit/1c5a2e19412fb6ec5888f6e3702fe783faa99f5b))
* Knowledge panels translations ([#860](https://github.com/openfoodfacts/openfoodfacts-web/issues/860)) ([48aa100](https://github.com/openfoodfacts/openfoodfacts-web/commit/48aa100d39b8a4a871b50b3302cba42aab773999))
* Knowledge panels translations ([#876](https://github.com/openfoodfacts/openfoodfacts-web/issues/876)) ([ad1ea1a](https://github.com/openfoodfacts/openfoodfacts-web/commit/ad1ea1aeadd3fec45ef80e0aa72259d2e6624a4b))
* Knowledge panels translations ([#879](https://github.com/openfoodfacts/openfoodfacts-web/issues/879)) ([700833e](https://github.com/openfoodfacts/openfoodfacts-web/commit/700833ed280b069d9bab06807b238a30e974d23c))
* Knowledge panels translations ([#880](https://github.com/openfoodfacts/openfoodfacts-web/issues/880)) ([8e56dc0](https://github.com/openfoodfacts/openfoodfacts-web/commit/8e56dc0da31cb39a07ad9ab44eb2360b48d920bf))
* Modernize OPF mobile app page with environmental impact emphasis ([#823](https://github.com/openfoodfacts/openfoodfacts-web/issues/823)) ([aac72b1](https://github.com/openfoodfacts/openfoodfacts-web/commit/aac72b18ef584062c2fb9ebcad6167e0804ca88b))
* new index.html for Open Products Facts ([#734](https://github.com/openfoodfacts/openfoodfacts-web/issues/734)) ([a997706](https://github.com/openfoodfacts/openfoodfacts-web/commit/a9977064dacab7b87137c47e318e6e16cf45677f))
* Nutrients knowledge panel kickstart ([#624](https://github.com/openfoodfacts/openfoodfacts-web/issues/624)) ([aa295de](https://github.com/openfoodfacts/openfoodfacts-web/commit/aa295decdb1f850037109d75c6e2a005a9d4286c))
* Parquet for Open Beauty Facts ([#673](https://github.com/openfoodfacts/openfoodfacts-web/issues/673)) ([bd38b49](https://github.com/openfoodfacts/openfoodfacts-web/commit/bd38b49d079a69c29b2949543ec8f66d3c64cc7c))
* preserve history of the mobile app fragment ([#462](https://github.com/openfoodfacts/openfoodfacts-web/issues/462)) ([1aafb12](https://github.com/openfoodfacts/openfoodfacts-web/commit/1aafb126cf38d66c3bca7c00585475dfeafd8425))
* revise 'Who We Are' page content and contact info ([ece9eb8](https://github.com/openfoodfacts/openfoodfacts-web/commit/ece9eb8886fac8ce5c2d49e06590b53c0c9ce6eb))
* small update on privacy policy ([#921](https://github.com/openfoodfacts/openfoodfacts-web/issues/921)) ([c83d09b](https://github.com/openfoodfacts/openfoodfacts-web/commit/c83d09b5d467b7b135729e676fae5e3270c8ab57))
* store test with Spar ([#758](https://github.com/openfoodfacts/openfoodfacts-web/issues/758)) ([af578de](https://github.com/openfoodfacts/openfoodfacts-web/commit/af578defa82e00a47c874b1da1295f4cbfb1edfc))
* Update build_html.py generation script for multi-project ([#681](https://github.com/openfoodfacts/openfoodfacts-web/issues/681)) ([450a478](https://github.com/openfoodfacts/openfoodfacts-web/commit/450a4787bf3a85777534aa0bc68f3655455f3223))
* Update contribute.html ([dee2043](https://github.com/openfoodfacts/openfoodfacts-web/commit/dee204374e289d7352da546c889d58366922be5d))
* Update discover.html ([af2d754](https://github.com/openfoodfacts/openfoodfacts-web/commit/af2d754726a4a86ff5b2aaf2a055b235756d2f25))
* Update follow-open-food-facts.html ([#639](https://github.com/openfoodfacts/openfoodfacts-web/issues/639)) ([c9fea34](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9fea345e304a1604ff71b45c0d20199801edd45))
* Update logo-obf.html ([feb9b43](https://github.com/openfoodfacts/openfoodfacts-web/commit/feb9b4324ac303e6c2535ce23ce510cf0f6290f9))
* Update new-nutriscore.html ([da28dfc](https://github.com/openfoodfacts/openfoodfacts-web/commit/da28dfcb9d1d984b59306b978217090bd51411ca))
* Update new-nutriscore.html ([87830bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/87830bb9f984d8c3239564e51c68244b8a64cd3f))
* Update new-nutriscore.html ([1988f32](https://github.com/openfoodfacts/openfoodfacts-web/commit/1988f324dd0548d3282e436a243b8c3384e5f6ae))
* Update open-beauty-facts-mobile-app.html ([#655](https://github.com/openfoodfacts/openfoodfacts-web/issues/655)) ([a3a743b](https://github.com/openfoodfacts/openfoodfacts-web/commit/a3a743bb1bcaf5223475b73b0474d2cef3082b6c))
* Update open-food-facts-mobile-app.html ([#743](https://github.com/openfoodfacts/openfoodfacts-web/issues/743)) ([8fe633b](https://github.com/openfoodfacts/openfoodfacts-web/commit/8fe633b4e39043059c936b1668d791b9f2fa8b3a))
* Update partners page with new partners (NGI Search, DRG4Food, AIC/DINUM, DIVINFOOD) [#571](https://github.com/openfoodfacts/openfoodfacts-web/issues/571) ([#865](https://github.com/openfoodfacts/openfoodfacts-web/issues/865)) ([ebf78ba](https://github.com/openfoodfacts/openfoodfacts-web/commit/ebf78ba76b59d8bb82fc841a522bbc28c77ca094))
* update Pet food index ([#735](https://github.com/openfoodfacts/openfoodfacts-web/issues/735)) ([aa38bff](https://github.com/openfoodfacts/openfoodfacts-web/commit/aa38bff92fa63cad836688030276c3a95dd0137d))
* Update presskit_en_UK_selection.html ([f474508](https://github.com/openfoodfacts/openfoodfacts-web/commit/f474508d7a6a91d52603105b5e5cd4f07f4a6cfd))
* Update presskit_en_UK_selection.html ([c73fe7d](https://github.com/openfoodfacts/openfoodfacts-web/commit/c73fe7d44136d5d96ee8be5c8963cd02b0a04a2c))
* Update presskit.html ([5231f94](https://github.com/openfoodfacts/openfoodfacts-web/commit/5231f942b18fb0308277fcfaad02e6c4ff5fa2e0))
* Update science.html with new scientific resources ([db46b7d](https://github.com/openfoodfacts/openfoodfacts-web/commit/db46b7dcb2faedb592c284292aa60eae5b475494))


### Bug Fixes

* Add homepage greeter for discovery and contribution ([cce37cd](https://github.com/openfoodfacts/openfoodfacts-web/commit/cce37cd40878917fe628d712f781a8b7a19daeaf))
* add logos for medias ([386bd14](https://github.com/openfoodfacts/openfoodfacts-web/commit/386bd14d29e5ec58cd6ed32db7df138ab1e18729))
* bad email ([#922](https://github.com/openfoodfacts/openfoodfacts-web/issues/922)) ([ee32d9b](https://github.com/openfoodfacts/openfoodfacts-web/commit/ee32d9ba706e3209b9b0f25e060a2f0dd18af6ae))
* bad translations ([#924](https://github.com/openfoodfacts/openfoodfacts-web/issues/924)) ([b6270c8](https://github.com/openfoodfacts/openfoodfacts-web/commit/b6270c823ab03dd0790dbcd53b0f6f6fbcdfec8c))
* bad translations ([#925](https://github.com/openfoodfacts/openfoodfacts-web/issues/925)) ([ea4ba58](https://github.com/openfoodfacts/openfoodfacts-web/commit/ea4ba586adae22870a63a56474bf083b66c79042))
* broken text center alignment on page 2 of pro platform ([#781](https://github.com/openfoodfacts/openfoodfacts-web/issues/781)) ([712f66d](https://github.com/openfoodfacts/openfoodfacts-web/commit/712f66dcf6e05b360dd897200778cc3e01b8433b))
* clean up data page HTML structure ([#883](https://github.com/openfoodfacts/openfoodfacts-web/issues/883)) ([#883](https://github.com/openfoodfacts/openfoodfacts-web/issues/883)) ([37d674f](https://github.com/openfoodfacts/openfoodfacts-web/commit/37d674f793d941e2e5164a08063b14d9cb23be3c)), closes [#776](https://github.com/openfoodfacts/openfoodfacts-web/issues/776)
* Create presskit-nutriscore-logos-lu.html ([e9f5312](https://github.com/openfoodfacts/openfoodfacts-web/commit/e9f53122a68dfab69c6b8a17fd8ce329c9568240))
* Create presskit-nutriscore-logos-nl.html ([6608de4](https://github.com/openfoodfacts/openfoodfacts-web/commit/6608de43dd8f1ec0d9d8928bbfec0a34ce89d128))
* Fix broken pages in multiple languages ([#773](https://github.com/openfoodfacts/openfoodfacts-web/issues/773)) ([6365aa5](https://github.com/openfoodfacts/openfoodfacts-web/commit/6365aa58f4fc11a8b354a9751c5b9608552d7e4e))
* fix knowledge panel content building ([#626](https://github.com/openfoodfacts/openfoodfacts-web/issues/626)) ([bdf85d8](https://github.com/openfoodfacts/openfoodfacts-web/commit/bdf85d84d064d02e42c7513e5a2e09a126061014))
* fix truncated text issue in nova.html ([#864](https://github.com/openfoodfacts/openfoodfacts-web/issues/864)) ([918a37b](https://github.com/openfoodfacts/openfoodfacts-web/commit/918a37b870099dd9833eefd3f0184253736a61c9))
* for 5 code quality findings ([#917](https://github.com/openfoodfacts/openfoodfacts-web/issues/917)) ([a9d941c](https://github.com/openfoodfacts/openfoodfacts-web/commit/a9d941c75c0eb4539db82cbc525d881a84288bb1))
* for 5 code quality findings ([#918](https://github.com/openfoodfacts/openfoodfacts-web/issues/918)) ([441061c](https://github.com/openfoodfacts/openfoodfacts-web/commit/441061c1d5713f4156a64fab7538bc2515912494))
* Glow up of the Pro Platform index ([5497095](https://github.com/openfoodfacts/openfoodfacts-web/commit/549709589f5ee045e9ff5908f94c1fc4b420ba48))
* green-score-fix-for-app ([#675](https://github.com/openfoodfacts/openfoodfacts-web/issues/675)) ([24543fe](https://github.com/openfoodfacts/openfoodfacts-web/commit/24543fe41b6c943a3fbfc321cd158a03e9c7deac))
* image URLs for DRG4Food and French Republic ([76f1e91](https://github.com/openfoodfacts/openfoodfacts-web/commit/76f1e91059a1b6d0601e10a5263230a927aa79a7))
* improve mediashowcase ([de90350](https://github.com/openfoodfacts/openfoodfacts-web/commit/de90350166a86118c2c56a277814a5733a713a93))
* index pro improvements - Update Eco-Score references to Green-Sc… ([#817](https://github.com/openfoodfacts/openfoodfacts-web/issues/817)) ([e1a24d5](https://github.com/openfoodfacts/openfoodfacts-web/commit/e1a24d5eeb88cdb1be51d76a6e0a75bcca68bf0a))
* index pro improvements - Update Eco-Score references to Green-Score ([e1a24d5](https://github.com/openfoodfacts/openfoodfacts-web/commit/e1a24d5eeb88cdb1be51d76a6e0a75bcca68bf0a))
* ingredients content yaml fix ([eff75ad](https://github.com/openfoodfacts/openfoodfacts-web/commit/eff75ad26e96534d0961ebab4a3a37127b4e4cc2))
* ingredients content yaml fix ([ca995cd](https://github.com/openfoodfacts/openfoodfacts-web/commit/ca995cd38f2a30012cbdd85fab7cb530edb4ef1c))
* Knowledge Panels catchall ([#709](https://github.com/openfoodfacts/openfoodfacts-web/issues/709)) ([872b054](https://github.com/openfoodfacts/openfoodfacts-web/commit/872b05471951a822be0d594ec7c7db6b8f26389b))
* language independant URLs for group-3-ingredients.html ([45d11c1](https://github.com/openfoodfacts/openfoodfacts-web/commit/45d11c199c9c78869ac864f65302c1dc2f555375))
* language independant URLs for group-4-ingredients.html ([2f05def](https://github.com/openfoodfacts/openfoodfacts-web/commit/2f05def1b456acf8c2c3118d228b365c103d28d1))
* Make all links to create an account consistent ([#914](https://github.com/openfoodfacts/openfoodfacts-web/issues/914)) ([73a7b50](https://github.com/openfoodfacts/openfoodfacts-web/commit/73a7b502cce2f110a8bb581e93c18e77ae311c91))
* missing link in australian english (unused) ([#928](https://github.com/openfoodfacts/openfoodfacts-web/issues/928)) ([d451a61](https://github.com/openfoodfacts/openfoodfacts-web/commit/d451a617a3cb793272e74d7ce32422262a5ec584))
* new facets urls for group-4-ingredients.html ([1bb5cba](https://github.com/openfoodfacts/openfoodfacts-web/commit/1bb5cba1a8291ac1c5fe206c9a1ab107d1d0a410))
* nutriscore page image size and other fixes ([#652](https://github.com/openfoodfacts/openfoodfacts-web/issues/652)) ([0935143](https://github.com/openfoodfacts/openfoodfacts-web/commit/0935143865716704b1abb84a1070fcfe2eae7140))
* only build HTML pages for knowledge panels on main ([#756](https://github.com/openfoodfacts/openfoodfacts-web/issues/756)) ([0afc459](https://github.com/openfoodfacts/openfoodfacts-web/commit/0afc459028e3cf87fc7a96398dedc3ce511b1c1a))
* OPFF data page ([#686](https://github.com/openfoodfacts/openfoodfacts-web/issues/686)) ([a24a9d2](https://github.com/openfoodfacts/openfoodfacts-web/commit/a24a9d27774d8ffa64c11f54f2097be647bd2f97))
* Potential fixes for 2 code quality findings ([#897](https://github.com/openfoodfacts/openfoodfacts-web/issues/897)) ([0f4667c](https://github.com/openfoodfacts/openfoodfacts-web/commit/0f4667c145c2f74dec7a3b51ae4819d8ef14656f))
* Potential fixes for 2 code quality findings ([#907](https://github.com/openfoodfacts/openfoodfacts-web/issues/907)) ([ed1141b](https://github.com/openfoodfacts/openfoodfacts-web/commit/ed1141b957734299bc68ec17da3b31b641a411e6))
* Potential fixes for 2 code quality findings ([#910](https://github.com/openfoodfacts/openfoodfacts-web/issues/910)) ([ab584ee](https://github.com/openfoodfacts/openfoodfacts-web/commit/ab584ee1c9fbb49473f0cae171c19916017e2a4c))
* Potential fixes for 4 code quality findings ([#909](https://github.com/openfoodfacts/openfoodfacts-web/issues/909)) ([a85f2a1](https://github.com/openfoodfacts/openfoodfacts-web/commit/a85f2a19da470b5ef202c36e2b909dff49306af3))
* Refactor ingredient keys to use hyphens ([e666f3f](https://github.com/openfoodfacts/openfoodfacts-web/commit/e666f3f4f17dff71b94be1133c7eec9726202bc2))
* Refactor NOVA food classification entries in YAML ([0d7dce6](https://github.com/openfoodfacts/openfoodfacts-web/commit/0d7dce6fcff4df8e816f3c95ab99e7df67b07778))
* Remove CODEOWNERS entry for French language ([8658047](https://github.com/openfoodfacts/openfoodfacts-web/commit/8658047722d6607aaebcc15d184636cd87646f81))
* remove invalid references to .net ([#891](https://github.com/openfoodfacts/openfoodfacts-web/issues/891)) ([dda3708](https://github.com/openfoodfacts/openfoodfacts-web/commit/dda3708b17063686e027c53c7164749e03b205d0))
* remove uservoice links ([#637](https://github.com/openfoodfacts/openfoodfacts-web/issues/637)) ([939b0a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/939b0a63ff06b97d0f34de71ced8ef417d7f05ba))
* Rename 'sun-creams' to 'sunscreen' in YAML ([49aaac4](https://github.com/openfoodfacts/openfoodfacts-web/commit/49aaac48877b7f6a44ba349bf97858575f740ff4))
* Rename HTML file for clarity on food processing ([150ae77](https://github.com/openfoodfacts/openfoodfacts-web/commit/150ae77a828af830d32c01498b20f64fb9263f14))
* Rename HTML file for processed culinary ingredients ([0edba95](https://github.com/openfoodfacts/openfoodfacts-web/commit/0edba95f60c52238c418fdfc4177f08af6b38a78))
* Rename HTML file for processed foods ([b95c203](https://github.com/openfoodfacts/openfoodfacts-web/commit/b95c2030a576782c413471eeb3179b6afd61858b))
* Rename index.MD to INDEX.md ([c352b31](https://github.com/openfoodfacts/openfoodfacts-web/commit/c352b31cbf8d47cb373174a293702c35cb1cdba2))
* Rename logo.html to logo-off.html ([308eb11](https://github.com/openfoodfacts/openfoodfacts-web/commit/308eb115005ed8f8fddbe7799be8e92af0767e54))
* Rename world-en.yml to world-en.yml ([b459749](https://github.com/openfoodfacts/openfoodfacts-web/commit/b459749929a823cd9c6b2d91e5b21ff800311d15))
* Rename world-en.yml to world-en.yml ([0c22005](https://github.com/openfoodfacts/openfoodfacts-web/commit/0c22005655fbdf42994b9acf8c2e8124df56c961))
* Rename world-en.yml to world-en.yml ([296d0b6](https://github.com/openfoodfacts/openfoodfacts-web/commit/296d0b67ba9363db332a4b4dca899cb4f4e3aae7))
* replace obsolete category URLs with facets ([#868](https://github.com/openfoodfacts/openfoodfacts-web/issues/868)) ([b935a0d](https://github.com/openfoodfacts/openfoodfacts-web/commit/b935a0d0b2309ba5613412bf4a4c51eba370ac08)), closes [#710](https://github.com/openfoodfacts/openfoodfacts-web/issues/710)
* test Update data.html ([79f8e1b](https://github.com/openfoodfacts/openfoodfacts-web/commit/79f8e1bf5e1eb066a04d69cb4f7cdcc4f4f781a0))
* Turkish index mixup with OPFF ([deca815](https://github.com/openfoodfacts/openfoodfacts-web/commit/deca8152eceb8ee4a130aa20ba42c1ba62b3c72f))
* typos ([#926](https://github.com/openfoodfacts/openfoodfacts-web/issues/926)) ([89fe7ca](https://github.com/openfoodfacts/openfoodfacts-web/commit/89fe7ca85a07339e4988fba3533fdbf9f32e4f84))
* typos ([#927](https://github.com/openfoodfacts/openfoodfacts-web/issues/927)) ([b3da5ed](https://github.com/openfoodfacts/openfoodfacts-web/commit/b3da5edb01ea8baeb3044bc298249a149ae7ec22))
* typos ([#930](https://github.com/openfoodfacts/openfoodfacts-web/issues/930)) ([1fd7897](https://github.com/openfoodfacts/openfoodfacts-web/commit/1fd78971de2e5ddbabe27334c35935fff7b7c5c7))
* typos and grammar errors in English content pages ([#799](https://github.com/openfoodfacts/openfoodfacts-web/issues/799)) ([5c4a372](https://github.com/openfoodfacts/openfoodfacts-web/commit/5c4a37212fb10ca0bfe0c27f550c14e2400b449b))
* typos in FAQ (en_AU) ([#929](https://github.com/openfoodfacts/openfoodfacts-web/issues/929)) ([9d2bd6c](https://github.com/openfoodfacts/openfoodfacts-web/commit/9d2bd6c03dc2d4764f245c61230343c7532c1250))
* typos in the French Green-Score documentation ([#797](https://github.com/openfoodfacts/openfoodfacts-web/issues/797)) ([9663b17](https://github.com/openfoodfacts/openfoodfacts-web/commit/9663b17cddb28cec21b4a10e0c6b0e035bb5c872))
* Update 'Open Pet Food Facts' to 'Open Food Facts' ([3e49a5f](https://github.com/openfoodfacts/openfoodfacts-web/commit/3e49a5f8a3be83300127a4131ee42912f582e09d))
* Update 2019-roadmap.html ([f102f2d](https://github.com/openfoodfacts/openfoodfacts-web/commit/f102f2dca101cacccfad25c927e5097cd32c3e6a))
* Update API documentation repository link in data.html ([e5d2e55](https://github.com/openfoodfacts/openfoodfacts-web/commit/e5d2e551b1fbccaaab815f9251ce32bac4dddb72))
* Update build-additives.yml ([7af8d25](https://github.com/openfoodfacts/openfoodfacts-web/commit/7af8d2566f88123cac59f2ad452d7d7c775331ef))
* Update contact.html ([03ed426](https://github.com/openfoodfacts/openfoodfacts-web/commit/03ed42608b0e6c8a1bccbfe7c135f9248fb06894))
* Update contacts.html ([964403c](https://github.com/openfoodfacts/openfoodfacts-web/commit/964403c7f9a2cc32ab68c2b2b04a2e0c93ec0b3f))
* Update contribute-to-open-food-facts-by-playing.html ([3667535](https://github.com/openfoodfacts/openfoodfacts-web/commit/3667535597dfd4098b315c39c0620fabb527c9a6))
* Update contribute-to-open-food-facts-by-playing.html ([4526495](https://github.com/openfoodfacts/openfoodfacts-web/commit/4526495b2a62330a6e6a2a93d7d5d19c3a1d70d5))
* Update contribute-to-open-food-facts-by-playing.html ([0acb5c7](https://github.com/openfoodfacts/openfoodfacts-web/commit/0acb5c7d2b8731f13661493ddbbc28e9b82e0793))
* Update contribute-to-open-food-facts-by-playing.html ([2e663db](https://github.com/openfoodfacts/openfoodfacts-web/commit/2e663db1f24e8f8efc328d65da31cedbd1c835a9))
* Update crowdin.yml ([ebf9def](https://github.com/openfoodfacts/openfoodfacts-web/commit/ebf9def83e7bf4f5a19b7e0713fa749b103b3e72))
* Update crowdin.yml ([e1f588c](https://github.com/openfoodfacts/openfoodfacts-web/commit/e1f588c2820db343e20505fd4633db9a74049c43))
* Update data.html ([6e9166f](https://github.com/openfoodfacts/openfoodfacts-web/commit/6e9166fbaa69023bf663f0851eac61e9dee77620))
* Update data.html ([be87e7b](https://github.com/openfoodfacts/openfoodfacts-web/commit/be87e7b6f8f67a5f43d242a1d2d9bd6d5e6b0df4))
* Update data.html with openfoodfacts-js ([#775](https://github.com/openfoodfacts/openfoodfacts-web/issues/775)) ([c592456](https://github.com/openfoodfacts/openfoodfacts-web/commit/c5924563405e179251111fe1ebf551950fd7fa14))
* Update development.html ([41a43c0](https://github.com/openfoodfacts/openfoodfacts-web/commit/41a43c0b54dbfb232d31f11bbaaafe48f2275daf))
* Update development.html ([9db7664](https://github.com/openfoodfacts/openfoodfacts-web/commit/9db7664a7cfa3ba03f6da6c192f1895a7ddf43b0))
* Update discover.html ([dd80a40](https://github.com/openfoodfacts/openfoodfacts-web/commit/dd80a40e8b90b5b3a024e7081fc5fde5919250e0))
* Update discover.html ([ad86918](https://github.com/openfoodfacts/openfoodfacts-web/commit/ad86918f75b73eb177d89cecb83ddec8c8344b41))
* Update follow-open-food-facts.html ([30e6acd](https://github.com/openfoodfacts/openfoodfacts-web/commit/30e6acd54a111dd833bda2a5da00f10e658ac7cb))
* Update google-podcast.html ([c435191](https://github.com/openfoodfacts/openfoodfacts-web/commit/c4351918cc89441c4e0573cccf573aee9357326c))
* Update google-podcast.html ([f32618f](https://github.com/openfoodfacts/openfoodfacts-web/commit/f32618fde398d7c46eabc6ed36800a70e453f4fa))
* Update google-podcast.html ([833d594](https://github.com/openfoodfacts/openfoodfacts-web/commit/833d594a497871bb257fa540d3b8052957b62a4d))
* Update group-2-ingredients.html ([9142ddd](https://github.com/openfoodfacts/openfoodfacts-web/commit/9142dddaf7ff37b018210c2a4bc369b100b1a67e))
* Update group-3-ingredients.html ([89f22f6](https://github.com/openfoodfacts/openfoodfacts-web/commit/89f22f6d16c40ecb92432caade040a2bc5b337c1))
* Update index.html ([6e0a5fa](https://github.com/openfoodfacts/openfoodfacts-web/commit/6e0a5fad5646861bb9c8b3b7a546f3017d0ea19d))
* Update index.html ([72714b6](https://github.com/openfoodfacts/openfoodfacts-web/commit/72714b633259cb66d66467833bad072e37a49273))
* Update index.html ([1523279](https://github.com/openfoodfacts/openfoodfacts-web/commit/1523279a2d4e24236ad924cdcdb2f6ddef7c7ea1))
* Update keyfacts.html ([69db1da](https://github.com/openfoodfacts/openfoodfacts-web/commit/69db1da5c9908e1f7fb3863c06f06f0f13ea2663))
* Update keyfacts.html ([b7a816a](https://github.com/openfoodfacts/openfoodfacts-web/commit/b7a816a2e77beccf8f5109309443fde9cab63b99))
* Update label.yml ([6a6d039](https://github.com/openfoodfacts/openfoodfacts-web/commit/6a6d0390320eb38933c6b3baba7f49d2cb9611d7))
* Update label.yml ([ff50325](https://github.com/openfoodfacts/openfoodfacts-web/commit/ff503250fec2d705d69ea409472612670a1fc902))
* Update labeler.yml ([f475edd](https://github.com/openfoodfacts/openfoodfacts-web/commit/f475eddabd490c3d6a07b54d263663dccbd2b583))
* Update labeler.yml ([529f6b7](https://github.com/openfoodfacts/openfoodfacts-web/commit/529f6b7fb10f8fa2c2ef97f42d5e44fed907314a))
* Update link for Green-Score of prepared meals ([60bd5f7](https://github.com/openfoodfacts/openfoodfacts-web/commit/60bd5f73ffb27c257857286a56ac08284caa7ff8))
* Update links for Eco-Score product comparison ([9c26363](https://github.com/openfoodfacts/openfoodfacts-web/commit/9c26363b2ca784b5ef576d19318aada4011aedf0))
* Update logo links to include 'Open' in French ([0ee5b2d](https://github.com/openfoodfacts/openfoodfacts-web/commit/0ee5b2dcf8f0d0df0adf18be110563513b954782))
* Update logo-obf.html ([f0685f7](https://github.com/openfoodfacts/openfoodfacts-web/commit/f0685f75158334f3654b63dfc8c892c829b34077))
* Update logo-obf.html ([aeed963](https://github.com/openfoodfacts/openfoodfacts-web/commit/aeed9632d288e12e0c703d765ca1f32db5def663))
* Update logo.html ([c9bc44c](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9bc44cb8c85bb6c3fbb062871e2cce0eff3902f))
* Update new-ecoscore-presskit.html ([62e9079](https://github.com/openfoodfacts/openfoodfacts-web/commit/62e9079db0ad439d14cd7d7599989241f8fa1343))
* Update new-ecoscore-presskit.html (Green-Score) ([81980fa](https://github.com/openfoodfacts/openfoodfacts-web/commit/81980fadb08607b800e59d80da41b188da72514e))
* Update new-nutriscore.html ([9a82d94](https://github.com/openfoodfacts/openfoodfacts-web/commit/9a82d942b14f74bee5b5daa2d1bf4d04d982bd06))
* Update new-nutriscore.html ([45d20fd](https://github.com/openfoodfacts/openfoodfacts-web/commit/45d20fdc8b3674645054a3c95a218f933f1d5ae3))
* Update new-nutriscore.html ([fb20727](https://github.com/openfoodfacts/openfoodfacts-web/commit/fb207276a48119667daefa38967311b7c12fe27d))
* Update nova.html ([feb0a87](https://github.com/openfoodfacts/openfoodfacts-web/commit/feb0a873cee885a962c930db3076a405cc293921))
* Update numbers-selected.html ([a0b57af](https://github.com/openfoodfacts/openfoodfacts-web/commit/a0b57af2d7dfd1531d183953a732adb7156e1344))
* Update Nutri-Score image source in HTML ([a02459f](https://github.com/openfoodfacts/openfoodfacts-web/commit/a02459f1ffba79c668193dff1539607480a90fa0))
* Update obf opff opf data ([#885](https://github.com/openfoodfacts/openfoodfacts-web/issues/885)) ([d3b295c](https://github.com/openfoodfacts/openfoodfacts-web/commit/d3b295c54e4e5175a8eae14172a9867069686ffe))
* Update open-beauty-facts-mobile-app.html ([bee7297](https://github.com/openfoodfacts/openfoodfacts-web/commit/bee7297a95effe7463f3db88577cd4abfc332084))
* Update open-food-facts-mobile-app.html with right prices URL ([5e38189](https://github.com/openfoodfacts/openfoodfacts-web/commit/5e38189705a6ee680383240c0669729f1f44fdd9))
* Update open-pet-food-facts-mobile-app.html ([712d70e](https://github.com/openfoodfacts/openfoodfacts-web/commit/712d70e4d15b0ba1cec3d1ee60e57e37eb801050))
* Update partner logos and links in partners.html ([3784708](https://github.com/openfoodfacts/openfoodfacts-web/commit/3784708407a7be6e6c36f978020c7d48431a626d))
* Update Portuguese text in homepage greeter ([b436272](https://github.com/openfoodfacts/openfoodfacts-web/commit/b4362723cad5ff4172abc525d837638f4a45e964))
* Update presskit selection ([1982ed3](https://github.com/openfoodfacts/openfoodfacts-web/commit/1982ed3f33d8aae6ddb664237bf8d653a77d462e))
* Update presskit-ecoscore.html ([4dddf9b](https://github.com/openfoodfacts/openfoodfacts-web/commit/4dddf9b64a0ae3a6069ff7551f7c09b1a3602375))
* Update presskit-nutriscore-logos.html ([9dcf897](https://github.com/openfoodfacts/openfoodfacts-web/commit/9dcf8977bcd76010d16e3d359cd58d3b7e4fa355))
* Update presskit-nutriscore-logos.html ([a9adb67](https://github.com/openfoodfacts/openfoodfacts-web/commit/a9adb6714f0e5773e9bb00911dc75be35d1b1914))
* Update presskit-nutriscore-logos.html ([128f43d](https://github.com/openfoodfacts/openfoodfacts-web/commit/128f43d616fcdf4f7097e01dfb879fae3a6b561c))
* Update presskit-nutriscore-logos.html ([8b00e75](https://github.com/openfoodfacts/openfoodfacts-web/commit/8b00e75427e880b0adba7751d223319144ae87bc))
* Update presskit-nutriscore-logos.html ([37618bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/37618bb5b69250f7ddef749accd0851d73c67ee1))
* Update presskit-nutriscore-logos.html to static ([2bbcdd0](https://github.com/openfoodfacts/openfoodfacts-web/commit/2bbcdd0902348ecc3c694108455b3c410c9fc905))
* Update presskit.html ([4eb4c7c](https://github.com/openfoodfacts/openfoodfacts-web/commit/4eb4c7c0fb076921d23a5a16fe1047c398d8ad17))
* Update presskit.html ([5041c7b](https://github.com/openfoodfacts/openfoodfacts-web/commit/5041c7b93da5d2bd6c14e805f97f0c188af086f1))
* Update presskit.html ([96cbf01](https://github.com/openfoodfacts/openfoodfacts-web/commit/96cbf01c208eee9e73141dc37d3f833e6a89b217))
* Update presskit.html ([f3ed8d8](https://github.com/openfoodfacts/openfoodfacts-web/commit/f3ed8d896aac6aa8e3ea5b492f69c5eaf6d7e641))
* Update presskit.html ([88d095b](https://github.com/openfoodfacts/openfoodfacts-web/commit/88d095b47443c3898638faf5516cb7ef510a5d42))
* Update presskit.html ([e8e534c](https://github.com/openfoodfacts/openfoodfacts-web/commit/e8e534c67b9bca463c311690e97db50c3fa46990))
* Update presskit.html ([c650423](https://github.com/openfoodfacts/openfoodfacts-web/commit/c650423255fd7bc4abdc445a42f03c2fcb4c3345))
* Update presskit.html ([fc9d858](https://github.com/openfoodfacts/openfoodfacts-web/commit/fc9d858b8496f1a7ffed66773f1fa6e308227e88))
* Update presskit.html ([2223569](https://github.com/openfoodfacts/openfoodfacts-web/commit/222356902394ab624e93cb8f24f42eaf4ebbf2df))
* Update presskit.html ([fda1c8a](https://github.com/openfoodfacts/openfoodfacts-web/commit/fda1c8ab990dcf48065c8449ee4e6a216fdbee11))
* Update presskit.html ([65f1fc5](https://github.com/openfoodfacts/openfoodfacts-web/commit/65f1fc5ba7bd49b0a0ed721a0a366de246998946))
* Update product-count.html ([8bbdb0e](https://github.com/openfoodfacts/openfoodfacts-web/commit/8bbdb0e18da8d5f67db4e719657d7798f3e6f230))
* Update revue-de-presse-fr.html ([131165f](https://github.com/openfoodfacts/openfoodfacts-web/commit/131165fca2ca205c50422885c7d2e60ff4637bb9))
* Update science.html ([a5a1005](https://github.com/openfoodfacts/openfoodfacts-web/commit/a5a1005d52fc14418791ef326613a15fbfdd9b66))
* Update science.html ([7ca0dac](https://github.com/openfoodfacts/openfoodfacts-web/commit/7ca0dacfa61728d1e7174acaf697150cd0d2379f))
* Update science.html ([c3ef66c](https://github.com/openfoodfacts/openfoodfacts-web/commit/c3ef66c55a674ac0f0e82cdcd896cd9d71827c1c))
* Update science.html ([7557ed7](https://github.com/openfoodfacts/openfoodfacts-web/commit/7557ed708c1e6d4f9275535bda58a3b5ca9c3594))
* Update science.html ([81a8449](https://github.com/openfoodfacts/openfoodfacts-web/commit/81a844909311c324edc9fdd4ce5b729e0f92a72b))
* Update sendinblue.html ([878d5fa](https://github.com/openfoodfacts/openfoodfacts-web/commit/878d5fa96aa5b32c6581ffa606bae84a4235453d))
* Update sendinblue.html ([21fb3e0](https://github.com/openfoodfacts/openfoodfacts-web/commit/21fb3e07fd0da69b4b8490e345140cac05c46bf1))
* Update sendinblue.html ([7f817ea](https://github.com/openfoodfacts/openfoodfacts-web/commit/7f817eae42f16c8e9795dd464a240bdde3403da9))
* Update sendinblue.html ([608b206](https://github.com/openfoodfacts/openfoodfacts-web/commit/608b206e6527de127360fafb33d4246088502477))
* Update un-sustainable-development-goals.html ([82ef320](https://github.com/openfoodfacts/openfoodfacts-web/commit/82ef320b254e81533b6d3aa75b819a622f0ce9c4))
* Update user guide links ([#771](https://github.com/openfoodfacts/openfoodfacts-web/issues/771)) ([e361425](https://github.com/openfoodfacts/openfoodfacts-web/commit/e3614255be51ce1cb167e756aa8777482f8f4da0))
* Update world-en.yml ([45b05d3](https://github.com/openfoodfacts/openfoodfacts-web/commit/45b05d35d1e63b01c9e9927683580e1cdadba0fe))
* Update world-en.yml ([7d04613](https://github.com/openfoodfacts/openfoodfacts-web/commit/7d046134ea70cdaab7d1ccf6c3e896a6b0865d0e))
* use presskit for /press in French? ([#839](https://github.com/openfoodfacts/openfoodfacts-web/issues/839)) ([74b1ede](https://github.com/openfoodfacts/openfoodfacts-web/commit/74b1ede4dc8516de070f03122ba09a02e027a78d))
* **web:** fix broken openproductsfacts.org link in privacy page ([#859](https://github.com/openfoodfacts/openfoodfacts-web/issues/859)) ([8cd809c](https://github.com/openfoodfacts/openfoodfacts-web/commit/8cd809c34d5b8e41d1adb1e7e10aef733940ffde)), closes [#789](https://github.com/openfoodfacts/openfoodfacts-web/issues/789)

## 1.0.0 (2025-09-06)


### Features

* Add Parquet format to data page ([#629](https://github.com/openfoodfacts/openfoodfacts-web/issues/629)) ([5d3c100](https://github.com/openfoodfacts/openfoodfacts-web/commit/5d3c10004ab0827b76492778abb29c0a79384578))
* add-new-social-networks to who-we-are.html ([#638](https://github.com/openfoodfacts/openfoodfacts-web/issues/638)) ([51f0f1f](https://github.com/openfoodfacts/openfoodfacts-web/commit/51f0f1fca654e82fb347f019f4608ed1e4947d7c))
* Added js script to calculate and send page height dynamically ([#748](https://github.com/openfoodfacts/openfoodfacts-web/issues/748)) ([dd44600](https://github.com/openfoodfacts/openfoodfacts-web/commit/dd446002fe8b53952bf4509a2e306f356114c86b))
* Cherry pick French Update new-nutriscore.html ([de10bd8](https://github.com/openfoodfacts/openfoodfacts-web/commit/de10bd8f99177cd1d6acdc827cc5c389fa9f2867))
* Cosmetic index ([#733](https://github.com/openfoodfacts/openfoodfacts-web/issues/733)) ([547fbeb](https://github.com/openfoodfacts/openfoodfacts-web/commit/547fbeb4d09c17e70b5782f66d8c6617b6937274))
* Create 1 sample "Ingredients" knowledge panels for Open Beauty Facts ([#660](https://github.com/openfoodfacts/openfoodfacts-web/issues/660)) ([8e6f6ef](https://github.com/openfoodfacts/openfoodfacts-web/commit/8e6f6ef6edf6e329012f73ab1ba0d5660f744a40))
* Create a new include with the features from the app press release ([#441](https://github.com/openfoodfacts/openfoodfacts-web/issues/441)) ([f878c87](https://github.com/openfoodfacts/openfoodfacts-web/commit/f878c87e19c07a91ed7fd4e6df44151565c7ac97))
* Create logo-opf.html ([5174ce5](https://github.com/openfoodfacts/openfoodfacts-web/commit/5174ce55f202632a04db70050209760d99836e04))
* Create logo-opff.html ([c995b83](https://github.com/openfoodfacts/openfoodfacts-web/commit/c995b83ba49a480aaf51dcb931c3fbad4f35c7d7))
* Create nutriscore-new-formula-presskit.html ([#551](https://github.com/openfoodfacts/openfoodfacts-web/issues/551)) ([0692a3a](https://github.com/openfoodfacts/openfoodfacts-web/commit/0692a3ab277dc1f0a4dcc3c61a40df3903c60119))
* Create PAGELIST.md ([05ed81e](https://github.com/openfoodfacts/openfoodfacts-web/commit/05ed81eda3bd5f9f57edc78a8aece842a58a8704))
* Create presskit-nutriscore-logos-de.html ([d476501](https://github.com/openfoodfacts/openfoodfacts-web/commit/d47650103fffc46e337a62d24103db26e684fe5d))
* Create presskit-nutriscore-logos-en.html ([c10913d](https://github.com/openfoodfacts/openfoodfacts-web/commit/c10913dbce30a6573a35b7aaf5c02cbba73675c6))
* Create presskit-nutriscore-logos-fr.html ([acfa248](https://github.com/openfoodfacts/openfoodfacts-web/commit/acfa24805887a348f8119a0c01308462784c0d3f))
* Create prompts.txt for knowledge panels draft generation ([#688](https://github.com/openfoodfacts/openfoodfacts-web/issues/688)) ([6038080](https://github.com/openfoodfacts/openfoodfacts-web/commit/60380800e23a839b06448b0ef52e4cbc098285a0))
* Create sample "Category" knowledge panels for Open Food Facts (en:easter eggs) ([#698](https://github.com/openfoodfacts/openfoodfacts-web/issues/698)) ([836b05d](https://github.com/openfoodfacts/openfoodfacts-web/commit/836b05dc66723dca36cb53e6bb0d2ebadfd0edb2))
* Create sample "Labels" knowledge panels for Open Food Facts ([#622](https://github.com/openfoodfacts/openfoodfacts-web/issues/622)) ([b9f329c](https://github.com/openfoodfacts/openfoodfacts-web/commit/b9f329c240c2c3e8dee29325c2e9d2934351f231))
* discover-cleanup-obf ([#611](https://github.com/openfoodfacts/openfoodfacts-web/issues/611)) ([e2d7458](https://github.com/openfoodfacts/openfoodfacts-web/commit/e2d745892ffb64d7d927c9206909fe5c4b865d15))
* fix knowledge panel outputs ([#754](https://github.com/openfoodfacts/openfoodfacts-web/issues/754)) ([2c5d991](https://github.com/openfoodfacts/openfoodfacts-web/commit/2c5d991d911585e3502e7eff8c30a3d8cc01453c))
* force release after green score pages merge ([#668](https://github.com/openfoodfacts/openfoodfacts-web/issues/668)) ([c1fa119](https://github.com/openfoodfacts/openfoodfacts-web/commit/c1fa119eced0481f84da478578d7845beeb3b002))
* Getting nutriscore-v2.html ready for release in France ([#643](https://github.com/openfoodfacts/openfoodfacts-web/issues/643)) ([1d83ad0](https://github.com/openfoodfacts/openfoodfacts-web/commit/1d83ad03ca513794a97254cffa04d2b5facfca28))
* Ingredient kickstart ([28cdfdd](https://github.com/openfoodfacts/openfoodfacts-web/commit/28cdfdd429f76f8fd7a04d66046b0feb1fe1b78a))
* Ingredient kickstart ([a6aa557](https://github.com/openfoodfacts/openfoodfacts-web/commit/a6aa5578b002b1678fdd9456f069d1c656be9873))
* Knowledge panels translations ([#738](https://github.com/openfoodfacts/openfoodfacts-web/issues/738)) ([a01663d](https://github.com/openfoodfacts/openfoodfacts-web/commit/a01663dbc80638c8b48a9c41e851c72c071ba127))
* Knowledge panels translations ([#741](https://github.com/openfoodfacts/openfoodfacts-web/issues/741)) ([00ef613](https://github.com/openfoodfacts/openfoodfacts-web/commit/00ef6135f37dc351192a8a247e0d351743aec6b8))
* Knowledge panels translations ([#742](https://github.com/openfoodfacts/openfoodfacts-web/issues/742)) ([5564ac4](https://github.com/openfoodfacts/openfoodfacts-web/commit/5564ac4550de742a53ac7ceb4f8d5fd2a70b3fbd))
* Knowledge panels translations ([#745](https://github.com/openfoodfacts/openfoodfacts-web/issues/745)) ([636fd0c](https://github.com/openfoodfacts/openfoodfacts-web/commit/636fd0c77d189a4c2d7773459bbe2be4c01dec09))
* Knowledge panels translations ([#746](https://github.com/openfoodfacts/openfoodfacts-web/issues/746)) ([e6cc764](https://github.com/openfoodfacts/openfoodfacts-web/commit/e6cc764f32a91fa4985cfa70123884cbcc79281b))
* Knowledge panels translations ([#752](https://github.com/openfoodfacts/openfoodfacts-web/issues/752)) ([b58975f](https://github.com/openfoodfacts/openfoodfacts-web/commit/b58975faa230f067ed3a8174348ff3ceee18fdab))
* Knowledge panels translations ([#757](https://github.com/openfoodfacts/openfoodfacts-web/issues/757)) ([7ccfde3](https://github.com/openfoodfacts/openfoodfacts-web/commit/7ccfde317b1f6c1d86da97deff387e2cae14e8a9))
* Knowledge panels translations ([#760](https://github.com/openfoodfacts/openfoodfacts-web/issues/760)) ([85372eb](https://github.com/openfoodfacts/openfoodfacts-web/commit/85372ebd24899f8b85fa057148af4e824e05baad))
* Knowledge panels translations ([#762](https://github.com/openfoodfacts/openfoodfacts-web/issues/762)) ([a303728](https://github.com/openfoodfacts/openfoodfacts-web/commit/a303728350e1adf55d352f4dcaf272e0a3523415))
* Knowledge panels translations ([#792](https://github.com/openfoodfacts/openfoodfacts-web/issues/792)) ([9617bcc](https://github.com/openfoodfacts/openfoodfacts-web/commit/9617bcc08c796093b4f9e3bb9bb991317ff12120))
* logos for Open Products Facts ([4062a0e](https://github.com/openfoodfacts/openfoodfacts-web/commit/4062a0ead369ff3cb95bedf986e9c5b965bd1acf))
* new index.html for Open Products Facts ([#734](https://github.com/openfoodfacts/openfoodfacts-web/issues/734)) ([a997706](https://github.com/openfoodfacts/openfoodfacts-web/commit/a9977064dacab7b87137c47e318e6e16cf45677f))
* Nutrients knowledge panel kickstart ([#624](https://github.com/openfoodfacts/openfoodfacts-web/issues/624)) ([aa295de](https://github.com/openfoodfacts/openfoodfacts-web/commit/aa295decdb1f850037109d75c6e2a005a9d4286c))
* obf-data-reload ([ca59b60](https://github.com/openfoodfacts/openfoodfacts-web/commit/ca59b600d0d73564d33502303cca7073de29284e))
* obf-data-reload ([e31332d](https://github.com/openfoodfacts/openfoodfacts-web/commit/e31332d7a529dfd1f3af0122f0c5f0749d54f28d))
* OPFF data reboot ([7b1e47c](https://github.com/openfoodfacts/openfoodfacts-web/commit/7b1e47c46a788c224e49ed6a3e1f9d61be2f59fd))
* Parquet for Open Beauty Facts ([#673](https://github.com/openfoodfacts/openfoodfacts-web/issues/673)) ([bd38b49](https://github.com/openfoodfacts/openfoodfacts-web/commit/bd38b49d079a69c29b2949543ec8f66d3c64cc7c))
* preserve history of the mobile app fragment ([#462](https://github.com/openfoodfacts/openfoodfacts-web/issues/462)) ([1aafb12](https://github.com/openfoodfacts/openfoodfacts-web/commit/1aafb126cf38d66c3bca7c00585475dfeafd8425))
* reboot OPF data page ([c53e513](https://github.com/openfoodfacts/openfoodfacts-web/commit/c53e51388b49a602fd366c094b3a1adf248fee01))
* reboot OPF data page ([6b4fc40](https://github.com/openfoodfacts/openfoodfacts-web/commit/6b4fc4044cc401ec7eb409cf2ddf285620d62479))
* Update build_html.py generation script for multi-project ([#681](https://github.com/openfoodfacts/openfoodfacts-web/issues/681)) ([450a478](https://github.com/openfoodfacts/openfoodfacts-web/commit/450a4787bf3a85777534aa0bc68f3655455f3223))
* Update contribute.html ([dee2043](https://github.com/openfoodfacts/openfoodfacts-web/commit/dee204374e289d7352da546c889d58366922be5d))
* Update discover.html ([af2d754](https://github.com/openfoodfacts/openfoodfacts-web/commit/af2d754726a4a86ff5b2aaf2a055b235756d2f25))
* Update follow-open-food-facts.html ([#639](https://github.com/openfoodfacts/openfoodfacts-web/issues/639)) ([c9fea34](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9fea345e304a1604ff71b45c0d20199801edd45))
* Update logo-obf.html ([feb9b43](https://github.com/openfoodfacts/openfoodfacts-web/commit/feb9b4324ac303e6c2535ce23ce510cf0f6290f9))
* Update new-nutriscore.html ([da28dfc](https://github.com/openfoodfacts/openfoodfacts-web/commit/da28dfcb9d1d984b59306b978217090bd51411ca))
* Update new-nutriscore.html ([87830bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/87830bb9f984d8c3239564e51c68244b8a64cd3f))
* Update new-nutriscore.html ([1988f32](https://github.com/openfoodfacts/openfoodfacts-web/commit/1988f324dd0548d3282e436a243b8c3384e5f6ae))
* Update open-beauty-facts-mobile-app.html ([#655](https://github.com/openfoodfacts/openfoodfacts-web/issues/655)) ([a3a743b](https://github.com/openfoodfacts/openfoodfacts-web/commit/a3a743bb1bcaf5223475b73b0474d2cef3082b6c))
* Update open-food-facts-mobile-app.html ([#743](https://github.com/openfoodfacts/openfoodfacts-web/issues/743)) ([8fe633b](https://github.com/openfoodfacts/openfoodfacts-web/commit/8fe633b4e39043059c936b1668d791b9f2fa8b3a))
* update Pet food index ([#735](https://github.com/openfoodfacts/openfoodfacts-web/issues/735)) ([aa38bff](https://github.com/openfoodfacts/openfoodfacts-web/commit/aa38bff92fa63cad836688030276c3a95dd0137d))
* Update presskit_en_UK_selection.html ([f474508](https://github.com/openfoodfacts/openfoodfacts-web/commit/f474508d7a6a91d52603105b5e5cd4f07f4a6cfd))
* Update presskit_en_UK_selection.html ([c73fe7d](https://github.com/openfoodfacts/openfoodfacts-web/commit/c73fe7d44136d5d96ee8be5c8963cd02b0a04a2c))
* Update presskit.html ([5231f94](https://github.com/openfoodfacts/openfoodfacts-web/commit/5231f942b18fb0308277fcfaad02e6c4ff5fa2e0))


### Bug Fixes

* Add homepage greeter for discovery and contribution ([cce37cd](https://github.com/openfoodfacts/openfoodfacts-web/commit/cce37cd40878917fe628d712f781a8b7a19daeaf))
* add logos for medias ([386bd14](https://github.com/openfoodfacts/openfoodfacts-web/commit/386bd14d29e5ec58cd6ed32db7df138ab1e18729))
* broken text center alignment on page 2 of pro platform ([#781](https://github.com/openfoodfacts/openfoodfacts-web/issues/781)) ([712f66d](https://github.com/openfoodfacts/openfoodfacts-web/commit/712f66dcf6e05b360dd897200778cc3e01b8433b))
* Create presskit-nutriscore-logos-lu.html ([e9f5312](https://github.com/openfoodfacts/openfoodfacts-web/commit/e9f53122a68dfab69c6b8a17fd8ce329c9568240))
* Create presskit-nutriscore-logos-nl.html ([6608de4](https://github.com/openfoodfacts/openfoodfacts-web/commit/6608de43dd8f1ec0d9d8928bbfec0a34ce89d128))
* Fix broken pages in multiple languages ([#773](https://github.com/openfoodfacts/openfoodfacts-web/issues/773)) ([6365aa5](https://github.com/openfoodfacts/openfoodfacts-web/commit/6365aa58f4fc11a8b354a9751c5b9608552d7e4e))
* fix knowledge panel content building ([#626](https://github.com/openfoodfacts/openfoodfacts-web/issues/626)) ([bdf85d8](https://github.com/openfoodfacts/openfoodfacts-web/commit/bdf85d84d064d02e42c7513e5a2e09a126061014))
* fr symlinks and PT index.html ([689a669](https://github.com/openfoodfacts/openfoodfacts-web/commit/689a669de0c21908af29f2450046fcc18dc46566))
* fr symlinks and PT index.html ([67701a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/67701a694058f1afeb0c6737060b670825c2e1df))
* Glow up of the Pro Platform index ([5497095](https://github.com/openfoodfacts/openfoodfacts-web/commit/549709589f5ee045e9ff5908f94c1fc4b420ba48))
* green-score-fix-for-app ([#675](https://github.com/openfoodfacts/openfoodfacts-web/issues/675)) ([24543fe](https://github.com/openfoodfacts/openfoodfacts-web/commit/24543fe41b6c943a3fbfc321cd158a03e9c7deac))
* improve mediashowcase ([de90350](https://github.com/openfoodfacts/openfoodfacts-web/commit/de90350166a86118c2c56a277814a5733a713a93))
* ingredients content yaml fix ([eff75ad](https://github.com/openfoodfacts/openfoodfacts-web/commit/eff75ad26e96534d0961ebab4a3a37127b4e4cc2))
* ingredients content yaml fix ([ca995cd](https://github.com/openfoodfacts/openfoodfacts-web/commit/ca995cd38f2a30012cbdd85fab7cb530edb4ef1c))
* Knowledge Panels catchall ([#709](https://github.com/openfoodfacts/openfoodfacts-web/issues/709)) ([872b054](https://github.com/openfoodfacts/openfoodfacts-web/commit/872b05471951a822be0d594ec7c7db6b8f26389b))
* language independant URLs for group-3-ingredients.html ([45d11c1](https://github.com/openfoodfacts/openfoodfacts-web/commit/45d11c199c9c78869ac864f65302c1dc2f555375))
* language independant URLs for group-4-ingredients.html ([2f05def](https://github.com/openfoodfacts/openfoodfacts-web/commit/2f05def1b456acf8c2c3118d228b365c103d28d1))
* new facets urls for group-4-ingredients.html ([1bb5cba](https://github.com/openfoodfacts/openfoodfacts-web/commit/1bb5cba1a8291ac1c5fe206c9a1ab107d1d0a410))
* nutriscore page image size and other fixes ([#652](https://github.com/openfoodfacts/openfoodfacts-web/issues/652)) ([0935143](https://github.com/openfoodfacts/openfoodfacts-web/commit/0935143865716704b1abb84a1070fcfe2eae7140))
* only build HTML pages for knowledge panels on main ([#756](https://github.com/openfoodfacts/openfoodfacts-web/issues/756)) ([0afc459](https://github.com/openfoodfacts/openfoodfacts-web/commit/0afc459028e3cf87fc7a96398dedc3ce511b1c1a))
* OPFF data page ([#686](https://github.com/openfoodfacts/openfoodfacts-web/issues/686)) ([a24a9d2](https://github.com/openfoodfacts/openfoodfacts-web/commit/a24a9d27774d8ffa64c11f54f2097be647bd2f97))
* remove bogus text ([25b1d59](https://github.com/openfoodfacts/openfoodfacts-web/commit/25b1d598ec397ab0ac44d83267e573103cd5cb94))
* remove uservoice links ([#637](https://github.com/openfoodfacts/openfoodfacts-web/issues/637)) ([939b0a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/939b0a63ff06b97d0f34de71ced8ef417d7f05ba))
* Rename index.MD to INDEX.md ([c352b31](https://github.com/openfoodfacts/openfoodfacts-web/commit/c352b31cbf8d47cb373174a293702c35cb1cdba2))
* Rename logo.html to logo-off.html ([308eb11](https://github.com/openfoodfacts/openfoodfacts-web/commit/308eb115005ed8f8fddbe7799be8e92af0767e54))
* test Update data.html ([79f8e1b](https://github.com/openfoodfacts/openfoodfacts-web/commit/79f8e1bf5e1eb066a04d69cb4f7cdcc4f4f781a0))
* Turkish index mixup with OPFF ([deca815](https://github.com/openfoodfacts/openfoodfacts-web/commit/deca8152eceb8ee4a130aa20ba42c1ba62b3c72f))
* Update 'Open Pet Food Facts' to 'Open Food Facts' ([3e49a5f](https://github.com/openfoodfacts/openfoodfacts-web/commit/3e49a5f8a3be83300127a4131ee42912f582e09d))
* Update 2019-roadmap.html ([f102f2d](https://github.com/openfoodfacts/openfoodfacts-web/commit/f102f2dca101cacccfad25c927e5097cd32c3e6a))
* Update build-additives.yml ([7af8d25](https://github.com/openfoodfacts/openfoodfacts-web/commit/7af8d2566f88123cac59f2ad452d7d7c775331ef))
* Update contact.html ([03ed426](https://github.com/openfoodfacts/openfoodfacts-web/commit/03ed42608b0e6c8a1bccbfe7c135f9248fb06894))
* Update contacts.html ([964403c](https://github.com/openfoodfacts/openfoodfacts-web/commit/964403c7f9a2cc32ab68c2b2b04a2e0c93ec0b3f))
* Update contribute-to-open-food-facts-by-playing.html ([3667535](https://github.com/openfoodfacts/openfoodfacts-web/commit/3667535597dfd4098b315c39c0620fabb527c9a6))
* Update contribute-to-open-food-facts-by-playing.html ([4526495](https://github.com/openfoodfacts/openfoodfacts-web/commit/4526495b2a62330a6e6a2a93d7d5d19c3a1d70d5))
* Update contribute-to-open-food-facts-by-playing.html ([0acb5c7](https://github.com/openfoodfacts/openfoodfacts-web/commit/0acb5c7d2b8731f13661493ddbbc28e9b82e0793))
* Update contribute-to-open-food-facts-by-playing.html ([2e663db](https://github.com/openfoodfacts/openfoodfacts-web/commit/2e663db1f24e8f8efc328d65da31cedbd1c835a9))
* Update crowdin.yml ([e1f588c](https://github.com/openfoodfacts/openfoodfacts-web/commit/e1f588c2820db343e20505fd4633db9a74049c43))
* Update data.html ([6e9166f](https://github.com/openfoodfacts/openfoodfacts-web/commit/6e9166fbaa69023bf663f0851eac61e9dee77620))
* Update data.html ([be87e7b](https://github.com/openfoodfacts/openfoodfacts-web/commit/be87e7b6f8f67a5f43d242a1d2d9bd6d5e6b0df4))
* Update data.html with openfoodfacts-js ([#775](https://github.com/openfoodfacts/openfoodfacts-web/issues/775)) ([c592456](https://github.com/openfoodfacts/openfoodfacts-web/commit/c5924563405e179251111fe1ebf551950fd7fa14))
* Update development.html ([41a43c0](https://github.com/openfoodfacts/openfoodfacts-web/commit/41a43c0b54dbfb232d31f11bbaaafe48f2275daf))
* Update development.html ([9db7664](https://github.com/openfoodfacts/openfoodfacts-web/commit/9db7664a7cfa3ba03f6da6c192f1895a7ddf43b0))
* Update discover.html ([dd80a40](https://github.com/openfoodfacts/openfoodfacts-web/commit/dd80a40e8b90b5b3a024e7081fc5fde5919250e0))
* Update discover.html ([ad86918](https://github.com/openfoodfacts/openfoodfacts-web/commit/ad86918f75b73eb177d89cecb83ddec8c8344b41))
* Update follow-open-food-facts.html ([30e6acd](https://github.com/openfoodfacts/openfoodfacts-web/commit/30e6acd54a111dd833bda2a5da00f10e658ac7cb))
* Update google-podcast.html ([c435191](https://github.com/openfoodfacts/openfoodfacts-web/commit/c4351918cc89441c4e0573cccf573aee9357326c))
* Update google-podcast.html ([f32618f](https://github.com/openfoodfacts/openfoodfacts-web/commit/f32618fde398d7c46eabc6ed36800a70e453f4fa))
* Update google-podcast.html ([833d594](https://github.com/openfoodfacts/openfoodfacts-web/commit/833d594a497871bb257fa540d3b8052957b62a4d))
* Update group-2-ingredients.html ([9142ddd](https://github.com/openfoodfacts/openfoodfacts-web/commit/9142dddaf7ff37b018210c2a4bc369b100b1a67e))
* Update group-3-ingredients.html ([89f22f6](https://github.com/openfoodfacts/openfoodfacts-web/commit/89f22f6d16c40ecb92432caade040a2bc5b337c1))
* Update index.html ([6e0a5fa](https://github.com/openfoodfacts/openfoodfacts-web/commit/6e0a5fad5646861bb9c8b3b7a546f3017d0ea19d))
* Update index.html ([72714b6](https://github.com/openfoodfacts/openfoodfacts-web/commit/72714b633259cb66d66467833bad072e37a49273))
* Update index.html ([1523279](https://github.com/openfoodfacts/openfoodfacts-web/commit/1523279a2d4e24236ad924cdcdb2f6ddef7c7ea1))
* Update keyfacts.html ([69db1da](https://github.com/openfoodfacts/openfoodfacts-web/commit/69db1da5c9908e1f7fb3863c06f06f0f13ea2663))
* Update keyfacts.html ([b7a816a](https://github.com/openfoodfacts/openfoodfacts-web/commit/b7a816a2e77beccf8f5109309443fde9cab63b99))
* Update label.yml ([6a6d039](https://github.com/openfoodfacts/openfoodfacts-web/commit/6a6d0390320eb38933c6b3baba7f49d2cb9611d7))
* Update label.yml ([ff50325](https://github.com/openfoodfacts/openfoodfacts-web/commit/ff503250fec2d705d69ea409472612670a1fc902))
* Update labeler.yml ([f475edd](https://github.com/openfoodfacts/openfoodfacts-web/commit/f475eddabd490c3d6a07b54d263663dccbd2b583))
* Update labeler.yml ([529f6b7](https://github.com/openfoodfacts/openfoodfacts-web/commit/529f6b7fb10f8fa2c2ef97f42d5e44fed907314a))
* Update labeler.yml ([768e318](https://github.com/openfoodfacts/openfoodfacts-web/commit/768e3183be016e1e27904b985b5c1027ae64739b))
* Update logo-obf.html ([f0685f7](https://github.com/openfoodfacts/openfoodfacts-web/commit/f0685f75158334f3654b63dfc8c892c829b34077))
* Update logo-obf.html ([aeed963](https://github.com/openfoodfacts/openfoodfacts-web/commit/aeed9632d288e12e0c703d765ca1f32db5def663))
* Update logo.html ([c9bc44c](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9bc44cb8c85bb6c3fbb062871e2cce0eff3902f))
* Update new-ecoscore-presskit.html ([62e9079](https://github.com/openfoodfacts/openfoodfacts-web/commit/62e9079db0ad439d14cd7d7599989241f8fa1343))
* Update new-ecoscore-presskit.html (Green-Score) ([81980fa](https://github.com/openfoodfacts/openfoodfacts-web/commit/81980fadb08607b800e59d80da41b188da72514e))
* Update new-nutriscore.html ([9a82d94](https://github.com/openfoodfacts/openfoodfacts-web/commit/9a82d942b14f74bee5b5daa2d1bf4d04d982bd06))
* Update new-nutriscore.html ([45d20fd](https://github.com/openfoodfacts/openfoodfacts-web/commit/45d20fdc8b3674645054a3c95a218f933f1d5ae3))
* Update new-nutriscore.html ([fb20727](https://github.com/openfoodfacts/openfoodfacts-web/commit/fb207276a48119667daefa38967311b7c12fe27d))
* Update nova.html ([feb0a87](https://github.com/openfoodfacts/openfoodfacts-web/commit/feb0a873cee885a962c930db3076a405cc293921))
* Update numbers-selected.html ([a0b57af](https://github.com/openfoodfacts/openfoodfacts-web/commit/a0b57af2d7dfd1531d183953a732adb7156e1344))
* Update open-beauty-facts-mobile-app.html ([bee7297](https://github.com/openfoodfacts/openfoodfacts-web/commit/bee7297a95effe7463f3db88577cd4abfc332084))
* Update open-food-facts-mobile-app.html with right prices URL ([5e38189](https://github.com/openfoodfacts/openfoodfacts-web/commit/5e38189705a6ee680383240c0669729f1f44fdd9))
* Update open-pet-food-facts-mobile-app.html ([712d70e](https://github.com/openfoodfacts/openfoodfacts-web/commit/712d70e4d15b0ba1cec3d1ee60e57e37eb801050))
* Update Portuguese text in homepage greeter ([b436272](https://github.com/openfoodfacts/openfoodfacts-web/commit/b4362723cad5ff4172abc525d837638f4a45e964))
* Update presskit selection ([1982ed3](https://github.com/openfoodfacts/openfoodfacts-web/commit/1982ed3f33d8aae6ddb664237bf8d653a77d462e))
* Update presskit-ecoscore.html ([4dddf9b](https://github.com/openfoodfacts/openfoodfacts-web/commit/4dddf9b64a0ae3a6069ff7551f7c09b1a3602375))
* Update presskit-nutriscore-logos.html ([9dcf897](https://github.com/openfoodfacts/openfoodfacts-web/commit/9dcf8977bcd76010d16e3d359cd58d3b7e4fa355))
* Update presskit-nutriscore-logos.html ([a9adb67](https://github.com/openfoodfacts/openfoodfacts-web/commit/a9adb6714f0e5773e9bb00911dc75be35d1b1914))
* Update presskit-nutriscore-logos.html ([128f43d](https://github.com/openfoodfacts/openfoodfacts-web/commit/128f43d616fcdf4f7097e01dfb879fae3a6b561c))
* Update presskit-nutriscore-logos.html ([8b00e75](https://github.com/openfoodfacts/openfoodfacts-web/commit/8b00e75427e880b0adba7751d223319144ae87bc))
* Update presskit-nutriscore-logos.html ([37618bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/37618bb5b69250f7ddef749accd0851d73c67ee1))
* Update presskit-nutriscore-logos.html to static ([2bbcdd0](https://github.com/openfoodfacts/openfoodfacts-web/commit/2bbcdd0902348ecc3c694108455b3c410c9fc905))
* Update presskit.html ([4eb4c7c](https://github.com/openfoodfacts/openfoodfacts-web/commit/4eb4c7c0fb076921d23a5a16fe1047c398d8ad17))
* Update presskit.html ([5041c7b](https://github.com/openfoodfacts/openfoodfacts-web/commit/5041c7b93da5d2bd6c14e805f97f0c188af086f1))
* Update presskit.html ([96cbf01](https://github.com/openfoodfacts/openfoodfacts-web/commit/96cbf01c208eee9e73141dc37d3f833e6a89b217))
* Update presskit.html ([f3ed8d8](https://github.com/openfoodfacts/openfoodfacts-web/commit/f3ed8d896aac6aa8e3ea5b492f69c5eaf6d7e641))
* Update presskit.html ([88d095b](https://github.com/openfoodfacts/openfoodfacts-web/commit/88d095b47443c3898638faf5516cb7ef510a5d42))
* Update presskit.html ([e8e534c](https://github.com/openfoodfacts/openfoodfacts-web/commit/e8e534c67b9bca463c311690e97db50c3fa46990))
* Update presskit.html ([c650423](https://github.com/openfoodfacts/openfoodfacts-web/commit/c650423255fd7bc4abdc445a42f03c2fcb4c3345))
* Update presskit.html ([fc9d858](https://github.com/openfoodfacts/openfoodfacts-web/commit/fc9d858b8496f1a7ffed66773f1fa6e308227e88))
* Update presskit.html ([2223569](https://github.com/openfoodfacts/openfoodfacts-web/commit/222356902394ab624e93cb8f24f42eaf4ebbf2df))
* Update presskit.html ([fda1c8a](https://github.com/openfoodfacts/openfoodfacts-web/commit/fda1c8ab990dcf48065c8449ee4e6a216fdbee11))
* Update presskit.html ([65f1fc5](https://github.com/openfoodfacts/openfoodfacts-web/commit/65f1fc5ba7bd49b0a0ed721a0a366de246998946))
* Update product-count.html ([8bbdb0e](https://github.com/openfoodfacts/openfoodfacts-web/commit/8bbdb0e18da8d5f67db4e719657d7798f3e6f230))
* Update revue-de-presse-fr.html ([131165f](https://github.com/openfoodfacts/openfoodfacts-web/commit/131165fca2ca205c50422885c7d2e60ff4637bb9))
* Update science.html ([a5a1005](https://github.com/openfoodfacts/openfoodfacts-web/commit/a5a1005d52fc14418791ef326613a15fbfdd9b66))
* Update science.html ([7ca0dac](https://github.com/openfoodfacts/openfoodfacts-web/commit/7ca0dacfa61728d1e7174acaf697150cd0d2379f))
* Update science.html ([c3ef66c](https://github.com/openfoodfacts/openfoodfacts-web/commit/c3ef66c55a674ac0f0e82cdcd896cd9d71827c1c))
* Update science.html ([7557ed7](https://github.com/openfoodfacts/openfoodfacts-web/commit/7557ed708c1e6d4f9275535bda58a3b5ca9c3594))
* Update science.html ([81a8449](https://github.com/openfoodfacts/openfoodfacts-web/commit/81a844909311c324edc9fdd4ce5b729e0f92a72b))
* Update sendinblue.html ([878d5fa](https://github.com/openfoodfacts/openfoodfacts-web/commit/878d5fa96aa5b32c6581ffa606bae84a4235453d))
* Update sendinblue.html ([21fb3e0](https://github.com/openfoodfacts/openfoodfacts-web/commit/21fb3e07fd0da69b4b8490e345140cac05c46bf1))
* Update sendinblue.html ([7f817ea](https://github.com/openfoodfacts/openfoodfacts-web/commit/7f817eae42f16c8e9795dd464a240bdde3403da9))
* Update sendinblue.html ([608b206](https://github.com/openfoodfacts/openfoodfacts-web/commit/608b206e6527de127360fafb33d4246088502477))
* Update un-sustainable-development-goals.html ([82ef320](https://github.com/openfoodfacts/openfoodfacts-web/commit/82ef320b254e81533b6d3aa75b819a622f0ce9c4))
* Update user guide links ([#771](https://github.com/openfoodfacts/openfoodfacts-web/issues/771)) ([e361425](https://github.com/openfoodfacts/openfoodfacts-web/commit/e3614255be51ce1cb167e756aa8777482f8f4da0))
* Update world-en.yml ([45b05d3](https://github.com/openfoodfacts/openfoodfacts-web/commit/45b05d35d1e63b01c9e9927683580e1cdadba0fe))
* Update world-en.yml ([7d04613](https://github.com/openfoodfacts/openfoodfacts-web/commit/7d046134ea70cdaab7d1ccf6c3e896a6b0865d0e))

## [1.3.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.2.0...v1.3.0) (2025-02-26)


### Features

* Parquet for Open Beauty Facts ([#673](https://github.com/openfoodfacts/openfoodfacts-web/issues/673)) ([bd38b49](https://github.com/openfoodfacts/openfoodfacts-web/commit/bd38b49d079a69c29b2949543ec8f66d3c64cc7c))


### Bug Fixes

* green-score-fix-for-app ([#675](https://github.com/openfoodfacts/openfoodfacts-web/issues/675)) ([24543fe](https://github.com/openfoodfacts/openfoodfacts-web/commit/24543fe41b6c943a3fbfc321cd158a03e9c7deac))

## [1.2.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.1.0...v1.2.0) (2025-02-20)


### Features

* force release after green score pages merge ([#668](https://github.com/openfoodfacts/openfoodfacts-web/issues/668)) ([c1fa119](https://github.com/openfoodfacts/openfoodfacts-web/commit/c1fa119eced0481f84da478578d7845beeb3b002))

## [1.1.0](https://github.com/openfoodfacts/openfoodfacts-web/compare/v1.0.0...v1.1.0) (2025-02-11)


### Features

* Add Parquet format to data page ([#629](https://github.com/openfoodfacts/openfoodfacts-web/issues/629)) ([5d3c100](https://github.com/openfoodfacts/openfoodfacts-web/commit/5d3c10004ab0827b76492778abb29c0a79384578))
* add-new-social-networks to who-we-are.html ([#638](https://github.com/openfoodfacts/openfoodfacts-web/issues/638)) ([51f0f1f](https://github.com/openfoodfacts/openfoodfacts-web/commit/51f0f1fca654e82fb347f019f4608ed1e4947d7c))
* Cherry pick French Update new-nutriscore.html ([de10bd8](https://github.com/openfoodfacts/openfoodfacts-web/commit/de10bd8f99177cd1d6acdc827cc5c389fa9f2867))
* discover-cleanup-obf ([#611](https://github.com/openfoodfacts/openfoodfacts-web/issues/611)) ([e2d7458](https://github.com/openfoodfacts/openfoodfacts-web/commit/e2d745892ffb64d7d927c9206909fe5c4b865d15))
* Getting nutriscore-v2.html ready for release in France ([#643](https://github.com/openfoodfacts/openfoodfacts-web/issues/643)) ([1d83ad0](https://github.com/openfoodfacts/openfoodfacts-web/commit/1d83ad03ca513794a97254cffa04d2b5facfca28))
* Ingredient kickstart ([a6aa557](https://github.com/openfoodfacts/openfoodfacts-web/commit/a6aa5578b002b1678fdd9456f069d1c656be9873))
* Nutrients knowledge panel kickstart ([#624](https://github.com/openfoodfacts/openfoodfacts-web/issues/624)) ([aa295de](https://github.com/openfoodfacts/openfoodfacts-web/commit/aa295decdb1f850037109d75c6e2a005a9d4286c))
* obf-data-reload ([e31332d](https://github.com/openfoodfacts/openfoodfacts-web/commit/e31332d7a529dfd1f3af0122f0c5f0749d54f28d))
* OPFF data reboot ([7b1e47c](https://github.com/openfoodfacts/openfoodfacts-web/commit/7b1e47c46a788c224e49ed6a3e1f9d61be2f59fd))
* reboot OPF data page ([6b4fc40](https://github.com/openfoodfacts/openfoodfacts-web/commit/6b4fc4044cc401ec7eb409cf2ddf285620d62479))
* Update follow-open-food-facts.html ([#639](https://github.com/openfoodfacts/openfoodfacts-web/issues/639)) ([c9fea34](https://github.com/openfoodfacts/openfoodfacts-web/commit/c9fea345e304a1604ff71b45c0d20199801edd45))
* Update new-nutriscore.html ([da28dfc](https://github.com/openfoodfacts/openfoodfacts-web/commit/da28dfcb9d1d984b59306b978217090bd51411ca))
* Update new-nutriscore.html ([87830bb](https://github.com/openfoodfacts/openfoodfacts-web/commit/87830bb9f984d8c3239564e51c68244b8a64cd3f))
* Update new-nutriscore.html ([1988f32](https://github.com/openfoodfacts/openfoodfacts-web/commit/1988f324dd0548d3282e436a243b8c3384e5f6ae))


### Bug Fixes

* add some who-we-are links ([a6e776e](https://github.com/openfoodfacts/openfoodfacts-web/commit/a6e776e9db7a6c22564088ac99ded67b363ebfb7)), closes [#587](https://github.com/openfoodfacts/openfoodfacts-web/issues/587)
* fix knowledge panel content building ([#626](https://github.com/openfoodfacts/openfoodfacts-web/issues/626)) ([bdf85d8](https://github.com/openfoodfacts/openfoodfacts-web/commit/bdf85d84d064d02e42c7513e5a2e09a126061014))
* fr symlinks and PT index.html ([67701a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/67701a694058f1afeb0c6737060b670825c2e1df))
* ingredients content yaml fix ([ca995cd](https://github.com/openfoodfacts/openfoodfacts-web/commit/ca995cd38f2a30012cbdd85fab7cb530edb4ef1c))
* nutriscore page image size and other fixes ([#652](https://github.com/openfoodfacts/openfoodfacts-web/issues/652)) ([0935143](https://github.com/openfoodfacts/openfoodfacts-web/commit/0935143865716704b1abb84a1070fcfe2eae7140))
* remove bogus text ([25b1d59](https://github.com/openfoodfacts/openfoodfacts-web/commit/25b1d598ec397ab0ac44d83267e573103cd5cb94))
* remove uservoice links ([#637](https://github.com/openfoodfacts/openfoodfacts-web/issues/637)) ([939b0a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/939b0a63ff06b97d0f34de71ced8ef417d7f05ba))
* Update crowdin.yml ([e1f588c](https://github.com/openfoodfacts/openfoodfacts-web/commit/e1f588c2820db343e20505fd4633db9a74049c43))
* Update label.yml ([ff50325](https://github.com/openfoodfacts/openfoodfacts-web/commit/ff503250fec2d705d69ea409472612670a1fc902))
* Update labeler.yml ([768e318](https://github.com/openfoodfacts/openfoodfacts-web/commit/768e3183be016e1e27904b985b5c1027ae64739b))
* Update new-nutriscore.html ([9a82d94](https://github.com/openfoodfacts/openfoodfacts-web/commit/9a82d942b14f74bee5b5daa2d1bf4d04d982bd06))
* Update new-nutriscore.html ([45d20fd](https://github.com/openfoodfacts/openfoodfacts-web/commit/45d20fdc8b3674645054a3c95a218f933f1d5ae3))
* Update new-nutriscore.html ([fb20727](https://github.com/openfoodfacts/openfoodfacts-web/commit/fb207276a48119667daefa38967311b7c12fe27d))

## 1.0.0 (2024-09-25)


### Bug Fixes

* add some who-we-are links ([a6e776e](https://github.com/openfoodfacts/openfoodfacts-web/commit/a6e776e9db7a6c22564088ac99ded67b363ebfb7)), closes [#587](https://github.com/openfoodfacts/openfoodfacts-web/issues/587)
* fr symlinks and PT index.html ([67701a6](https://github.com/openfoodfacts/openfoodfacts-web/commit/67701a694058f1afeb0c6737060b670825c2e1df))
* remove bogus text ([25b1d59](https://github.com/openfoodfacts/openfoodfacts-web/commit/25b1d598ec397ab0ac44d83267e573103cd5cb94))

## 1.0.0 (2024-02-13)


### Features

* Create privacy.html ([8cf043c](https://github.com/openfoodfacts/openfoodfacts-web/commit/8cf043cc0c056b87d728f42aa45aed639d451350))
* follow-open-food-facts.html ([#526](https://github.com/openfoodfacts/openfoodfacts-web/issues/526)) ([268a958](https://github.com/openfoodfacts/openfoodfacts-web/commit/268a95823453cd807d8eb6c09488c565cd44c740))
* legal-and-privacy-emails ([#505](https://github.com/openfoodfacts/openfoodfacts-web/issues/505)) ([fe95a62](https://github.com/openfoodfacts/openfoodfacts-web/commit/fe95a62510dac87c042b2498525079c921345ee8))
* logos for Open Beauty Facts ([#540](https://github.com/openfoodfacts/openfoodfacts-web/issues/540)) ([4bf5c87](https://github.com/openfoodfacts/openfoodfacts-web/commit/4bf5c876f1bed47a5511c191a4ee9e35cbb7cb52))
* update Nutri-Score based on SpF recos ([fdb1a5a](https://github.com/openfoodfacts/openfoodfacts-web/commit/fdb1a5ad3ad1b123ca7acc4d75990d97a44fd025))


### Bug Fixes

* ADEME partner added ([#510](https://github.com/openfoodfacts/openfoodfacts-web/issues/510)) ([467b25b](https://github.com/openfoodfacts/openfoodfacts-web/commit/467b25ba79eb4c592d8c6a537a1217ccd2f050be))
* fixes for issues spotted by [@galnaf](https://github.com/galnaf) in privacy.html ([a0a2772](https://github.com/openfoodfacts/openfoodfacts-web/commit/a0a2772b8842bfc9365db0ce311b2475f4ffa3e1))
* legal.html ([0f9fc8a](https://github.com/openfoodfacts/openfoodfacts-web/commit/0f9fc8a952226292049944fa6434a07a606ccd93))
* OBF Symbolic links Italian ([#542](https://github.com/openfoodfacts/openfoodfacts-web/issues/542)) ([fa21864](https://github.com/openfoodfacts/openfoodfacts-web/commit/fa2186438489bd9a85e6abfd6cab918666507e94))
* privacy urls ([103abd2](https://github.com/openfoodfacts/openfoodfacts-web/commit/103abd2475f74f8c5c0ff0d1925f4e0eac6df5fa))
* udpate GSOC page ([#532](https://github.com/openfoodfacts/openfoodfacts-web/issues/532)) ([3032104](https://github.com/openfoodfacts/openfoodfacts-web/commit/3032104c787681985ed33198757e287c54a89671))
