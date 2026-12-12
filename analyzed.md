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

### Beekeeper Studio

- URL: <https://github.com/beekeeper-studio/beekeeper-studio>
- Evaluated: 2026-12-12
- License: GPLv3 for the community edition. The [MongoDB client code](https://github.com/beekeeper-studio/beekeeper-studio/blob/master/apps/studio/src-commercial/backend/lib/db/clients/mongodb.ts) falls under the [commercial code license](https://github.com/beekeeper-studio/beekeeper-studio/blob/master/LICENSE-COMMERCIAL.md).
- Status: rejected
- Rejection reason: The MongoDB client is available under a commercial license only.

### Mongrel

- URL: <https://visorcraft.com/workbench>
- Evaluated: 2026-12-12
- License: Proprietary. [VisorCraft identifies the Mongrel workbench as closed source](https://www.visorcraft.com/news/2026/07/building-in-the-open/).
- Status: rejected
- Rejection reason: The workbench has no open-source license.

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
