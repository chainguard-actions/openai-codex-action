<!-- markdownlint-disable -->

# Hardening Report: openai--codex-action/v1.16

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **openai--codex-action/v1.16** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Determine server info path' (id: derive_server_info) builds server_info_file="$CODEX_HOME/$CODEX_RUN_ID.json". CODEX_HOME comes from steps.resolve_home.outputs.codex-home, which is derived from inputs['codex-home'] and inputs['codex-user']. The step then writes it with `echo "server_info_file=$server_info_file" >> "$GITHUB_OUTPUT"` and does not strip newlines first. If the value contains a newline, extra output entries can be injected. Fix: run `safe=$(printf '%s' "$server_info_file" | tr -d '\n\r')` and write "server_info_file=$safe" instead.

Locations:

- `action.yml:260`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, step derive_server_info now strips CR and LF from server_info_file before writing it to $GITHUB_OUTPUT.

