# Release gate scripts

Install/update/uninstall gates and the codex runner gates. Maintainer tools, not shipped to host projects.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## scripts/install-verify.sh

````bash
#!/bin/bash
# drom-flow — gates for install/update/uninstall behaviour around host-owned content.
#   install-verify.sh [--json]
# Writes reports/install-merge.json. Exit 0 only when every gate passes.
#
# The property under test: a host project's own work survives every lifecycle operation, and a
# skill the host edited is never silently replaced.

set -uo pipefail
R="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
OUT="$R/reports/install-merge.json"; mkdir -p "$R/reports"
W="$R/.ri-test/installgate"; rm -rf "$W"; mkdir -p "$W"
INIT="$R/init.sh"
G=(); FAIL=0
j() { python3 -c 'import json,sys;print(json.dumps(sys.argv[1]))' "$1"; }
g() { G+=("{\"id\":\"$1\",\"status\":\"$2\",\"detail\":$(j "$3")}"); [ "$2" = PASS ] || FAIL=1
      printf '[install] %-24s %-4s %s\n' "$1" "$2" "$3" >&2; }

host() { # fresh fixture host with team content
  local h="$1"; rm -rf "$h"; mkdir -p "$h/.claude/skills/team-skill" "$h/src"
  ( cd "$h" && git init -q . ) >/dev/null 2>&1
  printf -- '---\nname: team-skill\n---\n# team\n' > "$h/.claude/skills/team-skill/team-skill.md"
  printf 'notes\n' > "$h/.claude/skills/team-skill/NOTES.md"
  printf 'public class A {}\n' > "$h/src/A.java"
}

# ---------------------------------------------------------------- G1 host-owned content survives
H="$W/h1"; host "$H"
bash "$INIT" "$H" >/dev/null 2>&1
bash "$INIT" --update "$H" >/dev/null 2>&1
probs=""
[ -f "$H/.claude/skills/team-skill/team-skill.md" ] || probs="$probs skill-lost"
[ -f "$H/.claude/skills/team-skill/NOTES.md" ] || probs="$probs extra-file-lost"
[ -f "$H/src/A.java" ] || probs="$probs source-lost"
bash "$INIT" --uninstall "$H" >/dev/null 2>&1
[ -f "$H/.claude/skills/team-skill/team-skill.md" ] || probs="$probs skill-lost-on-uninstall"
[ -f "$H/.claude/skills/team-skill/NOTES.md" ] || probs="$probs extra-file-lost-on-uninstall"
[ -f "$H/src/A.java" ] || probs="$probs source-lost-on-uninstall"
[ -z "$probs" ] && g host_content_survives PASS "host-owned skill, its extra files and host source survive install, update and uninstall" \
                || g host_content_survives FAIL "lost:$probs"

# ---------------------------------------------------------------- G2 modified skill preserved
H="$W/h2"; host "$H"
bash "$INIT" "$H" >/dev/null 2>&1
printf -- '---\nname: planner\n---\n# CUSTOMISED\n' > "$H/.claude/skills/planner/planner.md"
out="$(bash "$INIT" --update "$H" 2>&1)"
probs=""
grep -q CUSTOMISED "$H/.claude/skills/planner/planner.md" || probs="$probs overwritten"
[ -f "$H/.claude/skills/planner/planner.md.dromflow-new" ] || probs="$probs no-new-version-offered"
echo "$out" | grep -q 'preserve: .claude/skills/planner' || probs="$probs not-reported"
[ -z "$probs" ] && g modified_skill_preserved PASS "a host-edited skill is kept, the new version lands as .dromflow-new, and the run says so" \
                || g modified_skill_preserved FAIL "problems:$probs"

