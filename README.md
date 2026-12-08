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

Paste this into PowerShell. It downloads the latest installer, checks its
checksum and DevPossible's signature, and starts it. Windows asks for
administrator approval.

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'   # much faster downloads
    [Net.ServicePointManager]::SecurityProtocol = [Net.ServicePointManager]::SecurityProtocol -bor [Net.SecurityProtocolType]::Tls12

    $release = Invoke-RestMethod 'https://api.github.com/repos/DevPossible/FlashPossible/releases/latest'
    $msi = $release.assets | Where-Object { $_.name -eq 'FlashPossible-Windows-x64.msi' }
    $sums = $release.assets | Where-Object { $_.name -eq 'SHA256SUMS' }
    $folder = Join-Path $env:TEMP "FlashPossible-$($release.tag_name)"
    New-Item -ItemType Directory -Force $folder | Out-Null
    $installer = Join-Path $folder $msi.name

    Write-Host "Downloading $($msi.name)..."
    Invoke-WebRequest $msi.browser_download_url -OutFile $installer -UseBasicParsing
    Invoke-WebRequest $sums.browser_download_url -OutFile "$folder\SHA256SUMS" -UseBasicParsing

    $line = Get-Content "$folder\SHA256SUMS" | Where-Object { $_.EndsWith($msi.name) }
    if (-not $line -or (Get-FileHash $installer -Algorithm SHA256).Hash -ne ($line -split ' ')[0]) {
        throw 'The download does not match its checksum.'
    }
    $signature = Get-AuthenticodeSignature $installer
    if ($signature.Status -ne 'Valid' -or $signature.SignerCertificate.Subject -notlike '*DevPossible*') {
        throw 'The installer is not signed by DevPossible.'
    }

    $setup = Start-Process msiexec.exe -ArgumentList '/i', "`"$installer`"" -Wait -PassThru
    if ($setup.ExitCode -notin 0, 3010) { throw "Setup did not finish (code $($setup.ExitCode))." }
    Write-Host 'Installed. Start FlashPossible from the Start menu.'
}
```

Or download `FlashPossible-Windows-x64.msi` from
[Releases](https://github.com/DevPossible/FlashPossible/releases/latest) and
double-click it.

The app draws its window with Microsoft's WebView2 runtime, which Windows 11
includes. If it is missing, the installer fetches it, which needs an internet
connection.

To install a downloaded MSI without any prompts, from an administrator terminal:

```powershell
msiexec /i FlashPossible-Windows-x64.msi /qn
```

**Update** from inside the app: when a newer version is out, an **Update** button
appears at the top. It downloads the installer, checks it is signed by
DevPossible, and installs it. Running the script again works too. **Uninstall** from *Settings > Apps > Installed apps*.

## Install on Linux

Paste this into a terminal. It picks the package for your system (`apt` or
`dnf`), checks its checksum and installs it, asking for your `sudo` password.
It needs `curl` (on Ubuntu: `sudo apt install curl`).

```bash
(
  set -eu
  if [ "$(uname -m)" != x86_64 ]; then
    echo "FlashPossible needs a 64-bit x86 computer." >&2; exit 1
  fi
  if command -v apt-get >/dev/null; then package='FlashPossible-Debian-amd64.deb'; manager=apt-get
  elif command -v dnf >/dev/null; then package='FlashPossible-Fedora-x86_64.rpm'; manager=dnf
  else echo "No apt or dnf found: there is no package for this system." >&2; exit 1
  fi

  release=$(curl -fsSL https://api.github.com/repos/DevPossible/FlashPossible/releases/latest)
  url=$(printf '%s' "$release" | grep -o "https://[^\"]*/$package" | head -n 1)
  folder=$(mktemp -d)
  chmod 755 "$folder"   # so apt can read the package
  cd "$folder"

  echo "Downloading ${url##*/}..."
  curl -fL --progress-bar -O "$url"
  curl -fsSL -O "${url%/*}/SHA256SUMS"
  sha256sum -c SHA256SUMS --ignore-missing

  sudo "$manager" install "./${url##*/}"
  echo "Installed. Start FlashPossible from your applications menu."
)
```

Or download the package from
[Releases](https://github.com/DevPossible/FlashPossible/releases/latest) and, in
that folder, run one of:

```bash
sudo apt install ./FlashPossible-Debian-amd64.deb    # Ubuntu and Debian
sudo dnf install ./FlashPossible-Fedora-x86_64.rpm    # Fedora
```

Both packages are GPG-signed. To check a download, get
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

Then start **FlashPossible** from your applications menu, or run `flashpossible`.
**Update** from inside the app: when a newer version is out, an **Update** button
appears at the top. It downloads the package, checks that DevPossible signed it
and installs it with `apt` or `dnf`, asking for your password. Versions 1.0.3 and earlier
can't do this yet, so update those by running the script again. **Uninstall** with
`sudo apt remove flashpossible` or `sudo dnf remove flashpossible`.

Writing a drive needs administrator rights, requested through polkit
(`pkexec`). Run FlashPossible as your normal user, not with `sudo`.

## Check a manual download

The scripts above do this for you. Each release includes `SHA256SUMS`. On Linux,
in the folder with your download:

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

On Windows, compare this with the line for your file:

```powershell
Get-FileHash .\FlashPossible-Windows-x64.msi -Algorithm SHA256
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
