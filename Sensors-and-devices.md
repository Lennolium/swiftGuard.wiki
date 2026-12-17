# Sensors and devices

## Choose what to monitor

The **Sensors** panel controls USB, Bluetooth, Wi-Fi and power monitoring.
Enable only the areas you intend to use and check the status shown by the app.
Wi-Fi monitoring needs macOS Location Services permission to read the network
name. If the name is unavailable, Wi-Fi monitoring is incomplete.

## Review devices and networks

Open **Devices** to review connected and remembered identities. Connection and
approval are separate: being connected does not mean a device is trusted.
Approve only devices and networks you recognize. You can revoke an approval
when it is no longer appropriate.

<img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/devices-2x.png" alt="Devices panel with example devices" width="650">

The search field and connection filter narrow the list. Each row shows an
identity and its approval state; scroll to see more entries.

An approved identity can be imitated. A Wi-Fi network name alone does not
prove that a network is genuine. Detection depends on the app being able to
observe the change and can miss brief changes.

## Dead-man switch

A trusted USB or Bluetooth device or Wi-Fi network can be configured as a
dead-man switch. Its disconnection can start an incident according to your
settings. Consider ordinary interruptions such as a wireless connection dropping
before choosing a power action or destructive response.

For detailed identity handling and detection limits, see the
[runtime reference](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/docs/reference/RUNTIME-REFERENCE.md#backend-integration-all-four-observation-adapters)
and [security limits](Security-and-technical-reference).
