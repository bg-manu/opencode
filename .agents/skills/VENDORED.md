# Vendored agent skills

These folders give every coding agent in this repo the same skills, including
cloud agents that can't install plugins (Claude Code on the web, Codex cloud,
Cursor background agents).

| Pack | Source | Commit | License |
|---|---|---|---|
| Ponytail (6 skills: `ponytail`, `ponytail-review`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`) | https://github.com/DietrichGebert/ponytail | `ebd8654` | MIT, see `LICENSES/ponytail.txt` |
| Superpowers (15 skills: `brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, …) | https://github.com/obra/superpowers | `22f0b46` | MIT, see `LICENSES/superpowers.txt` |

## Layout

| Path | What it is | Who reads it |
|---|---|---|
| `.agents/skills/<name>/` | The real files (single source of truth) | Codex, Cursor |
| `.claude/skills/<name>` | Symlink to `../../.agents/skills/<name>` | Claude Code |

There are no `.cursor/skills` or `.codex/skills` links on purpose: Cursor
already loads `.agents/skills` (and `.claude/skills` for compatibility), and
Codex reads `.agents/skills`. Extra links would make each skill show up twice.

## What you don't get from vendoring

- Superpowers' plugin `SessionStart` hook isn't included, so `using-superpowers`
  is not injected automatically. The skills still trigger from their
  descriptions; say "use superpowers" or invoke `/using-superpowers` to bootstrap.
- Ponytail's status band and `band` subcommands need the full plugin install on
  a local Claude Code; the skills themselves work standalone.

## Refresh to the latest upstream

```bash
git clone --depth 1 https://github.com/DietrichGebert/ponytail /tmp/ponytail
git clone --depth 1 https://github.com/obra/superpowers /tmp/superpowers
for s in /tmp/ponytail/skills/*/ /tmp/superpowers/skills/*/; do
  n=$(basename "$s")
  rm -rf ".agents/skills/$n" && cp -R "$s" ".agents/skills/$n"
  ln -sfn "../../.agents/skills/$n" ".claude/skills/$n"
done
```
