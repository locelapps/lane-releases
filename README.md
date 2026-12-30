# Lane downloads

This page holds the official installers for **Lane**, the calm web browser for Windows by [locel](https://locel.in) that blocks ads and trackers. Lane is in beta.

**Get Lane from [locel.in/downloads](https://locel.in/downloads/#lane).** The Download button there gives you the newest version straight from this page's Releases.

- Each release has `locel-lane_setup.exe` and `locel-lane_setup.exe.sha256`, its SHA-256 checksum.
- To check a download, run this in PowerShell in the folder you saved it to, and compare the result with the checksum:
  ```powershell
  (Get-FileHash .\locel-lane_setup.exe -Algorithm SHA256).Hash
  ```
- Lane's source code isn't published here. This repository only holds release files.

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
