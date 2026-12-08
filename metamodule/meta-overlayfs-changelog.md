Meta OverlayFS 1.3.2 (X00TD legacy-mount compatibility patch)

- Replace open_tree/move_mount recursive bind mounts with mount(2) MS_BIND|MS_REC for Linux 4.19 compatibility.
- Roll back successfully mounted child mounts in reverse order before reverting a failed parent overlay.
- Propagate partition mount failures to the process exit status; do not report false successful completion.
- Process partitions in a stable declared order.

This is a custom compatibility build based on upstream commit 7143eb79cc14d68f070081beed60ecf8344da3a8.
