# Changelog

## 0.1.0 (unreleased)

Initial release candidate for the GraphSpec v1 protocol.

### Migrating an earlier preview

GraphSpec was previously named LightSpec. No package was published under the old name. The rename has no aliases for the package, the executable or the environment variables. Update a project that used a preview as follows:

| LightSpec preview                     | GraphSpec                          |
| ------------------------------------- | ---------------------------------- |
| `@zaytra/lightspec`                   | `@zaytra/graphspec`                |
| `lightspec` executable                | `graphspec`                        |
| `lightspec.yml` or `light-spec.yml`   | `graphspec.yml`                    |
| `.lightspec/results`                  | `.graphspec/results`               |
| `LIGHT_SPEC.md`                       | `GRAPH_SPEC.md`                    |
| `LIGHT_SPEC_*` environment variables  | `GRAPH_SPEC_*`                     |
| `light_spec_unittest.py`              | `graph_spec_unittest.py`           |
| `lightspec:` or `light-spec:`         | `graphspec:` Playwright annotation |
| `lightspec-<attempt>` artifact        | `graphspec-<attempt>`              |
| `automation/lightspec-statuses`       | `automation/graphspec-statuses`    |
| `zaytra-labs/lightspec` workflow refs | `zaytra-labs/graphspec`            |

1. Install the reviewed `@zaytra/graphspec` archive, remove the old package and update imports.
2. Rename the configuration file and review custom paths. The CLI stops with a diagnostic while an old configuration file remains.
3. Update existing hooks and workflows. Initialization preserves existing workflows and refuses to replace hooks. Remove `.github/workflows/lightspec.yml` if you generate a new workflow.
4. Ignore `.graphspec/`, delete `.lightspec/` and collect fresh results. The configuration file is part of the project fingerprint, so earlier results are stale.
5. Update Playwright annotation prefixes when convenient. Both earlier prefixes remain readable.

### Changes

- Describe the whole method in `GRAPH_SPEC.md`, a self-contained document that people and agents can follow in any repository without installing anything.
- Compose Markdown specifications and validate implementation changes in Git.
- Link active test declarations to scenarios, public operations and browser requirements.
- Collect Node, Jest, Vitest, Playwright and Python unittest observations. Accept external reports and configurable CI commands.
- Require fresh evidence to claim verification after a requirement changes. Propose clearing unsupported verification after a complete run.
- Reuse complete pull request results on main when the tested tree and inputs match, including after a squash merge.
- Bind catalogs to test sources and honor Git ignore rules.
- Check tracked files, Git messages and pull request text for non-Latin letters. Optionally enforce an English specification policy.
- Publish schemas and conformance vectors for independent implementations.
