<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="pictures/lane-dark.svg">
  <img src="pictures/lane.svg" width="96" alt="">
</picture>

# Lane for Windows

**Your web. Your lane.**<br>
A calm web browser that blocks ads and trackers from the first start, and keeps your history on your PC.

<a href="https://github.com/locelapps/lane-releases/releases/latest/download/locel-lane_setup.exe"><img src="pictures/download-windows.svg" width="300" alt="Download Lane for Windows"></a>

This button always gives you the newest version. Lane needs Windows 11, 64-bit.<br>
Free, with no account. **Lane is in beta testing**, so please tell us what you find at support@locel.in.<br>
[See what's new](https://github.com/locelapps/lane-releases/releases/latest) · [About Lane](https://locel.in/lane/) · [Get help](https://locel.in/support/)

<img src="pictures/lane.png" width="820" alt="A new tab in Lane, with a search box and a road at dusk">

</div>

## Install
1. Open **locel-lane_setup.exe** from your Downloads folder.
2. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway**.
3. Choose **Install Lane**. It installs just for you, with no administrator prompt.
4. Open Lane from the Start menu.

**Already have Lane?** Run the new setup. It updates Lane and keeps your history, bookmarks and settings.

Windows can warn you because Lane isn't signed with a certificate yet.

<details>
<summary><b>Check your download first</b> (recommended)</summary>

In PowerShell, in the folder you saved it to, run this. The result must be the same as the checksum in [the newest release](https://github.com/locelapps/lane-releases/releases/latest).

```powershell
(Get-FileHash .\locel-lane_setup.exe -Algorithm SHA256).Hash
```
</details>

## About this place
This page is only for official installers. Lane's source code is not public. GitHub adds two "Source code" files to every release by itself. They hold only this front page, not the app, so you don't need them.

Help and bug reports: [locel.in/support](https://locel.in/support/) or support@locel.in.

© 2026 locel
