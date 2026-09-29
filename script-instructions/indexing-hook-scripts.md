# Indexing hook scripts

JavaDucker and repository-intelligence hooks, and the private repo-intel launcher, shipped to host projects.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## template/.claude/hooks/javaducker-check.sh

````bash
#!/bin/bash
# drom-flow — JavaDucker guard and lifecycle functions (sourced by other hooks)
# When .claude/.state/javaducker.conf does not exist, all functions return false.

JAVADUCKER_CONF="${CLAUDE_PROJECT_DIR:-.}/.claude/.state/javaducker.conf"
JAVADUCKER_SHARED=""

# Discover a shared JavaDucker instance from ancestor projects or running servers
javaducker_discover() {
  local dir
  dir="$(cd "${CLAUDE_PROJECT_DIR:-.}" && pwd)"

  # Phase 1: Walk up looking for an ancestor's javaducker.conf
  local parent
  parent="$(dirname "$dir")"
  while [ "$parent" != "/" ]; do
    if [ -f "$parent/.claude/.state/javaducker.conf" ]; then
      JAVADUCKER_CONF="$parent/.claude/.state/javaducker.conf"
      JAVADUCKER_SHARED="$parent"
      return 0
    fi
    parent="$(dirname "$parent")"
  done

  # Phase 2: Scan ports for a running JavaDucker (fast /dev/tcp pre-filter)
  # Use /api/info (returns app name) or /api/stats (returns artifact_count)
  # to positively identify JavaDucker and avoid false positives from other apps.
  local port resp
  for port in $(seq 8080 8180); do
    if (echo >/dev/tcp/localhost/$port) 2>/dev/null; then
      resp=$(curl -sf "http://localhost:$port/api/info" 2>/dev/null)
      if echo "$resp" | grep -qi '"javaducker"'; then
        JAVADUCKER_HTTP_PORT="$port"
        JAVADUCKER_SHARED="localhost:$port"
        return 0
      fi
      # Fallback: /api/stats is JavaDucker-specific (has artifact_count)
      if curl -sf "http://localhost:$port/api/stats" 2>/dev/null | grep -q '"artifact_count"'; then
        JAVADUCKER_HTTP_PORT="$port"
        JAVADUCKER_SHARED="localhost:$port"
        return 0
      fi
    fi
  done

  return 1
}

# Check if using a shared (non-local) JavaDucker instance
javaducker_is_shared() {
  [ -n "$JAVADUCKER_SHARED" ]
}

javaducker_available() {
  # Check local config first
  if [ -f "$JAVADUCKER_CONF" ]; then
    . "$JAVADUCKER_CONF"
    [ -n "$JAVADUCKER_ROOT" ] && return 0
  fi
  # Try discovering a shared instance
  if javaducker_discover; then
    [ -f "$JAVADUCKER_CONF" ] && . "$JAVADUCKER_CONF"
    return 0
  fi
  return 1
}

javaducker_healthy() {
  javaducker_available || return 1
  curl -sf "http://localhost:${JAVADUCKER_HTTP_PORT:-8080}/api/health" >/dev/null 2>&1
}

# Find a free TCP port in the 8080-8180 range
javaducker_find_free_port() {
  for port in $(seq 8080 8180); do
    if ! (echo >/dev/tcp/localhost/$port) 2>/dev/null; then
      echo "$port"
      return 0
    fi
  done
  echo "8080"
}

# Start the server with project-local data paths
javaducker_start() {
  javaducker_available || return 1
  javaducker_healthy && return 0

  # If using a shared instance, don't start — let the owning project handle it
  if javaducker_is_shared; then
    return 1
  fi

  local db="${JAVADUCKER_DB:-${CLAUDE_PROJECT_DIR:-.}/.claude/.javaducker/javaducker.duckdb}"
  local intake="${JAVADUCKER_INTAKE:-${CLAUDE_PROJECT_DIR:-.}/.claude/.javaducker/intake}"
  local port="${JAVADUCKER_HTTP_PORT:-8080}"

  mkdir -p "$(dirname "$db")" "$intake"

  # Check if the configured port is taken; if so, find a free one
  if (echo >/dev/tcp/localhost/$port) 2>/dev/null; then
    # Port in use — check if it's our server
    if curl -sf "http://localhost:$port/api/health" >/dev/null 2>&1; then
      return 0  # Already running
    fi
    # Port taken by something else — find a free one
    port=$(javaducker_find_free_port)
    # Update config with new port
    sed -i "s/^JAVADUCKER_HTTP_PORT=.*/JAVADUCKER_HTTP_PORT=$port/" "$JAVADUCKER_CONF"
    export JAVADUCKER_HTTP_PORT="$port"
  fi

  DB="$db" HTTP_PORT="$port" INTAKE_DIR="$intake" \
    nohup bash "${JAVADUCKER_ROOT}/run-server.sh" >/dev/null 2>&1 &

  # Wait for startup
  for i in 1 2 3 4 5 6 7 8; do
    sleep 1
    if curl -sf "http://localhost:$port/api/health" >/dev/null 2>&1; then
      return 0
    fi
  done
  return 1
}
````