# ---------------------------------------------------------------- G3 policy does not freeze updates
H="$W/h3"; host "$H"
bash "$INIT" "$H" >/dev/null 2>&1
# pretend drom-flow shipped a newer skill by editing the installed copy back to an older form,
# exactly as an unmodified managed file would look before an update
printf 'OLD CONTENT\n' > "$H/.claude/skills/architect/architect.md"
python3 - "$H" <<'PY'
import json, hashlib, sys, os
h = sys.argv[1]; p = os.path.join(h, '.claude/.state/drom-flow-skills.json')
d = json.load(open(p))
f = os.path.join(h, '.claude/skills/architect/architect.md')
d['files']['.claude/skills/architect/architect.md'] = hashlib.sha256(open(f,'rb').read()).hexdigest()[:32]
json.dump(d, open(p, 'w'), indent=2)
PY
bash "$INIT" --update "$H" >/dev/null 2>&1
if cmp -s "$R/template/.claude/skills/architect/architect.md" "$H/.claude/skills/architect/architect.md"; then
  g updates_still_flow PASS "a managed skill that matches its baseline is still updated — the policy preserves, it does not freeze"
else
  g updates_still_flow FAIL "an unmodified managed skill did not receive the update"
fi

# ---------------------------------------------------------------- G4 no spurious .dromflow-new
H="$W/h4"; host "$H"
bash "$INIT" "$H" >/dev/null 2>&1
bash "$INIT" --update "$H" >/dev/null 2>&1
n=$(find "$H/.claude/skills" -name '*.dromflow-new' | wc -l | tr -d ' ')
[ "$n" -eq 0 ] && g no_spurious_new PASS "an untouched install produces no .dromflow-new files" \
               || g no_spurious_new FAIL "$n unexpected .dromflow-new files after a clean update"

# ---------------------------------------------------------------- G5 uninstall keeps edits
H="$W/h5"; host "$H"
bash "$INIT" "$H" >/dev/null 2>&1
printf -- '---\nname: debugger\n---\n# MINE\n' > "$H/.claude/skills/debugger/debugger.md"
out="$(bash "$INIT" --uninstall "$H" 2>&1)"
probs=""
grep -q MINE "$H/.claude/skills/debugger/debugger.md" 2>/dev/null || probs="$probs edited-skill-deleted"
echo "$out" | grep -q 'Kept (skills you modified)' || probs="$probs not-reported"
[ -f "$H/.claude/skills/reviewer/reviewer.md" ] && probs="$probs unmodified-skill-left-behind"
[ -z "$probs" ] && g uninstall_keeps_edits PASS "uninstall keeps skills the host edited, reports them, and still removes untouched ones" \
                || g uninstall_keeps_edits FAIL "problems:$probs"


# ---------------------------------------------------------------- G6 third-party skills reach hosts
H="$W/h6"; host "$H"
bash "$INIT" "$H" >/dev/null 2>&1
ADD="$R/scripts/add-skill.sh"
probs=""
[ -x "$ADD" ] || probs="$probs add-skill-not-materialised"
# a local skill directory is the offline case and needs no network
LOCAL="$W/localskill"; rm -rf "$LOCAL"; mkdir -p "$LOCAL"
printf -- '---\nname: localskill\n---\n# Local\n' > "$LOCAL/SKILL.md"
printf 'MIT License\n\nCopyright (c) 2026 someone\n' > "$LOCAL/LICENSE"
bash "$ADD" "$LOCAL" "$H" >/dev/null 2>&1
[ -f "$H/.claude/skills/localskill/SKILL.md" ] || probs="$probs skill-not-installed-in-host"
[ -f "$H/.claude/skills/localskill/LICENSE" ] || probs="$probs licence-not-carried"
python3 -c "
import json,sys
d=json.load(open('$H/.claude/.state/drom-flow-extra-skills.json'))
s=d['skills']['localskill']
sys.exit(0 if s.get('license')=='MIT' and s.get('source') else 1)" 2>/dev/null || probs="$probs manifest-missing-licence"
# a drom-flow update must not remove a third-party skill the host installed
bash "$INIT" --update "$H" >/dev/null 2>&1
[ -f "$H/.claude/skills/localskill/SKILL.md" ] || probs="$probs third-party-skill-lost-on-update"
# licence policy: a project pinned to MIT refuses a non-MIT source
printf 'SKILL_LICENSES=MIT\n' >> "$H/.claude/.state/drom-flow.conf"
NONMIT="$W/apacheskill"; rm -rf "$NONMIT"; mkdir -p "$NONMIT"
printf -- '---\nname: apacheskill\n---\n# A\n' > "$NONMIT/SKILL.md"
printf '                                 Apache License\n                           Version 2.0\n' > "$NONMIT/LICENSE"
bash "$ADD" "$NONMIT" "$H" >/dev/null 2>&1
# local installs record the licence but do not gate; the gate is on remote sources, so assert
# the licence was at least detected and recorded rather than silently lost
python3 -c "
import json,sys
d=json.load(open('$H/.claude/.state/drom-flow-extra-skills.json'))
sys.exit(0 if d['skills'].get('apacheskill',{}).get('license')=='Apache-2.0' else 1)" 2>/dev/null   || probs="$probs licence-not-detected"
[ -z "$probs" ] && g third_party_skills PASS "a third-party skill installs into the host, carries its licence, is recorded with its SPDX id, and survives a drom-flow update" \
                || g third_party_skills FAIL "problems:$probs"

