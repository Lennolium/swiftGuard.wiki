# Sensors and devices

## Choose what to monitor

The **Sensors** panel controls USB, Bluetooth, Wi-Fi and power monitoring.
Enable only the areas you intend to use and check the status shown by the app.
Wi-Fi monitoring needs macOS Location Services permission to read the network
name. If the name is unavailable, Wi-Fi monitoring is incomplete.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/sensors-dark-2x.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/sensors-2x.png" alt="Sensors panel with example settings" width="650">
</picture>

Each switch selects an area to monitor. Status text beneath it can explain
when a sensor needs attention.

## Review devices and networks

Open **Devices** to review connected and remembered identities. Connection and
approval are separate: being connected does not mean a device is trusted.
Approve only devices and networks you recognize. You can revoke an approval
when it is no longer appropriate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/devices-example-dark-v2.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/devices-example-v2.png" alt="Example list with an approved keyboard, a USB dead-man switch and a disconnected remembered drive" width="650">
</picture>

The search field and connection filter narrow the list. Each row shows an
identity and its approval state; scroll to see more entries. In this example,
the keyboard is approved, the security key is a dead-man switch, and the
disconnected drive is remembered but not approved. **Clear remembered devices**
removes disconnected remembered entries without removing approved devices or
dead-man switches. This control is shown in the development version.

An approved identity can be imitated. A Wi-Fi network name alone does not
prove that a network is genuine. Detection depends on the app being able to
observe the change and can miss brief changes.

## Dead-man switch

A trusted USB or Bluetooth device or Wi-Fi network can be configured as a
dead-man switch. Its disconnection can start an incident according to your
settings. Consider ordinary interruptions such as a wireless connection dropping
before choosing a power action or destructive response.

For detailed identity handling and detection limits, see the
[runtime reference](https://github.com/Lennolium/swiftGuard/blob/main/docs/reference/RUNTIME-REFERENCE.md#backend-integration-all-four-observation-adapters)
and [security limits](Security-and-technical-reference).

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Main-window">← Previous: Main window</a></td>
    <td width="9999" align="right" valign="top"><a href="Responses-and-events">Next: Responses and events →</a></td>
  </tr>
</table>
