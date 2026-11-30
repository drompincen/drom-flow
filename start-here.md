# drom-flow -- Start Here

This repository contains **no scripts and no code**, only markdown and configuration. Every script
and every source file (the installer `init.sh`, the hooks, the generator itself, the Java repo-intel
engine, the Python helpers and the test fixtures) is stored as a code block in a
`script-instructions/*.md` file under a `## <path>` heading naming where it goes. The runnable files
are generated locally and gitignored. This keeps ZIP downloads and clones clean behind corporate
proxies and policies.

Using Claude Code? Run `claude "Read start-here.md and follow the setup instructions"` in this
directory and it will do step 1 for you.

## 1. Generate everything

From the drom-flow directory (bash, or Git Bash on Windows):

```bash
awk '/^## / && !f { n = split(substr($0, 4), P, " "); next }
     /^````/ { if (f) { f = 0; for (i = 1; i <= n; i++) close(P[i]); n = 0 }
               else if (n) { f = 1; for (i = 1; i <= n; i++) { system("mkdir -p \"$(dirname " P[i] ")\""); printf "" > P[i] } }
               next }
     f { for (i = 1; i <= n; i++) print > P[i] }' script-instructions/*.md
```

That writes each section's code block to the path(s) in its heading, byte for byte. A heading
naming several paths writes the same file to each: that is how `scripts/` and its shipped twin
`template/scripts/` stay identical.

From then on use the generator it just wrote, a single-file Java program (JDK 11+, no compile step):

```bash
java scripts/GenerateScripts.java
```

It does the same job, uses LF line endings, marks scripts executable where the file system supports
it, and only rewrites files whose source changed.

**No awk either?** Copy each code block to the path(s) in its heading by hand. Claude, following this
file, does exactly that: for every `## <path>` heading in every `script-instructions/*.md`, write the
fenced block's content unchanged to each named path, relative to this directory.

| Instruction file | Generates |
|---|---|
| `installer.md` | `init.sh` |
| `generator.md` | `scripts/GenerateScripts.java` |
| `hook-scripts.md`, `indexing-hook-scripts.md` | `template/.claude/hooks/*.sh`, `template/.claude/df/repo-intel/run` |
| `repo-intel-*.md` | the Java repo-intel engine in `template/.claude/df/repo-intel/` |
| `grok-fleet-script.md`, `grok-fleet-template-script.md`, `codex-fleet-script.md`, `fleet-scripts.md` | the agent-fleet scripts |
| `audit-scripts.md`, `benchmark-scripts.md`, `limit-scripts.md` | token audit, benchmarks, usage-limit watch, `orchestrate.sh` |
| `research-scripts.md` | `scripts/df-research*.sh` |
| `skill-scripts.md`, `ddb-scripts.md`, `skill-assets.md` | `add-skill.sh`, `skill-originality.sh`, `ddb-introspect.sh`, skill helper code |
| `gate-scripts.md`, `docs-scripts.md`, `repo-intel-scripts.md`, `maintainer-python.md` | maintainer release gates and their helpers (not shipped) |
| `test-fixture-*.md` | the corpora the repo-intel tests read |

## 2. Install into a project

```bash
bash /path/to/drom-flow/init.sh /path/to/my-project
```

`init.sh` regenerates stale files itself when `java` is on the path, so after a `git pull` you
can go straight to `init.sh --update`. It refuses to install when the files were never generated.

## Changing a script or source file

The markdown is the source of truth; the generated file is not tracked.

- **Edit the code block** in `script-instructions/*.md`, then run `java scripts/GenerateScripts.java`.
- **Edited the generated file in place?** Run `java scripts/GenerateScripts.java --adopt` to copy it
  back into its code block before committing, or the change never reaches git.
- **Adding a file:** add a `## <path>` heading and a fenced block (four backticks, so the content
  may itself contain triple backticks) to the fitting instruction file, and generate. Anything that
  ships to host projects goes under `template/`. Do not commit the generated file.
- **Check for drift:** `java scripts/GenerateScripts.java --check` exits non-zero if any file is
  missing or differs from its source.
