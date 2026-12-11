# Contributing

Project suggestions are welcome, including submissions from project maintainers.

Submit a pull request to add a project, correct an existing entry, or request its removal.

## Development dependencies

- [prek](https://github.com/j178/prek)
- [gitlint](https://github.com/jorisroovers/gitlint)
- Node.js 22 or later

## Installing hooks and linters

```bash
npm ci
prek install --verbose --force
gitlint install-hook
```

## Submitting an addition

### Application requirements

To be considered for inclusion, a project must:

- Provide meaningful functionality for MongoDB users.
- Be available under an open-source license.
- Have existed for at least 30 days.
- Provide sufficient documentation to install and use the software.
- Have relevant automated quality checks configured in CI.
- Be functional and maintained.

There are no minimum requirements for GitHub stars, downloads, external users, or release versions.

### Editing README

Put your project under an existing suitable section (e.g., "### Caching"). If no relevant section exists, add a new one. The following sections currently have no candidates:

- Drivers and ODMs
- Query and performance optimization
- Database administration
- Monitoring and observability
- Migration and backup
- Testing and development tools
- Command-line tools
- GUI and web interfaces
- Integrations
