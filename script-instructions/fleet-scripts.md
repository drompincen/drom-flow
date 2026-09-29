# Fleet scripts

Grok fleet verification and resume, and the runner-neutral fleet front end.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## scripts/grok-verify.sh template/scripts/grok-verify.sh

````bash
#!/bin/bash
# drom-flow — closed-loop verifier for the grok sub-agent fleet.
# Sourced by grok-fleet.sh; implements the six exit-criteria gates.
# Writes reports/grok-verify.json. Exit 0 only when every gate PASSes.

GATES_JSON=()
GATE_FAIL=0

gate() { # id status detail evidence
  local id="$1" st="$2" detail="$3" ev="${4:-}"
  GATES_JSON+=("{\"id\":\"$id\",\"status\":\"$st\",\"detail\":$(json_escape "$detail"),\"evidence\":$(json_escape "$ev")}")
  [[ "$st" == PASS ]] || GATE_FAIL=1
  log "gate $id: $st — $detail"
}

mk_task() { mkdir -p "$(dirname "$1")"; cat > "$1"; }

cmd_verify() {
  local as_json=false iteration="${GROK_ITERATION:-0}"
  while [[ $# -gt 0 ]]; do case $1 in
    --json) as_json=true; shift ;;
    --iteration) iteration="$2"; shift 2 ;;
    *) shift ;;
  esac; done

  mkdir -p "$REPORT_DIR" "$FLEET_ROOT"
  local t_start; t_start=$(date +%s)
  local RUN="verify-$(date +%H%M%S)"
  local TASKS="$FLEET_ROOT/_tasks"; mkdir -p "$TASKS"

  # ---------- Gate 1: feasibility ----------
  if cmd_doctor --live >/dev/null 2>&1; then
    gate feasibility PASS "doctor --live ok" "$REPORT_DIR/grok-doctor.json"
  else
    gate feasibility FAIL "doctor --live failed" "$REPORT_DIR/grok-doctor.json"
    finish_verify "$RUN" "$t_start" "$iteration" "$as_json"; return $?
  fi

  # ---------- Gates 2+3: work_done + monitor (one fan-out) ----------
  local -a AGENTS=(alpha bravo charlie)
  local i=1
  for a in "${AGENTS[@]}"; do
    mk_task "$TASKS/$a.md" <<EOF
You are fleet agent "$a" (unit $i of 3).

TASK: Write a file named findings.md in your working directory. It must contain:
  - line 1 exactly: MARKER_${a^^}
  - then 3 bullet points describing what a "closed-loop QA pipeline" is.

Do the work in at least two steps, appending a PROGRESS.md checkpoint after each.
EOF
    ((i++))
  done

  local -a pids=()
  for a in "${AGENTS[@]}"; do
    ( cmd_spawn --run-id "$RUN" --agent-id "$a" --task-file "$TASKS/$a.md" >/dev/null 2>&1 ) &
    pids+=($!)
  done

  # monitor while they run: sample progress checkpoints
  local max_ckpt=0 samples=0 saw_running=0
  while :; do
    local alive=0
    for p in "${pids[@]}"; do kill -0 "$p" 2>/dev/null && alive=1; done
    local s; s="$(cmd_status --run-id "$RUN" --json 2>/dev/null | tail -1)"
    if [[ -n "$s" ]]; then
      local c r
      c="$(python3 -c "import json,sys;d=json.loads(sys.argv[1]);print(max([a['checkpoints'] for a in d['agents']]+[0]))" "$s" 2>/dev/null || echo 0)"
      r="$(python3 -c "import json,sys;d=json.loads(sys.argv[1]);print(d['rollup']['running'])" "$s" 2>/dev/null || echo 0)"
      (( c > max_ckpt )) && max_ckpt=$c
      (( r > 0 )) && saw_running=1
      ((samples++))
    fi
    [[ $alive -eq 0 ]] && break
    sleep 3
  done
  wait "${pids[@]}" 2>/dev/null

  # work_done: every agent DONE and output carries its marker
  local wd_ok=true wd_detail=""
  for a in "${AGENTS[@]}"; do
    local d; d="$(agent_dir "$RUN" "$a")"
    local st; st="$(get_state "$d")"
    local marker="MARKER_${a^^}"
    if [[ "$st" != DONE ]]; then wd_ok=false; wd_detail+="$a=$st "; continue; fi
    if ! grep -rqs "$marker" "$d/output" 2>/dev/null; then wd_ok=false; wd_detail+="$a=no-marker "; fi
  done
  if $wd_ok; then gate work_done PASS "3/3 agents DONE with correct markers" "$FLEET_ROOT/$RUN"
  else gate work_done FAIL "agent problems: $wd_detail" "$FLEET_ROOT/$RUN"; fi

  # monitor: live status sampled + >=2 checkpoints seen on some agent
  if (( samples > 0 )) && (( max_ckpt >= 2 )) && (( saw_running == 1 )); then
    gate monitor PASS "sampled $samples times, max $max_ckpt checkpoints, live RUNNING observed" "$REPORT_DIR/grok-fleet-$RUN.json"
  else
    gate monitor FAIL "samples=$samples max_checkpoints=$max_ckpt saw_running=$saw_running" "$REPORT_DIR/grok-fleet-$RUN.json"
  fi

  # ---------- Gate 4: stop ----------
  mk_task "$TASKS/longrun.md" <<'EOF'