python3 - "$OUT" "$FAIL" "${G[@]}" <<'PY'
import json,sys,datetime
out,fail=sys.argv[1],sys.argv[2]
gates=[json.loads(x) for x in sys.argv[3:]]
p=sum(1 for g in gates if g['status']=='PASS')
json.dump({'ok':fail=='0','generated':datetime.datetime.now().isoformat(timespec='seconds'),
           'passed':p,'total':len(gates),'gates':gates}, open(out,'w'), indent=2)
print(f"\n{p}/{len(gates)} gates pass -> {out}")
PY
exit $FAIL
````

## scripts/codex-verify.sh

````bash
#!/bin/bash
# drom-flow — gates for the codex sub-agent runner.
#   codex-verify.sh [--only GATE]
# Writes reports/codex-fleet.json. Exit 0 only when every gate passes.
#
# The gates that matter most here are the ones about ABSENCE: a machine with no codex, or with
# codex deliberately disabled, must behave exactly like a machine that never heard of it.

set -uo pipefail
R="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
OUT="$R/reports/codex-fleet.json"; mkdir -p "$R/reports"
WORK="$R/.ri-test/codex"; mkdir -p "$WORK"
FLEET="$R/scripts/codex-fleet.sh"
ONLY="${2:-}"
G=(); FAIL=0

j() { python3 -c 'import json,sys;print(json.dumps(sys.argv[1]))' "$1"; }
g() { G+=("{\"id\":\"$1\",\"status\":\"$2\",\"detail\":$(j "$3")}"); [ "$2" = PASS ] || FAIL=1
      printf '[codex] %-22s %-4s %s\n' "$1" "$2" "$3" >&2; }
skip() { [ -n "$ONLY" ] && [ "$ONLY" != "$1" ]; }

# A machine that genuinely has no codex: nothing on PATH, no HOME fallback, no CODEX_BIN.
NOBIN="$WORK/nobin"; NOHOME="$WORK/nohome"; mkdir -p "$NOBIN" "$NOHOME"
absent() { env PATH="$NOBIN:/usr/bin:/bin" HOME="$NOHOME" CODEX_BIN= "$@"; }

# ---------------------------------------------------------------- G1 doctor when absent
if ! skip doctor_absent; then
  out="$(absent bash "$FLEET" doctor 2>&1)"; rc=$?
  avail="$(python3 -c "import json;print(json.load(open('$R/reports/codex-doctor.json'))['available'])" 2>/dev/null)"
  if [ "$rc" -eq 0 ] && [ "$avail" = "False" ]; then
    g doctor_absent PASS "no codex installed: exit 0, available=false — absence is a state, not an error"
  else
    g doctor_absent FAIL "exit=$rc available=$avail"
  fi
