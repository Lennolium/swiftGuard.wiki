# Responses and events

## Choose a response

In **Responses**, choose a countdown and what swiftGuard should request on the
Mac: **Hibernate**, **Shut down** or **Log only**. You can also configure
email, an optional webcam attachment and selected files or folders for
shredding.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/responses-dark-2x.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/responses-2x.png" alt="Responses panel with example settings" width="650">
</picture>

The action selector is on the left. The ring on the right sets the time
available to defuse an incident.

The Hibernate option requests macOS sleep. macOS decides the resulting sleep
state. Submitting a sleep or shutdown request does not confirm that the power
transition completed.

The countdown gives you time to defuse an incident. A zero-second countdown
provides no time to intervene. Authentication to defuse can be configured in
settings. Choose a countdown and response with accidental triggers in mind.

## Understand shredding

Shredding is optional and can destroy selected files. Closing file-blocking
apps can also discard unsaved work. Read the [shredding guide](Shredding)
before enabling it. Shredding is a best-effort file operation, not a
guarantee that every copy is unrecoverable.

## Review events

Open **Events** to inspect observed changes, incidents and reported outcomes.
Expand an entry for its details. An incident, a submitted response and a
confirmed result are different things; read the outcome rather than assuming
that a requested action succeeded.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/events-dark-2x.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/events-2x.png" alt="Event history with example events" width="650">
</picture>

Use search and the category filter to narrow the history. Select an event or
a point on the timeline to inspect its details.

See [permissions and privacy](Permissions-and-privacy) for email, camera and
file access, or [troubleshooting](Troubleshooting) if the helper is unavailable.

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Sensors-and-devices">← Previous: Sensors and devices</a></td>
    <td width="9999" align="right" valign="top"><a href="Shredding">Next: Shredding →</a></td>
  </tr>
</table>
