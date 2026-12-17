# Permissions and privacy

macOS controls when permission prompts appear. Review each prompt and grant
access only when you trust the installed app and need the feature.

## Keychain

swiftGuard uses Keychain items for encrypted settings, integrity checks and
helper request signing. Prompts can appear on first launch or after an update.
Check the app and item name before approving access. The
[Keychain guide](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#keychain)
explains the expected items and the consequences of allowing access.

If access is denied or the login Keychain is locked, settings verification or
helper authentication can fail. Do not delete keys or reset settings as a
first troubleshooting step.

## Wi-Fi, camera and files

- **Location Services:** macOS requires permission to read the Wi-Fi network
  name. swiftGuard does not request coordinates or send your geographic
  location. Without the name, Wi-Fi monitoring is incomplete.
- **Camera:** A photo is optional and can be attached to incident email after
  camera access is granted.
- **Full Disk Access:** The helper may need this for shredding selected items
  in protected locations. Grant it only if needed. Access does not guarantee
  successful deletion or secure erasure.

Review these permissions in **System Settings > Privacy & Security**. The
[installation guide](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#permissions-and-network-access)
has the complete instructions.

## Network connections

Email is optional and uses the SMTP server you configure. Test the settings
and check the recipient before relying on notifications. See the
[Gmail setup guide](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#gmail-smtp-setup)
if applicable. Never share passwords or app passwords in support requests.

Automatic update checks are off by default. A manual check or enabled
automatic check contacts GitHub's release API. GitHub receives your IP address
and a fixed browser-style User-Agent, not your installed version, settings or
device data. Updates are not downloaded or installed automatically.
swiftGuard does not collect usage analytics or require internet access for
its core monitoring.

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Settings">← Previous: Settings</a></td>
    <td width="9999" align="right" valign="top"><a href="About-and-uninstalling">Next: About and uninstalling →</a></td>
  </tr>
</table>
