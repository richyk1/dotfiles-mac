# Vendored skills — provenance

These skills are vendored (committed) into the repo so a fresh clone works
offline. `install.sh` symlinks this directory to `~/.omp/agent/skills`, omp's
native user-skills location, which is auto-scanned at startup. Only skills named
in `skills.includeSkills` in `config.yml` load, so add a new skill there too.

Scanning is non-recursive: every `<name>/SKILL.md` here is one skill.

| Skill | Upstream | Path | License |
|---|---|---|---|
| simple-english | github.com/AminBlg/SimpleEnglish | skills/simple-english | MIT |
| karpathy-guidelines | github.com/multica-ai/andrej-karpathy-skills | skills/karpathy-guidelines | MIT |
| impeccable | github.com/pbakaus/impeccable (built via `npx skills add`) | skills/impeccable | Apache-2.0 |

`omp/GLOBAL-RULES.md` holds two copied blocks: the rules from
`prompts/system-prompt.md` in AminBlg/SimpleEnglish, and the text of
`karpathy-guidelines/SKILL.md`. Update it by hand when either source changes.
It loads through `contextFiles.extra` in `config.yml`, because omp does not pass
files named `AGENTS.md` to subagents.

## Updating a skill

Re-fetch the upstream subdirectory and overwrite the vendored copy, e.g.:

```
tmp=$(mktemp -d)
git clone --depth 1 https://github.com/AminBlg/SimpleEnglish "$tmp"
rm -rf omp/skills/simple-english && cp -R "$tmp/skills/simple-english" omp/skills/simple-english
cp "$tmp/LICENSE" omp/skills/simple-english/LICENSE
rm -rf "$tmp"
```

`impeccable` is compiled from `SKILL.src.md`; rebuild with
`npx -y skills add pbakaus/impeccable --skill impeccable --agent claude-code --yes`
in a temp dir and copy the generated `.claude/skills/impeccable`.
