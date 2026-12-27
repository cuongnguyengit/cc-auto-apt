# CC Auto APT archive

## Desktop 2.0.10 — Repair Windows Remote and Tunnel settings

[Download the desktop release and checksums](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.10)
for Windows x64, Ubuntu 24.04+ amd64, or macOS 15+ Intel and Apple Silicon.

Run `cc-auto doctor --vscode` in the Remote window's terminal. The report
checks each detected VS Code Server separately from local VS Code. On
Windows, `cc-auto install --remote-only` repairs missing settings on that
host. A custom wrapper or configuration directory stays in place. Wait for
active work to finish before reloading a Remote window.

Existing conversations keep their original sign-in by default. With a compatible
Claude Code extension, you can opt in to copies between approved profiles.
With copies enabled, a pinned chat stays put until the account reaches its
5-hour or 7-day limit or Claude confirms the limit. On the next message,
after tools finish, CC Auto can move the chat to an eligible account and
keep it pinned there. Unpin the chat to use the configured thresholds again.

Each copy receives a new session ID. The destination organization's
administrators may be able to see earlier messages, attachments, tool calls,
results, work notes and readable thinking summaries. Only approve profiles
allowed to share this history in both directions. See the [privacy policy](docs/privacy.md)
for details and how to turn off notes and summaries.

After upgrading, replace `a,b` with two approved profile names on the
machine running Claude. Use these commands to enable automatic copies
in the same Claude Code tab and check that the mode is `native_fork`.

```sh
cc-account session-routing fork --profiles a,b --acknowledge-history-transfer
cc-account session-routing status
```

To approve all currently eligible signed-in profiles, review
`cc-account list --details` first, then substitute `--all` for `--profiles a,b`.
New profiles and changes of account or organization require fresh approval.

Finish active work, quit CC Auto from the tray, reopen it and reload your
VS Code window once. If a turn hits a quota limit, wait for outstanding tools
to finish and send the next message. Failed prompts and commands are never
automatically replayed. To stop future copies, run `cc-account session-routing disable`.

The signed APT package is `cc-auto-desktop` version `2.0.10-1`.
The separate stable CLI package `cc-auto` remains at 1.5.3.

To upgrade an existing Ubuntu installation, run the following commands.

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install --root "$HOME/.claude-accounts" --source /usr/lib/cc-auto-desktop --system-package
```

Run the `cc-auto install` line as your normal user, not with `sudo`. On
every platform, a **one-time** GUI restart plus a VS Code "Reload Window" /
new terminal is required afterward so the already-running managed wrapper
and native client both start fresh under the new build; existing profiles,
data and preferences are preserved. macOS 15+ (Intel and Apple Silicon)
builds are ad-hoc signed, not notarized by Apple — there is no Gatekeeper
bypass.

Kho APT của dự án cung cấp gói `cc-auto` bản Go cho amd64 và arm64.
Chạy lệnh dưới đây từ tài khoản sẽ sử dụng Claude Code:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
key=$(mktemp)
curl -fsSL https://cuongnguyengit.github.io/cc-auto-apt/apt/cc-auto-archive-keyring.gpg -o "$key" &&
    printf '%s  %s\n' 'ffdf76f4e3e1580b722f97f23ab203170b6d0b1cafdf14124ab06ccc9c7bba80' "$key" | sha256sum -c - &&
    sudo install -m 0644 "$key" /etc/apt/keyrings/cc-auto.gpg &&
    printf '%s\n' 'deb [signed-by=/etc/apt/keyrings/cc-auto.gpg] https://cuongnguyengit.github.io/cc-auto-apt/apt ./' |
    sudo tee /etc/apt/sources.list.d/cc-auto.list >/dev/null
rm -f "$key"
sudo apt update
sudo apt install cc-auto
cc-auto-setup
```

