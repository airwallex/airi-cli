---
name: airi-get-started
description: Get started with airi-cli, the command-line tool for the Airi wallet. Use when a user or agent needs installation and setup instructions, guidance on available capabilities, or help troubleshooting common issues.
---

# Get started with airi-cli

## Overview

Use `airi-cli` to work with the user's Airi wallet from a terminal or AI agent.
Install and verify the CLI, then follow the capability that matches the user's
request. Sign in before running commands that access the wallet.

Commands return JSON automatically for non-interactive callers. Use `-o json`
to request JSON explicitly and `--pretty` to indent it.

## Install

Supported platforms: macOS and Linux, on x86-64 and ARM64.

First check whether the CLI is already available:

```bash
airi-cli --help
```

If the command works, continue to **Update and verify**. If the command is not
found, install using one of the methods below, then continue to that section.

### With npm

```bash
npm install -g @airwallex/airi-cli@beta
```

The package downloads the matching platform binary and verifies its SHA256
checksum. The current release channel is `beta`; a plain npm install uses the
`latest` (stable) tag and may not select the newest beta.

### With the standalone installer

If npm is unavailable, install the binary directly:

```bash
curl -fsSL https://raw.githubusercontent.com/airwallex/airi-cli/master/install.sh | sh
```

The standalone installer puts the binary in `~/.local/bin` by default. Open a
new shell if the installer updated your `PATH`, then run `airi-cli --help`.
Use `AIRI_CLI_INSTALL_DIR` when you need a different install directory.

## Update and verify

```bash
airi-cli version --check -o json
```

Read the response:

- If `update_available` is true, run the returned `install_command`, then check
  again. If `current` still shows the old version, follow **The version is still
  old after updating** under **Troubleshooting**.
- If `update_available` is false and there is no `check_error`, continue.
- If `check_error` is present, follow **The version check fails** under
  **Troubleshooting**.
- If the installed build does not recognize `version --check`, reinstall using
  one of the install methods above, then check again.

The returned install command uses npm when available, or the standalone
installer otherwise. Stable builds check stable releases; prerelease builds
check newer prereleases and stable releases.

## Set up agent skills

Both install methods deploy bundled agent skills unless `AIRI_CLI_SKIP_SKILLS=1`
is set. After an update, re-deploy the skills to refresh the agent's copies:

```bash
airi-cli skills install
```

This writes to `~/.agents/skills` and detected agent skill directories. Run
`airi-cli skills list` to see the bundled skills. To install skills into a
specific project, run `npx skills add airwallex/airi-cli` from that project.

## Sign in

Check the session before wallet commands:

```bash
airi-cli auth whoami -o json
```

If `authenticated` is true, continue to the capability you need. Otherwise,
sign in:

```bash
airi-cli auth login --client-name "<agent-name>"
```

Replace `<agent-name>` with the calling agent's recognizable name. A person
using the terminal directly can use `airi-cli auth login`.

For a non-interactive agent, login returns immediately with `verification_uri`
and `user_code`. Show both verbatim to the user, each on its own line, so they
can open the URL, enter the code, and approve. Start polling immediately after
showing them:

```bash
airi-cli auth poll
```

Allow at least five minutes for the polling command. If the result is
`authorization_pending`, or your tool times out, run `auth poll` again using the
same login. Do not create a new code while the user is approving the existing
one. On success, `authenticated` is true. If login expires or is denied, show
the error to the user before starting another login.

The CLI refreshes session tokens automatically. If a wallet command still
reports an expired or unauthenticated session, sign in again and retry it.

## Capabilities

### Get a single-use payment credential

