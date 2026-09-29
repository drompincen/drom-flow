# Audit and orchestration scripts

Token audit, task-prompt templating, and the closed-loop orchestration template.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## scripts/token-audit.sh template/scripts/token-audit.sh

````bash
#!/bin/bash
# drom-flow — Claude token audit + delegation gates.
#
#   token-audit.sh mark <label>          record the current transcript position
#   token-audit.sh measure <label>       report Claude cost since that mark
#   token-audit.sh gates [--json]        evaluate the eight exit-criteria gates
#
# Measures the real thing: per-turn usage from the live Claude Code session
# transcript (~/.claude/projects/<slug>/<session>.jsonl), which records
# input_tokens / output_tokens / cache_read_input_tokens for every turn.
#
# Exit: 0 = all evaluated gates PASS, 1 = a gate failed, 2 = usage/env error

set -uo pipefail
REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
REPORT_DIR="$REPO_ROOT/reports"
STATE_DIR="${TOKEN_AUDIT_STATE:-$REPO_ROOT/.claude/.token-audit}"
mkdir -p "$STATE_DIR" "$REPORT_DIR"

log() { echo "[token-audit] $*" >&2; }
die() { echo "[token-audit] ERROR: $*" >&2; exit 2; }

# Resolve the transcript for THIS project (most recently modified session).
transcript() {
  [[ -n "${CLAUDE_TRANSCRIPT:-}" && -f "${CLAUDE_TRANSCRIPT:-}" ]] && { echo "$CLAUDE_TRANSCRIPT"; return; }
  local slug d
  slug="$(echo "$REPO_ROOT" | sed 's|/|-|g')"
  d="$HOME/.claude/projects/$slug"
  [[ -d "$d" ]] || return 1
  ls -t "$d"/*.jsonl 2>/dev/null | head -1
}

usage_between() { # file start_line end_line -> JSON of the window
  python3 - "$1" "$2" "$3" <<'PY'
import json,sys
f,a,b=sys.argv[1],int(sys.argv[2]),int(sys.argv[3])
turns=out=cr=cc=fresh=0; tr_bytes=0
for i,line in enumerate(open(f,errors='replace'),1):
    if i<=a or i>b: continue
    try: o=json.loads(line)
    except Exception: continue
    m=o.get('message') or {}
    if not isinstance(m,dict): continue
    u=m.get('usage')
    if u:
        turns+=1
        out+=u.get('output_tokens',0); fresh+=u.get('input_tokens',0)
        cr+=u.get('cache_read_input_tokens',0); cc+=u.get('cache_creation_input_tokens',0)
    c=m.get('content')
    if isinstance(c,list):
        for blk in c:
            if isinstance(blk,dict) and blk.get('type')=='tool_result':
                t=blk.get('content'); tr_bytes+=len(t if isinstance(t,str) else json.dumps(t))
print(json.dumps({'turns':turns,'output_tokens':out,'fresh_input_tokens':fresh,
                  'cache_read':cr,'cache_creation':cc,'tool_result_bytes':tr_bytes,
                  'billable_tokens':out+fresh+cc}))
PY
}

cmd_mark() {
  local label="${1:-}"; [[ -n "$label" ]] || die "mark needs a label"
  local f; f="$(transcript)" || die "no transcript found for $REPO_ROOT"
  wc -l < "$f" | tr -d ' ' > "$STATE_DIR/$label.mark"
  log "mark '$label' @ line $(cat "$STATE_DIR/$label.mark")"
}

cmd_measure() {
  local label="${1:-}"; [[ -n "$label" ]] || die "measure needs a label"
  local mk="$STATE_DIR/$label.mark"; [[ -f "$mk" ]] || die "no such mark: $label"
  local f; f="$(transcript)" || die "no transcript found"
  local a b; a="$(cat "$mk")"; b="$(wc -l < "$f" | tr -d ' ')"
  local j; j="$(usage_between "$f" "$a" "$b")"
  echo "$j" > "$STATE_DIR/$label.usage.json"
  echo "$j"
}

# --- gates ---------------------------------------------------------------------
gate() { # id status detail
  GATES+=("{\"id\":\"$1\",\"status\":\"$2\",\"detail\":$(python3 -c 'import json,sys;print(json.dumps(sys.argv[1]))' "$3")}")
  [[ "$2" == PASS ]] || FAIL=1
  log "gate $1: $2 — $3"
}

num() { python3 -c "
import json,sys
try: print(json.load(open(sys.argv[1])).get(sys.argv[2],0))
except Exception: print(0)" "$1" "$2"; }

pct_cut() { python3 -c "
b,d=float('$1'),float('$2')
print(round((b-d)/b*100,1) if b>0 else 0.0)"; }

cmd_gates() {
  local as_json=false; [[ "${1:-}" == "--json" ]] && as_json=true
  GATES=(); FAIL=0
  local B="$STATE_DIR/baseline.usage.json" D="$STATE_DIR/delegated.usage.json"

  # 1 measurable
  local f; if f="$(transcript)" && [[ -s "$f" ]]; then
    gate measurable PASS "transcript readable: $(basename "$f"), $(wc -l < "$f" | tr -d ' ') records"
  else gate measurable FAIL "no readable transcript"; fi

  # 2 delegation ratio (from the fleet ledger)
  local led="$STATE_DIR/ledger.tsv" tot=0 grok=0
  if [[ -f "$led" ]]; then
    tot=$(wc -l < "$led" | tr -d ' '); grok=$(grep -c $'\tgrok$' "$led" || echo 0)
  fi
  local ratio; ratio="$(python3 -c "print(round($grok/$tot*100,1) if $tot else 0.0)")"
  python3 -c "import sys;sys.exit(0 if $ratio>=95 else 1)" \
    && gate delegation PASS "$grok/$tot units on grok = ${ratio}%" \
    || gate delegation FAIL "$grok/$tot units on grok = ${ratio}% (need >=95%)"

  # 3 turns / 4 authoring — delegated vs measured Claude-only baseline
  if [[ -f "$B" && -f "$D" ]]; then
    local bt dt bo do_ ct co
    bt="$(num "$B" turns)"; dt="$(num "$D" turns)"
    bo="$(num "$B" output_tokens)"; do_="$(num "$D" output_tokens)"
    ct="$(pct_cut "$bt" "$dt")"; co="$(pct_cut "$bo" "$do_")"
    python3 -c "import sys;sys.exit(0 if $ct>=50 else 1)" \
      && gate turns PASS "turns $bt -> $dt (-${ct}%)" || gate turns FAIL "turns $bt -> $dt (-${ct}%, need -50%)"
    python3 -c "import sys;sys.exit(0 if $co>=50 else 1)" \
      && gate authoring PASS "output_tokens $bo -> $do_ (-${co}%)" || gate authoring FAIL "output_tokens $bo -> $do_ (-${co}%, need -50%)"
  else
    gate turns FAIL "missing baseline/delegated measurement"
    gate authoring FAIL "missing baseline/delegated measurement"
  fi

  # 5 context bytes into Claude for the fan-out
  local cb; cb="$(cat "$STATE_DIR/brief_bytes" 2>/dev/null || echo 999999)"
  (( cb <= 4096 )) && gate context PASS "collect --brief = ${cb}B (<=4096)" \
                   || gate context FAIL "collect --brief = ${cb}B (>4096)"

  # 6 parity
  local vg; vg="$(python3 -c "
import json
try:
  d=json.load(open('$REPORT_DIR/grok-verify.json'))
  print('ok' if d.get('ok') else 'fail')
except Exception: print('missing')")"
  local bench_ok; bench_ok="$(cat "$STATE_DIR/benchmark_ok" 2>/dev/null || echo no)"
  [[ "$vg" == ok && "$bench_ok" == yes ]] \
    && gate parity PASS "fleet verify 6/6 and benchmark output correct" \
    || gate parity FAIL "fleet verify=$vg benchmark_correct=$bench_ok"

  # 7 resume
  local rs; rs="$(cat "$STATE_DIR/resume_result" 2>/dev/null || echo no)"
  [[ "$rs" == pass ]] && gate resume PASS "$(cat "$STATE_DIR/resume_detail" 2>/dev/null)" \
                      || gate resume FAIL "$(cat "$STATE_DIR/resume_detail" 2>/dev/null || echo 'not run')"

  # 8 ship
  local sh; sh="$(cat "$STATE_DIR/ship_result" 2>/dev/null || echo no)"
  [[ "$sh" == pass ]] && gate ship PASS "$(cat "$STATE_DIR/ship_detail" 2>/dev/null)" \
                      || gate ship FAIL "$(cat "$STATE_DIR/ship_detail" 2>/dev/null || echo 'not shipped')"

  local IFS=,
  cat > "$REPORT_DIR/token-audit.json" <<EOF
{"ok":$([[ $FAIL -eq 0 ]] && echo true || echo false),"ts":"$(date -Iseconds)","gates":[${GATES[*]}]}
EOF
  $as_json && cat "$REPORT_DIR/token-audit.json"
  local p; p=$(grep -o '"status":"PASS"' "$REPORT_DIR/token-audit.json" | wc -l)
  log "gates: $p/${#GATES[@]} PASS"
  return $FAIL
}

# record a work unit and which engine executed it
cmd_ledger() { printf '%s\t%s\n' "${1:-unit}" "${2:-grok}" >> "$STATE_DIR/ledger.tsv"; }

case "${1:-}" in
  mark)    shift; cmd_mark "$@" ;;
  measure) shift; cmd_measure "$@" ;;
  gates)   shift; cmd_gates "$@" ;;
  ledger)  shift; cmd_ledger "$@" ;;
  *) die "usage: token-audit.sh {mark <label>|measure <label>|gates [--json]|ledger <unit> <engine>}" ;;
esac
````

## scripts/mk-task.sh template/scripts/mk-task.sh

````bash
#!/bin/bash
# drom-flow — generate a grok task.md from a template, so dispatching N units costs
# Claude one command instead of N hand-written prompts.
#
#   mk-task.sh <template> <out-file> KEY=VALUE ...
#
# Templates live in scripts/task-templates/*.md and use {{KEY}} placeholders.
# On an unmetered grok account, prompts are free — templates are verbose on purpose.

set -uo pipefail
REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
TPL_DIR="$REPO_ROOT/scripts/task-templates"

[[ $# -ge 2 ]] || { echo "usage: mk-task.sh <template> <out-file> KEY=VAL ..." >&2; exit 2; }
tpl="$1"; out="$2"; shift 2
src="$TPL_DIR/$tpl.md"
[[ -f "$src" ]] || { echo "no such template: $tpl (have: $(ls "$TPL_DIR" 2>/dev/null | sed 's/\.md//' | tr '\n' ' '))" >&2; exit 2; }

mkdir -p "$(dirname "$out")"
cp "$src" "$out"
for kv in "$@"; do
  k="${kv%%=*}"; v="${kv#*=}"
  python3 - "$out" "$k" "$v" <<'PY'
import sys
p,k,v=sys.argv[1],sys.argv[2],sys.argv[3]
s=open(p,encoding='utf-8').read().replace('{{'+k+'}}',v)
open(p,'w',encoding='utf-8').write(s)
PY
done
# Leftover placeholders mean a caller forgot a key — fail loudly rather than
# shipping a prompt with literal {{FOO}} in it.
if grep -q '{{[A-Z_]*}}' "$out"; then
  echo "ERROR: unfilled placeholders in $out: $(grep -o '{{[A-Z_]*}}' "$out" | sort -u | tr '\n' ' ')" >&2
  exit 2
fi
echo "$out"
````

## scripts/orchestrate.sh template/scripts/orchestrate.sh

````bash
#!/bin/bash
# drom-flow orchestration script template
# Copy and customize this for your project's pipeline.
#
# Usage:
#   ./scripts/orchestrate.sh [--iteration N] [--max N] [--check-only]
#
# Output:
#   Writes JSON report to ./reports/iteration-N.json
#   Exit 0 = all pass, Exit 1 = issues remain, Exit 2 = error

set -euo pipefail

# --- Configuration (customize these) ---
CHECK_CMD="echo 'Override CHECK_CMD with your test/check command'"
REPORT_DIR="./reports"
MAX_ITERATIONS=10
# ----------------------------------------

# Parse arguments
ITERATION=1
CHECK_ONLY=false
while [[ $# -gt 0 ]]; do
  case $1 in
    --iteration) ITERATION="$2"; shift 2 ;;
    --max) MAX_ITERATIONS="$2"; shift 2 ;;
    --check-only) CHECK_ONLY=true; shift ;;
    *) echo "Unknown arg: $1"; exit 2 ;;
  esac
done

mkdir -p "$REPORT_DIR"

run_check() {
  local iter=$1
  local report="$REPORT_DIR/iteration-${iter}.json"
  local start_time=$(date +%s)

  echo "[orchestrate] Iteration $iter — running check..."

  # Run the check command, capture output
  local exit_code=0
  local output
  output=$(eval "$CHECK_CMD" 2>&1) || exit_code=$?

  local end_time=$(date +%s)
  local duration=$((end_time - start_time))

  # Write report
  cat > "$report" <<EOF
{
  "iteration": $iter,
  "timestamp": "$(date -Iseconds)",
  "durationSeconds": $duration,
  "exitCode": $exit_code,
  "output": $(echo "$output" | python3 -c 'import sys,json; print(json.dumps(sys.stdin.read()))' 2>/dev/null || echo "\"$output\"")
}
EOF

  echo "[orchestrate] Report written to $report (exit code: $exit_code, ${duration}s)"
  return $exit_code
}

compare_iterations() {
  local prev="$REPORT_DIR/iteration-$(($1 - 1)).json"
  local curr="$REPORT_DIR/iteration-$1.json"

  if [ ! -f "$prev" ]; then
    echo "[orchestrate] No previous iteration to compare"
    return 0
  fi

  local prev_exit=$(python3 -c "import json; print(json.load(open('$prev'))['exitCode'])" 2>/dev/null || echo "1")
  local curr_exit=$(python3 -c "import json; print(json.load(open('$curr'))['exitCode'])" 2>/dev/null || echo "1")

  echo "[orchestrate] Previous exit: $prev_exit → Current exit: $curr_exit"

  if [ "$curr_exit" -gt "$prev_exit" ]; then
    echo "[orchestrate] WARNING: Possible regression detected"
    return 1
  fi
  return 0
}

# --- Main ---

if [ "$CHECK_ONLY" = true ]; then
  run_check "$ITERATION"
  exit $?
fi

echo "[orchestrate] Starting closed loop: iteration $ITERATION, max $MAX_ITERATIONS"

while [ "$ITERATION" -le "$MAX_ITERATIONS" ]; do
  if run_check "$ITERATION"; then
    echo "[orchestrate] ALL CHECKS PASSED at iteration $ITERATION"
    exit 0
  fi

  if [ "$ITERATION" -gt 1 ]; then
    if ! compare_iterations "$ITERATION"; then
      echo "[orchestrate] Regression at iteration $ITERATION — stopping for review"
      exit 1
    fi
  fi

  echo "[orchestrate] Issues remain. Report: $REPORT_DIR/iteration-${ITERATION}.json"
  echo "[orchestrate] Waiting for fixes before next iteration..."
  # Script exits here — Claude reads the report, spawns fix agents,
  # then re-runs: ./scripts/orchestrate.sh --iteration $((ITERATION+1))
  exit 1

done

echo "[orchestrate] Max iterations ($MAX_ITERATIONS) reached"
exit 1
````
