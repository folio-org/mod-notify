## 3.6.0 In Progress
* Add DeployConfig.json (ADR-0013 Configuration Management) ([MODNOTIFY-160](https://folio-org.atlassian.net/browse/MODNOTIFY-160))
* Use GitHub Workflows for Maven ([MODNOTIFY-154](https://folio-org.atlassian.net/browse/MODNOTIFY-154))
* Support version `2.0` of interface `mod-event` ([MODEVENTC-77](https://folio-org.atlassian.net/browse/MODEVENTC-77))
* Validate sms template formats ([MODNOTIFY-161](https://folio-org.atlassian.net/browse/MODNOTIFY-161))

### Dependencies
* bump `patron-notice` from `1.1` to `1.2`

---

## 3.5.0 2026-04-16

### Breaking changes
* Upgrade module to Vert.x 5.0 ([MODNOTIFY-148](https://folio-org.atlassian.net/browse/MODNOTIFY-148))

### Bug fixes
* Remove sensitive data from logs ([MODNOTIFY-142](https://folio-org.atlassian.net/browse/MODNOTIFY-142))

### Dependencies
* Bump `raml-module-builder` from `35.4.0` to `36.0.0`
* Bump `vert.x` from `4.5.13` to `5.0.6`
* Bump `log4j` to `2.25.2`
* Bump `rest-assured` to `6.0.0`
* Bump `wiremock` to `3.12.1`
* Bump `awaitility` to `4.3.0`
* Bump `assertj` to `3.25.3`
* Bump `mockito` to `5.16.0`
* Bump `okapi-testing` to `7.0.1`

## 3.4.0 2025-03-14
* Update mod-notify to Java 21 ([FOLIO-4226](https://folio-org.atlassian.net/browse/FOLIO-4226))

## 3.3.0 2024-10-30
* Upgrade RMB version to V.35.3.0 ([MODNOTIFY-136](https://folio-org.atlassian.net/browse/MODNOTIFY-136))
* Review and cleanup Module Descriptors for mod-notify ([MODNOTIFY-134](https://folio-org.atlassian.net/browse/MODNOTIFY-134))
* Update the permission name from MODSENDER-69 ([MODNOTIFY-135](https://folio-org.atlassian.net/browse/MODNOTIFY-135))

## 3.2.0 2024-03-20
* maven-model 3.9.5, plexus-utils 3.5.1 (MODNOTIFY-131)
* mod-notify Quesnelia 2024 R1 - RMB v35.2.x update (MODNOTIFY-133)

## 3.1.0 2023-10-11
* Use GitHub Workflows api-lint and api-schema-lint and api-doc (MODNOTIFY-123)
* Fixed Null Pointer Exception (MODNOTIFY-124)
* Investigate the Email body generated in logs while sending Notices. (MODNOTIFY-125)
* Update to Java 17 mod-notify (MODNOTIFY-129)

## 3.0.0 2022-02-23
* Logging improvement (MODNOTIFY-100)
* Logging improvement - check log4j configuration (MODNOTIFY-119)

## 2.12.0 2022-10-18
* Supports users interface versions 15.0 16.0 (MODNOTIFY-106)
* Upgrade to RMB 35.0.0 and Vertx 4.3.3 (MODNOTIFY-111)

## 2.11.0 2022-06-27
* Add undefined permissions: notify.user.collection.get, notify.user.collection.delete (MODNOTIFY-103)
* Add 'X-Okapi-Request-Id' header to API calls (MODNOTIFY-55)
* Upgrade to RMB v34.0.0 (MODNOTIFY-104)

## 2.10.0 2022-02-22
 * Upgrade to RMB 33.2.4 (MODNOTIFY-99)
 * Use new api-lint and api-doc CI facilities (FOLIO-3231)
 * Update copyright year (FOLIO-1021)
 * Upgrade to RMB 33.2.2 and Log4j 2.16.0 (MODNOTIFY-98)
 * Fix socket leak (MODNOTIFY-94)
 * JUnit 4.13.2 rest-assured 4.4.0

## 2.9.0 2021-06-11
 * Upgrade to RMB 33.0.0 and Vertx 4.1.0 (MODNOTIFY-87)

## 2.8.0 2021-03-09
 * Upgrade to RMB 31.1.5 and Vertx 3.9.4 (MODNOTIFY-83)
 * Upgrade to RMB 32.1.0 and Vertx 4.0.0 (MODNOTIFY-85)

## 2.7.0 2020-10-09
 * Upgrade to RMB v31.0.2 and JDK 11 (MODNOTIFY-80)
 * Replace CQL = by ==, fix CQL injection, use url encoding (MODNOTIFY-81)

## 2.6.0 2020-06-11
 * MODNOTIFY-75 Update to RMB 30.0.1
 * MODNOTIFY-72 Add permissionsRequired field
 * MODNOTIFY-61 Update ramls and readme

## 2.5.0 2020-03-12
 * MODNOTIFY-60 Provide ability to handle attachments

## 2.4.1 2019-12-03
 * MODNOTIFY-57 Use JVM features to manage container memory
 * FOLIO-2256 Enable kube-deploy pipeline for platform-core modules
 * FOLIO-2234 Add LaunchDescriptor settings to each backend core module repository
 * FOLIO-2321 Remove old ModuleDescriptor "metadata" section for each back-end module

 ## 2.3.1 2019-07-23
 * MODNOTIFY-53 Upgrade to RMB 26

## 2.3.0 2019-05-13
 * MODNOTIFY-52 Update to RMB 24 / CQLPG 4.0.0
 * MODNOTIFY-51 Require template-engine 2.0

## 2.2.0 2019-03-15
 * MODNOTIFY-50 Implement API for sending patron notices

## 2.1.0 2018-12-18
 * MODNOTIFY-48	NotifyTest fails on Windows
 * MODNOTIFY-49	Upgrade to RMB 23.3.0
 * Add _jsonSchemas and _ramls interfaces to the module descriptor

## 2.0.0 2018-11-30

 * MODNOTIFY-36	Bad pageable
 * MODNOTIFY-37 Remove test relying on bad behavior of RMB
 * MODNOTIFY-38	Set en.US for unit tests
 * MODNOTIFY-39	Unit tests fail if port 8081 is already in use
 * MODNOTIFY-40	Use description fields in RAML JSON schemas
 * MODNOTIFY-41	Change "mod-notify" for preparing and sending email messages
 * MODNOTIFY-43	Inconsistent field name
 * MODNOTIFY-44	Missing recepientUserId field in notifySendRequest
 * MODNOTIFY-45	Unit test failure for SendNotifyTest
 * MODNOTIFY-46	Unit test failure for NotifyTest
 * MODNOTIFY-47	Upgrade to RMB 23.1.0

## 1.1.7 2018-09-06
 * MODNOTIFY-34 Update to RAML 1.0 / RMB 21

## 1.1.6 2018-06-06
 * MODNOTIFY-5 Query validation
 * MODNOTIFY-25 GET /notify limit doesn't seem to be implemented
 * MODNOTIFY-26 GET /notify offset when outside the boundaries is being ignored
￼* MODNOTIFY-27 GET /notify - when invalid lang value provided - returns all rows and status 200
 * MODNOTIFY-29 PUT /notify/{non-existing-id} returns 500
 * MODNOTIFY-32 Use RMB 19.1.2
 * General code cleaning, using RMB's error helpers

## 1.1.5 2017-11-10
 * modnotify-15: Id is not returned with queries
 * modnotify-12: Upgrade to RMB 15
 * modnotify-14: Depend on mod-users 14.0 or 15.0, no direct mvn dependencies
 * modnotify-16: More strict validation, reject unknown fields

## 1.1.4 2017-10-18
 * modnotify-13: The lookup path is /_username/{username}, nothing with id.
 * modnotify-11: The user lookup returns a collection, not a user item

## 1.1.3 2017-10-12
 * Move the artifact into org.folio, not org.folio.rest.

## 1.1.2 2017-10-12
 * No changes, just re-releasing with a new version because of Jenkins problems

## 1.1.1 2017-10-11
 * MODNOTIFY-8: prevent PUT without recipient
 * MODNOTIFY-9: hack run.sh to work without dependencies

## 1.1.0 2017-10-11
 * MODNOTIFY-6: New endpoint to post notifications for userId.
   Dependency on mod-users.

## 1.0.0 2017-09-08
 * First real release
 * MODNOTIFY-2: Delete old notifications
 * MODNOTIFY-4: Use RMB 14.0.0. This is a BREAKING change, the "metaData"
   section has been renamed to "metadata". This affects the returned records,
   and the way things can be queried.

## 0.1.1 2017-08-29
 * Add forgotten Docker files

## 0.1.0 2017-08-29
 * Initial work
 * Basic CRUD interfaces in place