## template/.claude/hooks/javaducker-index.sh

````bash
#!/bin/bash
# drom-flow — index modified files in JavaDucker after edits
# Triggered by PostToolUse on Write|Edit|MultiEdit
# Fire-and-forget: does not block the edit. Silently no-ops if JavaDucker is not configured.

DIR="${CLAUDE_PROJECT_DIR:-.}"
. "$DIR/.claude/hooks/javaducker-check.sh" 2>/dev/null
javaducker_healthy || exit 0

# Extract file_path from tool input
file_path=""
if [ -n "$CLAUDE_TOOL_USE_INPUT" ]; then
  fp=$(echo "$CLAUDE_TOOL_USE_INPUT" | grep -o '"file_path":"[^"]*"' | head -1 | cut -d'"' -f4)
  [ -n "$fp" ] && file_path="$fp"
fi
[ -z "$file_path" ] && exit 0
[ -f "$file_path" ] || exit 0

# Index via REST API (background, fire-and-forget)
abs_path=$(realpath "$file_path" 2>/dev/null || echo "$file_path")
curl -sf -X POST "http://localhost:${JAVADUCKER_HTTP_PORT:-8080}/api/upload-file" \
  -H "Content-Type: application/json" \
  -d "{\"file_path\":\"$abs_path\"}" \
  >/dev/null 2>&1 &
````

## template/.claude/hooks/repo-intel-mark.sh

````bash
#!/bin/bash
# drom-flow — PostToolUse dirty marker for repository intelligence.
#
# This is the hot path: it runs after every Write/Edit/MultiEdit. It must never start a JVM,
# never parse anything, and never block the edit. It appends one line and returns.
# Everything expensive happens later, at the first structural query that actually needs it.

DIR="${CLAUDE_PROJECT_DIR:-.}"
STATE="${DROMFLOW_REPO_INTEL_STATE:-}"
if [ -z "$STATE" ] && [ -f "$DIR/.claude/hooks/repo-intel-path.sh" ]; then
  . "$DIR/.claude/hooks/repo-intel-path.sh"
  STATE="$(repo_intel_state_dir "$DIR")"
fi
STATE="${STATE:-$DIR/.claude/.state/repo-intel}"
[ -d "$STATE" ] || exit 0

payload="${CLAUDE_TOOL_USE_INPUT:-}"
if [ -z "$payload" ] && [ ! -t 0 ]; then
  IFS= read -r -t 0.2 -d '' payload 2>/dev/null
fi
[ -n "$payload" ] || exit 0