Count from 1 to 400. For EVERY number write a full sentence reflecting on it into
notes.md in your working directory, appending as you go. Work slowly and thoroughly.
Append a PROGRESS.md checkpoint every 10 numbers.
EOF
  ( cmd_spawn --run-id "$RUN" --agent-id longrun --task-file "$TASKS/longrun.md" >/dev/null 2>&1 ) &
  local lp=$!
  local ld; ld="$(agent_dir "$RUN" longrun)"
  local waited=0
  while (( waited < 60 )); do
    [[ -s "$ld/stream.jsonl" ]] && break
    sleep 2; ((waited+=2))
  done

  local stop_ok=false stop_detail="agent never started streaming"
  if [[ -s "$ld/stream.jsonl" ]]; then
    local before after tl
    before=$(stat -c%s "$ld/stream.jsonl")
    cmd_stop --run-id "$RUN" --agent-id longrun >/dev/null 2>&1
    sleep 5
    after=$(stat -c%s "$ld/stream.jsonl"); sleep 4
    local after2; after2=$(stat -c%s "$ld/stream.jsonl")
    tl="$(tasklist.exe /FI "IMAGENAME eq grok.exe" 2>/dev/null | grep -c grok.exe)"
    local st; st="$(get_state "$ld")"
    if [[ "$st" == STOPPED ]] && (( after == after2 )); then
      stop_ok=true; stop_detail="state=STOPPED, stream frozen at $after2 bytes (was $before growing), grok.exe procs=$tl"
    else
      stop_detail="state=$st stream $after->$after2 procs=$tl"
    fi
  fi
  kill $lp 2>/dev/null; wait $lp 2>/dev/null
  $stop_ok && gate stop PASS "$stop_detail" "$ld" || gate stop FAIL "$stop_detail" "$ld"

  # ---------- Gate 5: combined claude + grok ----------
  # (a) cross-model schema verdict from grok
  local schema="$TASKS/verdict.schema.json"
  cat > "$schema" <<'EOF'
{"type":"object","properties":{"verdict":{"type":"string","enum":["pass","fail"]},"reason":{"type":"string"}},"required":["verdict","reason"]}
EOF
  mk_task "$TASKS/review.md" <<EOF
Review this statement for correctness and answer with the required schema:
"A closed-loop pipeline re-runs its check after each fix round and stops on regression."
EOF
  cmd_spawn --run-id "$RUN" --agent-id reviewer --task-file "$TASKS/review.md" --schema "$schema" >/dev/null 2>&1
  local rd; rd="$(agent_dir "$RUN" reviewer)"
  local verdict=""
  # --json-schema results land in `structuredOutput`; fall back to parsing `text`.
  verdict="$(python3 -c "
import json,re
d=json.load(open('$rd/result.json'))
so=d.get('structuredOutput')
if isinstance(so,dict) and so.get('verdict'):
    print(so['verdict'])
