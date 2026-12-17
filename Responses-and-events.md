# Responses and events

## Choose a response

In **Responses**, choose a countdown and what swiftGuard should request on the
Mac: **Hibernate**, **Shut down** or **Log only**. You can also configure
email, an optional webcam attachment and selected files or folders for
shredding.

![The responses panel with example settings](https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/responses.png)

The Hibernate option requests macOS sleep. macOS decides the resulting sleep
state. Submitting a sleep or shutdown request does not confirm that the power
transition completed.

The countdown gives you time to defuse an incident. A zero-second countdown
provides no time to intervene. Authentication to defuse can be configured in
settings. Choose a countdown and response with accidental triggers in mind.

## Understand shredding

Shredding is optional and can destroy selected files. Closing file-blocking
apps can also discard unsaved work. Review the selection and warnings before
enabling it.

Shredding is a best-effort file operation, not a guarantee that every copy is
unrecoverable. SSD wear levelling, APFS snapshots and clones, backups and
other copies can retain data. For details, read
[shredding limitations](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/WHITEPAPER.md#why-successful-shredding-is-not-complete-media-sanitization).

## Review events

Open **Events** to inspect observed changes, incidents and reported outcomes.
Expand an entry for its details. An incident, a submitted response and a
confirmed result are different things; read the outcome rather than assuming
that a requested action succeeded.

![Event history with example events](https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/events.png)

See [permissions and privacy](Permissions-and-privacy) for email, camera and
file access, or [troubleshooting](Troubleshooting) if the helper is unavailable.