# Bash regex, not grep/cut: no forks on the hot path.
[[ "$payload" =~ \"file_path\"[[:space:]]*:[[:space:]]*\"([^\"]+)\" ]] || exit 0
fp="${BASH_REMATCH[1]}"
[ -n "$fp" ] || exit 0

case "$fp" in
  "$DIR"/*) fp="${fp#"$DIR"/}" ;;
  ./*)      fp="${fp#./}" ;;
esac
case "$fp" in
  /*|//*|\\\\*)          exit 0 ;;   # outside the project: not ours to track
  [A-Za-z]:[/\\]*)        exit 0 ;;   # Windows absolute path, likewise outside
  .claude/.state/*)        exit 0 ;;   # never make our own state look like a source change
esac

printf '%s\t%s\n' "$fp" "${EPOCHSECONDS:-0}" >> "$STATE/dirty" 2>/dev/null
exit 0
````

## template/.claude/hooks/repo-intel-path.sh

````bash
#!/bin/bash
# drom-flow — where repository-intelligence state lives. Sourced, never run directly.
#
# Default is inside the host project, so the graph travels with the repository it describes and
# is removed cleanly by uninstall. It is configurable because some hosts keep generated state off
# the project tree entirely: a slow or synced filesystem, a read-only checkout, or a policy that
# forbids machine-generated files in the working copy.
#
# Resolution order (first wins):
#   1. DROMFLOW_REPO_INTEL_STATE           environment, absolute or relative to the project
#   2. REPO_INTEL_STATE in .claude/.state/drom-flow.conf
#   3. <project>/.claude/.state/repo-intel  (default)

repo_intel_state_dir() {
  local root="${1:-${CLAUDE_PROJECT_DIR:-.}}"
  local configured=""

  if [ -n "${DROMFLOW_REPO_INTEL_STATE:-}" ]; then
    configured="$DROMFLOW_REPO_INTEL_STATE"
  elif [ -f "$root/.claude/.state/drom-flow.conf" ]; then
    configured="$(sed -n 's/^REPO_INTEL_STATE=//p' "$root/.claude/.state/drom-flow.conf" | tail -1)"
    configured="${configured%\"}"; configured="${configured#\"}"
  fi

  if [ -z "$configured" ]; then
    printf '%s\n' "$root/.claude/.state/repo-intel"
    return 0
  fi
  # `~` and relative paths are resolved against the project, never against the caller's cwd.
  case "$configured" in
    "~"/*) configured="$HOME/${configured#~/}" ;;
  esac
  # Absolute means POSIX, a Windows drive letter, or a UNC share -- all three reach here on
  # WSL, and treating `C:/graphs` as relative would silently create a directory called `C:`.
  case "$configured" in
    /*|//*|\\\\*) printf '%s\n' "$configured" ;;
    [A-Za-z]:[/\\]*) printf '%s\n' "$configured" ;;
    # A relative value is joined to the project and is NOT constrained to stay inside it:
    # `../shared/repo-intel` is a legitimate way to share one graph directory between sibling
    # checkouts. That is the same capability an absolute path already grants, and this value
    # comes from the project's own config, never from indexed content.
    *)  printf '%s\n' "$root/$configured" ;;
  esac
}
````

## template/.claude/hooks/repo-intel-session.sh

````bash
#!/bin/bash
# drom-flow — SessionStart check for repository intelligence.
#
# Metadata inspection only: this reads two small files and, when intake is genuinely needed,
# starts it detached so session startup is never blocked. Silent by design — the capability is
# supposed to be invisible, so a healthy graph prints nothing at all.

DIR="${CLAUDE_PROJECT_DIR:-.}"
RUN="$DIR/.claude/df/repo-intel/run"
if [ -f "$DIR/.claude/hooks/repo-intel-path.sh" ]; then
  . "$DIR/.claude/hooks/repo-intel-path.sh"
  STATE="$(repo_intel_state_dir "$DIR")"
else
  STATE="${DROMFLOW_REPO_INTEL_STATE:-$DIR/.claude/.state/repo-intel}"
fi

[ -f "$RUN" ] || exit 0
mkdir -p "$STATE" 2>/dev/null || true

# A machine already known to be unable to run the engine is left alone.
[ -f "$STATE/unavailable.json" ] && exit 0

needs_intake=1
if [ -f "$STATE/graph.json" ] && [ -f "$STATE/metadata.json" ]; then
  if grep -q '"status": *"ready"' "$STATE/metadata.json" 2>/dev/null; then
    installed="$(tr -d '[:space:]' < "$DIR/VERSION" 2>/dev/null)"
    recorded="$(sed -n 's/.*"drom_flow_version": *"\([^"]*\)".*/\1/p' "$STATE/metadata.json" 2>/dev/null)"
    if [ -z "$installed" ] || [ -z "$recorded" ] || [ "$installed" = "$recorded" ]; then
      needs_intake=0
    fi
  fi
fi

if [ "$needs_intake" = 1 ]; then
  # Detached and quiet. The engine also self-heals at query time, so a failure here is harmless.
  ( setsid nohup bash "$RUN" ensure >/dev/null 2>&1 & ) >/dev/null 2>&1
fi
exit 0
````

## template/.claude/df/repo-intel/run

````bash
#!/bin/bash
# drom-flow — private repository-intelligence runtime wrapper.
#
# Not a user command. drom-flow's hooks and skills call this; host users never see it.
#
# Execution mode is chosen for cost, not for purity:
#   1. cached classes  — a warm query is a bare JVM start, no compiler, no network
#   2. javac           — compile once into gitignored state, then mode 1 forever
#   3. jbang           — used when there is no JDK; jbang can provision its own
#   4. jbang bootstrap — one attempt, recorded, never retried in a loop
#   5. unavailable     — emit a structured "fall back to source search" and exit 3
#
# Anything that fails here must degrade, never break the session.

set -uo pipefail

SRC_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
ROOT="${CLAUDE_PROJECT_DIR:-$(cd "$SRC_DIR/../../.." && pwd)}"
ROOT="$(cd "$ROOT" && pwd)"
# State location is configurable; see .claude/hooks/repo-intel-path.sh for the contract.
if [ -f "$ROOT/.claude/hooks/repo-intel-path.sh" ]; then
  . "$ROOT/.claude/hooks/repo-intel-path.sh"
  STATE="$(repo_intel_state_dir "$ROOT")"
else
  STATE="${DROMFLOW_REPO_INTEL_STATE:-$ROOT/.claude/.state/repo-intel}"
fi
[ -f "$ROOT/VERSION" ] && export DROMFLOW_VERSION="$(tr -d '[:space:]' < "$ROOT/VERSION" 2>/dev/null)"
CLASSES="$STATE/classes"
UNAVAIL="$STATE/unavailable.json"
UNAVAIL_TTL="${DROMFLOW_REPO_INTEL_RETRY_SECS:-21600}"   # 6h: do not re-probe a broken toolchain every query
JAVA_RELEASE="${DROMFLOW_REPO_INTEL_JAVA_RELEASE:-21}"

mkdir -p "$STATE" 2>/dev/null || true

emit_unavailable() { # reason
  local reason="$1"
  printf '{"ok":false,"command":"unavailable","error":{"code":"engine_unavailable","message":%s},"results":[],"truncated":false}\n' \
    "\"$(printf '%s' "$reason" | sed 's/\\/\\\\/g; s/"/\\"/g')\""
  printf '{"state":"unavailable","reason":"%s","ts":%s}\n' "$(printf '%s' "$reason" | sed 's/"/\\"/g')" "$(date +%s)" \
    > "$UNAVAIL" 2>/dev/null || true
  exit 3
}

# A previous probe already established that this machine cannot run the engine. Say so cheaply.
if [ -f "$UNAVAIL" ] && [ "${DROMFLOW_REPO_INTEL_FORCE_PROBE:-0}" != "1" ]; then
  ts=$(sed -n 's/.*"ts":\([0-9]*\).*/\1/p' "$UNAVAIL" 2>/dev/null)
  now=$(date +%s)
  if [ -n "$ts" ] && [ $((now - ts)) -lt "$UNAVAIL_TTL" ]; then
    reason=$(sed -n 's/.*"reason":"\([^"]*\)".*/\1/p' "$UNAVAIL" 2>/dev/null)
    printf '{"ok":false,"command":"unavailable","error":{"code":"engine_unavailable","message":"%s (cached)"},"results":[],"truncated":false}\n' \
      "${reason:-unknown}"
    exit 3
  fi
  rm -f "$UNAVAIL"
fi

find_java() {
  if [ -n "${JAVA_HOME:-}" ] && [ -x "$JAVA_HOME/bin/java" ]; then echo "$JAVA_HOME/bin/java"; return 0; fi
  command -v java 2>/dev/null && return 0
  return 1
}
find_javac() {
  if [ -n "${JAVA_HOME:-}" ] && [ -x "$JAVA_HOME/bin/javac" ]; then echo "$JAVA_HOME/bin/javac"; return 0; fi
  command -v javac 2>/dev/null && return 0
  return 1
}
find_jbang() {
  command -v jbang 2>/dev/null && return 0
  [ -x "$HOME/.jbang/bin/jbang" ] && { echo "$HOME/.jbang/bin/jbang"; return 0; }
  [ -x "$STATE/jbang/bin/jbang" ] && { echo "$STATE/jbang/bin/jbang"; return 0; }
  return 1
}

# --- Windows JVM reached from WSL -------------------------------------------------
# A very common developer setup is WSL with the JDK installed on Windows. That JVM is a
# Windows process: it cannot see /home or /tmp, and every path handed to it must be a
# Windows path. Detect it once and translate, rather than failing in a way that looks
# like a bug in the engine.
IS_WIN_JVM=0
detect_win_jvm() {
  local j="$1"
  case "$j" in *.exe) IS_WIN_JVM=1; return ;; esac
  if [ -f "$j" ] && head -c 400 "$j" 2>/dev/null | grep -q '\.exe'; then IS_WIN_JVM=1; return; fi
  case "$(readlink -f "$j" 2>/dev/null)" in /mnt/[a-z]/*) IS_WIN_JVM=1 ;; esac
}
wpath() {
  if [ "$IS_WIN_JVM" = 1 ]; then wslpath -w "$1" 2>/dev/null || echo "$1"; else echo "$1"; fi
}

# Source stamp: recompile only when the engine sources actually change.
src_stamp() {
  ( cd "$SRC_DIR" && ls -la *.java 2>/dev/null | cksum ) | tr -d ' '
}

MODE=""
JAVA="$(find_java || true)"
JAVAC="$(find_javac || true)"
[ -n "$JAVA" ] && detect_win_jvm "$JAVA"

# A Windows JVM cannot reach a WSL-native project at all. Say why instead of half-working.
if [ "$IS_WIN_JVM" = 1 ]; then
  case "$ROOT" in
    /mnt/[a-z]/*) : ;;
    *) emit_unavailable "the only JVM found is a Windows binary, but the project lives on a WSL-native path it cannot read" ;;
  esac
fi

if [ -n "$JAVA" ]; then
  stamp="$(src_stamp)"
  if [ -f "$CLASSES/.stamp" ] && [ "$(cat "$CLASSES/.stamp" 2>/dev/null)" = "$stamp" ] && [ -f "$CLASSES/RepoIntel.class" ]; then
    MODE="cached"
  elif [ -n "$JAVAC" ]; then
    rm -rf "$CLASSES" 2>/dev/null
    mkdir -p "$CLASSES" 2>/dev/null
    _srcs=(); for _f in "$SRC_DIR"/*.java; do _srcs+=("$(wpath "$_f")"); done
    if "$JAVAC" --release "$JAVA_RELEASE" -nowarn -d "$(wpath "$CLASSES")" "${_srcs[@]}" 2>"$STATE/compile.log"; then
      printf '%s' "$stamp" > "$CLASSES/.stamp"
      MODE="compiled"
    else
      MODE=""
    fi
  fi
fi

if [ -z "$MODE" ]; then
  JBANG="$(find_jbang || true)"
  if [ -z "$JBANG" ] && [ "${DROMFLOW_REPO_INTEL_NO_NETWORK:-0}" != "1" ] && [ ! -f "$STATE/jbang-bootstrap-failed" ]; then
    if command -v curl >/dev/null 2>&1; then
      ( timeout 120 bash -c 'curl -Ls https://sh.jbang.dev | bash -s - app setup' >"$STATE/jbang-bootstrap.log" 2>&1 ) || true
    fi
    JBANG="$(find_jbang || true)"
    [ -z "$JBANG" ] && : > "$STATE/jbang-bootstrap-failed"
  fi
  if [ -n "$JBANG" ]; then
    MODE="jbang"
  fi
fi

case "$MODE" in
  cached|compiled)
    printf '{"mode":"%s","java":"%s","ts":%s}\n' "$MODE" "$JAVA" "$(date +%s)" > "$STATE/runtime.json" 2>/dev/null || true
    [ "${1:-}" = "--probe" ] && { cat "$STATE/runtime.json"; exit 0; }
    export DROMFLOW_REPO_INTEL_ENGINE_STAMP="$(src_stamp)"
    # A Windows JVM has no access to WSL's git, so the file list is computed here and
    # handed over; the engine still validates every path it is given.
    if [ "$IS_WIN_JVM" = 1 ] && command -v git >/dev/null 2>&1 \
       && git -C "$ROOT" rev-parse --git-dir >/dev/null 2>&1; then
      git -C "$ROOT" ls-files -co --exclude-standard -z > "$STATE/filelist" 2>/dev/null \
        && export DROMFLOW_REPO_INTEL_FILELIST="$(wpath "$STATE/filelist")"
    fi
    exec "$JAVA" -XX:TieredStopAtLevel=1 -XX:+UseSerialGC -Xshare:auto \
         -cp "$(wpath "$CLASSES")" RepoIntel "$@" --root "$(wpath "$ROOT")" --state "$(wpath "$STATE")"
    ;;
  jbang)
    printf '{"mode":"jbang","jbang":"%s","ts":%s}\n' "$JBANG" "$(date +%s)" > "$STATE/runtime.json" 2>/dev/null || true
    [ "${1:-}" = "--probe" ] && { cat "$STATE/runtime.json"; exit 0; }
    export DROMFLOW_REPO_INTEL_ENGINE_STAMP="$(src_stamp)"
    exec "$JBANG" run "$SRC_DIR/RepoIntel.java" "$@" --root "$ROOT" --state "$STATE"
    ;;
  *)
    if [ -z "$JAVA" ]; then emit_unavailable "no JVM found on PATH or JAVA_HOME, and JBang could not be provisioned"
    elif [ -z "$JAVAC" ]; then emit_unavailable "a JRE is present but no javac, and JBang could not be provisioned"
    else emit_unavailable "engine compilation failed; see .claude/.state/repo-intel/compile.log"; fi
    ;;
esac
````