else:
    m=re.search(r'\{.*\}',d.get('text','') or '',re.S)
    print(json.loads(m.group(0)).get('verdict','') if m else '')" 2>/dev/null)"

  # (b) Claude-side merged artifact consuming grok outputs
  local merged="$REPORT_DIR/grok-claude-merge.md"
  local merge_ok=false
  if [[ -f "$merged" ]]; then
    merge_ok=true
    for a in "${AGENTS[@]}"; do grep -qs "MARKER_${a^^}" "$merged" || merge_ok=false; done
  fi
  if [[ "$verdict" =~ ^(pass|fail)$ ]] && $merge_ok; then
    gate combined PASS "grok schema verdict='$verdict'; Claude merged all 3 grok outputs" "$merged"
  else
    gate combined FAIL "schema verdict='$verdict' merged_artifact=$merge_ok (needs $merged citing every MARKER_*)" "$merged"
  fi

  # ---------- Gate 6: control (failure honesty, budget guard, idempotent resume) ----------
  local ctl_ok=true ctl=""

  # failure honesty: an agent that cannot produce output must NOT be DONE
  mk_task "$TASKS/impossible.md" <<'EOF'
Do not create any file. Do not write anything to disk. Simply reply with the word SKIP and stop immediately.
EOF
  cmd_spawn --run-id "$RUN" --agent-id impossible --task-file "$TASKS/impossible.md" >/dev/null 2>&1
  local ist; ist="$(get_state "$(agent_dir "$RUN" impossible)")"
  [[ "$ist" == DONE ]] && { ctl_ok=false; ctl+="no-output-agent reported DONE; "; } || ctl+="failure-honesty=$ist ok; "
  if cmd_collect --run-id "$RUN" >/dev/null 2>&1; then ctl_ok=false; ctl+="collect exited 0 despite failure; "
  else ctl+="collect non-zero ok; "; fi

  # budget guard
  local spent; spent="$(python3 -c "import json;print(json.load(open('$REPORT_DIR/grok-fleet-$RUN.json'))['rollup']['total_cost_usd'])" 2>/dev/null || echo 0)"
  local over; over="$(python3 -c "print('yes' if float('$spent')>0.0001 else 'no')")"
  [[ "$over" == yes ]] && ctl+="budget-accounting ok (\$$spent tracked); " || { ctl_ok=false; ctl+="no cost tracked; "; }

  # idempotent resume: re-spawning a DONE agent must skip, not re-bill
  local before_cost; before_cost="$(python3 -c "import json;print(json.load(open('$(agent_dir "$RUN" alpha)/status.json')).get('cost_usd',0))" 2>/dev/null || echo 0)"
  cmd_spawn --run-id "$RUN" --agent-id alpha --task-file "$TASKS/alpha.md" >/dev/null 2>&1
  local after_cost; after_cost="$(python3 -c "import json;print(json.load(open('$(agent_dir "$RUN" alpha)/status.json')).get('cost_usd',0))" 2>/dev/null || echo 0)"
  if [[ "$before_cost" == "$after_cost" ]]; then ctl+="idempotent-resume ok (no re-bill); "
  else ctl_ok=false; ctl+="resume re-ran agent ($before_cost -> $after_cost); "; fi

  $ctl_ok && gate control PASS "$ctl" "$FLEET_ROOT/$RUN" || gate control FAIL "$ctl" "$FLEET_ROOT/$RUN"

  cmd_stop --all >/dev/null 2>&1
  finish_verify "$RUN" "$t_start" "$iteration" "$as_json"
}