Cài Claude Code CLI riêng theo [hướng dẫn của Anthropic](https://code.claude.com/docs/en/setup).
Lệnh `cc-auto-setup` cấu hình shell, VS Code và systemd cho user hiện tại và
có cùng các tùy chọn như `install.sh` bên dưới. Mở terminal mới sau khi setup.
Sau khi cập nhật gói, chạy lại `cc-auto-setup` để làm mới shell integration và
khởi động lại router. Trước khi gỡ gói, tắt dịch vụ đã bật bằng
`systemctl --user disable --now claude-account-router.service`.


## Go 1.3.0

Native Go binaries; Python is not required. Existing profiles are preserved.

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto
cc-auto-setup
# Reopen your terminal after setup.
cc-account --help
cc-auto --help
cc-auto check --watch -n 0.1
cc-account doctor
```

Includes complete CLI examples, per-account 5h/week routing limits, weekly pacing, priority/sticky/round-robin/least-used strategies, adaptive/static forecasting, and diagnostics. Watch refreshes the display while respecting quota polling and backoff.

See [the CLI guide](docs/cli.md). Windows, macOS, and Linux archives are available in this repository's Releases.

## macOS via Homebrew

CC Auto 1.3.1 fixes Keychain-backed quota monitoring on macOS (Apple Silicon and Intel):

```sh
brew install cuongnguyengit/tap/cc-auto
cc-auto-setup
```

To update: `brew update`, `brew upgrade cuongnguyengit/tap/cc-auto`, then `cc-auto-setup`.
Reopen your terminal and run `cc-auto check`. Monitoring preserves profiles; per-process routing remains independent of the configured VS Code profile shown as Active.

## Go 1.3.2: resumed-session recovery fix

APT and Homebrew provide 1.3.2. Resumed Claude terminal/VS Code conversations reclaim recovery state from exited managed launchers; live owners stay protected. New OS lifetime locks support crash recovery. Existing profiles and conversations are preserved.

Ubuntu: `sudo apt update && sudo apt install --only-upgrade cc-auto`, then `cc-auto-setup`.
Mac: `brew update && brew upgrade cuongnguyengit/tap/cc-auto`, then `cc-auto-setup`.

Reopen terminals/new VS Code processes after updating integrations. Legacy retained terminal directories without a lifetime lock remain protected if liveness is unknown. See the CLI guide for details.

## Go 1.3.3: legacy Linux ownership and diagnostics

APT and Homebrew now provide 1.3.3. Linux verifies same-user processes before reclaiming retained folders from older versions without lifetime locks. A surviving Claude child remains protected even if its launcher exited. Unknown ownership is distinguished from verified live ownership. `cc-auto recover status --json` includes owner state/PIDs; doctor flags stale or unknown bindings.

Ubuntu: `sudo apt update && sudo apt install --only-upgrade cc-auto`, then `cc-auto-setup`.
Mac: `brew update && brew upgrade cuongnguyengit/tap/cc-auto`, then `cc-auto-setup`.

Resume in a new managed process after upgrading. Existing profiles and credentials are preserved. The legacy /proc reclamation applies to Linux; other platforms retain conservative protection for legacy folders without owner locks.

## Go 1.4.0: account details

```sh
cc-account list --details
cc-account detail work
cc-account info work --json
cc-account detail --all --json
```

Shows cached email/name, subscription plan, organization/roles, seat/billing/rate-limit tiers, known creation/fetch/trial dates and credential expiry. Plain list now includes cached email/name. Missing values stay unknown. A strict allowlist excludes token values, API keys, MCP authentication, project data and unknown metadata. These views do not refresh tokens, make API requests or modify profiles.

Ubuntu: `sudo apt update && sudo apt install --only-upgrade cc-auto`, then `cc-auto-setup`.
Mac: `brew update && brew upgrade cuongnguyengit/tap/cc-auto`, then `cc-auto-setup`.
Windows native archives are available in Releases. See the [CLI guide](docs/cli.md).

## Go 1.5.0: optional scheduled soft activation

Warmup is disabled by default. To opt in for every signed-in account:

```sh
cc-auto warmup dry-run
cc-auto warmup enable --all --times 05:00,10:00,15:00 --timezone Asia/Ho_Chi_Minh
cc-auto warmup status
cc-auto warmup disable
```

Uses one isolated, minimal Haiku request for eligible accounts at each slot. Existing five-hour windows, weekly limits and routing policy are respected; unreadable credentials and unverified quota are skipped. This cannot force an active window to reset or increase weekly quota. The computer must be awake and user scheduling available. Windows Task Scheduler, Linux systemd user timers and macOS LaunchAgents are supported. See the [CLI guide](docs/cli.md) for spending, grace periods and limitations.

## Go 1.5.1: urgent Remote VS Code / shared-conversation hotfix

Fixes UserPromptSubmit being blocked when an older managed process still has the same conversation open, including after Remote VS Code reload. Recovery now uses independent conversation/process records, preventing one window's retry, cancellation or late Stop event from affecting another window. Profiles, credentials and conversation history are preserved; no manual recovery-file edits or fresh conversation are required.

```sh
sudo apt update && sudo apt install --only-upgrade cc-auto
cc-auto-setup
cc-account --version
```

Check that the version is **1.5.1**. Retry your prompt after upgrading. New hook invocations load the fixed binary. To load the updated automatic-recovery protocol wrapper, reopen the same conversation in a new managed process. CC Auto does not serialize or merge concurrent native Claude transcript writes.

Mac: `brew update && brew upgrade cuongnguyengit/tap/cc-auto`, then `cc-auto-setup`. Native Windows/Linux/macOS archives are available in Releases.

## Go 1.5.2: remove the blocking pre-prompt hook

No terminal `UserPromptSubmit` hook is installed. Retained commands in already-open sessions are silent success without reading input, checking roots, locks, credentials or networks. This includes background-task notifications. No profiles, credentials, recovery files or conversations need to be removed.

Automatic asyncRewake/replay and protocol-error suppression are disabled. Failure routing may prepare another account for the user's next manual message; proactive pre-prompt switching is no longer performed. Quota monitoring and warm-up remain available.

```sh
sudo apt update && sudo apt install --only-upgrade cc-auto
cc-auto-setup
cc-account --version
```

Verify **1.5.2**, then retry your message in the existing conversation. To load the updated immediate-forwarding protocol wrapper, reopen the same conversation in a new managed process. No fresh conversation is required.

## Go 1.5.2: removed pre-prompt gate

The terminal `UserPromptSubmit` hook is no longer installed. Invocations retained by already-open sessions immediately exit successfully, without reading payloads, roots, locks, credentials or networks. Background-task notifications cannot be blocked by this retired command.

Automatic asyncRewake continuation and VS Code error-frame suppression are disabled. Failure routing may prepare a verified alternate account; the user sends the next message manually. Proactive pre-prompt switching is disabled. Profiles, quota monitoring and warm-up remain available.

```sh
sudo apt update && sudo apt install --only-upgrade cc-auto
cc-auto-setup
cc-account --version
```

Verify **1.5.2**, then retry in the existing conversation. No sign-in, account/history deletion or recovery-file editing is needed. Reopen the same conversation in a new managed process to load immediate protocol forwarding in the wrapper.

GitHub Actions could not start this release due to account billing/spending limits. Windows tests and Linux Docker tests passed locally. Packages are built locally from the tagged source; macOS artifacts are cross-built and not runtime-validated for this patch.

## Go 1.5.3: Windows unattended tasks without console windows

Windows tasks use the GUI-subsystem `cc-auto-background.exe` launcher; unattended PowerShell and warmup Claude subprocesses use no-console flags. Upgrade the complete Windows archive. Existing disabled tasks stay disabled; task triggers/principals and warmup configuration are preserved. Unrelated tunnel tasks are not changed or enabled. Native Windows tests include a real isolated scheduled tick asserting zero console handle and disabled-task migration. Linux tests passed in Docker. macOS is cross-built for this patch; GitHub-hosted CI remained blocked by billing limits.

## Desktop 2.0.0 (Windows / Ubuntu / macOS)

Native EN/VI GUI with tray, account/quota views, managed sessions, routing guide, warm-up and diagnostics. CLI stable remains 1.5.3.

[Downloads and checksums](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0).

Ubuntu 24.04+ amd64, after adding this APT archive:

```sh
sudo apt update
sudo apt install cc-auto-desktop
cc-auto-desktop
```

macOS 15+ (Intel and Apple Silicon):

```sh
brew install --cask cuongnguyengit/tap/cc-auto-desktop
```

The Mac app is ad-hoc signed, not Apple-notarized. Windows portable ZIP is available in Releases; unsigned MSIX is for Partner Center, not direct installation. Store certification status is separate from the GitHub release. Claude Code CLI is installed separately. Configure matching CLI integrations in GUI Settings. Existing full-install profiles are reused; legacy manual-only Store LocalState profiles are not automatically merged.

<details>
<summary>Earlier desktop releases and historical upgrade instructions</summary>

## Desktop preview.6: integrated background lifecycle

The tray and CLI share one background backend and the same profiles/settings. Recognized full installations refresh matching companions when the GUI starts. Fresh preferences enable sign-in startup and hidden tray mode; saved opt-outs remain respected. Closing the window keeps background work running where a tray is available. CLI start/stop is reflected in the GUI independently of quota changes. macOS adds a per-user quota-monitoring agent; per-process routing remains separate from global switching.

## Desktop preview.7: idle session authentication

Updates account assignments and authoritative OAuth credentials in idle managed sessions without a blocking prompt hook. Reopen the existing conversation once after upgrading to load the new wrapper. No profile deletion or new conversation is required. Native Windows CLI 2.1.271 mock-provider tests verified A → B → B-rotated in the same process; all four native build jobs passed.

## Desktop preview.8: leave exhausted accounts before the next turn

Fixes retaining a quota-exhausted account when the global assignment lags, is missing or stale despite a fresh eligible alternative. Respects pin/pause and active/background turns. No prompt gate, HTTP on the prompt path or automatic prompt replay. Reopen existing conversations once after upgrading the wrapper. This quota-routing patch does not establish a fix for all OAuth refresh failures.

## Desktop preview.9: guarded routing Agent

Opt-in Claude Haiku observation and auto-apply with an explicitly selected execution account. The Agent tab compares proposals with the existing router using compact quota/account diagrams. The core rechecks quota and session guards, queues intent, and publishes credentials only at a verified safe boundary. The flow distinguishes queued requests from actual helper acknowledgements. Older conversations need one reopen to load matching version 3 helpers.

Haiku analyses consume quota. Credentials, email, project/title and conversation content are excluded from the Agent prompt. See [privacy details](docs/privacy.md). Auto-apply is an explicit opt-in; existing observation settings stay in observation mode. Configure matching integrations in GUI Settings after upgrading.

## Desktop preview.10: proactive Agent, inbox and timelines

Agent can analyze routing pressure and account/session health automatically while CC Auto is running, including in the tray. The selected Haiku account, budget, cooldown and safe-boundary guards remain enforced. Pins, pause and sign-in are respected. Regular routing continues independently when inference is unavailable.

The Notifications tab supports info, alerts, confirmations, single/multiple choices and questions. Validated repair actions are checked again before resolution. Answers stay local unless you explicitly choose Send to Agent. Native banners show a generic count and depend on OS support/permission; full interaction stays in the local inbox. Session timelines show actual queue, idle, credential synchronization and acknowledgement events.

Ubuntu desktop upgrade: `sudo apt update && sudo apt install --only-upgrade cc-auto-desktop`.
Mac desktop upgrade: `brew update && brew upgrade --cask cuongnguyengit/tap/cc-auto-desktop@preview`.
Windows: replace the complete portable bundle or install the Store update after Microsoft certification. Configure matching helpers in Settings and reopen existing managed processes once. Profiles are preserved. Stable standalone CLI remains 1.5.3. Native CI is not full interactive Mac/Linux hardware acceptance; Mac binaries are ad-hoc signed, not notarized.

## Desktop preview.11: actionable tasks and recent session activity

Notifications show work you actually need to do: sign in again, release a pinned account, or refresh older integrations. Routing Agent no longer asks for routine routing confirmations. Related tasks are grouped by project and session title. Live updates preserve scroll and expanded details. Session timelines open at the newest activity with the current account and last recorded switch; repeated technical events and older history are collapsed.

Windows, Linux amd64 and both Mac architectures are available from the desktop download link above. Ubuntu: `sudo apt update && sudo apt install cc-auto-desktop`. Mac: `brew update && brew upgrade --cask cuongnguyengit/tap/cc-auto-desktop@preview`. Profiles and settings are preserved. Windows Store MSIX 2.0.8.0 is submitted for certification; publication follows Microsoft approval.

## Desktop preview.12: Windows/Linux Agent dashboard and continuous triggers

Windows amd64 and Ubuntu 24.04+ amd64 now provide preview.12. Agent shows its purpose, current sessions, real switch outcomes and local diagnostics first; settings/token costs/raw comparisons are collapsed. Event/periodic triggers, retry backoff, duplicate protection, durable token accounting and fixed dialog close controls are included. Daily attempt limit 0 explicitly removes the cap; saved positive caps are retained. Agent inference still consumes quota.

Ubuntu: `sudo apt update && sudo apt install cc-auto-desktop`.
Windows: use the full portable ZIP from [preview.12](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.12), or update from Microsoft Store after certification of MSIX 2.0.9.0.

**macOS GUI remains preview.11**, including the Homebrew desktop cask. No native Mac runner is currently available; old binaries have not been relabeled. [Mac Intel and Apple Silicon downloads](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.11) remain available.

This release was built locally at the publisher's request while GitHub Actions budget is exhausted. Windows GUI/MakeAppx, Linux Go tests/Debian/Xvfb single-instance checks and 32 frontend tests passed locally; hosted/native Mac checks did not run. Profiles/settings are preserved. Stable standalone CLI remains 1.5.3.

## Ubuntu hotfix preview.13: OAuth lock contention

[Preview.13 downloads and checksums](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.13) are available for Ubuntu 24.04+ amd64 only. Startup retries a busy credential lock instead of immediately exiting. Setup removes exact retired CC Auto Python hooks while preserving user hooks and settings backups. Refresh attempts record safe timestamp/error classifications without credentials or conversation text.

Update and rerun setup as the user who runs Claude (only APT uses sudo):

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install \
  --root "$HOME/.claude-accounts" \
  --source /usr/lib/cc-auto-desktop \
  --system-package
"$HOME/.local/bin/cc-account" --version
```

The final version should be `2.0.0-preview.13`. Reopen the existing conversation once to load the new wrapper and remove cached legacy hook settings. No profile/history deletion or routine new login is required. Unknown-owner lock directories are not deleted automatically; this does not guarantee repair of a genuinely invalidated refresh token.

Local Ubuntu Go/race tests, installation/migration, Debian reinstall and Xvfb GUI/single-instance checks passed. Hosted CI did not start because of Actions budget. Windows and macOS channels remain unchanged; see BUILDINFO.json for validation limits.

## Ubuntu hotfix preview.14: abandoned OAuth lock

[Preview.14 downloads and checksums](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.14) are available for Ubuntu 24.04+ amd64 only. If a wrapper was killed (for example by a VS Code reload) while holding a profile refresh lock, preview.13 waited 30 seconds and exited with `credential initialization did not complete before startup deadline`. Preview.14 reclaims lock directories whose holder stopped heartbeating for 20 seconds, under a guard lock so concurrent launchers cannot remove each other's fresh lock. Live holders are never taken over.

Update and rerun setup as the user who runs Claude (only APT uses sudo):

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install \
  --root "$HOME/.claude-accounts" \
  --source /usr/lib/cc-auto-desktop \
  --system-package
"$HOME/.local/bin/cc-account" --version
```

The final version should be `2.0.0-preview.14`; then reload VS Code. No profile/history deletion is required. This does not repair a refresh token that was actually revoked.

Local Ubuntu race tests, a packaged end-to-end abandoned-lock launch, and a Debian upgrade from preview.13 with setup passed. Hosted CI is not claimed. Windows and macOS channels remain unchanged; see BUILDINFO.json for validation limits.

## Desktop preview.15 — account and session priority levels

Windows and Ubuntu downloads are available in [preview.15](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.15). Account/session levels range from low to ultra; Agent considers eligible levels with quota and safe-boundary guards. Ubuntu users can update `cc-auto-desktop` through APT and rerun the packaged `cc-auto install` command shown in the release notes. Profiles are retained. macOS/Homebrew retain preview.11 because Actions budget blocked native Mac builds. MSIX 2.0.12.0 is prepared; Store Submission 15 is still in certification. See release BUILDINFO.json for local validation scope.

## Session identity hotfix preview.16

Windows amd64 and Ubuntu 24.04+ amd64 packages are available in [preview.16](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.16). Default sessions preserve their sign-in while same-account OAuth tokens keep updating. Cross-account routing requires scoped history-transfer consent and a supported native Claude flag. Exact UUID resumes can restore the recorded native account/organization without editing transcripts.

See [update commands, opt-in and limits](docs/native-session-binding-hotfix.vi.md). This is not the proposed local proxy and real-provider rolling-gate resolution is not established by mock tests. Mac/Homebrew remain preview.11; the Windows MSIX is packaged, not submitted to Store.

## Native automatic routing hotfix preview.17

The desktop preview restores automatic account routing and bounded native quota/auth recovery on supported Claude Code versions. Saved pin/pause/routing restrictions are respected; `cc-account session-routing auto` restores automatic mode. No UserPromptSubmit blocker, proxy, transcript editing or thinking stripping.

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install --root "$HOME/.claude-accounts" --source /usr/lib/cc-auto-desktop --system-package
"$HOME/.local/bin/cc-account" session-routing auto
```

Reload VS Code/open a new terminal once after upgrading companions. See [upgrade details and validation](docs/native-session-binding-hotfix.vi.md). The CLI-only stable package is still 1.5.3; this fix is in `cc-auto-desktop`.

## Desktop preview.19 — refined desktop theme and Doctor

[Preview.18 downloads](https://github.com/cuongnguyengit/cc-auto-apt/releases/tag/desktop-v2.0.0-preview.19) provide Windows amd64, Ubuntu 24.04+ amd64 and macOS 15+ Intel/Apple Silicon packages. The interface uses warm terracotta accents, charcoal/cream themes, compact corners and fewer nested frames. Doctor separates excluded unsigned accounts and inactive recovery history from actionable faults. Native routing and bounded recovery from preview.17 are included.

Ubuntu:

```sh
sudo apt update
sudo apt install --only-upgrade cc-auto-desktop
/usr/lib/cc-auto-desktop/cc-auto install --root "$HOME/.claude-accounts" --source /usr/lib/cc-auto-desktop --system-package
```

macOS:

```sh
brew update
brew upgrade --cask cuongnguyengit/tap/cc-auto-desktop@preview
```

After updating matching helpers, reopen managed Terminal / VS Code processes once. Existing profiles and conversation history are retained. The new Microsoft Store MSIX 2.0.15.0 is submitted in Submission 17; availability follows Microsoft certification. Mac packages are ad-hoc signed. See release BUILDINFO.json for validation scope.

</details>
