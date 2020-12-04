## Types of tests:

### Automated

* CircleCI:
  * We’re using CircleCI to [run automated tests](https://circleci.com/gh/mozilla-services/syncstorage-rs) as a requirement before merging any PRs. These tests are configured [here](https://github.com/mozilla-services/syncstorage-rs/blob/master/.circleci/config.yml), and are currently setup to run:
   * Unit tests - configured [here](https://github.com/mozilla-services/syncstorage-rs/blob/master/.circleci/config.yml#L77); runs the entire test suite.
   * DB tests - configured [here](https://github.com/mozilla-services/syncstorage-rs/blob/master/.circleci/config.yml#L88), separate set of tests. we’re planning to combine these with the above test suite but for the time being they are broken out (see [#410](https://github.com/mozilla-services/syncstorage-rs/issues/410)).
   * End to end tests - run using a special [dockerfile](https://github.com/mozilla-services/syncstorage-rs/blob/master/docker-compose.e2e.yaml); hits [this test endpoint](https://github.com/mozilla-services/server-syncstorage/blob/master/docker-entrypoint.sh#L58-L60) that’s tied to the legacy [server-syncstorage](https://github.com/mozilla-services/server-syncstorage) repo.
* Load Testing:
  * We have a python based [load testing script](https://github.com/mozilla-services/syncstorage-loadtest/) that can be run both in an automated fashion and on demand. We’ve historically run it against the staging environment.
We’re defining rough pass/no pass thresholds here, and will refine as needed. Based a few recent data points ([here](https://mozilla.slack.com/archives/CHMUN2WV8/p1575946112170600) and [here](https://mozilla.slack.com/archives/CHMUN2WV8/p1575929380162400)) where we saw a 0.0006-.0008% failure rate, we are going to start with:
   * PASS - Failure rate less than 0.001%
   * FAIL - Failure greater than or equal to 0.001%.
* Client Integration Tests:
  * FxA automation - FxA + Sync
    * [https://mozilla.github.io/ecosystem-platform/docs/process/integration-with-fxa](https://mozilla.github.io/ecosystem-platform/docs/process/integration-with-fxa)
    * [https://github.com/mozilla/fxa/tree/master/packages/fxa-content-server/tests/functional](https://github.com/mozilla/fxa/tree/master/packages/fxa-content-server/tests/functional)
  * App services e2e tests
    * [https://github.com/mozilla/application-services/tree/master/testing/sync-test](https://github.com/mozilla/application-services/tree/master/testing/sync-test)
  * Desktop Fenix automation
    * [https://github.com/mozilla-mobile/fenix/blob/master/app/src/androidTest/java/org/mozilla/fenix/syncintegration/SyncIntegrationTest.kt](https://github.com/mozilla-mobile/fenix/blob/master/app/src/androidTest/java/org/mozilla/fenix/syncintegration/SyncIntegrationTest.kt)
  * Sync iOS automation
    * [https://github.com/mozilla-mobile/firefox-ios/blob/master/XCUITests/IntegrationTests.swift](https://github.com/mozilla-mobile/firefox-ios/blob/master/XCUITests/IntegrationTests.swift)

### Manual

* You can perform sync testing for the environments by [adjusting configuration](https://mozilla.github.io/ecosystem-platform/docs/process/sync-testing) on the various sync clients.
* If testing Android, you may wish to [enable android dev mode](https://github.com/mozilla-services/syncstorage-rs/wiki/Enabling-Dev-Mode-on-Android), and point to a local or stage sync server.
* Manual test plans:
  * [Durable Sync test plan](https://docs.google.com/document/d/1vL0lw6uLbfuoS0QnjWy-MXi5m1_y7DK-xJvt13-DsVo/edit#heading=h.z6ne0og04bp5) - Test plan used by Softvision for both the initial rollout and user migration for Durable Sync.
* Regular sync testing against staging is currently performed on a weekly cadence by Softvision as part of the Firefox train releases. Here’s a [list of the tests performed](https://testrail.stage.mozaws.net/index.php?/auth/login/L3N1aXRlcy92aWV3LzUyOCZncm91cF9ieT1jYXNlczpzZWN0aW9uX2lkJmdyb3VwX29yZGVyPWFzYyZncm91cF9pZD02MDg1Ny01ZjlmMzAxN2Q4MGE1MzEwZjI2YmRlN2E5MzRhOTAyNzg1YzY2ZmZiMjVjOTRhMzIyOTU0Y2QzMTNkMjQwMTYx).
 * If you open up one of those tests (ie [here](https://testrail.stage.mozaws.net/index.php?/auth/login/L2Nhc2VzL3ZpZXcvNDcxMzIwJmdyb3VwX2J5PWNhc2VzOnNlY3Rpb25faWQmZ3JvdXBfb3JkZXI9YXNjJmdyb3VwX2lkPTU1NjQyLTY2NDc5ZjE0MDFiOGUzZDY0M2E0NjM0MTg0YWU3NWQzYTg5MWZmNTM2Y2I2MDcwNDI0MWIyMTQyYzEwN2Q3MTk:)) you can see under “preconditions” there’s a set of testing instructions. Based on those instructions, we can confirm that SV is already testing against staging instance of Durable Sync here.
* If QA finds an issue in staging, they should contact #services-engineering for triage. We’ll identify if the issue is worth rolling a new release for staging, or if it’s safe to allow the issue to roll out to production without being immediately addressed. If a new release needs to be created, we need to also be cautious to understand what else may have been merged to master since the previous release so as not to introduce any unwanted changes that may go untested.

### Tools

* We have a collection of example bookmark files and tools [here](https://github.com/mozilla-services/services-engineering/tree/master/scripts/bookmarks) that can be useful when performing manual testing.
* There is also a collection of [Conditioned Profiles](https://searchfox.org/mozilla-central/source/testing/condprofile/README.rst) that can be useful in both manual and automated tests.

## Process:

### For regular releases:
* Code changes are required as part of the [release creation process](https://github.com/mozilla-services/syncstorage-rs#creating-releases), which means all the automated tests via CircleCI will be run.


### For major/high risk releases:
A major/high risk release is identified by the team as something that either impacts a large section of the codebase (ie, sweeping re-write), or is a change that we have other reason to suspect might need some extra attention. An example of this can be found [here](https://github.com/mozilla-services/syncstorage-rs/releases/tag/0.2.2) (identified by team as high risk because of the [pagination optimization](https://github.com/mozilla-services/syncstorage-rs/commit/9266f753cfdfc3203673eaf2fafb0899b2c76233)), or changes to the spanner queries that we’d like to perform additional specific tests against.

* Same as regular releases AND:
* Additional load tests run as needed.
* Release manager or EM/EPM should ensure we have an appropriate [PI request](https://jira.mozilla.com/browse/PI-430) created to coordinate manual testing. We’ll want to get this request in as early as possible to ensure time for coordination with the QA team. See [here](https://mana.mozilla.org/wiki/pages/viewpage.action?spaceKey=PI&title=PI+Request) for more details on the PI Request process.
* If the releases fixes a security issue, make sure to involve Security.

If we’re adding new tests as part of a release, we’ll need to pay attention to make sure they’re actually being run automatically. If not, they may need to be manually triggered for the first release create that includes them.