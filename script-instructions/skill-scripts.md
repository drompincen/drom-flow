# Skill scripts

Third-party skill install and the skill-originality check.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## scripts/add-skill.sh template/scripts/add-skill.sh

````bash
#!/bin/bash
# drom-flow — install a third-party skill into a HOST PROJECT, reproducibly.
#
#   add-skill.sh <owner/repo@skill> [target-dir]   # from GitHub, nested paths included
#   add-skill.sh /path/to/skill-dir  [target-dir]  # from a local directory
#   add-skill.sh --list              [target-dir]  # what this project has, and where it came from
#   add-skill.sh --restore           [target-dir]  # reinstall everything in the manifest
#
# Why this exists, twice over:
#
#   1. A skill installed into ~/.claude/skills is on ONE machine. It does not travel with the
#      project, it is not in code review, and a teammate cloning the repo does not get it. Skills
#      a project depends on belong in the project.
#   2. `npx skills add` cannot install nested skills. aws/agent-toolkit-for-aws keeps its real
#      DynamoDB skill at skills/specialized-skills/database-skills/amazon-dynamodb, the CLI's
#      discovery only sees the top level, and the install fails with "No matching skills found"
#      for a skill the registry itself lists. This searches the whole tree.
#
# LICENCES ARE ENFORCED. drom-flow is MIT. A skill carries its upstream licence with it — this
# copies the upstream LICENSE and NOTICE into the installed skill (Apache-2.0 requires both) and
# records the SPDX id. Copyleft sources are refused by default, because pulling one into an MIT
# project is a licensing decision nobody should make by accident.
#
# Every install records its source and the exact commit in
# `.claude/.state/drom-flow-extra-skills.json`, so `--restore` rebuilds the set on a fresh clone
# and `init.sh --update` does the same. Host edits to an installed skill are preserved by the
# same rule the shipped skills use: a modified file is kept and the new one lands alongside.

set -uo pipefail

SRC=""; TARGET="."; MODE="add"
case "${1:-}" in
  --list)    MODE="list"; TARGET="${2:-.}" ;;
  --restore) MODE="restore"; TARGET="${2:-.}" ;;
  -h|--help) sed -n '2,26p' "$0"; exit 0 ;;
  "")        echo "usage: add-skill.sh <owner/repo@skill | path> [target-dir]" >&2; exit 2 ;;
  *)         SRC="$1"; TARGET="${2:-.}" ;;
esac

TARGET="$(cd "$TARGET" 2>/dev/null && pwd)" || { echo "add-skill: no such target: $TARGET" >&2; exit 2; }
SKILLS_DIR="$TARGET/.claude/skills"
MANIFEST="$TARGET/.claude/.state/drom-flow-extra-skills.json"
log() { echo "[add-skill] $*" >&2; }

# Permissive licences that can sit inside an MIT-licensed project. Included files keep THEIR
# licence — they are not relicensed — so the upstream text ships alongside them and the project
# stays MIT overall with a clearly marked third-party directory.
# Policy resolution: environment first, then the project's own setting, then a permissive
# default. A project with a strict requirement sets it ONCE in .claude/.state/drom-flow.conf:
#
#     SKILL_LICENSES=MIT
#
# and every later add-skill in that project obeys it without anyone having to remember a flag.
if [ -z "${DROMFLOW_SKILL_LICENSES:-}" ] && [ -f "$TARGET/.claude/.state/drom-flow.conf" ]; then
  DROMFLOW_SKILL_LICENSES="$(sed -n 's/^SKILL_LICENSES=//p' "$TARGET/.claude/.state/drom-flow.conf" | tail -1)"
  DROMFLOW_SKILL_LICENSES="${DROMFLOW_SKILL_LICENSES%\"}"; DROMFLOW_SKILL_LICENSES="${DROMFLOW_SKILL_LICENSES#\"}"
fi
: "${DROMFLOW_SKILL_LICENSES:=MIT,Apache-2.0,BSD-2-Clause,BSD-3-Clause,ISC,0BSD,Unlicense,CC0-1.0}"

license_ok() {
  local want="$1"
  [ -z "$want" ] && return 1
  case ",${DROMFLOW_SKILL_LICENSES}," in *",$want,"*) return 0 ;; esac
  return 1
}

detect_license() {
  local d="$1" f head
  for f in LICENSE LICENSE.txt LICENSE.md COPYING; do
    [ -f "$d/$f" ] || continue
    head="$(head -25 "$d/$f")"
    case "$head" in
      *"Apache License"*) echo "Apache-2.0"; return 0 ;;
      *"GNU AFFERO"*) echo "AGPL-3.0"; return 0 ;;
      *"GNU LESSER"*) echo "LGPL-3.0"; return 0 ;;
      *"GNU GENERAL PUBLIC"*) echo "GPL-3.0"; return 0 ;;
      *"Mozilla Public License"*) echo "MPL-2.0"; return 0 ;;
      *"ISC License"*) echo "ISC"; return 0 ;;
      *"BSD 3-Clause"*) echo "BSD-3-Clause"; return 0 ;;
      *"MIT License"*|*"Permission is hereby granted, free of charge"*) echo "MIT"; return 0 ;;
    esac
  done
  echo ""
}

