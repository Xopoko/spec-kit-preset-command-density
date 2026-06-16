# Verification Notes

## Source

- Upstream issue: `github/spec-kit#2943`
- Upstream proof-of-concept PR: `github/spec-kit#2944`
- Source fork branch:
  `https://github.com/Xopoko/spec-kit/tree/chore/2943-compress-command-templates`
- Source commit: `12af048a2592a87c805f46e4a0d832ff50f79687`
- Original upstream base: `github/spec-kit@f2710f32cf8d1e32fa7fb15f0b08005c118f00a3`

## Compression Contract

Each command override was compared against the corresponding upstream command
template with these invariants:

- YAML frontmatter preserved, including descriptions, handoffs, scripts, tools,
  and agent routing metadata;
- fenced command and literal output-template blocks preserved, including
  `EXECUTE_COMMAND:` hook payloads;
- placeholders and path tokens preserved, including `$ARGUMENTS`, `{SCRIPT}`,
  curly-brace placeholders, and `.specify/` paths;
- numbered workflow steps preserved;
- MUST, NEVER, and "do not" rules preserved;
- no behavioral weakening of prerequisite checks, hook ordering, file-writing
  rules, validation scope, or task execution constraints.

## Review Findings

The first adversarial pass found real semantic losses in five of the nine
compressed commands, including dropped "do not" rules, weakened output-format
requirements, and over-collapsed rule groups. Those were repaired before the
upstream issue and PR were opened.

The proof-of-concept PR then received review feedback on `speckit.checklist`:
some guidance had been compressed into dense multi-clause sentences. The final
version restores one-rule-per-bullet structure for labeled NOT/FOR examples,
clarifying-question rules, context-loading strategy, file create/append/preserve
rules, quality dimensions, and item structure.

## Local Validation

Validation performed on the source branch:

```text
analyze: chars 10486 -> 8307, invariants pass
checklist: chars 19881 -> 14497, invariants pass
clarify: chars 17012 -> 13113, invariants pass
constitution: chars 8215 -> 6117, invariants pass
implement: chars 10944 -> 8760, invariants pass
plan: chars 7181 -> 5279, invariants pass
specify: chars 17395 -> 13141, invariants pass
tasks: chars 9947 -> 7839, invariants pass
taskstoissues: chars 4081 -> 2885, invariants pass
```

The source branch also passed the Spec Kit test suite and a `specify init`
render smoke test before the upstream PR was opened.

For this preset package, validate with:

```bash
python3 - <<'PY'
from pathlib import Path
from specify_cli.presets import PresetManifest
PresetManifest(Path("preset.yml"))
print("manifest ok")
PY

specify preset add --dev /path/to/spec-kit-preset-command-density
specify preset resolve speckit.specify
specify preset list
specify preset remove command-density
```
