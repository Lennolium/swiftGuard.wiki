# Settings

Open the main window from the menu bar and select the gear icon. Scroll through
Settings to reach options further down the panel.

The images below show sections of the scrolling panel using a development
fixture. The available controls and their appearance can vary by version.

## Appearance and startup

Choose the appearance and language you prefer. **Start at login** controls
whether swiftGuard starts when you sign in. Check the status shown below the
option if startup does not work as expected.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-dark-1.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-1.png" alt="Appearance, language and startup settings" width="650">
</picture>

## Authentication and shortcuts

Security options control authentication for sensitive actions such as
defusing an incident, pausing protection or disabling sensors. The app uses
your macOS account authentication and can use Touch ID when available and
allowed. Choose settings that suit your threat model and check that you can
authenticate before relying on them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-dark-2.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-2.png" alt="Authentication settings and the start of global shortcuts" width="650">
</picture>

Global shortcuts can provide another way to defuse an incident or pause and
resume protection. Use shortcuts you can remember and that do not conflict
with other apps.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-dark-3.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-3.png" alt="Global shortcut controls and start of email settings" width="650">
</picture>

## Email, helper and updates

Email delivery settings contain the SMTP server, sender and recipients. Use
the connection and test-email controls to check the configuration. The
[permissions and privacy guide](Permissions-and-privacy) covers camera access
and data sent to the server.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-dark-4.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-4.png" alt="Email delivery fields with placeholder addresses" width="650">
</picture>

The helper section shows connection status. If it is unavailable, see
[troubleshooting](Troubleshooting) rather than editing trust records.

Automatic update checks are off by default. **Check now** performs a manual
check without enabling automatic checks. The app does not download or install
updates automatically. Verify any package before installing it; see
[installation](Installation).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-dark-5.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/settings-detail-5.png" alt="Helper status and update check settings" width="650">
</picture>

The helper is unavailable in this isolated example. This status does not
represent an installed app.

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Shredding">← Previous: Shredding</a></td>
    <td width="9999" align="right" valign="top"><a href="Permissions-and-privacy">Next: Permissions and privacy →</a></td>
  </tr>
</table>
