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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/shredding-guide-dark-v2.png">
  <img src="https://raw.githubusercontent.com/wiki/Lennolium/swiftGuard/images/shredding-guide-v2.png" alt="Example shredding list with numbered markers for reordering, removal and estimates" width="650">
</picture>

The paths and estimates in this development-version example are simulated.

1. Drag the handle at the left of a row to change the order. The helper
   attempts top-level targets in this order. The order is captured when an
   incident starts; later edits affect future incidents.
2. The red **X** removes an item from the selection. It does not delete the
   file or folder.
3. Each row shows an estimated size and duration.
4. The total is a rough estimate, not a deadline or a guarantee. Actual
   processing can take longer or fail. If the estimate exceeds the helper's
   time limit, shredding may not finish.

The helper may need Full Disk Access for protected locations. Permission does
not guarantee that an item can be processed. Closing file-blocking apps can
discard unsaved work.

Selected directories are walked when the response runs. Files added or changed
after selection may also be included, subject to the helper's limits.
Shredding can still be selected with **Log only**; that choice skips the
primary power action, not the separate shredding response.

## Limits

Shredding is a best-effort logical file operation, not a guarantee of
complete erasure. SSD wear levelling, APFS snapshots and clones, backups and
other copies can retain data. See the
[whitepaper's shredding limitations](https://github.com/Lennolium/swiftGuard/blob/main/WHITEPAPER.md#why-successful-shredding-is-not-complete-media-sanitization).
Review the result in [Events](Responses-and-events) rather than assuming it
succeeded.

---

<table width="100%">
  <tr>
    <td width="9999" align="left" valign="top"><a href="Responses-and-events">← Previous: Responses and events</a></td>
    <td width="9999" align="right" valign="top"><a href="Settings">Next: Settings →</a></td>
  </tr>
</table>