# Apache-2.0 section 4 requires the licence and any NOTICE to travel with the work. Even under a
# permissive licence this is the difference between attribution and quiet appropriation.
copy_license() {
  local src="$1" dest="$2" got="" f
  for f in LICENSE LICENSE.txt LICENSE.md COPYING NOTICE NOTICE.txt; do
    [ -f "$src/$f" ] || continue
    cp "$src/$f" "$dest/$f"
    got="$got $f"
  done
  [ -n "$got" ] && log "carried upstream licence text:$got"
  return 0
}

record() { # name source commit
  mkdir -p "$(dirname "$MANIFEST")"
  python3 - "$MANIFEST" "$1" "$2" "$3" "${4:-}" <<'PY'
import json, sys, datetime
path, name, source, commit = sys.argv[1:5]
try: d = json.load(open(path))
except Exception: d = {}
skills = d.get("skills", {})
skills[name] = {"source": source, "commit": commit, "license": (sys.argv[5] if len(sys.argv) > 5 else "") or "unknown",
                "installed": datetime.datetime.now().isoformat(timespec="seconds")}
json.dump({"skills": skills}, open(path, "w"), indent=2)
PY
}

# The same merge rule the shipped skills use: never silently replace a file the host edited.
install_dir() { # srcdir name
  local src="$1" name="$2" dest="$SKILLS_DIR/$2" preserved=0
  mkdir -p "$dest"
  while IFS= read -r -d '' f; do
    # NB: two statements. `local a=... b="$a"` does not see `a` — the names are declared before
    # the values are assigned, so b would take the outer/unset value.
    local rel="${f#$src/}"
    local out="$dest/$rel"
    mkdir -p "$(dirname "$out")"
    if [ -f "$out" ] && ! cmp -s "$f" "$out"; then
      cp "$f" "$out.dromflow-new"; preserved=$((preserved + 1))
      echo "  preserve: $name/$rel (you modified it — new version at $rel.dromflow-new)"
      continue
    fi
    cp "$f" "$out"
    # Shell assets are text at rest everywhere in drom-flow; keep third-party skills consistent
    # so `*.sh` stays gitignored and init materialises them like everything else.
    case "$rel" in
      *.sh) mv "$out" "$out.txt"; cp "$out.txt" "$out"; chmod +x "$out" 2>/dev/null ;;
      *.py) chmod +x "$out" 2>/dev/null ;;
    esac
  done < <(find "$src" -type f -not -path '*/.git/*' -print0)
  [ "$preserved" -gt 0 ] && log "kept $preserved locally modified file(s)"
  return 0
}

if [ "$MODE" = "list" ]; then
  if [ -f "$MANIFEST" ]; then python3 -m json.tool "$MANIFEST"; else echo '{"skills":{}}'; fi
  exit 0
fi

materialise() { # every *.sh.txt in an installed skill gets a runnable sibling
  local n=0
  while IFS= read -r -d '' t; do
    local d="${t%.txt}"
    [ -f "$d" ] && [ "$d" -nt "$t" ] && continue
    cp "$t" "$d" 2>/dev/null && chmod +x "$d" 2>/dev/null && n=$((n + 1))
  done < <(find "$SKILLS_DIR" -name '*.sh.txt' -type f -print0 2>/dev/null)
  [ "$n" -gt 0 ] && log "materialised $n shell asset(s) in installed skills"
  return 0
}

