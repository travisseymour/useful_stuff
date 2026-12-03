# Linux Setup and Useful Apps for Ubuntu/Debian Distros
---

## Install uv tool installer and Python manager

> Everyone needs this! It's how I manage Python and Various Apps

1. Download & run installer

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# Ensure uv is on PATH for this session
export PATH="$HOME/.local/bin:$PATH"
```

2. **IF** you want to install and run the remaining installs automatically (optional)

```bash
uv tool install 'git+https://github.com/travisseymour/mylinux_install.git'
```

## Enable Host-Client Interopt When Running In VM

```bash
case "$(systemd-detect-virt --vm)" in
  kvm|qemu)
    sudo apt install nala -y
    sudo nala update
    sudo nala install -y spice-vdagent qemu-guest-agent spice-webdavd
    sudo systemctl start qemu-guest-agent || true
    ;;
esac
```

## Install nala

> this is a frontend for apt.

```bash
sudo apt install nala -y
```

## Update System

> Run this anytime you want to fully update your system from the terminal.

1. go to terminal and do this

```bash
sudo nala upgrade -y && sudo nala autoremove -y && flatpak update -y
```

## Install Multimedia Support

```bash
if grep -qi "linuxmint" /etc/os-release 2>/dev/null; then
  sudo nala install -y mint-meta-codecs
fi
sudo nala install -y libavcodec-extra vlc
```

## Improve Battery & Power Management (Laptops Only)

> Battery management tools are only useful on laptops. This checks for battery presence first.

- Check if system has a battery (indicates laptop)
```bash
if ls /sys/class/power_supply/BAT* >/dev/null 2>&1; then
  echo "✓ Battery detected - this is a laptop."
  echo "You can proceed with one of the approaches below."
else
  echo "✗ No battery detected - this is a desktop."
  echo "Battery management tools are not needed. Skip this section."
fi
# item: Approach 1 - Install TLP (simpler, focuses on battery life)
# note: Only run this if battery was detected above
# bash:
# if ls /sys/class/power_supply/BAT* >/dev/null 2>&1; then
#   sudo nala install -y tlp tlp-rdw
#   sudo systemctl enable --now tlp
#   echo "TLP installed and enabled."
# else
#   echo "Skipping - no battery detected."
# fi
```

- Approach 2 - Install auto-cpufreq (manages both battery and CPU power)
> Only run this if battery was detected AND you want auto-cpufreq instead of TLP

```bash
if ls /sys/class/power_supply/BAT* >/dev/null 2>&1; then
  # Uninstall tlp if present
  sudo nala autoremove -y tlp 2>/dev/null || true
  # Install auto-cpufreq
  git clone https://github.com/AdnanHodzic/auto-cpufreq.git
  cd auto-cpufreq && sudo ./auto-cpufreq-installer
  echo "auto-cpufreq installed."
else
  echo "Skipping - no battery detected."
fi
```

## Preparation for Virtualization

- install virtualization system (optional)
```bash
sudo nala install -y qemu-system-x86 libvirt-daemon-system virt-manager
sudo usermod -aG libvirt,kvm $USER
```

> Now log out and back in to set virtualization group membership

## Install Microsoft fonts

- Install MS fonts, many applications and previous documents may rely on these.
```bash
echo "ttf-mscorefonts-installer msttcorefonts/accepted-mscorefonts-eula select true" | sudo debconf-set-selections
sudo DEBIAN_FRONTEND=noninteractive nala install -y ttf-mscorefonts-installer
sudo fc-cache -f -v
```

## Enable Firewall

> Already installed on Linux Mint. UFW (Uncomplicated Firewall) provides simple, effective protection.

- Install GUFW (graphical frontend) if desired
```bash
sudo nala install -y gufw
```

- Set secure default policies (deny incoming, allow outgoing)
```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

- (Optional) Enable logging for troubleshooting
```bash
sudo ufw logging on
```

- (Optional) Allow SSH with rate limiting to prevent brute force attacks
> Only enable this if you need SSH access to this machine

```bash
sudo ufw limit 22/tcp
```

- (Optional) Allow SMB file sharing - **LOCAL NETWORK ONLY**
> Automatically detects your local subnet from the routing table

```bash
SUBNET=$(ip route | awk '/proto kernel/ && !/docker|br-/ {print $1; exit}')
echo "Detected subnet: $SUBNET"
sudo ufw allow from "$SUBNET" to any port 445 proto tcp
sudo ufw allow from "$SUBNET" to any port 139 proto tcp
sudo ufw allow from "$SUBNET" to any port 137,138 proto udp
```

- (Optional) Allow CUPS printer sharing - **LOCAL NETWORK ONLY**
```bash
SUBNET=$(ip route | awk '/proto kernel/ && !/docker|br-/ {print $1; exit}')
sudo ufw allow from "$SUBNET" to any port 631
```

- Enable the firewall
```bash
sudo ufw enable
```

- Verify firewall status and rules
```bash
sudo ufw status numbered
```

## Enable TRIM (SSDs Only)

> TRIM only applies to SSDs. This section checks if you have SSDs before enabling.

- Check if you have any SSDs (rota=0 means SSD, rota=1 means HDD)
```bash
lsblk -d -o name,rota
```

- Enable TRIM automatically (only if SSDs are detected)
```bash
# Check if any SSDs exist (rota=0)
if lsblk -d -o rota | grep -q '^0$'; then
  echo "SSDs detected. Checking TRIM status..."
  if systemctl is-enabled fstrim.timer >/dev/null 2>&1; then
    echo "TRIM is already enabled."
  else
    echo "Enabling TRIM for SSDs..."
    sudo systemctl enable --now fstrim.timer
    echo "TRIM enabled successfully."
  fi
else
  echo "No SSDs detected. TRIM is not needed (you have only HDDs)."
fi
```