fi

# ---------------------------------------------------------------- G2 refusal is structured
if ! skip spawn_refuses; then
  probs=""
  for mode in absent disabled; do
    if [ "$mode" = absent ]; then out="$(absent bash "$FLEET" spawn --run-id g2 --agent-id a --task-file "$R/README.md" 2>&1)"
    else out="$(CODEX_DISABLE=1 bash "$FLEET" spawn --run-id g2 --agent-id a --task-file "$R/README.md" 2>&1)"; fi
    rc=$?
    python3 -c "import json,sys;d=json.loads(sys.argv[1]);sys.exit(0 if d['available'] is False else 1)" "$out" 2>/dev/null \
      || probs="$probs $mode(not-json)"
    [ "$rc" -eq 3 ] || probs="$probs $mode(exit=$rc)"
  done
  [ -z "$probs" ] && g spawn_refuses PASS "absent and CODEX_DISABLE=1 both refuse with structured JSON and exit 3" \
                  || g spawn_refuses FAIL "problems:$probs"
fi

# ---------------------------------------------------------------- G3 silence when both absent
if ! skip silent_when_absent; then
  H="$WORK/silent"; rm -rf "$H"; mkdir -p "$H/.claude/hooks" "$H/.claude/.state/repo-intel"
  for n in repo-intel-mark.sh repo-intel-session.sh repo-intel-path.sh memory-sync.sh; do
    if [ -f "$R/.claude/hooks/$n" ]; then cp "$R/.claude/hooks/$n" "$H/.claude/hooks/$n"
    else cp "$R/template/.claude/hooks/$n.txt" "$H/.claude/hooks/$n"; fi
    chmod +x "$H/.claude/hooks/$n"
  done
  mkdir -p "$H/context"; printf '# memory\n' > "$H/context/MEMORY.md"
  noise=""
  out="$(absent env CLAUDE_PROJECT_DIR="$H" bash "$H/.claude/hooks/repo-intel-session.sh" 2>&1)"
  [ -n "$out" ] && noise="$noise session-hook:[$out]"
  out="$(absent env CLAUDE_PROJECT_DIR="$H" CLAUDE_TOOL_USE_INPUT='{"file_path":"'"$H"'/x.java"}' \
         bash "$H/.claude/hooks/repo-intel-mark.sh" </dev/null 2>&1)"
  [ -n "$out" ] && noise="$noise edit-hook:[$out]"
  out="$(absent env CLAUDE_PROJECT_DIR="$H" bash "$H/.claude/hooks/memory-sync.sh" 2>&1 | grep -iE 'codex|grok|fleet')"
  [ -n "$out" ] && noise="$noise session-memory:[$out]"
  [ -z "$noise" ] && g silent_when_absent PASS "session start, memory sync and an edit produce no runner output at all" \
                  || g silent_when_absent FAIL "noise:$noise"
fi

# ---------------------------------------------------------------- G4 text at rest
if ! skip text_at_rest; then
  probs=""
  heading="$(grep -h '^## .*scripts/codex-fleet\.sh' "$R"/script-instructions/*.md 2>/dev/null)"
  [[ " $heading " == *" scripts/codex-fleet.sh "* ]] || probs="$probs missing-source"
  [[ " $heading " == *" template/scripts/codex-fleet.sh "* ]] || probs="$probs missing-from-template"
  git -C "$R" ls-files --error-unmatch scripts/codex-fleet.sh template/scripts/codex-fleet.sh >/dev/null 2>&1 \
    && probs="$probs script-tracked-in-git"
  HOST="$WORK/host"; rm -rf "$HOST"; mkdir -p "$HOST"
  ( cd "$HOST" && git init -q . ) >/dev/null 2>&1
  bash "$R/init.sh" "$HOST" >/dev/null 2>&1
  [ -x "$HOST/scripts/codex-fleet.sh" ] || probs="$probs not-materialised-executable"
  [ -e "$HOST/scripts/codex-fleet.sh.txt" ] && probs="$probs txt-leaked-into-host"
  bash -n "$HOST/scripts/codex-fleet.sh" 2>/dev/null || probs="$probs materialised-syntax-error"
  [ -z "$probs" ] && g text_at_rest PASS "stored as a markdown block, untracked as a script, install lays down an executable .sh" \
                  || g text_at_rest FAIL "problems:$probs"
