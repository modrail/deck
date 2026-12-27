# Modrail

Modrail holds the skills, agents, rules and hooks that Rune installs.

## Editing rules

Edit shared rules in `runes/<module>/rules/`, such as `runes/core/rules/`. Leave installed copies alone.

Within `rules/`, Rune looks for the same filename in `user/`, `<provider>/<model-id>/`, then `<provider>/`. The first match wins. If it sets `mode: replace` or omits `mode`, only that variant supplies the prose.

From the repository root, run `REQUIRE_GATES=1 prek run -v vale rumdl --files FILE` with the edited path. Check the output for skipped or filtered files.

## Conventions

- Run `make install` once after cloning to install the check tools and activate the commit and push hooks. Without `prek`, `make validate` runs only the secret scan.
- Commit format: `type: description` (feat, fix, docs, chore, refactor, test), lowercase, no scope.
- Every text file ends with a newline. 4-space indentation. No tabs outside Makefiles.