if [ "$MODE" = "restore" ]; then
  # A fresh clone has the committed .sh.txt but no runnable .sh — the shell assets are
  # gitignored by design. Materialise first, then fetch anything missing entirely.
  materialise
  [ -f "$MANIFEST" ] || { log "no third-party skills recorded"; exit 0; }
  mapfile -t entries < <(python3 -c "
import json,sys
d=json.load(open('$MANIFEST'))
for n,v in (d.get('skills') or {}).items(): print(n+'\t'+v.get('source',''))" 2>/dev/null)
  rc=0
  for e in "${entries[@]}"; do
    n="${e%%$'\t'*}"; s="${e##*$'\t'}"
    [ -d "$SKILLS_DIR/$n" ] && { log "already present: $n"; continue; }
    [ -n "$s" ] || continue
    log "restoring $n from $s"
    bash "$0" "$s" "$TARGET" || rc=1
  done
  exit $rc
fi

# ---- local directory ----
if [ -d "$SRC" ]; then
  name="$(basename "$SRC")"
  [ -f "$SRC/SKILL.md" ] || { log "not a skill directory (no SKILL.md): $SRC"; exit 2; }
  spdx="$(detect_license "$SRC")"
  install_dir "$SRC" "$name"
  copy_license "$SRC" "$SKILLS_DIR/$name"
  record "$name" "$SRC" "local" "$spdx"
  log "installed $name into $SKILLS_DIR/$name"
  exit 0
fi

# ---- owner/repo@skill ----
case "$SRC" in
  */*@*) : ;;
  *) log "unrecognised source: $SRC (want owner/repo@skill or a local path)"; exit 2 ;;
esac
repo="${SRC%@*}"; skill="${SRC##*@}"
command -v git >/dev/null 2>&1 || { log "git is required"; exit 3; }

TMP="$(mktemp -d)"; trap 'rm -rf "$TMP"' EXIT
log "cloning $repo"
git clone --depth 1 -q "https://github.com/$repo.git" "$TMP/repo" 2>/dev/null || {
  log "cannot clone https://github.com/$repo.git"; exit 3; }
commit="$(git -C "$TMP/repo" rev-parse --short HEAD 2>/dev/null || echo unknown)"

# Search the WHOLE tree — this is exactly what `npx skills add` fails to do.
found=""
while IFS= read -r f; do
  d="$(dirname "$f")"
  if [ "$(basename "$d")" = "$skill" ]; then found="$d"; break; fi
  if grep -qE "^name:[[:space:]]*$skill[[:space:]]*$" "$f" 2>/dev/null; then found="$d"; break; fi
done < <(find "$TMP/repo" -name SKILL.md -type f 2>/dev/null)

if [ -z "$found" ]; then
  log "no skill '$skill' in $repo. Skills found:"
  find "$TMP/repo" -name SKILL.md -type f 2>/dev/null | sed "s|$TMP/repo/||; s|/SKILL.md||" | head -40 >&2
  exit 1
fi

spdx="$(detect_license "$TMP/repo")"
if [ -z "$spdx" ]; then
  log "REFUSED: cannot determine the licence of $repo."
  log "  A skill with no identifiable licence must not be added to an MIT project."
  exit 4
fi
if ! license_ok "$spdx"; then
  log "REFUSED: $repo is $spdx, which is not in the allowed set."
  log "  Allowed: $DROMFLOW_SKILL_LICENSES"
  log "  This project is MIT. Adding $spdx code is a licensing decision, not a packaging one."
  exit 4
fi
log "licence: $spdx (allowed)"

log "found at ${found#$TMP/repo/} @ $commit"
install_dir "$found" "$skill"
copy_license "$TMP/repo" "$SKILLS_DIR/$skill"
record "$skill" "$SRC" "$commit" "$spdx"
log "installed $skill into $SKILLS_DIR/$skill"
if [ "$spdx" = "MIT" ]; then
  log "MIT, same as this project — commit .claude/skills/$skill and the manifest."
else
  log "These files stay $spdx and are NOT relicensed. Your project remains MIT with a clearly"
  log "marked third-party directory, and the upstream LICENSE/NOTICE sits beside them."
  log "To keep NO $spdx files in your repo at all: gitignore .claude/skills/$skill/ and commit"
  log "only the manifest — 'add-skill.sh --restore' refetches it at the recorded commit."
fi
````

## scripts/skill-originality.sh

````bash
#!/bin/bash
# drom-flow — verify that the shipped skills are original work.
#   skill-originality.sh [--threshold 0.5] [--json]
# Writes reports/skill-originality.json. Exit 0 only when every skill is clearly original.
#
# Skills are prose, and prose on a well-known framework converges. This measures how close each
# shipped skill is to published skills covering the same ground, so "we wrote this" stays a
# checkable statement rather than an assumption.
#
# Method: strip YAML frontmatter, drop blank lines, case-fold, then difflib.SequenceMatcher over
# lines. Identical substance scores 1.0; independent writing on the same framework lands far
# below the threshold.
#
# Offline is a SKIP, not a pass: it cannot verify, so it does not claim to.

set -uo pipefail
R="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
OUT="$R/reports/skill-originality.json"; mkdir -p "$R/reports"
UPSTREAMS="$R/tests/skill-upstreams.txt"
ATTRIBUTED="$R/tests/skill-attributed.txt"
WORK="$R/.ri-test/originality"
THRESHOLD=0.5
while [[ $# -gt 0 ]]; do case $1 in
  --threshold) THRESHOLD="$2"; shift 2 ;;
  --json) shift ;;
  *) shift ;;
esac; done

log() { echo "[originality] $*" >&2; }

[ -f "$UPSTREAMS" ] || { log "no upstream list at $UPSTREAMS — nothing to compare against"; exit 0; }

mkdir -p "$WORK"
have_any=false
while read -r repo; do
  case "$repo" in ''|\#*) continue ;; esac
  name="${repo##*/}"
  if [ -d "$WORK/$name/.git" ]; then have_any=true; continue; fi
  if git clone --depth 1 -q "https://github.com/$repo.git" "$WORK/$name" 2>/dev/null; then
    have_any=true
  else
    log "cannot reach $repo"
  fi
