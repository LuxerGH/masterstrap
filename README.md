# ⚑ Masterstrap — Installation Guide (Linux)

> FFlag Manager for Roblox Sober

---

## Requirements

- Linux (any distro: Ubuntu, Fedora, Arch, etc.)
- Python **3.8** or newer
- [Sober](https://sober.vinegarhq.org/) — Roblox client for Linux
- `tkinter` Python module

---

## Step 1 — Install Python and tkinter

### Ubuntu / Debian / Linux Mint
```bash
sudo apt update
sudo apt install python3 python3-tk
```

### Fedora / RHEL
```bash
sudo dnf install python3 python3-tkinter
```

### Arch Linux / Manjaro
```bash
sudo pacman -S python tk
```

### openSUSE
```bash
sudo zypper install python3 python3-tk
```

---

## Step 2 — Download Masterstrap

Go to the **[latest release](https://github.com/LuxerGH/masterstrap/releases/tag/masterstrap)** page and download the ZIP archive from the **Assets** section.

Then extract it:

```bash
unzip masterstrap.zip
cd masterstrap
```

**Or clone with Git:**

```bash
git clone https://github.com/LuxerGH/masterstrap.git
cd masterstrap
```

---

## Step 3 — Run the App

```bash
python3 masterstrap.py
```

No additional pip packages needed — only Python's standard library is used.

---

## Step 4 — (Optional) Create a Desktop Shortcut

To launch Masterstrap from your app menu, create a `.desktop` entry:

```bash
cat > ~/.local/share/applications/masterstrap.desktop << EOF
[Desktop Entry]
Name=Masterstrap
Comment=FFlag Manager for Roblox Sober
Exec=python3 /path/to/masterstrap/masterstrap.py
Icon=/path/to/masterstrap/icon.png
Terminal=false
Type=Application
Categories=Game;Utility;
EOF
```

> ⚠️ Replace `/path/to/masterstrap/` with the actual folder where you extracted the files.

Refresh the app menu:
```bash
update-desktop-database ~/.local/share/applications/
```

---

## How it works

Masterstrap auto-detects your Sober config file on launch. It checks these paths in order:

| Sober install type | Config path |
|---|---|
| Flatpak (most common) | `~/.var/app/org.vinegarhq.Sober/data/sober/exe/ClientSettings/ClientAppSettings.json` |
| Native (local share) | `~/.local/share/sober/exe/ClientSettings/ClientAppSettings.json` |
| Native (config dir) | `~/.config/sober/exe/ClientSettings/ClientAppSettings.json` |

If the file doesn't exist yet, Masterstrap will **create it automatically** the first time you press **Save**.

> ⚠️ **Restart Sober after saving for your flags to take effect.**

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'tkinter'`**
→ Install `python3-tk` using your distro's package manager (see Step 1).

**App opens but no config file is detected**
→ Click **Browse…** and manually navigate to your `ClientAppSettings.json`.

**Not sure if Sober is installed (Flatpak)?**
```bash
flatpak list | grep Sober
```

---

## Updating

```bash
cd masterstrap
git pull
```

Or download the new ZIP from the [releases page](https://github.com/LuxerGH/masterstrap/releases) and replace the files.

---

## Links

- 🐙 GitHub: [github.com/LuxerGH/masterstrap](https://github.com/LuxerGH/masterstrap)
- 📦 Latest release: [releases/tag/masterstrap](https://github.com/LuxerGH/masterstrap/releases/tag/masterstrap)
- 🍷 Sober (Roblox for Linux): [sober.vinegarhq.org](https://sober.vinegarhq.org/)