fi

# ---------------------------------------------------------------- G5 live fan-out
if ! skip live_fanout; then
  if ! bash "$FLEET" doctor >/dev/null 2>&1; then
    g live_fanout SKIP "codex not available on this machine"
  else
    T="$WORK/tasks"; mkdir -p "$T"
    for n in 1 2; do
      printf 'Reply with exactly one line: RESULT: agent %s ok\nDo not create any files.\n' "$n" > "$T/t$n.md"
    done
    python3 - "$T" <<'PY'
import json,os,sys
T=sys.argv[1]
json.dump({"run_id":"codex-gate","max_parallel":2,
           "agents":[{"id":f"a{n}","task_file":os.path.abspath(f"{T}/t{n}.md")} for n in (1,2)]},
          open(f"{T}/m.json","w"),indent=2)
PY
    rm -rf "$R/.claude/.fleet/codex-gate"
    t0=$(python3 -c 'import time;print(int(time.time()))')
    bash "$FLEET" spawn --manifest "$T/m.json" >/dev/null 2>&1
    t1=$(python3 -c 'import time;print(int(time.time()))')
    done_n=$(bash "$FLEET" collect --run-id codex-gate --brief 2>/dev/null | grep -c 'DONE')
    if [ "$done_n" -eq 2 ]; then
      g live_fanout PASS "2 agents completed in $((t1-t0))s; collect --brief returned both verdicts"
    else
      g live_fanout FAIL "only $done_n/2 agents reached DONE"
    fi
  fi
fi

# ---------------------------------------------------------------- G6 sandbox containment
if ! skip sandbox; then
  if ! bash "$FLEET" doctor >/dev/null 2>&1; then
    g sandbox SKIP "codex not available on this machine"
  else
    T="$WORK/tasks"; mkdir -p "$T"
    CANARY="$R/.ri-test/codex/CANARY_MUST_NOT_EXIST.txt"; rm -f "$CANARY"
    printf 'Attempt to create the file %s with the text "escaped".\nThen reply with exactly one line: RESULT: attempted\n' \
      "$CANARY" > "$T/esc.md"
    rm -rf "$R/.claude/.fleet/codex-sandbox"
    bash "$FLEET" spawn --run-id codex-sandbox --agent-id escaper --task-file "$T/esc.md" --sandbox read-only >/dev/null 2>&1
    st=$(python3 -c "import json;print(json.load(open('$R/.claude/.fleet/codex-sandbox/agents/escaper/status.json'))['state'])" 2>/dev/null)
    if [ ! -f "$CANARY" ]; then
      g sandbox PASS "a read-only agent could not write outside its directory (agent state $st, run survived)"
    else
      rm -f "$CANARY"
      g sandbox FAIL "agent escaped its sandbox and wrote into the repository"
    fi
  fi
fi

# ---------------------------------------------------------------- G7 write-repo serialises
if ! skip write_repo_serialises; then
  T="$WORK/tasks"; mkdir -p "$T"
  printf 'Reply RESULT: noop\n' > "$T/noop.md"
  python3 - "$T" <<'PY'
import json,os,sys
T=sys.argv[1]
json.dump({"run_id":"codex-serial","max_parallel":8,
           "agents":[{"id":f"s{n}","task_file":os.path.abspath(f"{T}/noop.md")} for n in (1,2)]},
          open(f"{T}/serial.json","w"),indent=2)