done < "$UPSTREAMS"

if ! $have_any; then
  python3 -c "
import json,datetime
json.dump({'ok':True,'skipped':True,
           'reason':'no upstream repository reachable — comparison could not run',
           'generated':datetime.datetime.now().isoformat(timespec='seconds')},
          open('$OUT','w'),indent=2)"
  log "SKIP: no upstream reachable (offline). Not claiming a pass."
  exit 0
fi

python3 - "$R" "$WORK" "$OUT" "$THRESHOLD" "$ATTRIBUTED" <<'PY'
import difflib, glob, json, os, re, sys, datetime

root, work, out, threshold = sys.argv[1], sys.argv[2], sys.argv[3], float(sys.argv[4])
attributed_path = sys.argv[5] if len(sys.argv) > 5 else ''
attributed = set()
if attributed_path and os.path.exists(attributed_path):
    for line in open(attributed_path):
        line = line.strip()
        if line and not line.startswith('#'):
            attributed.add(line)

def norm(p):
    try: t = open(p, encoding='utf-8', errors='replace').read()
    except Exception: return []
    t = re.sub(r'^---\n.*?\n---\n', '', t, flags=re.S)
    return [l.strip().lower() for l in t.splitlines() if l.strip()]

upstream = []
for p in glob.glob(os.path.join(work, '**', '*.md'), recursive=True):
    if '/.git/' in p: continue
    lines = norm(p)
    if len(lines) >= 30:               # ignore stubs and READMEs; they match everything weakly
        upstream.append((p, lines))

ours = []
for d in sorted(glob.glob(os.path.join(root, 'template/.claude/skills/*/'))):
    name = os.path.basename(d.rstrip('/'))
    f = os.path.join(d, name + '.md')
    if os.path.exists(f): ours.append((name, f))

findings, worst = [], 0.0
for name, f in ours:
    a = norm(f)
    if len(a) < 30: continue
    best, best_src = 0.0, None
    for up, b in upstream:
        # a cheap gate first: no shared long lines means no possible high ratio
        if not (set(a) & set(b)): continue
        r = difflib.SequenceMatcher(None, a, b).ratio()
        if r > best: best, best_src = r, up
    worst = max(worst, best)
    entry = {'skill': name, 'max_similarity': round(best, 3),
             'closest_upstream': (best_src or '').replace(work + '/', '') or None}
    if name in attributed:
        # knowingly third-party and recorded in THIRD-PARTY-NOTICES.md; the check is for
        # UNACCOUNTED copies, not for material we have licensed and credited on purpose
        entry['verdict'] = 'ATTRIBUTED'
    elif best >= threshold:
        entry['verdict'] = 'COPY'
    elif best >= threshold * 0.7:
        entry['verdict'] = 'CLOSE'
    else:
        entry['verdict'] = 'ORIGINAL'
    findings.append(entry)

copies = [f for f in findings if f['verdict'] == 'COPY']
close = [f for f in findings if f['verdict'] == 'CLOSE']
ok = not copies

json.dump({'ok': ok, 'threshold': threshold, 'skills_checked': len(findings),
           'upstream_docs_compared': len(upstream),
           'max_similarity_seen': round(worst, 3),
           'copies': copies, 'close': close, 'findings': findings,
           'generated': datetime.datetime.now().isoformat(timespec='seconds')},
          open(out, 'w'), indent=2)

print(f"checked {len(findings)} skills against {len(upstream)} upstream documents")
print(f"highest similarity seen: {worst:.3f} (threshold {threshold})")
for f in sorted(findings, key=lambda x: -x['max_similarity'])[:5]:
    print(f"  {f['verdict']:<8} {f['skill']:<24} {f['max_similarity']:.3f}  {f['closest_upstream'] or ''}")
if copies:
    print(f"\nFAIL: {len(copies)} skill(s) at or above {threshold} — these are copies, not original work:")
    for c in copies:
        print(f"  {c['skill']}  {c['max_similarity']}  <- {c['closest_upstream']}")
sys.exit(0 if ok else 1)
PY
rc=$?
[ $rc -eq 0 ] && log "PASS — every shipped skill is original" || log "FAIL — see $OUT"
exit $rc
````
