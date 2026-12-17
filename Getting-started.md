# Getting started

Set up the devices, sensors and response you want to use before turning on
protection. This guide takes you from the first launch to reviewing an event.

## Before you begin

[Install swiftGuard](Installation) and open it from **Applications**. Click
its menu bar icon to open the main window.

On first setup, protection starts paused and connected devices are not
automatically approved. The image below shows an example of an active setup;
your status and settings may differ.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/getting-started-main-dark.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/getting-started-main.png" alt="Example swiftGuard main window" width="650">
</picture>

For a tour of the controls, see the [main window guide](Main-window).

## Set up protection

### 1. Review your devices

Open **Devices** and review the connected devices and networks. Approve only
identities you recognize and trust. A connected device is not automatically
trusted. See [sensors and devices](Sensors-and-devices) for details.

### 2. Choose sensors

Open **Sensors** and choose what to monitor. A fresh setup enables USB
monitoring; you can enable other sensors when needed. Check the status shown
for each selected sensor.

### 3. Choose a response

Open **Responses** and select a countdown and local response. Consider
**Log only** when you do not want a power action. Review optional email and
[shredding](Shredding) settings before enabling them; shredding can destroy
selected files. See [responses and events](Responses-and-events) for details.

### 4. Check the helper and permissions

In **Settings**, check the helper status. Review any macOS prompts and grant
access only when you trust the app and need the feature. See
[permissions and privacy](Permissions-and-privacy) for Keychain, Wi-Fi,
camera and file access.

## Before turning protection on

> [!IMPORTANT]
> An unapproved connected identity can start an incident immediately when
> protection is enabled. Review your devices and choose a countdown and
> response you can tolerate if an identity is incorrect or a change is
> unexpected.

When you are ready, complete setup and enable protection. The main window
shows the current protection status and a summary of the response.

## After setup

Open **Events** to review observed changes and expand entries for details.
Check the reported outcome: a configured or requested response does not prove
it was carried out. If something is not working, visit
[troubleshooting](Troubleshooting).

While protection is paused, new incidents are not started. Pausing does not
cancel a countdown that is already running.

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Installation">← Previous: Installation</a></td>
    <td width="9999" align="right" valign="top"><a href="Main-window">Next: Main window →</a></td>
  </tr>
</table>