Read and follow the [airi-get-credential skill](https://raw.githubusercontent.com/airwallex/airi-cli/master/skills/airi-get-credential/SKILL.md)
for the full checkout workflow. It covers signing in, choosing an agent-enabled
payment method, creating a mandate for the exact merchant and order, showing
the user the payment approval URL, retrieving the credential, and reporting the
checkout result.

The credential contains a tokenized PAN, expiry, and CVV for one checkout.
Follow the skill's instructions to retrieve it with `--file` so secrets stay
out of terminal output and agent transcripts. Delete the file after submitting
checkout. Never request the user's raw card details, reuse the credential, or
skip the user's payment approval. It supports a single charge, not recurring
subscription renewals.

### List agentic transactions

The CLI calls agentic transactions **mandates**. When the user asks about past
or in-progress Airi transactions, payments, purchases, or orders, sign in and
run:

```bash
airi-cli mandate list --size 10 --pretty
```

Results are most recent first. When `hasMore` is true, fetch the next page with
`--page 1`, then `--page 2`, keeping the same filters and page size. Pages start
at `0`; `--size` accepts 1–100.

Filter by display status or creation time, for example:

```bash
airi-cli mandate list --status NEEDS_APPROVAL --status IN_PROGRESS --pretty
airi-cli mandate list --created-from "2026-10-01T00:00:00Z" --created-to "2026-11-01T00:00:00Z" --pretty
```

The repeatable `--status` flag accepts `NEEDS_APPROVAL`, `IN_PROGRESS`,
`PAID` and `NOT_COMPLETED`. Date filters require full ISO-8601 timestamps, not
bare dates.
Show merchant, the returned `displayStatus` and non-empty
`displayStatusDescription`, description, URL, amount with currency, creation
time in the user's timezone (name it), and `mandateId`. Do not create a new
mandate or retrieve a credential just to view transaction history. Refer to the
credential skill's **Listing mandates** section for more guidance.

## Troubleshooting

### The version is still old after updating

1. **Check which installation is running.**

   ```bash
   which -a airi-cli
   command -v airi-cli
   npm prefix -g
   npm ls -g @airwallex/airi-cli --depth=0
   ```

   Run the npm commands only if npm is available. Compare the active path with
   the npm prefix's `bin` directory. Multiple npm installations or Node version
   managers can have separate global packages; update using the npm associated
   with the active CLI. Also check for shell aliases/functions if the active
   command differs from the paths shown by `which`.

2. **Remove a standalone copy that shadows npm.** If you switched to npm and an
   old `~/.local/bin/airi-cli` takes precedence, uninstall that standalone copy:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/airwallex/airi-cli/master/install.sh | sh -s -- uninstall
   ```

   If you installed it to a custom directory, pass that original directory:

   ```bash
   curl -fsSL https://raw.githubusercontent.com/airwallex/airi-cli/master/install.sh | AIRI_CLI_INSTALL_DIR="/path/to/original/bin" sh -s -- uninstall
   ```

   Only remove the standalone installation you identified. The uninstaller
   leaves local session state and skills in place.

3. **Check the channel and version pin.** For the current beta channel, use
   `npm install -g @airwallex/airi-cli@beta`. Inspect its published version with
   `npm view @airwallex/airi-cli@beta version`. If `AIRI_CLI_VERSION` was set for
   a previous installation, unset it and re-run your chosen installer:

   ```bash
   unset AIRI_CLI_VERSION
   ```

   Remove a persistent pin from your shell setup too. For a standalone install,
   re-run the install command above to replace the binary in the same install
   directory. Keep checksum verification enabled.

4. **Refresh shell command lookup and verify again.** Open a new shell, or run
   `hash -r` in Bash / `rehash` in Zsh, then:

   ```bash
   which -a airi-cli
   airi-cli version --check -o json
   airi-cli skills install
   ```

   If the version still differs, compare the active binary's path and version
   with the npm package version and the [published GitHub releases](https://github.com/airwallex/airi-cli/releases).
   Report those details and any `check_error` when seeking help; do not include
   session tokens or payment credentials.

### The version check fails

If `airi-cli version --check -o json` returns `check_error`, the latest version
could not be checked. `update_available: false` in that response does not
confirm that the CLI is current. Resolve the reported network or GitHub API
error, then run the check again. Include the error when seeking help.

## Further reference

Use `airi-cli --help` or `airi-cli <command> --help` for command options.
The [README](https://github.com/airwallex/airi-cli#readme) contains the complete
command reference, installation options, and telemetry settings.
