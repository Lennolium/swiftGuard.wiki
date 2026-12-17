# Security and technical reference

## What protection can and cannot do

swiftGuard observes selected changes while the required app, helper and macOS
services are available. Observation can be delayed or miss a brief event.
Device identities and network names can be imitated. An attacker may interfere
with a running app, and actions or notifications may fail or be interrupted.
The app does not provide pre-boot protection or guarantee a response.

Use FileVault, screen locking, backups and physical security independently.
Locking the screen is not the same as locking an encrypted volume. Do not
interpret a configured response, a helper connection or an accepted email as
proof that the intended outcome occurred.

File shredding is a best-effort logical operation. It does not erase snapshots,
backups or other copies and cannot guarantee erasure of inaccessible SSD
storage. Review [responses and events](Responses-and-events) before using it.

## Technical documentation

These documents follow the [main branch](https://github.com/Lennolium/swiftGuard)
and may describe changes that have not yet been released.

- [Architecture and security whitepaper](https://github.com/Lennolium/swiftGuard/blob/main/WHITEPAPER.md): threat model, trust boundaries, response lifecycle and limitations.
- [Runtime reference](https://github.com/Lennolium/swiftGuard/blob/main/docs/reference/RUNTIME-REFERENCE.md): sensors, approvals, notifications, settings and history.
- [Helper reference](https://github.com/Lennolium/swiftGuard/blob/main/docs/reference/HELPER-REFERENCE.md): privileged helper, protocol and operational behavior.
- [Build reference](https://github.com/Lennolium/swiftGuard/blob/main/docs/reference/BUILD-REFERENCE.md): release builds, signing and installation.
- [Development and UI reference](https://github.com/Lennolium/swiftGuard/blob/main/docs/reference/DEVELOPMENT-REFERENCE.md): development, tests and UI implementation.
- [Contributing](https://github.com/Lennolium/swiftGuard/blob/main/.github/CONTRIBUTING.md) and [security reporting](https://github.com/Lennolium/swiftGuard/blob/main/.github/SECURITY.md).

Normal and development source launches can monitor real hardware; they are not
isolated previews. Use the fixture and test instructions in the development
reference when testing safely.

---

<p align="left"><a href="Troubleshooting">← Previous: Troubleshooting</a></p>
