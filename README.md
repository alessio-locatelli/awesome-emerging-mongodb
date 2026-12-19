# Awesome Emerging MongoDB

A curated list of emerging and lesser-known open-source MongoDB libraries, tools, frameworks, and applications.

Discover promising projects before they become widely adopted and explore alternatives to established solutions.

## Why this list exists

New open-source projects often face a chicken-and-egg problem: they need visibility to attract their first users, but existing adoption is often a prerequisite for gaining visibility.

This list aims to bridge that gap by helping developers discover useful software regardless of its popularity. Projects do not need an established user base, a minimum GitHub star count, or a stable major release to be included.

## Projects

### Backup and Restore

- [Portabase](https://github.com/Portabase/portabase) - Self-hosted backup scheduling and restores for MongoDB, including Atlas and self-hosted replica sets ([MongoDB setup guide](https://portabase.io/docs/agent/db/mongodb)).

### Caching

- [client-query-cache](https://github.com/alessio-locatelli/client-query-cache) - Client-side query caching for PyMongo with automatic change-stream invalidation and optional shared caching across processes.

### Data Migration

- [dbclone](https://github.com/phuthuycoding/dbclone) - Clones MongoDB databases or selected collections between servers using parallel, streamed dump and restore operations.
- [NoSQLSync](https://github.com/NoSQLSync/nosqlsync) - CLI for migrating MongoDB data to PostgreSQL with automatic relational schema mapping, resumable bulk loads, and validation.

### Data Replication

- [OLake Go](https://github.com/datazip-inc/olake-go) - Replicates MongoDB collections to Apache Iceberg or Parquet with parallel full loads and change data capture.

### GUI Tools

- [Adminer](https://github.com/vrana/adminer) - Single-file PHP database manager with an alpha MongoDB driver plugin for browsing and editing documents ([plugin installation](https://www.adminer.org/en/plugins/)).
- [DbGate](https://github.com/dbgate/dbgate) - Desktop and self-hosted web database manager with MongoDB document editing, a JSON view, and a JavaScript query editor.
- [LibreDB Studio](https://github.com/libredb/libredb-studio) - Self-hosted browser and desktop database client with MongoDB collection and query management.
- [mongo-express](https://github.com/mongo-express/mongo-express) - Self-hosted web admin interface for MongoDB databases, collections, documents, and GridFS files.
- [MongoBuddy](https://github.com/terebentina/mongo-buddy) - Lightweight desktop MongoDB client with inline document editing, aggregation queries, and query history.
- [Mongoku](https://github.com/huggingface/Mongoku) - Self-hosted web client for querying and editing MongoDB documents, with mappings for navigating between related documents.
- [Mongonaut](https://github.com/withzu/mongonaut) - Self-hosted web interface that edits documents as Extended JSON to preserve BSON types, with OIDC and database- and collection-level permissions.
- [MQLens](https://github.com/mqlens/mqlens-mongodb) - Desktop MongoDB client with an aggregation pipeline builder, visual explain plans, and schema analysis.
- [Rustyrobo](https://github.com/Tatayoyoh/rustyrobo) - Rust rewrite of Robo 3T with document editing, an embedded shell, and support for MongoDB 3.6 through 8.x.

### Monitoring

- [Percona Monitoring and Management](https://github.com/percona/pmm) - Self-hosted monitoring platform for MongoDB metrics, replica sets, and query analytics.

### Web Framework Integration

- [Flask-MongoEngine](https://github.com/idoshr/flask-mongoengine) - Flask integration for MongoEngine with optional WTForms and Flask Debug Toolbar support.

## Support emerging projects

If you discover a useful project, consider trying it, reporting issues, providing feedback, contributing, or starring its repository.

If you find this list useful, star it to bookmark it and help others discover it.

## Related lists

We evaluate projects independently of other lists. Listed projects can stay here as they gain adoption.

For established projects and other MongoDB resources, see:

- [Awesome MongoDB](https://github.com/ramnes/awesome-mongodb)

## Disclaimer

Inclusion is not a certification of software quality, security, or production readiness. Evaluate each project against your own requirements before adopting it.
