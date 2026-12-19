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

CI runs the same hooks on every pull request and checks each commit message with gitlint. Commit titles must follow [Conventional Commits](https://www.conventionalcommits.org/).

## Submitting an addition

### Project requirements

To be considered for inclusion, a project must:

- **MongoDB relevance.** The project must address at least one identifiable use case for MongoDB users. Multi-database projects are eligible.
- **License.** The MongoDB functionality being listed must be available under an open-source license and usable without proprietary components from the project. Check the license terms for the relevant component against the [Open Source Definition](https://opensource.org/osd), including the rights to use, modify, and redistribute the code. Optional commercial extensions, hosting, support, and paid distributions are compatible with inclusion.
- **Project age.** The project must be at least 30 days old. Use the earliest verifiable date when a functional implementation was public. The repository creation date is a reasonable proxy when it reflects the project's history. Follow the project through repository renames, transfers, and migrations. For a fork, count from when it became a distinct, functional project. If an existing project adds MongoDB support later, use the age of the project as a whole.
- **Documentation.** Users must be able to understand what the software does, install or build it, and see how to use it with MongoDB. A README can provide all of this.
- **Automated checks.** The project must have relevant automated quality checks configured in CI. Look for evidence that the checks run. Tests, linting, type checks, and build checks can all count.
- **Functionality and maintenance.** The project must be functional and maintained. Public evidence can include source code, successful CI runs, releases, reproducible examples, or demonstrations. For multi-database tools, look for evidence specific to the MongoDB functionality. Consider a smoke test if public evidence is inconclusive. A stable project may need few changes.

There are no minimum requirements for GitHub stars, downloads, external users, release versions, or test coverage.

### Editing README

Put your project under an existing suitable section (e.g., "### Caching"). If no relevant section exists, add a new one.

Link to the canonical public source repository by default. Link directly to the MongoDB documentation if it offers readers a substantially better starting point.

### Recording evaluations

Contributors can submit a README entry and optionally include supporting evidence in the pull request. List maintainers verify eligibility and record the decision in [analyzed.md](analyzed.md). For maintainer-initiated additions, include the evaluation in the same pull request.
