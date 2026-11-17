<!-- markdownlint-disable -->

# Hardening Report: openai--codex-action/v1.14

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **openai--codex-action/v1.14** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

The 'Determine server info path' step in action.yml writes a value built from untrusted data to $GITHUB_OUTPUT without stripping newlines. The value is server_info_file="$CODEX_HOME/$CODEX_RUN_ID.json", where CODEX_HOME comes from steps.resolve_home.outputs.codex-home and that output comes from the caller-supplied inputs['codex-home']. The write is `echo "server_info_file=$server_info_file" >> "$GITHUB_OUTPUT"`. There is no `printf '%s' ... | tr -d '\n\r'` step and no random heredoc delimiter, so a newline in the value could add extra step outputs. Fix: run safe=$(printf '%s' "$server_info_file" | tr -d '\n\r') right before the write and write "$safe" instead.

Locations:

- `action.yml:199`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection

**Notes:**

In the 'Determine server info path' step of action.yml, server_info_file now has \n and \r stripped (printf '%s' | tr -d '\n\r') before it is written to $GITHUB_OUTPUT.

