# FlashPossible

**One USB drive that boots everything.** Pick a disk, pick your images, build it
once: Linux live sessions with persistent storage, installers, Windows setup
media and Windows-to-Go images, all from one stick, SSD or NVMe enclosure.

FlashPossible builds drives in the layout [Ventoy](https://www.ventoy.net/)
boots, so anything Ventoy can start (`.iso`, `.wim`, `.img`, `.vhd(x)`, `.efi`)
works here too.

## Download

Get the latest version from **[Releases](https://github.com/DevPossible/FlashPossible/releases/latest)**.

| System | File |
|--------|------|
| Windows 10 or 11, 64-bit | `FlashPossible-<version>-x64.msi` |
| Ubuntu 24.04+, Debian 13+ | `flashpossible-<version>-amd64.deb` |
| Fedora and other RPM distributions with GTK 4 and WebKitGTK 6.0 | `flashpossible-<version>-x86_64.rpm` |
| Other 64-bit Linux | `FlashPossible-<version>-x86_64.AppImage` |

In the commands below, replace `<version>` with the version you downloaded.

## Install on Windows

1. Download `FlashPossible-<version>-x64.msi`.
2. Double-click it, accept the license and choose **Install**. Windows asks for
   administrator approval; the installer is signed by DevPossible LLC.
3. Start **FlashPossible** from the Start menu.

The app draws its window with Microsoft's WebView2 runtime, which Windows 11
includes. If it is missing, the installer fetches it, which needs an internet
connection.

To install without any prompts, from an administrator terminal:

```powershell
msiexec /i FlashPossible-<version>-x64.msi /qn
```

**Update** by installing the newer MSI over the old one. **Uninstall** from
*Settings > Apps > Installed apps*.

## Install on Linux

Run these from the folder holding the download.

**Ubuntu and Debian**

```bash
sudo apt install ./flashpossible-<version>-amd64.deb
```

**Fedora and other RPM distributions**

```bash
sudo dnf install ./flashpossible-<version>-x86_64.rpm
```

Then start **FlashPossible** from your applications menu, or run `flashpossible`.
**Update** by installing the newer package the same way. **Uninstall** with
`sudo apt remove flashpossible` or `sudo dnf remove flashpossible`.

**AppImage (no installation)**

```bash
chmod +x FlashPossible-<version>-x86_64.AppImage
./FlashPossible-<version>-x86_64.AppImage
```

If it reports that FUSE is missing, either install your distribution's FUSE 2
package (`libfuse2t64` on Ubuntu 24.04) or add `--appimage-extract-and-run`.

Writing a drive needs administrator rights, requested through polkit
(`pkexec`). Run FlashPossible as your normal user, not with `sudo`.

## Check your download

Each release includes `SHA256SUMS`. On Linux, in the folder with your download:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows, compare this with the line for your file:

```powershell
Get-FileHash .\FlashPossible-<version>-x64.msi -Algorithm SHA256
```

## First run

FlashPossible downloads Ventoy the first time, so have an internet connection.
Then pick your images, plug in a drive and select **Create USB**.

> **Creating a drive erases it.** Check the disk you select and back up anything
> you want to keep.

## Free and licensed

| | Free | Personal license |
|--|------|----------|
| Browse and download images | ✔ | ✔ |
| Persistent storage, bootloader updates | ✔ | ✔ |
| Images per drive | 3 | No limit |
| Boot menu background and colors | | ✔ |
| Menu resolution and text mode | | ✔ |

**[Buy a personal license](https://buy.polar.sh/polar_cl_MlZxTul5Cdhd4NEXe5jeSRQFqkoVFM2s4p3GE2X6nM8)**:
one purchase, no expiry. It is for one person, for home or work use, on up to
five computers; it is not an organization license. Paste the key into
Settings in the app. Find your key and manage activations in the
[customer portal](https://polar.sh/devpossible/portal).

## Help

Report problems and ask questions in
[Issues](https://github.com/DevPossible/FlashPossible/issues). Please do not post
your license key there.

## License

FlashPossible is proprietary software; see [LICENSE](LICENSE). This repository
holds downloads only. Third-party components keep their own licenses, which are
shown in the app under Settings, together with the source code of the MPL-2.0
components.

FlashPossible is not affiliated with or endorsed by Ventoy.