## Install Rust

- Install rustup + stable toolchain
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
# Install some handy Rust components
rustup component add rustfmt clippy
```

## Install Many Important System Tools

> Includes things like access to exfat and ntfs, compatability with 7zip, java runtime, linux headers, and others.

- Common Stuff
```bash
sudo nala install -y btop exfatprogs libu2f-udev samba-common-bin default-jre curl wget unrar git unzip ntfs-3g p7zip-full
```

- Install fastfetch, but fallback to neofetch (older, arrested development) if fastfetch is not available.
```bash
sudo nala install -y fastfetch || sudo nala install -y neofetch
```

## Install Essential Development Tools

> For developers. Includes C/C++ compilers, Java SDK, Python headers, and common build libraries.

```bash
sudo nala install -y libxml2-dev libxslt1-dev build-essential python3-dev pkg-config libssl-dev clang default-jdk
```

## Install Dropbox

> Auto-detects your desktop environment and installs the appropriate Dropbox file manager integration.

- Auto-detect desktop and install appropriate Dropbox integration
```bash
# Detect desktop environment
DESKTOP=$(echo $XDG_CURRENT_DESKTOP | tr '[:upper:]' '[:lower:]')
if [[ "$DESKTOP" == *"cinnamon"* ]] || pgrep -x "nemo" > /dev/null; then
  echo "Detected Cinnamon/Nemo - installing nemo-dropbox"
  sudo nala install -y nemo-dropbox
elif [[ "$DESKTOP" == *"gnome"* ]] || pgrep -x "nautilus" > /dev/null; then
  echo "Detected GNOME/Nautilus - installing nautilus-dropbox"
  sudo nala install -y nautilus-dropbox
elif [[ "$DESKTOP" == *"mate"* ]] || pgrep -x "caja" > /dev/null; then
  echo "Detected MATE/Caja - installing caja-dropbox"
  sudo nala install -y caja-dropbox
elif [[ "$DESKTOP" == *"xfce"* ]] || pgrep -x "thunar" > /dev/null; then
  echo "Detected Xfce/Thunar - installing thunar-dropbox-plugin"
  sudo nala install -y thunar-dropbox-plugin
elif [[ "$DESKTOP" == *"cosmic"* ]]; then
  echo "Detected COSMIC Desktop - installing standalone Dropbox"
  cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
  ~/.dropbox-dist/dropboxd &
  echo "Dropbox daemon started. It will appear in your system tray."
else
  echo "Could not detect desktop environment. Install manually:"
  echo "  Cinnamon/Nemo: sudo nala install -y nemo-dropbox"
  echo "  GNOME/Nautilus: sudo nala install -y nautilus-dropbox"
  echo "  MATE/Caja: sudo nala install -y caja-dropbox"
  echo "  Xfce/Thunar: sudo nala install -y thunar-dropbox-plugin"
fi
```

## Install ffmpeg

> Command-line toolkit for converting, recording, and streaming audio/video in virtually any format.

```bash
sudo nala install -y ffmpeg libavcodec-extra ffmpegthumbnailer
```

## Enable Flatpak & Flathub

> Ensures Flatpak is installed and the Flathub repo is enabled (Mint usually has this already).

```bash
sudo nala update
sudo nala install -y flatpak
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

## Install the NPM package

> Allows management of software built using Node.

```bash
# add NodeSource repo for Node.js LTS
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo nala install -y nodejs
node -v
npm -v
```

## Deno - the modern way to support javascript!

- Install:
```bash
curl -fsSL https://deno.land/install.sh | sh -s -- -y
```

## Install better commandline search (fd-find)

- Installation:
```bash
sudo nala install -y fd-find
```

- to find files with "deploy" (any casing) in the name that ends with ".sh", use this: (optional)
```bash
fdfind -i "deply.*\.sh$" ~
```

## On Linux Mint (Cinnamon) Add Power Options To Login Screen

> Cinnamon-specific. Checks if you're running Cinnamon first.

- Check if running Cinnamon desktop
```bash
DESKTOP=$(echo $XDG_CURRENT_DESKTOP | tr '[:upper:]' '[:lower:]')
if [[ "$DESKTOP" == *"cinnamon"* ]] || pgrep -x "cinnamon" > /dev/null; then
  echo "✓ Cinnamon detected. Proceeding with power menu configuration."
  echo "Note: Check if the power menu is already visible in the login screen."
  echo "If it's already there, you can skip the manual configuration below."
else
  echo "✗ Cinnamon not detected. This configuration is only for Cinnamon desktop."
  echo "Skipping this section."
fi
```

- Open `/etc/lightdm/lightdm.conf` (create it if missing):
```bash
# Only proceed if Cinnamon is running
DESKTOP=$(echo $XDG_CURRENT_DESKTOP | tr '[:upper:]' '[:lower:]')
if [[ "$DESKTOP" == *"cinnamon"* ]] || pgrep -x "cinnamon" > /dev/null; then
  sudo nano /etc/lightdm/lightdm.conf
fi
```

- Ensure the following lines exist:
```bash
# Only proceed if Cinnamon is running
DESKTOP=$(echo $XDG_CURRENT_DESKTOP | tr '[:upper:]' '[:lower:]')
if [[ "$DESKTOP" == *"cinnamon"* ]] || pgrep -x "cinnamon" > /dev/null; then
  cat << 'EOF'
[Seat:*]
session-cleanup-script=/usr/bin/systemctl suspend
greeter-show-power=true
EOF
fi
```

