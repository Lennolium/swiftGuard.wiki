# About and uninstalling

Open the main window and select the information icon to open **About
swiftGuard**. It shows version and license information and links for support.
The development version shown below can differ from your installed release.

<img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/about-2x.png" alt="About panel with version information and uninstall button" width="650">

## Uninstall

1. Select **Uninstall swiftGuard** in About.
2. Read the confirmation and the optional data-removal choice. Data removal is
   off by default.
3. If you want to proceed, confirm and approve the macOS administrator prompt.
   Read the completion or partial-failure message.

Uninstallation removes the app's login startup entry and helper LaunchDaemon.
For details and the scope of optional data removal, read the
[v1.0.1 uninstall instructions](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/INSTALL.md#uninstalling).
Do not delete protected files, trust records or the replay journal by hand.

**Known issue in v1.0.1:** uninstall can report service and Keychain warnings
and optional data removal can fail. A fix is in the development branch for the
next release. See [issue #104](https://github.com/Lennolium/swiftGuard/issues/104)
and the [release notes](https://github.com/Lennolium/swiftGuard/releases) for
availability.

When asking for help, remove passwords, private paths, device identifiers and
other personal data from logs and screenshots. See [troubleshooting](Troubleshooting).
