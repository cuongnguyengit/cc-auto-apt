# CC Auto privacy policy

CC Auto for Microsoft Store manages local profiles for the separately installed
Claude Code command-line application. CC Auto has no server and sends no telemetry
to its developer. Claude Code handles sign-in and communicates with Anthropic
under its own terms.
[Anthropic privacy policy](https://www.anthropic.com/legal/privacy)

CC Auto stores profile names and configuration files locally in its Windows
package data. Claude Code stores each named profile's sign-in data in that
profile's configuration directory. CC Auto can copy settings from the default
Claude Code configuration and link shared project and session directories.
The manual profile launcher leaves sign-in and network requests to Claude Code.

If you run the optional full Windows setup, CC Auto installs a user-scoped
quota router. The router reads access and refresh tokens that Claude Code stored
for your existing profiles. It sends them only to Anthropic to check quota or
refresh the login and writes refreshed tokens back to the local credentials
file. It retains quota readings and activity logs locally and selects profiles
using your routing settings. The usage hooks may read local Claude Code session
files to record token counts, timestamps, profile and model names, and session
identifiers. That local usage ledger does not store prompt or response text.

## Optional VS Code conversation copies

With full setup and a compatible Claude Code extension, you can approve
automatic conversation copies between specific profiles. The default
`automatic` mode keeps existing VS Code conversations with their original
account and organization. Installing an update does not enable copies.

To grant permission, you must select profiles and explicitly acknowledge
history transfer with `cc-account session-routing fork --profiles a,b --acknowledge-history-transfer`.
Replace `a,b` with the profiles you approve. Alternatively, using
`--all` instead of `--profiles a,b` approves all eligible signed-in
routing profiles at that moment. New profiles and changes of identity
require fresh approval. This setting applies across
eligible projects managed by this installation. CC Auto stores the approved
profile names and identifiers derived from the account and organization
locally to detect a change of identity.

On the next message you type after a routing change or a confirmed quota
rejection, Claude Code can create a new local session with a new UUID in
the same VS Code tab. CC Auto reads and compares the original and copied
conversation files and restores the visible history to the panel. Claude
Code may send earlier messages, code, attachments, tool arguments and
results to Anthropic using the destination account. **Administrators of the
destination organization may be able to read this history.** Approve only
accounts authorized to receive it in both directions.

In eligible tabs, the history can also include short work notes and
readable summaries of Claude's reasoning. These can be shared with the
approved destination when a chat moves. Set `CC_AUTO_ISSUE_NOTES=off`
to disable both, or set `"showThinkingSummaries": false` to disable
summaries. Reload VS Code after changing these settings.
CC Auto can prepare up to 64,000 UTF-16 units of readable summaries in
numbered temporary files inside the private terminal directory. It removes
them after delivery or on normal child exit. An interrupted process may
leave files behind. Disabling summaries does not erase existing history.

The original and copied conversations remain in Claude Code's local session
storage. Local `/effort` entries or an unused copy may remain after preparation.
Use `cc-account session-routing disable` to revoke future transfers. This
does not erase existing copies or withdraw data already sent. Manage saved
conversations through Claude Code and consult the destination organization's
retention policy for data sent under its account.

## Sign-in health and optional services

Sign-in health reads local sign-in data to check access expiry and the presence
of renewal information. CC Auto records status changes in `auth-health.json`
under the manager root, using a hash of the profile name. Records include
observation times, quota status codes, the observing component and its version.
The history shows up to 30 days, 128 events per profile and 2,048 in total.
Older entries are pruned on a subsequent write. When you export a JSON report,
CC Auto saves it in the location you choose. The report includes the platform
and uses profile aliases. It omits names, email addresses, identifiers from
the account provider, file paths, conversations and token values. CC Auto
does not automatically upload these reports. Exports remain until you remove
them.

The optional routing Agent uses Claude Code with the selected account and Haiku
model. When enabled or run manually, it sends Anthropic account/scope aliases,
quota readings, reset times, priority, routing limits and session busy/pin/pause
state to obtain a routing proposal. It does not include email addresses, profile
names, credentials, project paths, conversation titles or conversation content in
that prompt. Proposals, local account mappings and session display metadata are
stored in the manager root. This feature consumes some of the selected account's
quota. Observation mode only compares proposals; optional auto-apply rechecks
quota and queues supported session switches for a safe boundary. Disable Agent
in its tab to stop automatic analyses.

Local notifications and their answers are stored in the manager root. Free-text
answers are not automatically included in model requests. If you explicitly
choose Send to Agent, that answer and the associated Agent question are included
in a subsequent analysis sent to Anthropic through your selected Haiku account.
Do not include credentials or other secrets in answers you choose to share.
Native desktop banners contain a generic count, with full content shown inside
CC Auto. Native notifications require available OS notification support and
permission; local inbox and tray remain available without it. Session timelines
retain locally recorded transition metadata and receipt timestamps, not prompt
or response text. The optional MCP interface is local stdio, not a network server.

Use `cc-auto-profile remove <profile>` to remove a named profile and its local
sign-in data. Windows removes the app's local package data on uninstall. Shared
Claude Code data remains in the original configuration directory. Sign out
through Claude Code or Anthropic to manage access to your account. Full setup
keeps its data in the manager root, normally `%USERPROFILE%\.claude-accounts`.
Use `cc-auto stop` to stop the router for the current session. Run
`cc-auto-profile remove-integrations` before uninstalling to remove the logon
task, usage hooks and editor and shell integration. Full setup profiles and
backups stay in the manager root until you remove them.

For questions, use the project issue tracker. Please keep credentials and
session data out of public issues. [CC Auto support](https://github.com/cuongnguyengit/cc-auto-apt/issues)
