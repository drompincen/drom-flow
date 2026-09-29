# drom-flow -- Start Here

This repository contains **no scripts**, only markdown, Java and configuration. Every script, the
installer `init.sh` included, is stored as a code block in a `script-instructions/*.md` file under a
`## <path>` heading naming where it goes, and the runnable files are generated locally (and
gitignored). This keeps ZIP downloads and clones clean behind corporate proxies and policies.

Using Claude Code? Run `claude "Read start-here.md and follow the setup instructions"` in this
directory and it will do step 1 for you.

## 1. Generate the scripts

From the drom-flow directory:

```bash
java scripts/GenerateScripts.java
```

That is a single-file Java program (JDK 11+): no compilation step, no bash or Python needed to run
it. It reads every `script-instructions/*.md`, writes each section's code block to the path(s) in its
heading with LF line endings, and marks it executable where the file system supports it. A heading
naming several paths writes the same script to each: that is how `scripts/` and its shipped twin
`template/scripts/` stay identical. Re-running only rewrites scripts whose source changed.

| Instruction file | Generates |
|---|---|
| `installer.md` | `init.sh` |
| `hook-scripts.md`, `indexing-hook-scripts.md` | `template/.claude/hooks/*.sh`, `template/.claude/df/repo-intel/run` |
| `grok-fleet-script.md`, `grok-fleet-template-script.md`, `codex-fleet-script.md`, `fleet-scripts.md` | the agent-fleet scripts |
| `audit-scripts.md`, `benchmark-scripts.md`, `limit-scripts.md` | token audit, benchmarks, usage-limit watch, `orchestrate.sh` |
| `research-scripts.md` | `scripts/df-research*.sh` |
| `skill-scripts.md`, `ddb-scripts.md` | `add-skill.sh`, `skill-originality.sh`, `ddb-introspect.sh` |
| `gate-scripts.md`, `docs-scripts.md`, `repo-intel-scripts.md` | maintainer release gates (not shipped) |
| `test-fixture-scripts.md` | the bash corpus the repo-intel tests read |

**Without a JDK on the path**, copy each code block to the path(s) in its heading by hand, or with awk:

```bash
awk '/^## / && !f { n = split(substr($0, 4), P, " "); next }
     /^````/ { if (f) { f = 0; for (i = 1; i <= n; i++) close(P[i]); n = 0 }
               else if (n) { f = 1; for (i = 1; i <= n; i++) { system("mkdir -p \"$(dirname " P[i] ")\""); printf "" > P[i] } }
               next }
     f { for (i = 1; i <= n; i++) print > P[i] }' script-instructions/*.md
```

## 2. Install into a project

```bash
bash /path/to/drom-flow/init.sh /path/to/my-project
```

`init.sh` regenerates stale scripts itself when `java` is on the path, so after a `git pull` you
can go straight to `init.sh --update`. It refuses to install when the scripts were never generated.

## Changing a script

The markdown is the source of truth; the generated script is not tracked.

- **Edit the code block** in `script-instructions/*.md`, then run `java scripts/GenerateScripts.java`.
- **Edited the `.sh` in place?** Run `java scripts/GenerateScripts.java --adopt` to copy it back
  into its code block before committing, or the change never reaches git.
- **Adding a script:** add a `## <path>` heading and a fenced block (four backticks, so the script
  may itself contain triple backticks) to the fitting instruction file, and generate. A script that
  ships to host projects goes under `template/`. Do not commit the `.sh`.
- **Check for drift:** `java scripts/GenerateScripts.java --check` exits non-zero if any script is
  missing or differs from its source.
