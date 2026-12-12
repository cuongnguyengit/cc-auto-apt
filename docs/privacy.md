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
session data out of public issues. [CC Auto support](https://github.com/cuongnguyengit/cc-auto/issues)
