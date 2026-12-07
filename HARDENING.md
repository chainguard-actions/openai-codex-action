<!-- markdownlint-disable -->

# Hardening Report: openai--codex-action/v1.15

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **openai--codex-action/v1.15** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Determine server info path' (id: derive_server_info) builds server_info_file="$CODEX_HOME/$CODEX_RUN_ID.json". CODEX_HOME comes from steps.resolve_home.outputs.codex-home, which is computed from inputs['codex-home'], and CODEX_RUN_ID comes from github.run_id. The step then runs `echo "server_info_file=$server_info_file" >> "$GITHUB_OUTPUT"` with no `printf '%s' ... | tr -d '\n\r'` step first. If the value contains a newline, extra key=value lines can be added to the step outputs. Fix: safe=$(printf '%s' "$server_info_file" | tr -d '\n\r'); echo "server_info_file=$safe" >> "$GITHUB_OUTPUT".

Locations:

- `action.yml:257`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Determine server info path' step, newlines are now removed from server_info_file with printf '%s' | tr -d '\n\r' before it is written to $GITHUB_OUTPUT.

