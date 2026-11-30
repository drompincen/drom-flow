# Architecture Decisions

<!-- Format:
## [Date] Decision Title
**Context:** Why this decision was needed
**Decision:** What was decided
**Consequences:** Trade-offs accepted
-->

## 2026-08-01 — Grok sub-agents via CLI + filesystem, not the API

**Decision:** drive grok sub-agents through the **grok CLI binary** with a filesystem control plane,
rather than the xAI HTTP API.

**Why:** reuses the user's existing `grok login` session (no key to store or leak); the CLI already
provides agentic tool use, sessions, permission modes, and structured output; and a file-based
contract (`task.md` in, `status.json`/`result.json` out) survives context compaction, session
restarts, and crashes, while being inspectable by hand.

**Consequence:** the control plane must live on a Windows-visible mount (`/mnt/<drive>`), because
grok.exe is a Windows process and cannot see WSL-native paths.

## 2026-08-01 — Engine routing between Claude and grok sub-agents

**Decision:** Claude sub-agents own anything needing repo context, memory, hooks, multi-file
coherence, or writes to the working tree — plus all final integration. Grok sub-agents own wide,
independent, well-specified units with verifiable outputs, and cross-model second opinions.
**Both engines never write the same files in one phase:** grok writes only inside its `output/`.

**Why:** it keeps the parallel fan-out safe from write conflicts and plays each engine to its
strength. Cross-model review demonstrated real value — a grok reviewer correctly rejected a
plausible-but-wrong claim about regression handling that a single-model pipeline would likely
have accepted.

## 2026-08-01 — Claude is the interruptible component

**Decision:** treat Claude as the component that may run out mid-task, and grok as the one
that keeps going. Fan-outs dispatch detached (`drain`), state is written atomically, and a
cold Claude session resumes from a ≤2 KB `RESUME.md` rather than re-deriving context.

**Why:** Claude tokens are finite here and grok's are not. Verified: killing an agent
mid-flight and resuming yields 4/4 complete, 0 re-run, 0 lost.

## 2026-08-01 — Optimize turns and authoring, not tool output

**Decision:** target Claude turn count and Claude-authored text, not the size of tool results.

**Why:** measurement showed cache reads (turns × context) at 36.4M tokens and Claude output
at 366K, versus only ~27K for all tool results combined. The first delegated attempt cut
turns 64% but output only 28%, because Claude still wrote the dispatch script by hand —
encapsulating that in `bench-audit.sh` took the output cut to 65%.

## 2026-08-09 — Repository intelligence is a zero-dependency Java engine, not Tree-sitter

**Decision.** The repo-intel engine is hand-written syntactic scanners in dependency-free Java 21,
runnable through JBang but preferring a cached `javac` compile.

**Why.** Requirement was a subsystem that still works when outbound Maven is blocked. Evidence
gathered 2026-08-08: `io.github.bonede:tree-sitter` 0.26.6 is the only binding publishing Linux
and Windows natives inside its jars with ready grammars for all five target languages (~3.85 MB),
but it still needs first-time Maven resolution — precisely what fails in the environments where
graceful degradation matters. `io.github.tree-sitter:jtreesitter` 0.26.1 additionally requires
JDK 23 FFM plus separately installed native libraries. Zero dependencies means the engine runs
where a resolver cannot. `Extractor` is an interface so a Tree-sitter backend can be added per
language later.

**Cost accepted.** We maintain the parsers. Mitigated by a fixture corpus with independently
authored ground truth and a false-positive trap set: 170/170 declarations, 97.3% of relations,
92.4% of cross-file relationships, 0 of 489 confident edges wrong.

## 2026-08-09 — A wrong confident edge costs more than a missing edge

**Decision.** Resolution is syntax-directed only. An import binding, a declared type, a package
or an include may produce a `CALLS` edge; a bare simple-name match may not. Where more than one
target is plausible the edges are emitted as `AMBIGUOUS` rather than collapsed to the first match.

**Why.** The graph exists to point Claude at the right files. A confidently wrong edge sends it
to the wrong file and is worse than no edge at all, because it is trusted. Recall was traded for
precision deliberately, and the trap fixtures measure the trade.

## 2026-08-09 — The engine source fingerprint triggers rebuilds, not just the version constant

**Decision.** The launcher hashes the engine sources into `DROMFLOW_REPO_INTEL_ENGINE_STAMP`;
a change forces a full rebuild.

**Why.** Found during development: editing an extractor without bumping `ENGINE_VERSION` left a
graph built by the old parser in service, and every measurement taken against it was wrong. A
version constant depends on a human remembering; a fingerprint does not.

## 2026-09-29 — Scripts live as markdown code blocks, not `*.sh.txt`

**Decision.** Every script, `init.sh` and the `template/` copies included, is a fenced block
under a `## <path>` heading in `script-instructions/*.md`. `java scripts/GenerateScripts.java`
writes them (`--check`, `--adopt`); git tracks no script-shaped file. Same scheme as code-helper
and reladynamo. `SCRIPTS.md` is gone — it had drifted from the `.sh.txt` sources it mirrored.

**Why.** Corporate policy and ZIP filters object to executable-looking files, and `.sh.txt` is
still one. A heading may name several paths, so a maintainer script and its shipped twin in
`template/scripts/` are one block and cannot drift. `init.sh` regenerates stale scripts itself
(markdown newer than its stamp), re-execing if it rewrote itself, and refuses to install when the
template scripts were never generated.

## 2026-11-29 — User journeys are markdown runbooks; their Playwright specs are generated

**Decision.** The `/journey-runbooks` skill keeps each user journey as one markdown file under
`docs/journeys/` in the host project: the procedure a person follows, its troubleshooting table, and
the Playwright spec as a fenced block under a `## tests/journeys/<id>.spec.ts` heading. Specs and
`playwright.config.ts` are generated from the markdown and gitignored, the same rule as drom-flow's
own scripts. Runbook steps carry stable IDs that must match the `test.step` titles.

**Why.** A test kept apart from the procedure people read drifts from it. With one source, a renamed
button fails the test at the runbook step it belongs to, and the step-ID check catches a runbook
edited without its spec.

## 2026-11-29 — No code in git either: Java, Python and fixtures are markdown blocks too

**Decision.** The markdown-only rule now covers source code as well as scripts. The generator
(`generator.md`), the repo-intel engine (`repo-intel-*.md`, grouped by subsystem, each file under
about 500 lines), the Python helpers (`maintainer-python.md`, `skill-assets.md`) and the Java,
Python, TS/JS and Gradle test fixtures (`test-fixture-*.md`) are fenced blocks under `## <path>`
headings. `.gitignore` blocks `*.java *.py *.ts *.js *.gradle *.kts`. The generator accepts those
extensions but sets the executable bit only on scripts.

**Why.** The original `no-scripts` branch (v0.4.0) kept the repo to markdown and config, and that is
what made ZIP downloads reliable behind corporate filters; the later scheme still tracked 69 code
files. Because the generator is itself a block, a fresh download bootstraps with the awk command in
`start-here.md` (or Claude following it), and `java scripts/GenerateScripts.java` takes over from
there. All 69 moved files regenerate byte-identically via awk and via Java.
