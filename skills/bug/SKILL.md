---
name: bug
description: 'Report a handoff-terminal bug on GitHub. Use when the user wants to report a problem with the handoff-terminal plugin. Collects the versions and a log with sites, ids and paths removed, shows the user the report, and sends it only after a clear yes.'
argument-hint: "[what went wrong]"
disable-model-invocation: true
version: "0.7.12"
metadata:
  author: Lucas Saldanha Werneck <lucas@2olhares.com>
  tags: [bug-report, github, support]
---

# Report a handoff-terminal bug

The user wants to report a bug in the handoff-terminal plugin. What they typed: $ARGUMENTS

1. If they did not say what went wrong, ask in one short question and wait.
2. Write the problem in 1-3 plain sentences: what they did, what they expected, what happened. Leave out passwords, codes, card numbers, emails, names, addresses and site names.
3. Run this, with the sentences between the two `EOF` lines (the quoted `'EOF'` keeps the shell from running `$(...)` or backticks in the text):
   ```
   python3 "${CLAUDE_PLUGIN_ROOT}/bin/handoff-bug" draft - <<'EOF'
   <the sentences>
   EOF
   ```
   The log in the report has sites, ids and paths removed. Error "no report at ...": the draft step was skipped.
4. Show the user the whole report exactly as printed, and a short title (under 80 characters). Ask: "Send this to GitHub?" Say that the issue is public. If they want changes, edit the report file printed after `REPORT FILE:` and show it again.
5. Only after a clear yes, run (the title goes between the `EOF` lines the same way):
   ```
   python3 "${CLAUDE_PLUGIN_ROOT}/bin/handoff-bug" send "<report file>" --title - <<'EOF'
   <title>
   EOF
   ```
6. Give the user the link it prints. Without a signed-in `gh`, or if `gh` fails, it opens the browser on a new issue with the report filled in: tell them to press Submit there.

Never send without the yes. Never add anything to the report that the user did not see.