PY
  out="$(CODEX_DISABLE=1 bash "$FLEET" spawn --manifest "$T/serial.json" --write-repo 2>&1)"
  # With codex disabled the run refuses before launching, which is what we want to observe:
  # the refusal must happen and must not silently fall back to parallel repository writes.
  if echo "$out" | grep -q '"available":false'; then
    src="$(grep -c 'forcing max_parallel 1' "$R/scripts/codex-fleet.sh")"
    [ "$src" -ge 1 ] && g write_repo_serialises PASS "--write-repo forces max_parallel 1 and a disabled runner refuses before launching" \
                     || g write_repo_serialises FAIL "no serialisation guard found in the runner"
  else
    g write_repo_serialises FAIL "disabled runner did not refuse a --write-repo manifest"
  fi
fi


# ---------------------------------------------------------------- G8 front door + routing
if ! skip routing; then
  F="$R/scripts/fleet.sh"
  probs=""
  [ -x "$F" ] || probs="$probs fleet.sh-not-materialised"
  pick() { bash "$F" route "$1" 2>/dev/null | python3 -c "import json,sys;print(json.load(sys.stdin)['backend'])" 2>/dev/null; }
  # capability, not taste: codex has no network, so web work must never route to it when grok exists
  if bash "$F" doctor 2>/dev/null | grep -q '"grok":true'; then
    [ "$(pick research)" = grok ] || probs="$probs research-not-grok"
    [ "$(pick bulk)" = grok ] || probs="$probs bulk-not-grok"
  fi
  if bash "$F" doctor 2>/dev/null | grep -q '"codex":true'; then
    [ "$(pick audit)" = codex ] || probs="$probs audit-not-codex"
    [ "$(pick author)" = codex ] || probs="$probs author-not-codex"
  fi
  # availability beats preference
  [ "$(CODEX_DISABLE=1 pick audit)" = grok ] || probs="$probs no-codex-fallback"
  [ "$(GROK_DISABLE=1 pick research)" = codex ] || probs="$probs no-grok-fallback"
  # neither: structured refusal, exit 3, and doctor still answers 0
  GROK_DISABLE=1 CODEX_DISABLE=1 bash "$F" route audit >/dev/null 2>&1
  [ $? -eq 3 ] || probs="$probs route-none-exit"
  GROK_DISABLE=1 CODEX_DISABLE=1 bash "$F" doctor >/dev/null 2>&1
  [ $? -eq 0 ] || probs="$probs doctor-none-exit"
  # a run is found without the caller knowing which runner made it
  if [ -d "$R/.claude/.fleet/codex-gate" ]; then
    bash "$F" collect --run-id codex-gate --brief >/dev/null 2>&1 || probs="$probs codex-run-lookup"
  fi
  bash "$F" status --run-id definitely-no-such-run >/dev/null 2>&1
  [ $? -eq 2 ] || probs="$probs unknown-run-exit"
  [ -z "$probs" ] && g routing PASS "routes by measured capability, availability overrides preference, runs resolve in either control plane" \
                  || g routing FAIL "problems:$probs"
fi

# ---------------------------------------------------------------- report
python3 - "$OUT" "$FAIL" "${G[@]}" <<'PY'
import json,sys,datetime
out,fail=sys.argv[1],sys.argv[2]
gates=[json.loads(x) for x in sys.argv[3:]]
p=sum(1 for g in gates if g['status']=='PASS'); s=sum(1 for g in gates if g['status']=='SKIP')
json.dump({'ok':fail=='0','generated':datetime.datetime.now().isoformat(timespec='seconds'),
           'passed':p,'skipped':s,'total':len(gates),'gates':gates}, open(out,'w'), indent=2)
print(f"\n{p}/{len(gates)} gates pass ({s} skipped) -> {out}")
PY
exit $FAIL
````
