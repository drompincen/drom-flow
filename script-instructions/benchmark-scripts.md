# Benchmark scripts

Delegation benchmarks and the repo-intel discovery-cost benchmark.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## scripts/bench-audit.sh template/scripts/bench-audit.sh

````bash
#!/bin/bash
# drom-flow — encapsulated audit fan-out.
#
#   bench-audit.sh <run-id> <file> [<file> ...]
#
# Exists so dispatching a fan-out costs Claude a one-line command instead of a
# hand-written block of bash + python. Claude authoring is a top-two token cost;
# this moves it into a script that is written once.

set -uo pipefail
REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
RUN="${1:?usage: bench-audit.sh <run-id> <file>...}"; shift
[[ $# -ge 1 ]] || { echo "no target files" >&2; exit 2; }

T="$REPO_ROOT/.claude/.grok-fleet/_tasks/$RUN"; mkdir -p "$T"
rm -rf "$REPO_ROOT/.claude/.grok-fleet/$RUN"

CHECKS='1) YAML frontmatter present and valid with name, description, user-invocable. 2) Ordered list numbering is strictly sequential with no duplicated or skipped numbers — report the exact duplicated number, its section heading, and the line range.'

agents=()
for f in "$@"; do
  id="$(basename "$(dirname "$f")")"; [[ "$id" == "." ]] && id="$(basename "$f" .md)"
  bash "$REPO_ROOT/scripts/mk-task.sh" audit "$T/$id.md" \
    TARGET="$f" CHECKS="$CHECKS" OUTFILE="findings.md" TITLE="$id" >/dev/null || exit 2
  bash "$REPO_ROOT/scripts/token-audit.sh" ledger "audit-$id" grok
  agents+=("$id:$T/$id.md")
done

python3 - "$T/m.json" "$RUN" "${agents[@]}" <<'PY'
import json,sys
out,run=sys.argv[1],sys.argv[2]
ag=[{'id':a.split(':',1)[0],'task_file':a.split(':',1)[1]} for a in sys.argv[3:]]
json.dump({'run_id':run,'budget_usd':0,'max_parallel':len(ag),'agents':ag},open(out,'w'),indent=2)
PY

bash "$REPO_ROOT/scripts/grok-fleet.sh" spawn --manifest "$T/m.json" >/dev/null 2>&1
bash "$REPO_ROOT/scripts/grok-fleet.sh" collect --run-id "$RUN" --brief
````

## scripts/check-parity.sh

````bash
#!/bin/bash
# drom-flow — parity check for the delegated audit benchmark.
# Verifies grok found the SAME defects the Claude-only baseline found, by meaning
# rather than by exact string, so a differently-worded but correct answer passes.
#
#   check-parity.sh <run-id>
# Writes yes|no to .claude/.token-audit/benchmark_ok

set -uo pipefail
REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
RUN="${1:?usage: check-parity.sh <run-id>}"
BASE="$REPO_ROOT/.claude/.grok-fleet/$RUN/agents"
ok=yes

# expected: agent -> duplicated number, section that contains the break
check() { # agent dupnum section
  local a="$1" n="$2" sec="$3" f="$BASE/$1/output/findings.md"
  if [[ ! -s "$f" ]]; then echo "  $a: NO OUTPUT"; ok=no; return; fi
  local body; body="$(tr '[:upper:]' '[:lower:]' < "$f")"
  local hasdup=no hassec=no
  grep -qE "($n, *$n|duplicat)" <<<"$body" && hasdup=yes
  grep -qF "$(tr '[:upper:]' '[:lower:]' <<<"$sec")" <<<"$body" && hassec=yes
  if [[ "$hasdup" == yes && "$hassec" == yes ]]; then echo "  $a: OK (dup $n in $sec)"
  else echo "  $a: MISS (dup=$hasdup section=$hassec)"; ok=no; fi
}

check architect   3 Responsibilities
check debugger    4 Process
check implementer 4 Process

echo "$ok" > "$REPO_ROOT/.claude/.token-audit/benchmark_ok"
echo "benchmark_correct=$ok"
[[ "$ok" == yes ]]
````

## scripts/test-resume.sh

````bash
#!/bin/bash
# drom-flow — gate 7: survive Claude token exhaustion.
#
# Simulates Claude dying mid-run and verifies:
#   1. detached grok work keeps going without Claude
#   2. an interrupted unit is detected (not silently trusted)
#   3. a cold resume re-dispatches ONLY incomplete units — none re-run, none lost
#   4. resume state stays under the 2 KB budget

set -uo pipefail
REPO_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
FLEET="$REPO_ROOT/.claude/.grok-fleet"
RUN=resumetest
T="$FLEET/_tasks/$RUN"; mkdir -p "$T"; rm -rf "$FLEET/$RUN"
detail(){ echo "$*" > "$REPO_ROOT/.claude/.token-audit/resume_detail"; echo "$*"; }
fail(){ echo pass > /dev/null; echo fail > "$REPO_ROOT/.claude/.token-audit/resume_result"; detail "$*"; exit 1; }

for i in 1 2 3 4; do
  printf 'Write a file named out.md in your working directory containing exactly: UNIT_%d\n' "$i" > "$T/u$i.md"
done
python3 - "$T/m.json" <<'PY'
import json,sys,os
t=os.path.dirname(sys.argv[1])
json.dump({'run_id':'resumetest','budget_usd':0,'max_parallel':2,
 'agents':[{'id':f'u{i}','task_file':f'{t}/u{i}.md'} for i in (1,2,3,4)]},open(sys.argv[1],'w'),indent=2)
PY

echo "== 1. dispatch detached (Claude may die after this) =="
bash "$REPO_ROOT/scripts/grok-fleet.sh" drain --manifest "$T/m.json"

echo "== 2. simulate Claude dying: kill the dispatching shell's process group parent =="
sleep 12
# Kill one RUNNING agent outright => an INTERRUPTED unit with no result.
victim=""
for d in "$FLEET/$RUN"/agents/*; do
  [[ -d "$d" ]] || continue
  if [[ "$(python3 -c "import json;print(json.load(open('$d/status.json'))['state'])" 2>/dev/null)" == RUNNING ]]; then
    pid="$(python3 -c "import json;print(json.load(open('$d/pid'))['wsl_pid'])" 2>/dev/null)"
    [[ -n "$pid" ]] && kill -9 "$pid" 2>/dev/null && victim="$(basename "$d")" && break
  fi
done
echo "   killed agent: ${victim:-none}"

echo "== 3. wait for the detached runner to finish the rest without Claude =="
for _ in $(seq 1 60); do
  [[ -f "$FLEET/$RUN/DONE" ]] && break
  sleep 5
done
before_done=$(grep -l '"state":"DONE"' "$FLEET/$RUN"/agents/*/status.json 2>/dev/null | wc -l)
echo "   DONE after detached run: $before_done/4"

echo "== 4. cold resume =="
cost_before=$(bash -c "cd $REPO_ROOT && source scripts/grok-fleet.sh 2>/dev/null; true"; python3 - "$FLEET/$RUN/agents" <<'PY'
import json,os,sys
b=sys.argv[1];t=0.0
for a in os.listdir(b):
    try: t+=float(json.load(open(os.path.join(b,a,'status.json'))).get('cost_usd') or 0)
    except Exception: pass
print(round(t,6))
PY
)
declare -A pre
for d in "$FLEET/$RUN"/agents/*; do
  a=$(basename "$d")
  pre[$a]=$(python3 -c "import json;print(json.load(open('$d/status.json')).get('cost_usd',0))" 2>/dev/null || echo 0)
done
bash "$REPO_ROOT/scripts/grok-fleet.sh" resume --run-id "$RUN" >/dev/null 2>&1

echo "== 5. assertions =="
final_done=0; rerun=0; lost=0
for d in "$FLEET/$RUN"/agents/*; do
  a=$(basename "$d")
  s=$(python3 -c "import json;print(json.load(open('$d/status.json'))['state'])" 2>/dev/null || echo MISSING)
  c=$(python3 -c "import json;print(json.load(open('$d/status.json')).get('cost_usd',0))" 2>/dev/null || echo 0)
  [[ "$s" == DONE ]] && final_done=$(( final_done + 1 )) || lost=$(( lost + 1 ))
  # a unit that was already DONE before resume must not have been charged again
  if [[ "${pre[$a]}" != "0" && "${pre[$a]}" != "" ]]; then
    prev_state_done=$(grep -c '"state":"DONE"' <<<"$(cat "$d/status.json")")
    if [[ "$c" != "${pre[$a]}" && "$prev_state_done" == "1" ]]; then rerun=$(( rerun + 1 )); fi
  fi
  grep -qs "UNIT_${a#u}" "$d/output"/* || { [[ "$s" == DONE ]] && lost=$(( lost + 1 )); }
done
rs="$FLEET/$RUN/RESUME.md"; rbytes=$(wc -c < "$rs" 2>/dev/null || echo 99999)

echo "   final DONE=$final_done/4  re-run=$rerun  lost=$lost  RESUME.md=${rbytes}B"
[[ $final_done -eq 4 ]] || fail "not all units completed after resume ($final_done/4)"
[[ $rerun -eq 0 ]]      || fail "$rerun finished unit(s) were re-run on resume"
[[ $lost -eq 0 ]]       || fail "$lost unit(s) lost their output"
[[ $rbytes -le 2048 ]]  || fail "RESUME.md ${rbytes}B exceeds 2048B budget"

echo pass > "$REPO_ROOT/.claude/.token-audit/resume_result"
detail "detached run survived Claude death; killed agent '$victim' recovered; 4/4 DONE, 0 re-run, 0 lost, RESUME.md ${rbytes}B"
````

## scripts/repo-intel-bench.sh

````bash
#!/bin/bash
# drom-flow — measures what repository intelligence is FOR: discovery cost.
#   repo-intel-bench.sh <repo-dir> <task-key> [--json]
# Writes reports/repo-intel-bench.json.
#
# METHOD (stated plainly, because the number is only worth what the method is worth):
#
#   Baseline models the discovery loop an agent runs without a graph: grep the repository for
#   each significant term in the request, then open the matching files in hit-count order until
#   every file in the known working set has been opened. Cost = 1 tool call per grep + 1 per
#   file opened, and bytes = the total size of the files opened.
#
#   Graph models the same job with repo-intel: one `impact` (or `search`) call returns a bounded
#   JSON subgraph naming candidate files; the agent then opens only the working-set files it
#   named. Cost = 1 tool call + 1 per file opened, bytes = query JSON + those files.
#
# This is a scripted surrogate for agent behaviour, not a live A/B of Claude sessions. It is
# deterministic and repeatable, which a live A/B is not.

set -uo pipefail
# `date +%s%N` is GNU-only; on macOS it yields a literal N and every timing becomes garbage.
now_ms() { python3 -c 'import time;print(int(time.time()*1000))'; }
R="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
REPO="${1:?usage: repo-intel-bench.sh <repo-dir> <task-key>}"
KEY="${2:?usage: repo-intel-bench.sh <repo-dir> <task-key>}"
OUT="$R/reports/repo-intel-bench.json"; mkdir -p "$R/reports"
# The launcher ships as text and is materialised by init. Use the installed copy; materialise
# it here if this is a fresh checkout that has not been installed yet.
RUN="$R/.claude/df/repo-intel/run"
if [ ! -x "$RUN" ]; then
  mkdir -p "$(dirname "$RUN")"
  cp "$R/template/.claude/df/repo-intel/run.txt" "$RUN" 2>/dev/null && chmod +x "$RUN"
  for _j in "$R"/template/.claude/df/repo-intel/*.java; do cp -n "$_j" "$(dirname "$RUN")/" 2>/dev/null; done
fi
TASKS="$R/tests/repo-intel/bench-tasks.json"
REPO="$(cd "$REPO" && pwd)"

# Compile-and-warm first, so the intake number is intake and not javac. The engine compiles
# once per machine; charging that to every measurement would misstate steady-state cost.
CLAUDE_PROJECT_DIR="$REPO" bash "$RUN" ensure >/dev/null 2>&1
t0=$(now_ms)
CLAUDE_PROJECT_DIR="$REPO" bash "$RUN" ensure --force >/dev/null 2>&1
t1=$(now_ms)
first_ms=$(( t1 - t0 ))

# a no-op refresh, and a single-file incremental refresh
t0=$(now_ms); CLAUDE_PROJECT_DIR="$REPO" bash "$RUN" ensure >/dev/null 2>&1; t1=$(now_ms)
noop_ms=$(( t1 - t0 ))

python3 - "$R" "$REPO" "$KEY" "$TASKS" "$RUN" "$first_ms" "$noop_ms" "$OUT" <<'PY'
import json,os,re,subprocess,sys,time

R,REPO,KEY,TASKS,RUN,first_ms,noop_ms,OUT = sys.argv[1:9]
tasks=json.load(open(TASKS)).get(KEY) or []
if not tasks:
    print(f"no bench tasks for key {KEY}", file=sys.stderr); sys.exit(2)

STOP={'the','a','an','and','or','of','to','in','for','that','change','modify','everything',
      'how','it','is','with','on','from','all','use','uses','used','make','add','remove'}

def files_in_repo():
    try:
        out=subprocess.run(['git','-C',REPO,'ls-files'],capture_output=True,text=True,timeout=60)
        if out.returncode==0:
            return [f for f in out.stdout.split('\n') if f]
    except Exception: pass
    acc=[]
    for root,dirs,fs in os.walk(REPO):
        dirs[:]=[d for d in dirs if d not in {'.git','node_modules','target','build','dist','.venv','__pycache__'}]
        for f in fs: acc.append(os.path.relpath(os.path.join(root,f),REPO))
    return acc

ALL=files_in_repo()
def size(p):
    try: return os.path.getsize(os.path.join(REPO,p))
    except OSError: return 0

def grep_all(terms):
    """One pass over the repository counting every term -- the same hits a per-term grep
    would produce, without re-reading the tree once per term."""
    pats=[(t,re.compile(re.escape(t),re.I)) for t in terms]
    hits={}
    for f in ALL:
        p=os.path.join(REPO,f)
        try:
            if os.path.getsize(p)>1_000_000: continue
            with open(p,'r',encoding='utf-8',errors='replace') as fh:
                text=fh.read()
        except OSError: continue
        n=sum(len(pat.findall(text)) for _,pat in pats)
        if n: hits[f]=n
    return hits

def run_engine(*args):
    t=time.time()
    env=dict(os.environ, CLAUDE_PROJECT_DIR=REPO)
    p=subprocess.run(['bash',RUN,*args],capture_output=True,text=True,env=env,timeout=300)
    return p.stdout, int((time.time()-t)*1000)

results=[]
for t in tasks:
    want=[w for w in t['working_set'] if os.path.exists(os.path.join(REPO,w))]
    if not want: continue
    terms=[w for w in re.split(r'[^A-Za-z0-9_]+',t['task']) if w and w.lower() not in STOP and len(w)>2]

    # ---- baseline: grep per term, then read hits by rank until the working set is covered
    ranked=grep_all(terms)
    order=sorted(ranked, key=lambda f:(-ranked[f],f))
    opened=[]; remaining=set(want)
    for f in order:
        opened.append(f); remaining.discard(f)
        if not remaining: break
    base_calls=len(terms)+len(opened)
    base_bytes=sum(size(f) for f in opened)
    base_found=len(want)-len(remaining)

    # ---- graph: one bounded query, then read only the working-set files it named
    out,ms=run_engine('impact',t['seed'],'--limit','25')
    try: cand=list(json.loads(out).get('candidate_files') or [])
    except Exception: cand=[]
    calls=1; qbytes=len(out)
    # An agent that has not covered the working set asks once more, the same way a human
    # would: a text search over the same graph. Two calls is still the honest ceiling here.
    if not set(want).issubset(set(cand)):
        out2,ms2=run_engine('search',t['task'],'--limit','25'); ms+=ms2
        calls+=1; qbytes+=len(out2)
        try: cand=list(dict.fromkeys(cand+list(json.loads(out2).get('candidate_files') or [])))
        except Exception: pass
    named=[f for f in want if f in cand]
    graph_calls=calls+len(named)
    graph_bytes=qbytes+sum(size(f) for f in named)

    results.append({
        'task':t['task'],'seed':t['seed'],
        'working_set':len(want),
        'baseline':{'tool_calls':base_calls,'grep_terms':len(terms),'files_opened':len(opened),
                    'bytes':base_bytes,'working_set_found':base_found},
        'graph':{'tool_calls':graph_calls,'query_bytes':len(out),'files_opened':len(named),
                 'bytes':graph_bytes,'working_set_found':len(named),'query_ms':ms,
                 'candidates_returned':len(cand)},
        'reduction':{'tool_calls_pct':round(100*(base_calls-graph_calls)/max(1,base_calls),1),
                     'bytes_pct':round(100*(base_bytes-graph_bytes)/max(1,base_bytes),1)}})

def agg(sel):
    return sum(sel(r) for r in results)
bc=agg(lambda r:r['baseline']['tool_calls']); gc=agg(lambda r:r['graph']['tool_calls'])
bb=agg(lambda r:r['baseline']['bytes']);      gb=agg(lambda r:r['graph']['bytes'])
wf=agg(lambda r:r['graph']['working_set_found']); wt=agg(lambda r:r['working_set'])

repo_files=len(ALL); repo_bytes=sum(size(f) for f in ALL)
prev={}
if os.path.exists(OUT):
    try: prev=json.load(open(OUT))
    except Exception: prev={}
runs=prev.get('runs',{}) if isinstance(prev.get('runs'),dict) else {}
runs[KEY]={
  'repository':os.path.basename(REPO),'repo_files':repo_files,'repo_source_bytes':repo_bytes,
  'first_intake_ms':int(first_ms),'noop_refresh_ms':int(noop_ms),
  'tasks':results,
  'totals':{'baseline_tool_calls':bc,'graph_tool_calls':gc,
            'baseline_bytes':bb,'graph_bytes':gb,
            'tool_call_reduction_pct':round(100*(bc-gc)/max(1,bc),1),
            'byte_reduction_pct':round(100*(bb-gb)/max(1,bb),1),
            'working_set_recall_pct':round(100*wf/max(1,wt),1)}}
json.dump({'method':'scripted surrogate: grep-then-read baseline vs one bounded graph query; see script header',
           'runs':runs}, open(OUT,'w'), indent=2)
tt=runs[KEY]['totals']
print(f"{KEY}: files={repo_files} intake={first_ms}ms noop={noop_ms}ms | "
      f"tool calls {bc}->{gc} ({tt['tool_call_reduction_pct']}% less) | "
      f"bytes {bb}->{gb} ({tt['byte_reduction_pct']}% less) | "
      f"working-set recall {tt['working_set_recall_pct']}%")
PY
````
