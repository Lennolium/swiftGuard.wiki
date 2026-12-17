# Troubleshooting

## A download cannot be verified

Confirm that the PKG, checksum file and signature come from the same release
and match your Mac's architecture. Authenticate the release key independently.
If the signature or checksum still fails, stop and do not install. The
[verification guide](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#verify-the-download)
describes the checks.

## macOS blocks the app or installer

The package is not Apple Developer ID signed or notarized. Read the
[security warning guidance](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#macos-security-warnings)
before making an exception. Do not bypass malware, revoked, damaged or
modified-file warnings or disable macOS protections globally.

## Wi-Fi monitoring is incomplete

Check whether Location Services access is enabled for swiftGuard in
**System Settings > Privacy & Security > Location Services**. The network name
may still be unavailable. Other sensors operate independently. See
[permissions and privacy](Permissions-and-privacy).

## Helper or settings are unavailable

Read the status and any installer error. Check that the login Keychain is
unlocked and that expected swiftGuard requests have not been denied. Do not
delete keys, helper trust records or the replay journal as a workaround.
See [helper availability](https://github.com/Lennolium/swiftGuard/blob/main/docs/reference/HELPER-REFERENCE.md#helper-availability-and-startup).

## Update or uninstall

Verify a new package before installing it. An update closes the running app
and replaces the helper; successful updates preserve settings and helper
registrations. Read the [update instructions](https://github.com/Lennolium/swiftGuard/blob/main/INSTALL.md#updating-an-existing-installation).

For removal, see [About and uninstalling](About-and-uninstalling).

## Ask for help

For a reproducible problem, open an
[issue](https://github.com/Lennolium/swiftGuard/issues). Remove passwords,
tokens, private paths, device identifiers and other personal data from logs
and screenshots. Report vulnerabilities privately through the
[security policy](https://github.com/Lennolium/swiftGuard/blob/main/.github/SECURITY.md).

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="About-and-uninstalling">← Previous: About and uninstalling</a></td>
    <td width="9999" align="right" valign="top"><a href="Security-and-technical-reference">Next: Security and technical reference →</a></td>
  </tr>
</table>
