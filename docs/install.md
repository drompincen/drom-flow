---
title: Install and updates
nav_order: 9
---

# Install, update, uninstall

## Why scripts ship as markdown

GitHub routes ZIP downloads through `codeload.github.com` when a repo contains `.sh` files, which some
corporate firewalls block. So the repository tracks **no scripts and no code**: every script and source file, `init.sh`
and the generator included, is a code block in
[`script-instructions/*.md`](https://github.com/drompincen/drom-flow/tree/main/script-instructions),
and the generated files are gitignored. Generate them once with the awk command in
[`start-here.md`](https://github.com/drompincen/drom-flow/blob/main/start-here.md); after that,
`java scripts/GenerateScripts.java` keeps them current. After a `git pull`, `init.sh` regenerates stale scripts itself when `java` is available.

## Install / update / uninstall

### Your skills are yours

drom-flow ships skills, and teams tune them. On update, a skill file you have edited is **kept** —
the new version lands beside it as `<name>.dromflow-new` and the run tells you which files it
preserved. A skill you have not touched updates normally, so the policy preserves without freezing.
Skills drom-flow does not ship are never read, moved or deleted, and `--uninstall` leaves both
your own skills and any you edited in place.

This applies to `.claude/skills/` only. Hooks, scripts and the engine still update in place with a
backup, because freezing those on a local edit would silently deny you every future fix.

```bash
bash /path/to/drom-flow/init.sh              # install into the current project
bash /path/to/drom-flow/init.sh --check .    # dry run
bash /path/to/drom-flow/init.sh --update .   # upgrade
bash /path/to/drom-flow/init.sh --uninstall .
```

**Never overwritten:** `CLAUDE.md`, `context/MEMORY.md`, `context/DECISIONS.md`,
`context/CONVENTIONS.md`, `scripts/orchestrate.sh`, plans, reports. Overwritten files are backed up to
`setup-backup/<timestamp>/` first.

`--update` also **merges** new guidance sections into an existing `CLAUDE.md` rather than replacing it,
and **preserves third-party hooks** in `.claude/settings.json` (a tool like hyperresearch registering
its own hook is not clobbered).

## What a host project receives

| Path | Contents |
|---|---|
| `CLAUDE.md` | behavioural rules, parallelism, closed-loop and plan protocol |
| `.claude/skills/` | the skills marked *ships* in [Skills](skills.md) |
| `.claude/hooks/` | lifecycle hooks (see [Hooks](hooks.md)) |
| `.claude/docs/` | **operator runbooks — gitignored**, including `runbook.md` |
| `scripts/` | the fleet, research, audit and watcher scripts |
| `workflows/`, `context/`, `drom-plans/`, `reports/` | protocol, memory, plans, run output |

**This site is never installed.** `docs/` is the public guide and stays in the repo; host projects get
`.claude/docs/` instead — terse, operational, and gitignored so it never pollutes your tree.
