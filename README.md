# Command Density

Command Density is a Spec Kit preset that replaces the nine core
`/speckit.*` command prompts with denser versions of the same workflows.

It is for teams that want the standard Spec Kit behavior with less repeated
prompt prose loaded into agent context. It does not change generated artifact
templates, scripts, paths, handoffs, command names, or workflow semantics.

## What It Overrides

| Command | Purpose |
| --- | --- |
| `speckit.specify` | Create or update a feature specification |
| `speckit.clarify` | Ask targeted clarification questions and update the spec |
| `speckit.plan` | Produce the implementation plan and design artifacts |
| `speckit.tasks` | Generate dependency-ordered tasks |
| `speckit.analyze` | Check spec, plan, and tasks consistency |
| `speckit.implement` | Execute the implementation plan from tasks |
| `speckit.checklist` | Generate requirements-quality checklists |
| `speckit.constitution` | Create or update the project constitution |
| `speckit.taskstoissues` | Convert tasks into GitHub issues |

## Design Rules

The compression is editorial, not behavioral:

- command frontmatter, scripts, and handoffs were preserved;
- hook output blocks and literal command/output templates were preserved;
- placeholders such as `$ARGUMENTS`, `{SCRIPT}`, path tokens, and `.specify/`
  references were preserved;
- numbered steps, MUST/NEVER rules, and "do not" rules were preserved;
- one-rule-per-bullet structure was kept after review feedback on
  `github/spec-kit#2944`.

The reduction comes from removing repeated explanation, redundant examples, and
boilerplate phrasing while keeping the operational contracts intact.

## Measurements

Measured with `o200k_base` on the command files:

| Command | Tokens before | Tokens after | Reduction |
| --- | ---: | ---: | ---: |
| `speckit.analyze` | 2,282 | 1,854 | 19% |
| `speckit.checklist` | 4,460 | 3,257 | 27% |
| `speckit.clarify` | 3,638 | 2,849 | 22% |
| `speckit.constitution` | 1,764 | 1,309 | 26% |
| `speckit.implement` | 2,810 | 2,281 | 19% |
| `speckit.plan` | 1,635 | 1,206 | 26% |
| `speckit.specify` | 3,824 | 3,016 | 21% |
| `speckit.tasks` | 2,326 | 1,832 | 21% |
| `speckit.taskstoissues` | 964 | 697 | 28% |
| **Total** | **23,703** | **18,301** | **23%** |

## Installation

From the community catalog, after the catalog entry is accepted:

```bash
specify preset add command-density
```

Directly from the release archive:

```bash
specify preset add --from https://github.com/Xopoko/spec-kit-preset-command-density/archive/refs/tags/v1.0.0.zip
```

For local development:

```bash
specify preset add --dev /path/to/spec-kit-preset-command-density
```

## Verification

See [docs/verification.md](docs/verification.md) for the source branch,
invariants, review history, and local validation steps.

## AI Disclosure

The initial compression drafts were produced with LLM assistance, then checked
with deterministic invariants and adversarial semantic review. The final preset
package was assembled and tested from those reviewed command overrides.

## License

MIT