- Save and reboot.

## RipGrep: file content search

> ripgrep-all (rga command) will search everything, including ms office files!

- Install
```bash
sudo nala install -y ripgrep
sudo nala install -y ripgrep-all
```

- Usage (optional)
```bash
rg -l "pygame" --type py
rga -l "Amnesia" ~/Dropbox/classes
rga -l "Amnesia" --glob "*.docx" ~/Dropbox/classes
```

## share your android screen on linux

- First Enable debug mode on phone
```bash
# 1. Go to Settings-About Phone/Device
# 2. Tap Build Number 7 times to unlock Developer Options
# 3. Go to Settings-Ssystem-Developer Options and ENABLE USB Debugging
# 4. For safety, disable this when not needed
```

- Install scrcpy
```bash
sudo nala update && sudo nala install -y scrcpy
```

- To Run (optional)
```bash
scrcpy
# to record session:
scrcpy --record session.mp4
```

- For wireless mode (⚠️ Use on trusted networks only!) (optional)
```bash
# First, connect via USB and enable TCP/IP mode
adb tcpip 5555
# Find your Android device's IP address (go to Settings > Wi-Fi > Tap your network > IP Address).
# Disconnect USB, then type:
adb connect YOUR_PHONE_IP:5555  # Replace YOUR_PHONE_IP (e.g., 192.168.1.100:5555)
```

- Now run `scrcpy` in the terminal (optional)
```bash
scrcpy
```

- When done, disable wireless debugging for security (optional)
```bash
adb disconnect
# Or disable USB debugging entirely on your phone
```

## xscreensaver

```bash
sudo nala install -y xscreensaver xscreensaver-data xscreensaver-data-extra xscreensaver-gl xscreensaver-gl-extra
```

## Make Sure RClone is the latest version!

> this is important for some of my backup scripts to the home nas

```bash
curl https://rclone.org/install.sh | sudo bash
```

## Add Active Window Highlight To Cinnamon Desktop

> Cinnamon-specific. Checks if you're running Cinnamon first.

- Check if running Cinnamon desktop
```bash
DESKTOP=$(echo $XDG_CURRENT_DESKTOP | tr '[:upper:]' '[:lower:]')
if [[ "$DESKTOP" == *"cinnamon"* ]] || pgrep -x "cinnamon" > /dev/null; then
  echo "✓ Cinnamon detected. Proceeding with Active Window Highlight installation."
else
  echo "✗ Cinnamon not detected. This extension is only for Cinnamon desktop."
  echo "Skipping this section."
fi
```

- Clone and install the extension (only if Cinnamon is running)
```bash
# Only proceed if Cinnamon is running
DESKTOP=$(echo $XDG_CURRENT_DESKTOP | tr '[:upper:]' '[:lower:]')
if [[ "$DESKTOP" == *"cinnamon"* ]] || pgrep -x "cinnamon" > /dev/null; then
  git clone https://github.com/ClaudiuSchuster/cinnamon-active-window-highlight.git
  cd cinnamon-active-window-highlight
  ./install.sh
  echo "Installation complete!"
fi
```

> After install, then disable and re-enable Active Window Highlight in System Settings → Extensions.

## MKV Tools

```bash
sudo nala install -y mkvtoolnix
```

## MediaInfo

```bash
sudo nala install -y mediainfo
```

## Setup Blu-Ray Disc Reading with VLC

- 1. Install VLC and Blu-ray decryption libraries
```bash
sudo nala update
sudo nala install -y vlc libaacs0 libbdplus0 libbluray-bdj
```

- 2. Set up the AACS config directory
```bash
mkdir -p ~/.config/aacs
cd ~/.config/aacs
```

- 3. Download the community keydb (comes as a zip, despite the .cfg-style URL)
```bash
wget "http://fvonline-db.bplaced.net/fv_download.php?lang=eng" -O KEYDB.zip
```

- 4. Unzip and rename to the exact filename libaacs expects
```bash
unzip -o KEYDB.zip
mv -f keydb.cfg KEYDB.cfg 2>/dev/null   # only renames if it extracted lowercase; harmless if not
```

- 5. Sanity check — should show plain-text key entries, not binary/HTML
```bash
head -5 KEYDB.cfg
```

- 6. Test playback (adjust path/disc name) (optional)
```bash
vlc bluray:///media/[USER]/"[Disc Name Here]"
```

## nvtop for monitoring nvidia graphics cards during llm jobs

```bash
sudo nala install -y nvtop
```

## GDU (**FAST** Go Disk Usage Analyzer)