finish_verify() {
  local run="$1" t0="$2" iter="$3" as_json="$4"
  local spent; spent="$(python3 -c "import json;print(json.load(open('$REPORT_DIR/grok-fleet-$run.json'))['rollup']['total_cost_usd'])" 2>/dev/null || echo 0)"
  local ok=true; [[ $GATE_FAIL -eq 0 ]] || ok=false
  local IFS=,
  cat > "$REPORT_DIR/grok-verify.json" <<EOF
{"ok":$ok,"iteration":$iter,"run_id":"$run","gates":[${GATES_JSON[*]}],
 "cost_usd":$spent,"wall_clock_s":$(( $(date +%s) - t0 )),"ts":"$(date -Iseconds)"}
EOF
  $as_json && cat "$REPORT_DIR/grok-verify.json"
  local passed=$(( ${#GATES_JSON[@]} - $(grep -o '"status":"FAIL"' "$REPORT_DIR/grok-verify.json" | wc -l) ))
  log "verify: $passed/${#GATES_JSON[@]} gates PASS, \$$spent, $(( $(date +%s) - t0 ))s"
  return $GATE_FAIL
}
````

## scripts/grok-resume.sh template/scripts/grok-resume.sh

````bash
#!/bin/bash
# drom-flow — resume support for the grok fleet.
# Sourced by grok-fleet.sh. Provides: drain (detached runner), checkpoint (compact
# resume record), resume (reconcile + re-dispatch).
#
# Premise: Claude tokens are finite, grok's are not. Claude is therefore the
# interruptible component — in-flight grok work must be able to finish without it,
# and a cold Claude session must resume from a tiny amount of state.

RESUME_MAX_BYTES="${RESUME_MAX_BYTES:-2048}"

# --- drain: run a manifest to completion detached from this shell ---------------
# Survives the Claude session ending, so a fan-out is never stranded.
cmd_drain() {
  local mf=""
  while [[ $# -gt 0 ]]; do case $1 in --manifest) mf="$2"; shift 2 ;; *) shift ;; esac; done
  [[ -f "$mf" ]] || die "drain needs --manifest <file>"
  local run_id; run_id="$(python3 -c "import json;print(json.load(open('$mf'))['run_id'])")"
  mkdir -p "$FLEET_ROOT/$run_id"
  local logf="$FLEET_ROOT/$run_id/drain.log"
  nohup setsid bash "$REPO_ROOT/scripts/grok-fleet.sh" spawn --manifest "$mf" \
        > "$logf" 2>&1 < /dev/null &
  disown 2>/dev/null
  echo "{\"run_id\":\"$run_id\",\"detached\":true,\"log\":\"$logf\"}"
  log "drain: run $run_id detached — it will finish without Claude"
}

# --- checkpoint: the entire cost of resuming --------------------------------------
cmd_checkpoint() {
  local run_id="" goal="" plan="" chapter=""
  while [[ $# -gt 0 ]]; do case $1 in
    --run-id) run_id="$2"; shift 2 ;;
    --goal) goal="$2"; shift 2 ;;
    --plan) plan="$2"; shift 2 ;;
    --chapter) chapter="$2"; shift 2 ;;
    *) shift ;;
  esac; done
  [[ -n "$run_id" ]] || die "checkpoint needs --run-id"
  local rd="$FLEET_ROOT/$run_id"; mkdir -p "$rd"
  [[ -n "$goal"    ]] && echo "$goal"    > "$rd/.goal"
  [[ -n "$plan"    ]] && echo "$plan"    > "$rd/.plan"
  [[ -n "$chapter" ]] && echo "$chapter" > "$rd/.chapter"

  python3 - "$rd" "$RESUME_MAX_BYTES" <<'PY'
import json,os,sys
rd,cap=sys.argv[1],int(sys.argv[2])
def rd_file(n,d=''):
    p=os.path.join(rd,n)
    return open(p).read().strip() if os.path.exists(p) else d
base=os.path.join(rd,'agents')
done=[];pend=[];run=[]
if os.path.isdir(base):
    for a in sorted(os.listdir(base)):
        try: st=json.load(open(os.path.join(base,a,'status.json')))['state']
        except Exception: st='UNKNOWN'
        (done if st=='DONE' else run if st=='RUNNING' else pend).append(f"{a}:{st}")
L=[]
L.append(f"# RESUME — {os.path.basename(rd)}")
g=rd_file('.goal');  L.append(f"goal: {g}") if g else None
p=rd_file('.plan');  L.append(f"plan: {p}") if p else None
c=rd_file('.chapter');L.append(f"chapter: {c}") if c else None
L.append(f"done({len(done)}): {', '.join(done) or '-'}")
L.append(f"running({len(run)}): {', '.join(run) or '-'}")
L.append(f"pending({len(pend)}): {', '.join(pend) or '-'}")
L.append(f"next: bash scripts/grok-fleet.sh resume --run-id {os.path.basename(rd)}")
L.append("note: DONE units are never re-run. Read outputs only for FAILED units.")
out='\n'.join(L)+'\n'
if len(out.encode())>cap:                      # hard cap — resuming must stay cheap
    out=out.encode()[:cap-20].decode('utf-8','ignore')+"\n...(truncated)\n"
tmp=os.path.join(rd,'.RESUME.tmp')
open(tmp,'w').write(out); os.replace(tmp,os.path.join(rd,'RESUME.md'))
print(out,end='')
PY
}

# --- resume: reconcile reality, re-dispatch only what is genuinely incomplete -----
cmd_resume() {
  local run_id=""
  while [[ $# -gt 0 ]]; do case $1 in --run-id) run_id="$2"; shift 2 ;; *) shift ;; esac; done
  [[ -n "$run_id" ]] || die "resume needs --run-id"
  local rd="$FLEET_ROOT/$run_id" base="$FLEET_ROOT/$run_id/agents"
  [[ -d "$base" ]] || die "no such run: $run_id"

  # Reconcile: trust on-disk results over the recorded state. An agent whose process
  # is gone but whose result is complete really did finish; one with neither is
  # INTERRUPTED and must be redone.
  local recovered=0 interrupted=0
  for d in "$base"/*; do [[ -d "$d" ]] || continue
    local s; s="$(get_state "$d")"
    [[ "$s" == RUNNING ]] || continue
    local pid alive=0
    pid="$(python3 -c "import json;print(json.load(open('$d/pid'))['wsl_pid'])" 2>/dev/null)"
    [[ -n "$pid" ]] && kill -0 "$pid" 2>/dev/null && alive=1
    (( alive )) && continue
    if [[ -s "$d/result.json" ]] && [[ -n "$(ls -A "$d/output" 2>/dev/null)" ]]; then
      local c; c="$(python3 -c "import json;print(json.load(open('$d/result.json')).get('total_cost_usd',0))" 2>/dev/null || echo 0)"
      set_status "$d" DONE "\"recovered\":true,\"cost_usd\":${c:-0}"; recovered=$(( recovered + 1 ))
    else
      set_status "$d" INTERRUPTED "\"reason\":\"process gone, no result\""; interrupted=$(( interrupted + 1 ))
    fi
  done
  log "resume: recovered=$recovered interrupted=$interrupted"

  # Re-dispatch. spawn is idempotent — DONE agents are skipped, never re-billed.
  local mf="$rd/run.json"
  if [[ -f "$mf" ]]; then
    cmd_spawn_manifest "$mf"
  else
    log "resume: no stored manifest; nothing to re-dispatch automatically"
  fi
  cmd_checkpoint --run-id "$run_id" >/dev/null
  cmd_collect --run-id "$run_id" --brief
}
````

## scripts/fleet.sh template/scripts/fleet.sh

````bash
#!/bin/bash
# drom-flow — one front door to the sub-agent runners.
#
#   fleet.sh doctor
#   fleet.sh route <kind>                       # which runner, and why
#   fleet.sh spawn --manifest M [--backend B]   # B = auto (default) | grok | codex
#   fleet.sh status|collect|stop|resume --run-id R [...]
#
# The caller is Claude, and two entry points meant the choice of runner leaked into every plan.
# This decides it once, from measured capability rather than preference, and says why.
#
# Exit: 0 ok, 1 gate/agent failure, 2 usage, 3 no runner available here.

set -uo pipefail
R="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
REPO_ROOT="$(cd "$R/.." && pwd)"
GROK="$R/grok-fleet.sh"
CODEX="$R/codex-fleet.sh"

log() { echo "[fleet] $*" >&2; }
die() { echo "[fleet] ERROR: $*" >&2; exit 2; }

have_grok()  { [ -x "$GROK" ]  && bash "$GROK"  doctor >/dev/null 2>&1 \
               && python3 -c "import json;import sys;sys.exit(0 if json.load(open('$REPO_ROOT/reports/grok-doctor.json')).get('available') else 1)" 2>/dev/null; }
have_codex() { [ -x "$CODEX" ] && bash "$CODEX" doctor >/dev/null 2>&1 \
               && python3 -c "import json;import sys;sys.exit(0 if json.load(open('$REPO_ROOT/reports/codex-doctor.json')).get('available') else 1)" 2>/dev/null; }

unavailable() {
  printf '{"ok":false,"available":false,"reason":"no sub-agent runner available (install grok or codex, or unset GROK_DISABLE/CODEX_DISABLE)","results":[]}\n'
  exit 3
}

# Preference by work kind. Capability first, taste second — the reason string says which.
#
# The single hard capability difference measured on this machine: codex's sandbox has NO network
# (DNS resolution fails), so anything needing the web or X can only be grok.
route_for() {
  local kind="${1:-default}" g=false c=false
  have_grok && g=true
  have_codex && c=true

  if ! $g && ! $c; then echo "none|no runner installed or both disabled"; return 3; fi

  case "$kind" in
    research|web|social|search)
      if $g; then echo "grok|needs the web; codex's sandbox has no network access"
      else echo "codex|only codex is available, but it cannot reach the network — expect no web sources"; fi ;;
    bulk|breadth|sweep)
      if $g; then echo "grok|breadth fan-out is what grok is for"
      else echo "codex|grok unavailable"; fi ;;
    audit|review|analysis|code|author|implement|refactor|test)
      if $c; then echo "codex|repository-grounded work: reliable repo reads and a sandbox that enforces write containment"
      else echo "grok|codex unavailable"; fi ;;
    *)
      if $c; then echo "codex|default: native binary, no path translation, real progress events"
      else echo "grok|codex unavailable"; fi ;;
  esac
}

cmd_route() {
  local kind="${1:-default}" out backend why
  out="$(route_for "$kind")" || { unavailable; }
  backend="${out%%|*}"; why="${out#*|}"
  [ "$backend" = none ] && unavailable
  printf '{"kind":%s,"backend":"%s","reason":%s}\n' \
    "$(python3 -c 'import json,sys;print(json.dumps(sys.argv[1]))' "$kind")" "$backend" \
    "$(python3 -c 'import json,sys;print(json.dumps(sys.argv[1]))' "$why")"
}

cmd_doctor() {
  local g=false c=false
  have_grok && g=true
  have_codex && c=true
  local any=false
  { $g || $c; } && any=true
  printf '{"ok":true,"grok":%s,"codex":%s,"any":%s}\n' "$g" "$c" "$any"
  # Reporting "neither" is a valid answer, not a failure: callers ask in order to decide.
  return 0
}

# Which control plane holds this run? Saves every caller from remembering.
backend_of_run() {
  local run="$1"
  [ -d "${GROK_FLEET_ROOT:-$REPO_ROOT/.claude/.grok-fleet}/$run" ] && { echo grok; return 0; }
  [ -d "${CODEX_FLEET_ROOT:-$REPO_ROOT/.claude/.fleet}/$run" ] && { echo codex; return 0; }
  return 1
}

delegate() { # backend subcommand args...
  local b="$1"; shift
  case "$b" in
    grok)  bash "$GROK"  "$@" ;;
    codex) bash "$CODEX" "$@" ;;
    *) die "unknown backend: $b" ;;
  esac
}

cmd_spawn() {
  local backend="auto" kind="default" args=()
  while [[ $# -gt 0 ]]; do case $1 in
    --backend) backend="$2"; shift 2 ;;
    --kind)    kind="$2"; shift 2 ;;
    *) args+=("$1"); shift ;;
  esac; done
  if [ "$backend" = auto ]; then
    local out; out="$(route_for "$kind")" || unavailable
    backend="${out%%|*}"
    [ "$backend" = none ] && unavailable
    log "backend=$backend (${out#*|})"
  else
    case "$backend" in
      grok)  have_grok  || unavailable ;;
      codex) have_codex || unavailable ;;
      *) die "unknown backend: $backend" ;;
    esac
  fi
  delegate "$backend" spawn "${args[@]}"
}

cmd_passthrough() { # subcommand args...
  local sub="$1"; shift
  local run="" args=()
  local i=0 argv=("$@")
  while [[ $i -lt ${#argv[@]} ]]; do
    if [[ "${argv[$i]}" == "--run-id" ]]; then run="${argv[$((i+1))]}"; fi
    args+=("${argv[$i]}"); ((i++))
  done
  [ -n "$run" ] || die "$sub needs --run-id"
  local b
  b="$(backend_of_run "$run")" || die "no such run in either control plane: $run"
  delegate "$b" "$sub" "${args[@]}"
}

[[ $# -eq 0 ]] && die "usage: fleet.sh {doctor|route|spawn|status|collect|stop|resume}"
SUB="$1"; shift
case "$SUB" in
  doctor)  cmd_doctor "$@" ;;
  route)   cmd_route "$@" ;;
  spawn)   cmd_spawn "$@" ;;
  status|collect|stop|resume) cmd_passthrough "$SUB" "$@" ;;
  *) die "unknown subcommand: $SUB" ;;
esac
````
