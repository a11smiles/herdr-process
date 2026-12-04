# Herdr project process

Each project has one Director in Herdr. Projects share a user installation under `~/.process` and keep their own configuration in `.process/project.json`.

Install a signed distribution through **Agent Instructions → Update** in the Director mod. The [installation guide](.process/guide/installation.md) covers registration, machine configuration, and project-specific harness and model selection. The [operations guide](.process/guide/operations.md) covers running a project and recovering work.

The shared runtime lives in [`.process`](.process). Run its tests from a clean checkout using the [test instructions](process-development/README.md).
