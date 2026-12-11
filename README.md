# FlashPossible

**One USB drive that boots everything.** Pick a disk, pick your images, build it
once: Linux live sessions with persistent storage, installers, Windows setup
media and Windows-to-Go images, all from one stick, SSD or NVMe enclosure.

FlashPossible builds drives in the layout [Ventoy](https://www.ventoy.net/)
boots, so anything Ventoy can start (`.iso`, `.wim`, `.img`, `.vhd(x)`, `.efi`)
works here too.

## Download

Get the latest version from **[Releases](https://github.com/DevPossible/FlashPossible/releases/latest)**.

| System | Direct download |
|--------|-----------------|
| Windows 10 or 11, 64-bit | [FlashPossible-Windows-x64.msi](https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-Windows-x64.msi) |
| Ubuntu 24.04+, Debian 13+ | [FlashPossible-Debian-amd64.deb](https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-Debian-amd64.deb) |
| Fedora and other RPM distributions with GTK 4 and WebKitGTK 6.0 | [FlashPossible-Fedora-x86_64.rpm](https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-Fedora-x86_64.rpm) |

## Install on Windows

Download the MSI above and double-click it, or paste this into PowerShell. It
checks DevPossible's signature before starting the installer.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'   # much faster download
    $msi = "$env:TEMP\FlashPossible-Windows-x64.msi"
    Invoke-WebRequest https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-Windows-x64.msi -OutFile $msi -UseBasicParsing
    $signature = Get-AuthenticodeSignature $msi
    if ($signature.Status -ne 'Valid' -or $signature.SignerCertificate.Subject -notlike '*DevPossible*') {
        throw 'The installer is not signed by DevPossible.'
    }
    Start-Process msiexec.exe -ArgumentList '/i', "`"$msi`"" -Wait
}
```

The app draws its window with Microsoft's WebView2 runtime, which Windows 11
includes. If it is missing, the installer fetches it, which needs an internet
connection. To install without any prompts, run this from an administrator
terminal, in the folder with the MSI:

```powershell
msiexec /i FlashPossible-Windows-x64.msi /qn
```

**Update** from inside the app: when a newer version is out, an **Update** button
appears at the top. **Uninstall** from *Settings > Apps > Installed apps*.

## Install on Linux

Ubuntu and Debian:

```bash
wget -O FlashPossible-Debian-amd64.deb https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-Debian-amd64.deb &&
sudo apt install ./FlashPossible-Debian-amd64.deb
```

Fedora:

```bash
curl -fLO https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-Fedora-x86_64.rpm &&
sudo dnf install ./FlashPossible-Fedora-x86_64.rpm
```

Then start **FlashPossible** from your applications menu, or run `flashpossible`.
**Update** from inside the app: when a newer version is out, an **Update** button
appears at the top. It checks that DevPossible signed the package and installs
it, asking for your password. Versions 1.0.3 and earlier can't do this yet, so
update those by running the command above again. **Uninstall** with
`sudo apt remove flashpossible` or `sudo dnf remove flashpossible`.

Writing a drive needs administrator rights, requested through polkit
(`pkexec`). Run FlashPossible as your normal user, not with `sudo`.

## Check a download

Optional. Each release includes
[SHA256SUMS](https://github.com/DevPossible/FlashPossible/releases/latest/download/SHA256SUMS). On Linux, in the folder with your download:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows, compare this with the line for your file:

```powershell
Get-FileHash .\FlashPossible-Windows-x64.msi -Algorithm SHA256
```

The Linux packages are also GPG-signed. Get
[FlashPossible-signing-key.asc](https://github.com/DevPossible/FlashPossible/releases/latest/download/FlashPossible-signing-key.asc)
into the same folder, then:

```bash
# Fedora
sudo rpm --import FlashPossible-signing-key.asc
rpm -K FlashPossible-Fedora-x86_64.rpm

# Ubuntu and Debian
gpg --import FlashPossible-signing-key.asc
mkdir check && cd check && ar x ../FlashPossible-Debian-amd64.deb
cat debian-binary control.tar.* data.tar.* | gpg --verify _gpgorigin -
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

The [user guide](https://github.com/DevPossible/FlashPossible/wiki) covers every
feature; the **?** button in the app's title bar opens it. For anything else,
email support@devpossible.com. Never send or post your license key.

## License

FlashPossible is proprietary software; see [LICENSE](LICENSE). This repository
holds downloads only. Third-party components keep their own licenses, which are
shown in the app under Settings, together with the source code of the MPL-2.0
components.

FlashPossible is not affiliated with or endorsed by Ventoy.
