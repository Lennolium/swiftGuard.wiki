# Troubleshooting

## A download cannot be verified

Confirm that the PKG, checksum file and signature come from the same release
and match your Mac's architecture. Authenticate the release key independently.
If the signature or checksum still fails, stop and do not install. The
[verification guide](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/INSTALL.md#verify-the-download)
describes the checks.

## macOS blocks the app or installer

The package is not Apple Developer ID signed or notarized. Read the
[security warning guidance](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/INSTALL.md#macos-security-warnings)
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
See [helper availability](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/docs/reference/HELPER-REFERENCE.md#helper-availability-and-startup).

## Update or uninstall

Verify a new package before installing it. An update closes the running app
and replaces the helper; successful updates preserve settings and helper
registrations. Read the [update instructions](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/INSTALL.md#updating-an-existing-installation).

To uninstall, choose **Uninstall swiftGuard** in **About** and review the
confirmation. The optional data-removal checkbox is off by default. See the
[uninstall instructions](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/INSTALL.md#uninstalling).
Version 1.0.1 has a reported uninstall issue involving service and Keychain
warnings and optional data removal. A fix is included in the development
branch for the next release. See [issue #104](https://github.com/Lennolium/swiftGuard/issues/104)
and check the release notes for availability.

## Ask for help

For a reproducible problem, open an
[issue](https://github.com/Lennolium/swiftGuard/issues). Remove passwords,
tokens, private paths, device identifiers and other personal data from logs
and screenshots. Report vulnerabilities privately through the
[security policy](https://github.com/Lennolium/swiftGuard/blob/main/.github/SECURITY.md).
