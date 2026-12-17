# Settings

Open the main window from the menu bar and select the gear icon. Scroll through
Settings to reach options further down the panel.

<img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-2x.png" alt="Top of the Settings panel showing appearance, language, startup and security" width="650">

This example shows the top of the panel. The screenshot is from a development
fixture; the available controls and their appearance can vary by version.

## Appearance and startup

Choose the appearance and language you prefer. **Start at login** controls
whether swiftGuard starts when you sign in. Check the status shown below the
option if startup does not work as expected.

## Authentication and shortcuts

Security options control authentication for sensitive actions such as
defusing an incident, pausing protection or disabling sensors. The app uses
your macOS account authentication and can use Touch ID when available and
allowed. Choose settings that suit your threat model and check that you can
authenticate before relying on them.

Global shortcuts can provide another way to defuse an incident or pause and
resume protection. Use shortcuts you can remember and that do not conflict
with other apps.

## Email, helper and updates

Email delivery settings contain the SMTP server, sender and recipients. Use
the connection and test-email controls to check the configuration. The
[permissions and privacy guide](Permissions-and-privacy) covers camera access
and data sent to the server.

The helper section shows connection status. If it is unavailable, see
[troubleshooting](Troubleshooting) rather than editing trust records.

Automatic update checks are off by default. **Check now** performs a manual
check without enabling automatic checks. The app does not download or install
updates automatically. Verify any package before installing it; see
[installation](Installation).
