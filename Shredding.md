# Shredding

Shredding is an optional response that can destroy selected files. Review your
selection and keep any backups you need before enabling it.

## Choose files and folders

1. Open **Responses** from the main window.
2. Choose **Choose files and folders** to open the selection panel.
3. Use **Add files** or **Add folder**, then review the selection and any
   warnings shown by the app.
4. Return to **Responses** and select **Shred selected files** only when you
   intend to use it as an incident response.

<img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/shredding-2x.png" alt="Empty shredding selection panel with Add files and Add folder buttons" width="650">

The example shows an empty selection in the development version. The helper
may need Full Disk Access for protected locations. Permission does not
guarantee that an item can be processed. Closing file-blocking apps can
discard unsaved work.

Selected directories are walked when the response runs. Files added or changed
after selection may also be included, subject to the helper's limits.
Shredding can still be selected with **Log only**; that choice skips the
primary power action, not the separate shredding response.

## Limits

Shredding is a best-effort logical file operation, not a guarantee of
complete erasure. SSD wear levelling, APFS snapshots and clones, backups and
other copies can retain data. See the
[whitepaper's shredding limitations](https://github.com/Lennolium/swiftGuard/blob/v1.0.1/WHITEPAPER.md#why-successful-shredding-is-not-complete-media-sanitization).
Review the result in [Events](Responses-and-events) rather than assuming it
succeeded.