> Installs from GitHub binary (PPA doesn't support all Ubuntu versions/derivatives).

```bash
curl -L https://github.com/dundee/gdu/releases/latest/download/gdu_linux_amd64.tgz | tar xz
sudo mv gdu_linux_amd64 /usr/local/bin/gdu
echo "GDU installed to /usr/local/bin/gdu"
gdu --version
```

## Gear Lever - Way to manage appimage apps

```bash
flatpak install --user -y flathub it.mijorus.gearlever
```

## Live Scribe (Online Speech To Text Widget)

```bash
flatpak install --user -y flathub net.sapples.LiveCaptions
```

## Easy Effects

> Apply audio effect IN REAL TIME to audio as you produce it!!

```bash
flatpak install --user -y flathub com.github.wwmm.easyeffects
```

## XnView MP3

> Allows batch actions (including rotate) on images

```bash
flatpak install --user -y flathub com.xnview.XnViewMP
```

## Darktable

> Photography workflow application and RAW developer for processing and managing digital images.

```bash
sudo nala install -y darktable
```

## Handbrake

> Open-source video transcoder for converting video formats and ripping DVDs/Blu-rays.

```bash
sudo nala install -y handbrake
```

## Mission Center

> System monitoring app similar to Windows Task Manager, showing CPU, memory, disk, network, and GPU usage.

```bash
flatpak install --user -y flathub io.missioncenter.MissionCenter
```

## Anki

> Flashcard App

```bash
flatpak install --user -y flathub net.ankiweb.Anki
```

## ShortWave Radio Client

> Shortwave is a modern looking open source Internet Radio player for Linux desktop

```bash
flatpak install --user -y flathub de.haeckerfelix.Shortwave
```

## Asunder CD Ripper

> Supportes WAV, FLAC, OGG, MP3 AND ACC

```bash
sudo nala install -y asunder
```

## PDF Arranger

> Lightweight tool to merge, split, rotate, crop, and reorder PDF pages.

```bash
sudo nala install -y pdfarranger
```

## Stimulator

> Tool that keeps your system “awake” by temporarily preventing screen dimming and sleep.

```bash
flatpak install --user -y flathub io.github.sigmasd.stimulator
```

## Pika Backup

> User data backup solution

```bash
flatpak install --user -y flathub org.gnome.World.PikaBackup
```

## PicoCrypt

> Free, open-source disk-encryption tool. It encrypts data on the fly so files are readable only after you unlock them, and they appear as a normal mounted drive while in use.

- Install
```bash
flatpak install --user -y flathub io.github.picocrypt.Picocrypt
```

## SpeechNote

> A lightweight note-taking app with built-in speech recognition (voice-to-text) **and** (text-to-speech).

- install SpeechNote
```bash
flatpak install --user -y flathub net.mkiol.SpeechNote
```

- install support for AMD (auto-detected) (optional)
```bash
if lspci | grep -i 'vga\|3d\|display' | grep -qi 'amd\|ati\|radeon'; then
  echo "AMD GPU detected, installing SpeechNote AMD addon..."
  flatpak install --user -y net.mkiol.SpeechNote.Addon.amd
else
  echo "No AMD GPU detected, skipping AMD addon."
fi
```

## Elisa Music Player

> KDE's clean, modern music player and library manager for local audio collections.

```bash
sudo nala install -y elisa
```

## Audacity

> Popular open-source audio recorder and multitrack editor.

```bash
sudo nala install -y audacity
```

## BleachBit

> System cleaner that frees disk space and removes traces.

```bash
sudo nala install -y bleachbit
```

## Boxy SVG

> User-friendly SVG vector editor optimized for UI/web graphics.

```bash
flatpak install --user -y flathub com.boxy\_svg.BoxySVG
```

## Brasero Disc Burner

> Simple CD/DVD burning application for creating data and audio discs.

```bash
sudo nala install -y brasero
```

## draw\.io / diagrams.net

> Full-featured diagramming tool for flowcharts, UML, mind maps, and more.

```bash
flatpak install --user -y flathub com.jgraph.drawio.desktop
```

## EasyTAG

> Audio tag editor that quickly fixes and organizes music metadata.

```bash
sudo nala install -y easytag
```

## Eyedropper

> Handy color picker for grabbing and managing colors from your screen.

```bash
flatpak install --user -y flathub com.github.finefindus.eyedropper
```

## Filelight

> Sunburst-style disk usage viewer to find large folders and files fast.

```bash
sudo nala install -y filelight
```

## Fluent Reader

> Modern, cross-platform RSS reader with a clean, distraction-free UI.

```bash
flatpak install --user -y flathub me.hyliu.fluentreader
```

## Flatseal

> GUI to review and adjust Flatpak app permissions per application.

```bash
flatpak install --user -y flathub com.github.tchx84.Flatseal
```

## GIMP

> Powerful raster graphics editor for photo retouching and image creation.

```bash
# sudo nala install -y gimp
flatpak install --user -y flathub org.gimp.GIMP
```

## GPU Screen Recorder

> Low-overhead screen recorder leveraging GPU encoders for high performance.

```bash
flatpak install --user -y flathub com.dec05eba.gpu\_screen\_recorder
```

## GPU Viewer

> Shows detailed OpenGL/Vulkan/Mesa/driver information for your system.

```bash
flatpak install --user -y flathub io.github.arunsivaramanneo.GPUViewer
```

## Inkscape

> Professional-grade vector graphics editor ideal for logos and illustrations.

```bash
sudo nala install -y inkscape
```

## JASP (Statistics)

> Easy-to-use statistical analysis suite with APA-style outputs and plots.

```bash
flatpak install --user -y flathub org.jaspstats.JASP
```

## Jamovi (Statistics)

> Free, open-source statistical spreadsheet and analysis suite (SPSS-like) with R-based add-ons; the official Linux build is distributed via Flathub.

```bash
flatpak install --user -y flathub org.jamovi.jamovi
```

## K3b Disc Burner

> Feature-rich disc authoring tool for CDs, DVDs, and Blu-ray.

```bash
sudo nala install -y k3b
```

## Kooha

> Minimal screen recording app with a simple, elegant GNOME-style UI.

```bash
flatpak install --user -y flathub io.github.seadve.Kooha
```

## LocalSend

> Share files securely over your local network without the internet or cloud.

```bash
flatpak install --user -y flathub org.localsend.localsend\_app
```

## OnionShare

> Share files, host websites, and chat securely over Tor.

```bash
flatpak install --user -y flathub org.onionshare.OnionShare
```

## LosslessCut

> Ultra-fast lossless video/audio trimming, splitting, and merging.

```bash
flatpak install --user -y flathub no.mifi.losslesscut
```

## MakeMKV

> Rips DVDs/Blu-rays to high-quality MKV files while preserving most metadata.

- Add the MakeMKV beta PPA and install
```bash
sudo add-apt-repository -y ppa\:heyarje/makemkv-beta
sudo nala update
sudo nala install -y makemkv-oss makemkv-bin
```

## Meld (Diff/Merge)

> Visual diff and merge tool for comparing files and directories.

```bash
sudo nala install -y meld
```

## Mullvad Browser

> Privacy-focused web browser with anti-tracking and fingerprinting defenses. It may not run unless there is an active VPN!

```bash
flatpak install --user -y flathub net.mullvad.MullvadBrowser
```

## MuseScore

> Full music notation editor and playback tool for composers and students.

```bash
flatpak install --user -y flathub org.musescore.MuseScore
```

## MusicBrainz Picard

> Tag your music files using the MusicBrainz database with acoustic fingerprints.

```bash
sudo nala install -y picard
```

## ONLYOFFICE Desktop Editors

> Full office suite for text documents, spreadsheets, and presentations.

- Install (assuming you don't want to just go with the artcraft apps) (optional)
```bash
flatpak install --user -y flathub org.onlyoffice.desktopeditors
```

## Peruse

> Comic book reader supporting CBZ/CBR/PDF with a library view.

```bash
flatpak install --user -y flathub org.kde.peruse
```

## Transmission

> Lightweight, reliable BitTorrent client with a clean interface. <span style="color:orange;">This is already installed on Linux Mint</span>

```bash
sudo nala install -y transmission-gtk
```

## VLC

> Swiss-army-knife media player with wide codec support and streaming tools.

```bash
sudo nala install -y vlc
```

## Zotero

> Reference manager for collecting, organizing, citing, and sharing research.

```bash
flatpak install --user -y flathub org.zotero.Zotero
```

## QuickGUI

> Simple GUI for creating and running virtual machines using Quickemu.

> Tries PPA first (Ubuntu/Mint), falls back to GitHub .deb (Pop!_OS, etc.)

> Check [quickgui releases](https://github.com/quickemu-project/quickgui/releases) for latest version

```bash
# Try PPA method first (works on Ubuntu/Mint)
if sudo add-apt-repository -y ppa:flexiondotorg/quickemu 2>/dev/null && \
   sudo nala update && \
   sudo nala install -y quickgui; then
  echo "QuickGUI installed via PPA."
else
  echo "PPA failed, falling back to GitHub .deb..."
  # Remove failed PPA if it was added
  sudo add-apt-repository -y --remove ppa:flexiondotorg/quickemu 2>/dev/null || true
  # Download and install from GitHub
  mkdir -p ~/tmp_installs && cd ~/tmp_installs
  wget https://github.com/quickemu-project/quickgui/releases/download/v1.2.9/quickgui_1.2.9-1_amd64.deb
  sudo nala install -y ./quickgui_1.2.9-1_amd64.deb
  echo "QuickGUI installed via GitHub .deb."
fi
```

## Sublime Text 3 (not v4)

> Fast, extensible text editor with powerful search, multi-cursor, and plugins.

> ⚠️ I only have lic for v3, so this approach forces v3. If you want the latest, look in the app store.

- <span style="color:orange;">Optional</span> remove any Sublime apt repo you might have added earlier
```bash
sudo rm -f /etc/apt/sources.list.d/sublime-text.list /etc/apt/sources.list.d/sublime-text.sources
sudo rm -f /etc/apt/keyrings/sublimehq-pub.asc /usr/share/keyrings/sublimehq-archive.gpg
sudo apt update -y
```

- Download Sublime Text 3 (Build 3211) .deb
```bash
mkdir -p ~/tmp_installs && cd ~/tmp_installs
wget -O sublime-text_3211_amd64.deb "https://download.sublimetext.com/sublime-text_build-3211_amd64.deb"
```

- Install it
```bash
sudo nala install -y ./sublime-text_3211_amd64.deb
```

- Hold the package so apt won’t upgrade it to ST4
```bash
sudo apt-mark hold sublime-text
apt-mark showhold
```

## Zoom

> Video conferencing client with screen sharing and breakout rooms.

```bash
flatpak install --user -y flathub us.zoom.Zoom
```

## SimpleScreenRecorder

> Feature-rich screen recorder with live preview and fine-grained control.

```bash
sudo nala install -y simplescreenrecorder
```

## KDiskMark

> Cross-platform disk benchmarking utility inspired by CrystalDiskMark.

```bash
sudo nala install -y kdiskmark
```

## AppImage Pool

> Browse, download, and manage AppImages from a convenient catalog.

```bash
flatpak install --user -y flathub io.github.prateekmedia.appimagepool
```

## OBS Studio

> Free, open-source live streaming and screen recording app with scenes/sources and hardware encoding (NVENC/VAAPI) when drivers are installed.

- Uses the official OBS PPA for newer versions, even on older distros
```bash
sudo add-apt-repository -y ppa:obsproject/obs-studio
sudo nala update
sudo nala install -y obs-studio
```

- Enable Virtual Camera (so OBS appears as a webcam) (optional)
```bash
sudo nala install -y v4l2loopback-dkms
sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="OBS Virtual Camera" exclusive_caps=1
```

## HydraPaper

> Manage desktop wallpaper(s), including multimonitor and lock screen.

```bash
flatpak install --user -y flathub org.gabmus.hydrapaper
```

## Travis Apps

```bash
uv tool install git+https://github.com/travisseymour/epicpy.git
uv tool install git+https://github.com/travisseymour/pixelbox.git
uv tool install git+https://github.com/travisseymour/gemsedit.git
uv tool install git+https://github.com/travisseymour/gemsrun.git
uv tool install git+https://github.com/travisseymour/flattool.git
uv tool install git+https://github.com/travisseymour/travsearch.git
uv tool install git+https://github.com/travisseymour/calc.git
uv tool install git+https://github.com/travisseymour/autoscore.git
uv tool install git+https://github.com/travisseymour/md2pdf.git
uv tool install git+https://github.com/travisseymour/pptxtool.git
uv tool install git+https://github.com/travisseymour/theone.git
```

## Mail Viewer

> Reads mail files without trying to be an email client!

```bash
flatpak install --user -y flathub io.github.alescdb.mailviewer
```

## Ente Auth

> End-to-end encrypted two-factor authentication app with cloud backup.

```bash
flatpak install --user -y flathub io.ente.auth
```

## Jellyfin Media Player

> Desktop client for Jellyfin media server with native playback and remote control.

```bash
flatpak install --user -y flathub com.github.iwalton3.jellyfin-media-player
```

## Discord

> Voice, video, and text chat platform for communities and gaming.

```bash
flatpak install --user -y flathub com.discordapp.Discord
```

## qBittorrent

> Lightweight, feature-rich BitTorrent client with built-in search and RSS support.

```bash
flatpak install --user -y flathub org.qbittorrent.qBittorrent
```

## QMidiPlayer

> MIDI file player and visualizer with SoundFont support.

```bash
flatpak install --user -y flathub org.chrisoft.qmidiplayer
```

## RetroArch

> All-in-one emulation frontend supporting dozens of game systems and advanced features.

```bash
flatpak install --user -y flathub org.libretro.RetroArch
```

## Shotcut

> Free, cross-platform video editor with professional features and wide format support.

```bash
flatpak install --user -y flathub org.shotcut.Shotcut
```

## ArtCraft Launcher

> Launcher for Craft creative applications. Installs and manages the Craft suite of apps.

> Check [craft-launcher releases](https://github.com/storytold/craft-launcher/releases) for latest version

```bash
mkdir -p ~/tmp_installs && cd ~/tmp_installs
wget https://github.com/storytold/craft-launcher/releases/download/v0.20.4/artcraft-launcher-0.20.4-linux-x86_64.flatpak
flatpak install --user -y ./artcraft-launcher-0.20.4-linux-x86_64.flatpak
# ========================================== NEWER ONS =================================
```

## Chromium Browser

> Open-source browser. Flatpak version is sandboxed and updates independently of system.

```bash
flatpak install --user -y flathub org.chromium.Chromium
```

## Thunderbird Email Client

> Full-featured email client. Uses apt for better system integration.

```bash
sudo nala install -y thunderbird
```

## VSCodium

> VS Code without Microsoft telemetry. Uses official VSCodium repo.

- Add the GPG key and repository
```bash
wget -qO - https://gitlab.com/paulcarroty/vscodium-deb-rpm-repo/raw/master/pub.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/vscodium-archive-keyring.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/vscodium-archive-keyring.gpg] https://download.vscodium.com/debs vscodium main" | sudo tee /etc/apt/sources.list.d/vscodium.list
```

- Install
```bash
sudo nala update && sudo nala install -y codium
```

## Docker CE

> Container runtime. Must use apt for kernel access. Works on Mint and Pop!_OS.

```bash
# Add Docker's official GPG key
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
# Get the upstream Ubuntu codename (works on Mint, Pop!_OS, etc.)
UBUNTU_CODENAME=$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
# Fallback: map known derivative codenames to Ubuntu codenames
case "$UBUNTU_CODENAME" in
  wilma|virginia|vera|vanessa) UBUNTU_CODENAME="jammy" ;;  # Mint 21.x -> Ubuntu 22.04
  faye) UBUNTU_CODENAME="noble" ;;                          # Mint 22.x -> Ubuntu 24.04
  "") UBUNTU_CODENAME="noble" ;;                            # Default fallback
esac
echo "Using Ubuntu codename: $UBUNTU_CODENAME"
# Add the Docker repo (amd64 only - Docker doesn't support i386)
echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $UBUNTU_CODENAME stable" | sudo tee /etc/apt/sources.list.d/docker.list
# Update and install (ignore i386 warnings if present)
sudo apt-get update
sudo nala install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
# Add user to docker group (requires logout/login)
sudo usermod -aG docker $USER
echo "Docker installed. Log out and back in to use docker without sudo."
```

## GitHub CLI (gh)

> Official GitHub command-line tool.

```bash
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list
sudo nala update && sudo nala install -y gh
```

## Graphviz

> Graph visualization tools (dot, neato, etc.) for creating diagrams from text.

```bash
sudo nala install -y graphviz
```

## Pandoc

> Universal document converter. Converts between markdown, docx, PDF, HTML, and many more.

```bash
sudo nala install -y pandoc
```

## Quarto

> Scientific publishing system for creating documents, websites, and books.

- Download and install latest Quarto
```bash
mkdir -p ~/tmp_installs && cd ~/tmp_installs
wget https://github.com/quarto-dev/quarto-cli/releases/download/v1.6.42/quarto-1.6.42-linux-amd64.deb
sudo nala install -y ./quarto-1.6.42-linux-amd64.deb
```

> Check [quarto releases](https://github.com/quarto-dev/quarto-cli/releases) for latest version

## R Programming Language

> Statistical computing and graphics environment.

```bash
sudo nala install -y r-base r-base-dev
```

## Hardinfo

> System information and benchmarking tool.

```bash
sudo DEBIAN_FRONTEND=noninteractive nala install -y hardinfo
```

## Piper (Gaming Mouse Config)

> Configure gaming mice (Logitech, etc.) via libratbag. Requires system access.

```bash
sudo nala install -y piper
```

## Timeshift

> System backup and restore tool. Creates snapshots for easy recovery.

```bash
sudo nala install -y timeshift
```

## ClamAV Antivirus

> Open-source antivirus scanner for Linux.

- Install ClamAV and freshclam (signature updater)
```bash
sudo nala install -y clamav clamav-daemon
```

- Update virus definitions
```bash
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam
```

## Nautilus file manager

- Install (warning: installs entire gnome de to support this!!!) (optional)
```bash
sudo DEBIAN_FRONTEND=noninteractive nala install -y nautilus
```

## File Manager Dropbox integration

> I think this only works with Nemo on mint, or nautilus elsewhere (so many other combos missing)

- Install dropbox integration
```bash
# Detect desktop environment and install appropriate integration
if command -v nemo &>/dev/null; then
  sudo nala install -y nemo-dropbox
elif command -v nautilus &>/dev/null; then
  sudo nala install -y nautilus-dropbox
else
  # Fallback: headless daemon
  cd ~ && wget -O - "https://www.dropbox.com/download?plat=lnx.x86_64" | tar xzf -
  echo "Run ~/.dropbox-dist/dropboxd to start and link"
fi
```

## VeraCrypt

> Create and manage encrypted volumes (LUKS, VeraCrypt containers, etc.).

> Check [VeraCrypt releases](https://github.com/veracrypt/VeraCrypt/releases) for latest version

```bash
# Determine Ubuntu base version for package selection
UBUNTU_CODENAME=$(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
case "$UBUNTU_CODENAME" in
  wilma|virginia|vera|vanessa|jammy) UBUNTU_VER="22.04" ;;
  faye|noble|*) UBUNTU_VER="24.04" ;;
esac
# Download and install VeraCrypt
mkdir -p ~/tmp_installs && cd ~/tmp_installs
wget "https://github.com/veracrypt/VeraCrypt/releases/download/VeraCrypt_1.26.14/veracrypt-1.26.14-Ubuntu-${UBUNTU_VER}-amd64.deb"
sudo nala install -y ./veracrypt-1.26.14-Ubuntu-${UBUNTU_VER}-amd64.deb
echo "VeraCrypt installed for Ubuntu ${UBUNTU_VER} base."
```

## ImageMagick

> Powerful CLI toolkit for image conversion, resizing, and manipulation.

```bash
sudo nala install -y imagemagick
```

## Peek

> Simple animated GIF/WebM/MP4 screen recorder with a minimal UI.

```bash
sudo nala install -y peek
```

## Puddletag

> Audio tag editor similar to Mp3tag for Windows.

```bash
flatpak install --user -y flathub net.puddletag.puddletag
```

## Shutter

> Feature-rich screenshot tool with annotation and editing capabilities.

```bash
sudo nala install -y shutter
```

## Whipper

> Accurate CD ripper using AccurateRip verification for bit-perfect copies.

```bash
sudo nala install -y whipper
```

## yt-dlp

> Download videos from YouTube and many other sites. Fork of youtube-dl with more features.

```bash
sudo nala install -y yt-dlp
```

## Kitty Terminal

> Fast, GPU-accelerated terminal emulator with ligature support and image rendering.

```bash
sudo nala install -y kitty
```

## Micro Text Editor

> Modern, intuitive terminal text editor. Easy to use like nano, powerful like vim.

```bash
sudo nala install -y micro
```

## Steam Gaming Platform

> Valve's gaming platform. Uses official repo for best compatibility.

- Enable i386 architecture and install Steam
```bash
sudo dpkg --add-architecture i386
sudo nala update
sudo nala install -y steam-installer
```

## Wine (Windows Compatibility)

> Run Windows applications on Linux.

- Enable i386 architecture and install Wine
```bash
sudo dpkg --add-architecture i386
sudo nala update
sudo nala install -y wine wine64 wine32
```

- Install Winetricks for easy configuration
```bash
sudo nala install -y winetricks
```

## Speedtest CLI

> Command-line internet speed test using Speedtest.net.

```bash
sudo nala install -y speedtest-cli
```

## WeasyPrint

> Modern HTML/CSS to PDF converter. Python-based alternative to wkhtmltopdf.

```bash
uv tool install weasyprint
```

## Pinta

> Simple image editor similar to Paint.NET. Good for quick edits and basic graphics.

```bash
flatpak install --user -y flathub com.github.PintaProject.Pinta
```

## PDF Tricks

> Simple PDF manipulation: compress, split, merge, convert images.

```bash
flatpak install --user -y flathub com.github.muriloventuroso.pdftricks
```

## Bottles

> Run Windows software easily with managed Wine prefixes. Great for games and apps.

```bash
flatpak install --user -y flathub com.usebottles.bottles
```

## Sticky Notes

> Simple sticky notes app for quick reminders on your desktop.

```bash
flatpak install --user -y flathub com.vixalien.sticky
```

## Clapgrep

> GUI grep tool for searching text in files with a friendly interface.

```bash
flatpak install --user -y flathub de.leopoldluley.Clapgrep
```

## DBeaver Community

> Universal database tool for PostgreSQL, MySQL, SQLite, and many more.

```bash
flatpak install --user -y flathub io.dbeaver.DBeaverCommunity
```

## AntiMicroX

> Map gamepad/joystick buttons to keyboard and mouse. Great for games without controller support.

```bash
flatpak install --user -y flathub io.github.antimicrox.antimicrox
```

## DOSBox Staging

> Modern DOS emulator for running classic DOS games and software.

```bash
flatpak install --user -y flathub io.github.dosbox-staging
```

## Warehouse

> GUI tool for managing Flatpak apps, remotes, and permissions.

```bash
flatpak install --user -y flathub io.github.flattool.Warehouse
```

## FontFinder

> Browse and install Google Fonts easily on your system.

```bash
flatpak install --user -y flathub io.github.mmstick.FontFinder
```

## ASCII Draw

> Create ASCII art and diagrams in a simple drawing interface.

```bash
flatpak install --user -y flathub io.github.nokse22.asciidraw
```

## Drum Machine

> Simple drum machine for creating beats and rhythm patterns.

```bash
flatpak install --user -y flathub io.github.revisto.drum-machine
```

## Webcamoid

> Full-featured webcam app with effects, recording, and virtual camera support.

```bash
flatpak install --user -y flathub io.github.webcamoid.Webcamoid
```

## Switcheroo (Image Converter)

> Batch convert images between formats with a simple drag-and-drop interface.

```bash
flatpak install --user -y flathub io.gitlab.adhami3310.Converter
```

## LibreWolf

> Privacy-focused Firefox fork with enhanced security and no telemetry.

```bash
flatpak install --user -y flathub io.gitlab.librewolf-community
```

## Upscaler

> AI-powered image upscaling using Real-ESRGAN for enlarging images without quality loss.

```bash
flatpak install --user -y flathub io.gitlab.theevilskeleton.Upscaler
```

## Gaupol

> Subtitle editor for text-based subtitle files (SRT, ASS, etc.).

```bash
flatpak install --user -y flathub io.otsaloma.gaupol
```

## VMPK (Virtual MIDI Piano Keyboard)

> Virtual piano keyboard for testing MIDI setups and playing software instruments.

```bash
flatpak install --user -y flathub net.sourceforge.VMPK
```

## dmidiplayer

> MIDI file player with soundfont support and visual piano roll.

```bash
flatpak install --user -y flathub net.sourceforge.dmidiplayer
```

## PDF Chain

> GUI for pdftk to merge, split, rotate, and manipulate PDF files.

```bash
flatpak install --user -y flathub net.sourceforge.pdfchain
```

## Denemo

> Music notation editor and LilyPond frontend for creating sheet music.

```bash
flatpak install --user -y flathub org.denemo.Denemo
```

## Frescobaldi

> LilyPond sheet music editor with live preview and syntax highlighting.

```bash
flatpak install --user -y flathub org.frescobaldi.Frescobaldi
```

## gThumb

> Image viewer and organizer with basic editing, batch operations, and slideshows.

```bash
flatpak install --user -y flathub org.gnome.gThumb
```

## Hydrogen

> Advanced drum machine and sequencer for creating drum patterns and songs.

```bash
flatpak install --user -y flathub org.hydrogenmusic.Hydrogen
```

## Subtitle Composer

> Advanced subtitle editor with waveform display and speech recognition support.

```bash
flatpak install --user -y flathub org.kde.subtitlecomposer
```

## pgAdmin 4

> PostgreSQL database administration and development platform.

```bash
flatpak install --user -y flathub org.pgadmin.pgadmin4
```

## Remmina

> Remote desktop client supporting RDP, VNC, SSH, and more protocols.

```bash
flatpak install --user -y flathub org.remmina.Remmina
```

## Signal Desktop

> End-to-end encrypted messaging app. Syncs with your phone.

```bash
flatpak install --user -y flathub org.signal.Signal
```

## PDF App for Viewing/Commenting/FormFilling/Signatures

> If none of the FOSS apps are good enough, consider <b>PDF Studio</b>

- Install PDF Viewer (Free)
```bash
mkdir -p ~/tmp_installs
cd ~/tmp_installs
wget https://download.qoppa.com/pdfstudioviewer/PDFStudioViewer_linux64.sh
chmod +x PDFStudioViewer_linux64.sh
./PDFStudioViewer_linux64.sh
# item: Install PDF Studio (**PAID**)
# bash:
# mkdir -p ~/tmp_installs
# cd ~/tmp_installs
# wget https://download.qoppa.com/pdfstudio/PDFStudio_linux64.sh
# chmod +x PDFStudioViewer_linux64.sh
# ./PDFStudioViewer_linux64.sh
```

## Setup NordVPN

- Install
```bash
sh <(wget -qO - https://downloads.nordcdn.com/apps/linux/install.sh) -n -p nordvpn-gui
```

- Setup user group
```bash
sudo groupadd nordvpn
sudo usermod -aG nordvpn $USER
```

> YOU NEED TO REBOOT HERE (at least log out and then back in)

- If you plan on using this with Tailscale, do this (optional)
```bash
nordvpn allowlist add subnet 100.64.0.0/10
```

- Login (optional)
```bash
nordvpn login
```

- connect (optional)
```bash
nordvpn connect
```

- Start gui (optional)
```bash
nordvpn-gui
```
