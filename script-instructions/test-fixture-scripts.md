# Test fixture scripts

The bash corpus the repo-intel extractor is tested on. These are data, not tools: the ground truth in `tests/repo-intel/fixtures/bash-tools.ground-truth.json` depends on them byte for byte.

Each `## <path>` section below is one script; a heading naming several paths writes the same
script to each. `java scripts/GenerateScripts.java` writes it there (relative to the repository
root) with LF line endings; the generated file is gitignored.

## tests/repo-intel/fixtures/bash-tools/bin/run.sh

````bash
#!/usr/bin/env bash
# Entrypoint: loads libs and runs deploy.

# Dot-form source of common
. lib/common.sh

# Explicit source of deploy (which itself sources common)
source lib/deploy.sh

main() {
  log "starting run"
  run_deploy
  die "done" || true
}

main "$@"
````

## tests/repo-intel/fixtures/bash-tools/lib/common.sh

````bash
#!/usr/bin/env bash
# Shared helpers for bash-tools.

export APP_NAME="bash-tools"
export LOG_LEVEL="info"
readonly MAX_RETRIES=3
readonly DEFAULT_TIMEOUT=30

# Variable named like a function (trap — not a call)
log_prefix="[common]"

# name() form
log() {
  printf '%s %s\n' "$log_prefix" "$1"
}

# function name form; same-file call to log
function die {
  log "ERROR: $1"
  return 1
}

check_ready() {
  # Function name only in a comment: die
  # Single-quoted string must not count as a call: 'please die quietly'
  local hint='never invoke die from this string'
  log "ready:$hint"
}

# Shadow-name trap target: external `printf` must not resolve here
printf_fmt() {
  printf '%s\n' "$1"
}
````

## tests/repo-intel/fixtures/bash-tools/lib/deploy.sh

````bash
#!/usr/bin/env bash
# Deploy helpers. Sources only common.sh — not other-common.sh.

source lib/common.sh

prepare_deploy() {
  log "preparing deploy"
  check_ready
}

function deploy {
  prepare_deploy
  log "deploying app=$APP_NAME retries=$MAX_RETRIES"
  # External/builtin test — must NOT resolve to other-common.sh:test
  if test -n "$APP_NAME"; then
    log "app name is set"
  fi
  # External/builtin printf — must NOT resolve to a repo function
  printf 'deploy complete\n'
}

run_deploy() {
  deploy
}
````

## tests/repo-intel/fixtures/bash-tools/lib/other-common.sh

````bash
#!/usr/bin/env bash
# Alternate helpers — deliberately NOT sourced by deploy.sh.
# Defines log() with the same name as common.sh (resolution trap).

log() {
  echo "OTHER-LOG: $1"
}

# External-name trap: a function called test; external `test` must not resolve here
test() {
  log "other-test:$1"
}

other_helper() {
  log "from other-common"
}
````

## tests/repo-intel/fixtures/bash-tools/tests/run_test.sh

````bash
#!/usr/bin/env bash
# Simple test runner for bash-tools fixtures (syntax only).

. lib/common.sh
source lib/deploy.sh

run_all_tests() {
  log "running tests"
  check_ready
  prepare_deploy
  # External test builtin — not other-common.sh:test
  if test 1 -eq 1; then
    log "smoke ok"
  fi
}

function main {
  run_all_tests
}

main "$@"
````
