# Evaluated projects

A record of previously evaluated projects to avoid duplicate work and facilitate reconsideration of rejected candidates.

## Evaluation procedure

Before evaluating a project, check whether it has already been recorded in this file.

Evaluate candidates against the [project requirements](CONTRIBUTING.md#project-requirements) in the following order:

1. Open-source license.
2. Project age.
3. Automated quality checks in CI.
4. Documentation.
5. Relevance to MongoDB users.
6. Functionality and maintenance.

Stop as soon as a mandatory requirement is not met.

Record concise findings and links to supporting evidence where useful. Omit criteria that were not evaluated. Do not assess projects against popularity or adoption metrics.

Record both accepted and rejected projects. Reconsider rejected projects when there is a reasonable indication that the reason for rejection no longer applies. Update the existing entry rather than creating a duplicate.

If the reason for rejection is temporary and a reconsideration date can be determined, record that date. For a candidate rejected on age, record the date it reaches 30 days.

Use the canonical public source repository as the project URL when one exists. Otherwise, use the official project page.

## Entry template

```markdown
### <project name>

- URL: <canonical public repository or project URL>
- Evaluated: YYYY-MM-DD
- License: <SPDX license identifier, or license findings for mixed or proprietary software>
- Created: YYYY-MM-DD <date used to assess project age, with evidence if useful>
- CI: <findings>
- Documentation: <findings>
- Relevance: <findings>
- Functionality and maintenance: <findings>
- Status: <accepted or rejected>
- Rejection reason: <if rejected>
- Reconsider after: <YYYY-MM-DD, if applicable>
```

## Projects

### Aqua Data Studio

- URL: <https://aquadatastudio.com/>
- Submitted: [awesome-mongodb #56](https://github.com/ramnes/awesome-mongodb/pull/56)
- Evaluated: 2026-12-18
- License: The vendor offers [commercial subscription licenses](https://aquadatastudio.com/store-licensing/) and a time-limited evaluation. No open-source license for the application was identified.
- Status: rejected
- Rejection reason: No open-source license for the MongoDB client was found.

### Beekeeper Studio

- URL: <https://github.com/beekeeper-studio/beekeeper-studio>
- Evaluated: 2026-12-12
- License: GPLv3 for the community edition. The [MongoDB client code](https://github.com/beekeeper-studio/beekeeper-studio/blob/master/apps/studio/src-commercial/backend/lib/db/clients/mongodb.ts) falls under the [commercial code license](https://github.com/beekeeper-studio/beekeeper-studio/blob/master/LICENSE-COMMERCIAL.md).
- Status: rejected
- Rejection reason: The MongoDB client is available under a commercial license only.

### Canopy

- URL: <https://github.com/marco-bertelli/canopy>
- Submitted: [awesome-mongodb #187](https://github.com/ramnes/awesome-mongodb/pull/187)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2026-10-18
- CI: The [project documents local unit, integration and UI tests](https://github.com/marco-bertelli/canopy#contributing), but the public repository has no CI configuration.
- Status: rejected
- Rejection reason: Automated quality checks are not configured in CI.

### dbclone

- URL: <https://github.com/phuthuycoding/dbclone>
- Submitted: [awesome-mongodb #177](https://github.com/ramnes/awesome-mongodb/pull/177)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2026-10-02
- CI: [Runs Go formatting, vet, tests and builds](https://github.com/phuthuycoding/dbclone/actions/runs/45039150182), including [MongoDB driver unit tests](https://github.com/phuthuycoding/dbclone/blob/main/internal/driver/mongo/mongo_test.go).
- Documentation: The [README](https://github.com/phuthuycoding/dbclone#readme) covers installation, Docker prerequisites, connection profiles and cloning selected collections.
- Relevance: Copies MongoDB databases or collections between servers using streamed dump and restore operations.
- Functionality and maintenance: The [v0.3.0 release](https://github.com/phuthuycoding/dbclone/releases/tag/v0.3.0) was published in November 2026, and CI passed on November 22.
- Status: accepted

### DBMCP

- URL: <https://github.com/shoomkloom/dbmcp-server>
- Submitted: [awesome-mongodb #134](https://github.com/ramnes/awesome-mongodb/pull/134)
- Evaluated: 2026-12-18
- License: Apache-2.0 for the [server](https://github.com/shoomkloom/dbmcp-server/blob/main/LICENSE) and [frontend](https://github.com/shoomkloom/dbmcp-app/blob/master/LICENSE).
- Created: 2025-08-21
- CI: Neither the server nor the companion [frontend](https://github.com/shoomkloom/dbmcp-app) has a public CI configuration.
- Status: rejected
- Rejection reason: Automated quality checks are not configured in CI.

### DeriveODM

- URL: <https://github.com/yuval-a/deriveODM>
- Submitted: [awesome-mongodb #63](https://github.com/ramnes/awesome-mongodb/pull/63), [#90](https://github.com/ramnes/awesome-mongodb/pull/90) (as DeriveJS)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2018-01-24
- CI: No CI configuration in the public repository.
- Status: rejected
- Rejection reason: Automated quality checks are not configured in CI.

### Dynaboard

- URL: <https://dynaboard.com/>
- Submitted: [awesome-mongodb #117](https://github.com/ramnes/awesome-mongodb/pull/117)
- Evaluated: 2026-12-18
- License: The [public GitHub organization](https://github.com/dynaboard) provides open-source app templates and desktop downloads, but no open-source implementation of the submitted low-code IDE was found.
- Status: rejected
- Rejection reason: No open-source license for the low-code IDE was found.

### FactorJS (Fiction)

- URL: <https://github.com/fictionco/fiction>
- Submitted: [awesome-mongodb #80](https://github.com/ramnes/awesome-mongodb/pull/80) (as Factor Platform)
- Evaluated: 2026-12-18
- License: The current [README](https://github.com/fictionco/fiction#license) declares GPLv2, while the [package manifest](https://github.com/fictionco/fiction/blob/dev/package.json) declares MIT. Both are open-source licenses, although the declarations differ.
- Created: 2019-03-04
- CI: GitHub's [scheduled CodeQL analysis](https://github.com/fictionco/fiction/actions/runs/24185601242) passed in April 2026.
- Documentation: The original [MongoDB integration instructions](https://github.com/fictionco/fiction/blob/dev/.ref/.ref-old/.ref/__docs/integrations/mongo-local/index.md) are preserved in the historical reference tree. The current [core package](https://github.com/fictionco/fiction/blob/dev/@fiction/core/package.json) uses PostgreSQL dependencies and has no MongoDB driver dependency. No current MongoDB usage guide was found.
- Status: rejected
- Rejection reason: The maintained version no longer documents how to use the submitted MongoDB integration.

### Flask-MongoEngine (flask-mongoengine-3)

- URL: <https://github.com/idoshr/flask-mongoengine>
- Submitted: [awesome-mongodb #123](https://github.com/ramnes/awesome-mongodb/pull/123)
- Evaluated: 2026-12-18
- License: [BSD-3-Clause](https://github.com/idoshr/flask-mongoengine/blob/master/LICENSE.md)
- Created: 2023-05-10 ([JSON provider fix](https://github.com/idoshr/flask-mongoengine/commit/7b1e11192790a4ae80ad65a896b375e16da7b177), the first implementation change in the maintained fork's independent history). The repository was created on 2021-09-14 and shares its history with the upstream project through [2022-08-16](https://github.com/MongoEngine/flask-mongoengine/commit/d4526139cb1e2e94111ab7de96bb629d574c1690).
- CI: [Configures tests against MongoDB 4.4 through 8.0](https://github.com/idoshr/flask-mongoengine/blob/master/.github/workflows/tests.yml). Test workflow runs are no longer retained, but a [successful CodeQL run](https://github.com/idoshr/flask-mongoengine/actions/runs/25951894672) verifies automated Python code analysis on the current source.
- Documentation: The [documentation](https://flask-mongoengine-3.readthedocs.io/en/latest/) covers installation, MongoEngine configuration and integration with Flask.
- Relevance: Integrates Flask applications with MongoEngine, WTForms and Flask Debug Toolbar.
- Functionality and maintenance: [Version 1.1.0 is published on PyPI](https://pypi.org/project/flask-mongoengine-3/), and a [pagination bug fix](https://github.com/idoshr/flask-mongoengine/pull/16) was merged in November 2025.
- Status: accepted

### Leaf ORM

- URL: <https://github.com/eman-development-design/Leaf-Orm>
- Submitted: [awesome-mongodb #47](https://github.com/ramnes/awesome-mongodb/pull/47)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2018-04-09
- CI: No automated quality-check configuration in the public repository, which is archived.
- Status: rejected
- Rejection reason: Automated quality checks are not configured in CI.

### LibreDB Studio

- URL: <https://github.com/libredb/libredb-studio>
- Submitted: [awesome-mongodb #169](https://github.com/ramnes/awesome-mongodb/pull/169), closed as a duplicate of [#163](https://github.com/ramnes/awesome-mongodb/pull/163)
- Evaluated: 2026-12-18
- License: MIT for the main application and the [bundled MongoDB provider](https://github.com/libredb/libredb-studio-plugins/tree/main/providers/mongodb).
- Created: 2025-12-23
- CI: [Passing application lint, build, unit, integration and end-to-end checks](https://github.com/libredb/libredb-studio/actions/runs/50240697609), plus [passing MongoDB live checks in the provider repository](https://github.com/libredb/libredb-studio-plugins/actions/runs/50263062969).
- Documentation: The [README](https://github.com/libredb/libredb-studio#readme) covers installation and the [provider guide](https://github.com/libredb/libredb-studio-plugins/blob/main/providers/mongodb/docs/mongodb.md) documents the MongoDB integration.
- Relevance: Self-hosted browser and desktop database client with MongoDB collection and query management.
- Functionality and maintenance: The MongoDB provider ships with the application, which publishes [regular releases](https://github.com/libredb/libredb-studio/releases), and the provider's December 18 live checks passed.
- Status: accepted

### Mingo

- URL: <https://mingo.io/>
- Submitted: [awesome-mongodb #75](https://github.com/ramnes/awesome-mongodb/pull/75)
- Evaluated: 2026-12-18
- License: Proprietary. The [EULA](https://mingo.io/eula) covers the free and commercial binary distributions and restricts modification and distribution.
- Status: rejected
- Rejection reason: The MongoDB client is not available under an open-source license.

### momo

- URL: <https://github.com/tans/momo>
- Submitted: [awesome-mongodb #82](https://github.com/ramnes/awesome-mongodb/pull/82)
- Evaluated: 2026-12-18
- License: ISC, declared in [package.json](https://github.com/tans/momo/blob/master/package.json).
- Created: 2020-02-02
- CI: No CI configuration. The manifest's test script is a placeholder that exits with an error.
- Status: rejected
- Rejection reason: Automated quality checks are not configured in CI.

### Mongo Management Studio

- URL: <https://www.litixsoft.de/> (publisher; the submitted product site is unavailable)
- Submitted: [awesome-mongodb #55](https://github.com/ramnes/awesome-mongodb/pull/55)
- Evaluated: 2026-12-18
- License: The publisher's [MIT-licensed localization repository](https://github.com/litixsoft/mongo-management-studio-localization) contains translation files. No open-source license for the application was identified.
- Status: rejected
- Rejection reason: No open-source license for the MongoDB client was found.

### MongoDB Atlas

- URL: <https://www.mongodb.com/products/platform/atlas-database>
- Submitted: [awesome-mongodb #25](https://github.com/ramnes/awesome-mongodb/pull/25), [#59](https://github.com/ramnes/awesome-mongodb/pull/59)
- Evaluated: 2026-12-18
- License: Commercial hosted service under the [MongoDB Cloud Terms of Service](https://www.mongodb.com/legal/terms-and-conditions/cloud). MongoDB confirms that the [Atlas service software is closed source](https://www.mongodb.com/community/forums/t/question-about-ssplv1/136914/2).
- Status: rejected
- Rejection reason: The managed database service is not available under an open-source license.

### MongoDB Atlas App Services

- URL: <https://www.mongodb.com/docs/atlas/app-services/>
- Submitted: [awesome-mongodb #25](https://github.com/ramnes/awesome-mongodb/pull/25) (as MongoDB Stitch)
- Evaluated: 2026-12-18
- License: Hosted service under the [MongoDB Cloud Terms of Service](https://www.mongodb.com/legal/terms-and-conditions/cloud). The [service was renamed](https://www.mongodb.com/legal/sla/realm) from Stitch to Realm and later Atlas App Services. No open-source implementation of the hosted backend was found.
- Status: rejected
- Rejection reason: No open-source license for the backend service was found.

### MongoDB Cloud Manager

- URL: <https://www.mongodb.com/docs/cloud-manager/>
- Submitted: [awesome-mongodb #25](https://github.com/ramnes/awesome-mongodb/pull/25)
- Evaluated: 2026-12-18
- License: Hosted management and backup service under the [MongoDB Cloud Terms of Service](https://www.mongodb.com/legal/terms-and-conditions/cloud). No open-source implementation of the service was found.
- Status: rejected
- Rejection reason: No open-source license for the management service was found.

### mongodb-to-elasticsearch

- URL: <https://github.com/dataworkstr/mongodb-to-elasticsearch>
- Submitted: [awesome-mongodb #19](https://github.com/ramnes/awesome-mongodb/pull/19)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2016-07-27
- CI: No CI configuration in the public repository.
- Status: rejected
- Rejection reason: Automated quality checks are not configured in CI.

### mongoose-profiler

- URL: <https://github.com/kelp404/mongoose-profiler>
- Submitted: [awesome-mongodb #76](https://github.com/ramnes/awesome-mongodb/pull/76)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2019-04-12
- CI: The [lint and test workflow](https://github.com/kelp404/mongoose-profiler/blob/master/.github/workflows/test.yml) targets `ubuntu-20.04`, a GitHub-hosted runner image [retired in April 2025](https://github.blog/changelog/2025-01-15-github-actions-ubuntu-20-runner-image-brownout-dates-and-other-breaking-changes/). No retained successful runs were found.
- Status: rejected
- Rejection reason: The configured CI tests cannot run on the retired runner image.

### Mongrel

- URL: <https://visorcraft.com/workbench>
- Evaluated: 2026-12-12
- License: Proprietary. [VisorCraft identifies the Mongrel workbench as closed source](https://www.visorcraft.com/news/2026/07/building-in-the-open/).
- Status: rejected
- Rejection reason: The workbench has no open-source license.

### Mongster

- URL: <https://github.com/mallgroup/mal-mongster>
- Submitted: [awesome-mongodb #78](https://github.com/ramnes/awesome-mongodb/pull/78)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2019-08-22
- CI: The [Travis test configuration](https://github.com/mallgroup/mal-mongster/blob/master/.travis.yml) refers to the legacy Travis service via the README badge. The [API image build workflow](https://github.com/mallgroup/mal-mongster/blob/master/.github/workflows/docker-publish-api.yml) remains configured, but no retained successful GitHub Actions runs were found.
- Documentation: The [README](https://github.com/mallgroup/mal-mongster#readme) describes Docker Compose installation and its MongoDB cluster control panel.
- Relevance: Manages MongoDB replica sets and nodes.
- Functionality and maintenance: The [last release](https://github.com/mallgroup/mal-mongster/releases/tag/v4.4.6) was in May 2021. The current [Compose configuration](https://github.com/mallgroup/mal-mongster/blob/master/docker-compose.yml) still uses a MongoDB 4.4.6 image, and [MongoDB 4.4 reached end of life in February 2024](https://www.mongodb.com/legal/support-policy/lifecycles).
- Status: rejected
- Rejection reason: Maintenance could not be established for a supported MongoDB deployment, and CI execution could not be verified.

### MQLens

- URL: <https://github.com/mqlens/mqlens-mongodb>
- Evaluated: 2026-12-12
- License: Apache-2.0
- Created: 2026-05-29
- CI: [Runs frontend unit tests and backend integration tests against MongoDB](https://github.com/mqlens/mqlens-mongodb/blob/dev/.github/workflows/ci.yml).
- Documentation: The [getting-started guide](https://mqlens.com/docs/) covers installation and the first connection.
- Relevance: Desktop client dedicated to browsing, querying, and managing MongoDB.
- Functionality and maintenance: The project publishes [desktop builds](https://github.com/mqlens/mqlens-mongodb/releases) and has recent [passing CI runs](https://github.com/mqlens/mqlens-mongodb/actions/runs/48791575540).
- Status: accepted

### NoSQL Manager for MongoDB

- URL: <https://www.nosqlmanager.com/>
- Submitted: [awesome-mongodb #54](https://github.com/ramnes/awesome-mongodb/pull/54)
- Evaluated: 2026-12-18
- License: Vendor-issued [commercial application licenses](https://www.nosqlmanager.com/purchase?lic=site). No open-source license for the MongoDB client was found.
- Status: rejected
- Rejection reason: No open-source license for the MongoDB client was found.

### NoSQLSync

- URL: <https://github.com/NoSQLSync/nosqlsync>
- Submitted: [awesome-mongodb #190](https://github.com/ramnes/awesome-mongodb/pull/190) (hosted NoSQLSync service)
- Evaluated: 2026-12-18
- License: The project describes itself as [open core](https://nosqlsync.com/about). Its [standalone CLI](https://github.com/NoSQLSync/nosqlsync#license) is MIT OR Apache-2.0 and performs bulk migrations without the hosted service.
- Created: 2026-10-23
- CI: [Passing formatting, Clippy, workspace tests and end-to-end migration tests using MongoDB and PostgreSQL](https://github.com/NoSQLSync/nosqlsync/actions/runs/40003124906).
- Documentation: The [getting-started guide](https://github.com/NoSQLSync/nosqlsync/blob/main/docs/getting-started.md) covers installation, schema planning, migration and validation.
- Relevance: Migrates MongoDB data to PostgreSQL with automatic relational schema mapping, resumable bulk loads and validation. Live CDC and additional target databases are outside the open-source CLI's scope.
- Functionality and maintenance: The [v0.1.3 release](https://github.com/NoSQLSync/nosqlsync/releases/tag/v0.1.3) provides installable binaries, and the MongoDB-to-PostgreSQL end-to-end tests passed.
- Status: accepted

### Nucleon Database Master

- URL: <https://nucleonsoftware.com/products/database-master>
- Submitted: [awesome-mongodb #53](https://github.com/ramnes/awesome-mongodb/pull/53)
- Evaluated: 2026-12-18
- License: No public source repository or open-source license for the application was identified on the submitted product site.
- Status: rejected
- Rejection reason: No open-source license for the database client was found.

### OLake Go

- URL: <https://github.com/datazip-inc/olake-go>
- Evaluated: 2026-12-12
- License: Apache-2.0
- Created: 2024-10-15
- CI: Runs container-backed unit tests and Go build and lint checks. [Unit test run](https://github.com/datazip-inc/olake-go/actions/runs/48974807636), [build and lint run](https://github.com/datazip-inc/olake-go/actions/runs/48974807706).
- Documentation: The [quickstart](https://olake.io/docs/getting-started/quickstart/) and [MongoDB connector guide](https://olake.io/docs/connectors/mongodb/) cover Docker setup, connection configuration, and sync modes.
- Relevance: Replicates MongoDB data to Apache Iceberg or Parquet with full and incremental sync modes.
- Functionality and maintenance: The project publishes [regular releases](https://github.com/datazip-inc/olake-go/releases), and the MongoDB guide links to an [end-to-end replication example](https://olake.io/docs/integrations/mongodb-to-iceberg/).
- Status: accepted

### Percona Monitoring and Management

- URL: <https://github.com/percona/pmm>
- Submitted: [awesome-mongodb #36](https://github.com/ramnes/awesome-mongodb/pull/36)
- Evaluated: 2026-12-18
- License: [AGPLv3 server and Apache-2.0 client](https://github.com/percona/pmm#license).
- Created: 2016-04-17
- CI: [Passing PMM agent tests against MongoDB and Percona Server for MongoDB](https://github.com/percona/pmm/actions/runs/50325590543) across several server versions, plus other API and UI checks.
- Documentation: The [MongoDB connection guide](https://docs.percona.com/percona-monitoring-and-management/3/install-pmm/install-pmm-client/connect-database/mongodb.html) describes configuring monitoring privileges and query analytics.
- Relevance: Self-hosted monitoring of MongoDB metrics, replica sets, and query performance.
- Functionality and maintenance: [Version 3.12.0](https://github.com/percona/pmm/releases/tag/v3.12.0) was released on December 16, 2026, and agent integration tests passed on December 18.
- Status: accepted

### Portabase

- URL: <https://github.com/Portabase/portabase>
- Evaluated: 2026-12-12
- License: Apache-2.0 for the dashboard and the [backup agent](https://github.com/Portabase/agent).
- Created: 2024-10-19
- CI: The dashboard runs end-to-end tests with the agent, and the agent runs Rust tests with coverage. [Dashboard test run](https://github.com/Portabase/portabase/actions/runs/48547857750), [agent test run](https://github.com/Portabase/agent/actions/runs/47780064732).
- Documentation: The [installation guide](https://portabase.io/docs/installation) covers dashboard and agent setup, and the [MongoDB guide](https://portabase.io/docs/agent/db/mongodb) explains database configuration.
- Relevance: Schedules MongoDB backups and restores them using MongoDB Database Tools.
- Functionality and maintenance: The dashboard and agent both publish releases. The [supported data sources](https://portabase.io/docs#supported-data-sources) list the tested MongoDB versions.
- Status: accepted

### QueryAssist for MongoDB

- URL: `queryassist.com` (submitted product site was unreachable)
- Submitted: [awesome-mongodb #51](https://github.com/ramnes/awesome-mongodb/pull/51)
- Evaluated: 2026-12-18
- License: The [submitter's public GitHub profile](https://github.com/queryassist) contains forks of resource lists. No application source repository or open-source license was identified.
- Status: rejected
- Rejection reason: No open-source license for the MongoDB client was found.

### Rustyrobo

- URL: <https://github.com/Tatayoyoh/rustyrobo>
- Evaluated: 2026-12-12
- License: Apache-2.0
- Created: 2026-10-21
- CI: [Runs Rust tests, linting, and live MongoDB and UI tests](https://github.com/Tatayoyoh/rustyrobo/blob/main/.github/workflows/ci.yml).
- Documentation: The [README](https://github.com/Tatayoyoh/rustyrobo#readme) provides installation steps, feature descriptions, and screenshots.
- Relevance: Desktop MongoDB client modeled on Robo 3T with document editing and an embedded shell.
- Functionality and maintenance: The project publishes [desktop builds](https://github.com/Tatayoyoh/rustyrobo/releases) and has a recent [passing run of its live tests](https://github.com/Tatayoyoh/rustyrobo/actions/runs/43846350264).
- Status: accepted

### ScaffoldHub

- URL: <https://scaffoldhub.io/>
- Submitted: [awesome-mongodb #74](https://github.com/ramnes/awesome-mongodb/pull/74)
- Evaluated: 2026-12-18
- License: Proprietary. The [software license agreement](https://scaffoldhub.io/docs/license) restricts publication and redistribution of the generator's source and templates.
- Status: rejected
- Rejection reason: The generator is not available under an open-source license.

### Velt Sample Apps

- URL: <https://github.com/velt-js/sample-apps>
- Submitted: [awesome-mongodb #155](https://github.com/ramnes/awesome-mongodb/pull/155)
- Evaluated: 2026-12-18
- License: ISC, as declared in the [sample repository README](https://github.com/velt-js/sample-apps#readme). The MongoDB demo stores application data locally but requires the Velt cloud for collaboration synchronization and rendering, as explained in Velt's [self-hosting documentation](https://velt.ai/self-hosting).
- Status: rejected
- Rejection reason: The submitted collaboration functionality requires Velt's proprietary cloud service.

### WebMongo

- URL: <https://github.com/jozsefsallai/webmongo>
- Submitted: [awesome-mongodb #88](https://github.com/ramnes/awesome-mongodb/pull/88)
- Evaluated: 2026-12-18
- License: MIT
- Created: 2020-04-16
- CI: The [CI workflow](https://github.com/jozsefsallai/webmongo/blob/master/.github/workflows/ci.yml) configures application and documentation linting on Node.js 10 and 12. No retained successful runs were found.
- Documentation: The [deployment guide](https://webmongo.vercel.app/docs/deployment.html) explains how to deploy the web UI.
- Relevance: Browser-based MongoDB client for managing collections and documents.
- Functionality and maintenance: The last default-branch commit was in October 2021, and subsequent [dependency updates](https://github.com/jozsefsallai/webmongo/pull/40) remain open as of evaluation.
- Status: rejected
- Rejection reason: Maintenance and execution of current automated quality checks could not be established.

### Yaw Terminal

- URL: <https://yaw.sh/>
- Submitted: [awesome-mongodb #143](https://github.com/ramnes/awesome-mongodb/pull/143)
- Evaluated: 2026-12-18
- License: Proprietary under the [Yaw Terminal terms](https://yaw.sh/terms/). The [public repository](https://github.com/YawLabs/yaw-feedback) is a feedback tracker.
- Status: rejected
- Rejection reason: The terminal's MongoDB client is not available under an open-source license.
