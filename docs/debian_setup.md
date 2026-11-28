# Linux Setup and Useful Apps for Ubuntu/Debian Distros
---

## Install nala

> this is a frontend for apt.

```bash
sudo apt install nala -y
```

## Update System

> Run this anytime you want to fully update your system from the terminal.

1. go to terminal and do this

```bash
sudo nala update -y && sudo nala upgrade -y && sudo nala autoremove -y
```

## Install Multimedia Support

```bash
sudo nala install -y mint-meta-codecs
sudo nala install -y libavcodec-extra vlc
```

## Improve Battery & Power Management (Approach 1)

> ⚠️ Only do this if you're setting up a laptop

```bash
sudo nala install -y tlp tlp-rdw
sudo systemctl enable --now tlp
```

## Improve Battery & Power Management (Approach 2 - <span style="color:orange;">May manage both battery life and cpu power monitoring, unlike tlp, which foces on battery</span>)

> ⚠️ Only do this if you're setting up a laptop

- Uninstall tlp, if it's installed
```bash
sudo nala autoremove -y tlp
```

- Install auto-cpufreq
```bash
git clone https://github.com/AdnanHodzic/auto-cpufreq.git
cd auto-cpufreq && sudo ./auto-cpufreq-installer
```

## Install GNOME Customizations

> ⚠️ Only if you are using **GNOME** and your distro is missing this stuff.

1. Install `gnome-tweaks` and `gnome-shell-extension-manager`

```bash
sudo nala install -y gnome-tweaks gnome-shell-extension-manager
```

2. Restore Dock Features (only required on some distros)

- [Dash To Dock](https://extensions.gnome.org/)
- [Tray Icons](https://extensions.gnome.org/extension/615/appindicator-support)

## Install uv tool installer and Python manager

> Everyone needs this! It's how I manage Python and Various Apps

1. Download & run installer

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. Ensure uv is on PATH for this session

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Preparation for Virtualization

```bash
sudo nala install -y qemu-kvm libvirt-daemon-system virt-manager
sudo usermod -aG libvirt,kvm $USER
sudo nala install -y gnome-boxes
sudo nala install -y virtualbox
```

> Now log out and back in to set virtualization group membership

## Post Virtual Machine Install (GNOME-Boxes)

> Linux VMs

- After you install a linux distro as a guest VM, you may need to install the spice system to get proper integration and desktop resizing:
```bash
# Inside the Linux VM
sudo nala update -y
sudo nala install -y spice-vdagent qemu-guest-agent
reboot
```

- With Boxes, Cinnamon (e.g., Linux Mint) doesn't work properly with spice. So <span style="color:orange;">**BEFORE** running the above command</span>, switch to the _XFCE_ destkop.
```bash
sudo nala install -y mint-meta-xfce
```

> After running the above command: 1) Log out of Cinnamon, 2) Choose the Xfce desktop, 3) Log back in, 4) Run the above commands.

> Windows VMs...tba

## Install Microsoft fonts

- Install MS fonts, many applications and previous documents may rely on these.
```bash
sudo nala install -y ttf-mscorefonts-installer
```

- Refresh the font cache
```bash
sudo fc-cache -f -v
```

## Enable Firewall

> Already installed on Linux Mint

- Turn it ON (Home profile is fine)
```bash
sudo nala install -y gufw
gufw
```

- Allow SMB file sharing (adjust to your LAN as needed)
```bash
sudo ufw allow 445/tcp
```

## Enable TRIM

- First check if it is already running
```bash
systemctl status fstrim.timer
```

- If, the above step suggests TRIM is not enabled, do this:
```bash
sudo systemctl enable --now fstrim.timer
```

## Install GStreamer

- Core
```bash
sudo nala update -y && sudo nala install -y gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav
```

- Nice to Haves
```bash
sudo nala install -y gstreamer1.0-plugins-good gstreamer1.0-tools gstreamer1.0-gl
```

- Optional GPU Acceleration for <span style="color:orange;">AMD GPU</span>
```bash
sudo nala install -y mesa-va-drivers gstreamer1.0-vaapi vainfo
```

- Optional GPU Acceleration for <span style="color:orange;">INTEL/NVIDIA GPU</span>
> On Linux Mint -- You already have what you need! Otherwise:

```bash
sudo nala update -y
# Install/refresh the proprietary driver automatically
sudo ubuntu-drivers autoinstall
sudo reboot
```

## Install Text-To-Speech Voices

- eSpeak NG via Speech Dispatcher (classic & tiny but works everywhere)
```bash
sudo nala update -y
sudo nala install -y espeak-ng speech-dispatcher-espeak-ng
spd-say "Hello from e-Speak N.G. via Speech Dispatcher"
```

- RHVoice (higher-quality, lightweight voices)
```bash
sudo nala install -y rhvoice rhvoice-english speech-dispatcher-rhvoice
spd-say -o rhvoice -l en "Hello from R.H. Voice via Speech Dispatcher"
```

## Install Rust

- Install rustup + stable toolchain
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
```

- Install some handy Rust components
```bash
rustup component add rustfmt clippy
```

## Install Many Important System Tools

> Includes things like access to exfat and ntfs, compatability with 7zip, java sdk, linux headers, and others.

- Common Stuff
```bash
sudo nala install -y htop btop clang exfatprogs libu2f-udev samba-common-bin default-jdk curl wget unrar git unzip ntfs-3g p7zip-full
```

- Linux headers (then pick the right headers meta (Debian/LMDE vs Ubuntu/Mint))
```bash
# on Debian
if apt-cache show linux-headers-amd64 >/dev/null 2>&1; then
  sudo nala install -y linux-headers-amd64
# on Ubuntu/Mint
elif apt-cache show linux-headers-generic >/dev/null 2>&1; then
  sudo nala install -y linux-headers-generic
fi
```

- Install fastfetch, but fallback to neofetch (older, arrested development) if fastfetch is not available.
```bash
sudo nala install -y fastfetch || sudo nala install -y neofetch
```

## Install Essential Development Tools

```bash
sudo nala install -y libxml2-dev libxslt1-dev build-essential python3-dev pkg-config libssl-dev
```

## Install Dropbox

> <span style="color:orange;">⚠️ Only download the one appropriate for your desktop file manager</span>. That usually depends on which desktop type you use. Installing the correct file-manager integration will automatically pull in and install the Dropbox daemon on first run.

- Cinnamon (Linux Mint's Deafult Desktop)
```bash
sudo nala install -y nemo-dropbox
```

- Nautilus (On GNOME Desktop)
```bash
sudo nala install -y nautilus-dropbox
```

- Caja (On MATE Desktop)
```bash
sudo nala install -y caja-dropbox
```

- Thunar (On Xfce Desktop)
```bash
sudo nala install -y thunar-dropbox-plugin
```

- Nemo (Mint)
```bash
sudo nala install -y nemo-dropbox
```

## Install ffmpeg

> Command-line toolkit for converting, recording, and streaming audio/video in virtually any format.

```bash
sudo nala install -y ffmpeg
sudo nala install -y libavcodec-extra
```

## Enable Flatpak & Flathub

> Ensures Flatpak is installed and the Flathub repo is enabled (Mint usually has this already).

```bash
sudo nala update -y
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

## Install better commandline search (fd-find)

- Installation:
```bash
sudo nala install -y fd-find
```

- to find files with "deploy" (any casing) in the name that ends with ".sh", use this:
```bash
fdfind -i "deply.*\.sh$" ~
```

## On Linux Mint (Cinnamon) Add Power Options To Login Screen

> It is possible that the power menu is already visible in the upper-right of your login screen. If so, then you don't need to do this.

- Open `/etc/lightdm/lightdm.conf` (create it if missing):
```bash
sudo nano /etc/lightdm/lightdm.conf
```

- Ensure the following lines exist:
```bash
[Seat:*]
session-cleanup-script=/usr/bin/systemctl suspend
greeter-show-power=true
```

- Save and reboot.

## Deno - the modern way to support javascript!

- Install:
```bash
curl -fsSL https://deno.land/install.sh | sh
```

## RipGrep: file content search

> ripgrep-all (rga command) will search everything, including ms office files!

- Install
```bash
sudo nala install -y RipGrep
sudo nala install -y ripgrep-all
```

> Usage

```bash
rg -l "pygame" --type py
rga -l "Amnesia" ~/Dropbox/classes
rga -l "Amnesia" --glob "*.docx" ~/Dropbox/classes
```

## RipGrep-All: file content search that include ms docs and other stuff

- Install
```bash
cargo install ripgrep_all
```

> Usage

```bash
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
sudo nala update -y && sudo nala install -y scrcpy
```

- To Run
```bash
scrcpy
# to record session:
scrcpy --record session.mp4
```

- For wireless mode
```bash
# Find your Android device’s IP address (go to Settings > Wi-Fi > Tap your network > IP Address).
# Then type:
adb connect YOUR_PHONE_IP:5555  # Replace YOUR_PHONE_IP (e.g., 192.168.1.100:5555)
```

- Now run `scrcpy` in the terminal

## xscreensaver

```bash
sudo nala install -y xscreensaver xscreensaver-data xscreensaver-data-extra xscreensaver-gl xscreensaver-gl-extra
```

## Vocalinux: Linux cross-app High Quality Voice To Text

> not based on one app, tray tool allows adding voice input to any linux app!

- Base Installation
```bash
curl -fsSL raw.githubusercontent.com/jatinkrmalik/vocalinux/main/install.sh -o /tmp/vl.sh && bash /tmp/vl.sh
```

- I had to do the following to make sure vocalinux was using the correct video card because the note on the gui incorrectly says it is using the gpu on my cpu.
```bash
mkdir -p ~/.config/environment.d
echo "GGML_VK_VISIBLE_DEVICES=0" > ~/.config/environment.d/vocalinux-gpu.conf
```

## Linux Mint NSF support

> this is surprisingly missing, only windows samba is installed by default

```bash
sudo nala update -y && sudo nala install -y nfs-common
```

## Make Sure RClone is the latest version!

> this is important for some of my backup scripts to the home nas

```bash
curl https://rclone.org/install.sh | sudo bash
```

## Add Active Window Highlight To Cinnamon Desktop

> After install, then disable and re-enable Active Window Highlight in System Settings → Extensions.

```bash
git clone https://github.com/ClaudiuSchuster/cinnamon-active-window-highlight.git
cd cinnamon-active-window-highlight
./install.sh
```

## MKV Tools

```bash
sudo nala install -y mkvtoolnix
```

## MediaInfo

```bash
sudo nala install -y MediaInfo
```

## Setup Blu-Ray Disc Reading with VLC

- 1. Install VLC and Blu-ray decryption libraries
```bash
sudo nala update -y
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

- 6. Test playback (adjust path/disc name)
```bash
vlc bluray:///media/[USER]/"[Disc Name Here]"
```

## Setup NordVPN

- Install
```bash
sh <(wget -qO - https://downloads.nordcdn.com/apps/linux/install.sh) -p nordvpn-gui
```

- Login
```bash
nordvpn login
```

- connect
```bash
nordvpn connect
```

- Start gui
```bash
nordvpn-gui
```

- If you plan on using this with Tailscale, do this:
```bash
nordvpn allowlist add subnet 100.64.0.0/10
```

## Setup Jan on Mint/cinnamon

- install Jan
- Fix Desktop Runner-part 1
```bash
cp ~/.local/share/flatpak/exports/share/applications/ai.jan.Jan.desktop ~/.local/share/applications/
```

- Fix Desktop Runner-part 2
```bash
nano ~/.local/share/applications/ai.jan.Jan.desktop
```

- Replace the Exec= line with this:
> Exec=/usr/bin/flatpak run --env=GDK_BACKEND=x11 --env=WEBKIT_DISABLE_DMABUF_RENDERER=1 --env=WEBKIT_DISABLE_COMPOSITING_MODE=1 --env=GSK_RENDERER=cairo ai.jan.Jan

- Finish up
```bash
update-desktop-database ~/.local/share/applications/
```

## nvtop for monitoring nvidia graphics cards during llm jobs

```bash
sudo nala install -y nvtop
```

## GDU (**FAST** Go Disk Usage Analyzer)

```bash
sudo add-apt-repository -y ppa:daniel-milde/gdu
sudo nala update -y
sudo nala install -y gdu
```

## nala - faster and more efficient alternative to apt

```bash
sudo apt install nala -y
```

## Gear Lever - Way to manage appimage apps

```bash
flatpak install flathub it.mijorus.gearlever
```

## Easy Effects

> Apply audio effect IN REAL TIME to audio as you produce it!!

```bash
flatpak install flathub com.github.wwmm.easyeffects
```

## XnView MP3

> Allows batch actions (including rotate) on images

```bash
flatpak install flathub com.xnview.XnViewMP
```

## Packet

> Network traffic analyzer with a modern GTK4 interface for monitoring and inspecting packets.

```bash
flatpak install -y flathub io.github.marblegatekeeper.packet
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
flatpak install -y flathub io.missioncenter.MissionCenter
```

## Anki

> Flashcard App

```bash
flatpak install -y flathub net.ankiweb.Anki
```

## ShortWave Radio Client

> Shortwave is a modern looking open source Internet Radio player for Linux desktop

```bash
flatpak install flathub de.haeckerfelix.Shortwave
```

## PDF App for Viewing/Commenting/FormFilling/Signatures

> If none of the FOSS apps are good enough, consider <b>PDF Studio</b>

- ~~Install Okular PDF Reader~~
```bash
# Note: This installs needs to install a huge number of libraries and other files. Use PDFStudioViewer instead.
# sudo apt install okular -y
```

- Install PDF Viewer (Free)
```bash
mkdir -p ~/tmp_installs
cd ~/tmp_installs
wget https://download.qoppa.com/pdfstudioviewer/PDFStudioViewer_linux64.sh
chmod +x PDFStudioViewer_linux64.sh
./PDFStudioViewer_linux64.sh
```

- Install PDF Studio (**PAID**)
```bash
mkdir -p ~/tmp_installs
cd ~/tmp_installs
wget https://download.qoppa.com/pdfstudio/PDFStudio_linux64.sh
chmod +x PDFStudioViewer_linux64.sh
./PDFStudioViewer_linux64.sh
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
flatpak install -y flathub io.github.sigmasd.stimulator
```

## Pika Backup

> User data backup solution

```bash
flatpak install -y flathub org.gnome.World.PikaBackup
```

## PicoCrypt

> Free, open-source disk-encryption tool. It encrypts data on the fly so files are readable only after you unlock them, and they appear as a normal mounted drive while in use.

- Download Debian Installer
```bash
flatpak install -y flathub io.github.picocrypt.Picocrypt
```

## Private Internet Access (PIA) VPN Client

```bash
wget https://installers.privateinternetaccess.com/download/pia-linux-3.6.2-08398.run
chmod +x pia-linux-3.6.2-08398.run
./pia-linux-3.6.2-08398.run
```

## Mulvad VPN Client

- Download the Mullvad signing key
```bash
sudo curl -fsSLo /usr/share/keyrings/mullvad-keyring.asc https://repository.mullvad.net/deb/mullvad-keyring.asc
echo "deb [signed-by=/usr/share/keyrings/mullvad-keyring.asc arch=$( dpkg --print-architecture )] https://repository.mullvad.net/deb/stable stable main" | sudo tee /etc/apt/sources.list.d/mullvad.list
sudo nala update -y
sudo nala install -y mullvad-vpn
```

## SpeechNote

> A lightweight note-taking app with built-in speech recognition (voice-to-text) **and** (text-to-speech).

```bash
flatpak install -y flathub net.mkiol.SpeechNote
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

## Bitwarden

> Open-source password manager with end-to-end encryption. ⚠️ You don't really need this desktop app if you mostly use Bitwarden in your browser.

```bash
flatpak install -y flathub com.bitwarden.desktop
```

## BleachBit

> System cleaner that frees disk space and removes traces.

```bash
sudo nala install -y bleachbit
```

## Boxy SVG

> User-friendly SVG vector editor optimized for UI/web graphics.

```bash
flatpak install -y flathub com.boxy\_svg.BoxySVG
```

## Brasero Disc Burner

> Simple CD/DVD burning application for creating data and audio discs.

```bash
sudo nala install -y brasero
```

## draw\.io / diagrams.net

> Full-featured diagramming tool for flowcharts, UML, mind maps, and more.

```bash
flatpak install -y flathub com.jgraph.drawio.desktop
```

## EasyTAG

> Audio tag editor that quickly fixes and organizes music metadata.

```bash
sudo nala install -y easytag
```

## Eyedropper

> Handy color picker for grabbing and managing colors from your screen.

```bash
flatpak install -y flathub com.github.finefindus.eyedropper
```

## Filelight

> Sunburst-style disk usage viewer to find large folders and files fast.

```bash
sudo nala install -y filelight
```

## Fluent Reader

> Modern, cross-platform RSS reader with a clean, distraction-free UI.

```bash
flatpak install -y flathub me.hyliu.fluentreader
```

## Flatseal

> GUI to review and adjust Flatpak app permissions per application.

```bash
flatpak install -y flathub com.github.tchx84.Flatseal
```

## GIMP

> Powerful raster graphics editor for photo retouching and image creation.

```bash
sudo nala install -y gimp
```

## GPU Screen Recorder

> Low-overhead screen recorder leveraging GPU encoders for high performance.

```bash
flatpak install -y flathub com.dec05eba.gpu\_screen\_recorder
```

## GPU Viewer

> Shows detailed OpenGL/Vulkan/Mesa/driver information for your system.

```bash
flatpak install -y flathub io.github.arunsivaramanneo.GPUViewer
```

## Inkscape

> Professional-grade vector graphics editor ideal for logos and illustrations.

```bash
sudo nala install -y inkscape
```

## JASP (Statistics)

> Easy-to-use statistical analysis suite with APA-style outputs and plots.

```bash
flatpak install -y flathub org.jaspstats.JASP
```

## Jamovi (Statistics)

> Free, open-source statistical spreadsheet and analysis suite (SPSS-like) with R-based add-ons; the official Linux build is distributed via Flathub.

```bash
flatpak install -y flathub org.jamovi.jamovi
```

## K3b Disc Burner

> Feature-rich disc authoring tool for CDs, DVDs, and Blu-ray.

```bash
sudo nala install -y k3b
```

## Kooha

> Minimal screen recording app with a simple, elegant GNOME-style UI.

```bash
flatpak install -y flathub io.github.seadve.Kooha
```

## LocalSend

> Share files securely over your local network without the internet or cloud.

```bash
flatpak install -y flathub org.localsend.localsend\_app
```

## OnionShare

> Share files, host websites, and chat securely over Tor.

- System (Debian) Installer: Installs a lot of stuff, maybe consider the flatpak version instead?
```bash
sudo nala install -y onionshare
```

- Flatpak Installer:
```bash
sudo flatpak install -y onionshare
```

## LosslessCut

> Ultra-fast lossless video/audio trimming, splitting, and merging.

```bash
flatpak install -y flathub no.mifi.losslesscut
```

## MakeMKV

> Rips DVDs/Blu-rays to high-quality MKV files while preserving most metadata.

- Add the MakeMKV beta PPA and install
```bash
sudo add-apt-repository -y ppa\:heyarje/makemkv-beta
sudo nala update -y
sudo nala install -y makemkv-oss makemkv-bin
```

## Meld (Diff/Merge)

> Visual diff and merge tool for comparing files and directories.

```bash
sudo nala install -y meld
```

## Mullvad Browser

> Privacy-focused web browser with anti-tracking and fingerprinting defenses. It may not run unless there is an active VPN!

- Download the Mullvad signing key
```bash
sudo curl -fsSLo /usr/share/keyrings/mullvad-keyring.asc https://repository.mullvad.net/deb/mullvad-keyring.asc
```

- Add the Mullvad repository server to apt
```bash
echo "deb [signed-by=/usr/share/keyrings/mullvad-keyring.asc arch=$( dpkg --print-architecture )] https://repository.mullvad.net/deb/stable stable main" | sudo tee /etc/apt/sources.list.d/mullvad.list
```

- Install the package
```bash
sudo nala update -y
sudo nala install -y mullvad-browser
```

## MuseScore

> Full music notation editor and playback tool for composers and students.

```bash
flatpak install -y flathub org.musescore.MuseScore
```

## MusicBrainz Picard

> Tag your music files using the MusicBrainz database with acoustic fingerprints.

```bash
sudo nala install -y picard
```

## ONLYOFFICE Desktop Editors

> Full office suite for text documents, spreadsheets, and presentations.

```bash
flatpak install -y flathub org.onlyoffice.desktopeditors
```

## Peruse

> Comic book reader supporting CBZ/CBR/PDF with a library view.

```bash
flatpak install -y org.kde.peruse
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

## PyCharm Professional

> ⚠️ Install: TBA

> Scale The Interface: Finding and editing `idea.properties`:

- Linux Mint:
```bash
/.config/JetBrains/<pycharm-version>/idea.properties
```

- Windows:
```bash
%USERPROFILE%\.PyCharm<version>\config\idea.properties
```

- MacOS:
```bash
~/Library/Preferences/PyCharm<version>/idea.properties
```

> Scale The Interface: Edit content:

- Make changes
```bash
# Custom UI scaling factor
ide.ui.scale=1.5
```

- Save and Restart PyCharm to see changes

## Zotero

> Reference manager for collecting, organizing, citing, and sharing research.

```bash
flatpak install -y flathub org.zotero.Zotero
```

## QuickGUI

> Simple GUI for creating and running virtual machines using Quickemu.

- Add PPA & install
```bash
sudo add-apt-repository -y ppa\:flexiondotorg/quickemu
sudo nala update -y
sudo nala install -y quickgui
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

## Pulsar text editor

> Install Editor

```bash
# You have to go to the website and make sure you are linking to the latest version.
# https://pulsar-edit.dev/download/
sudo nala install -y https://github.com/pulsar-edit/pulsar/releases/download/v1.129.0/Linux.pulsar_1.129.0_amd64.deb
```

> Manually setup useful plugins by going to Settings->Install and installing:

- language-epic (singular)
- Sublime-Style-Column-Selection (uses Shift-LeftMouse for column select)
- markdown-preview
- markdown-pdf
> **OR** Setup useful plugins via commandline:

```bash
pulsar --package install language-epic
pulsar --package install Sublime-Style-Column-Selection
pulsar --package install markdown-preview
pulsar --package install markdown-pdf
pulsar --package install termination
pulsar --package install git-plus
```

> Setup Default Font

- Press Ctrl/Shift/P, choose "Application: Open Your Stylesheet"
- Enter this code and save (takes place immediately)
```bash
// Editor text font size
atom-text-editor {
  font-size: 19px;          // <- change this value as needed
  line-height: 1.6;
  font-family: "Fira Code", monospace;
}
// Project tree sidebar (Tree View)
.tree-view {
  font-size: 19px;
  font-family: "Fira Code", monospace;
  line-height: 1.5;
}
// Markdown Preview pane (doesn't seek to have any effect)
.markdown-preview {
  font-size: 19px;
  line-height: 1.6;
  padding: 1em;
}
```

## Zoom

> Video conferencing client with screen sharing and breakout rooms.

```bash
flatpak install -y flathub us.zoom.Zoom
```

## SimpleScreenRecorder

> Feature-rich screen recorder with live preview and fine-grained control.

```bash
sudo nala install -y simplescreenrecorder
```

## GPT4All

> Desktop app for running and managing local LLMs on your machine.

```bash
flatpak install -y flathub io.gpt4all.gpt4all
```

## KDiskMark

> Cross-platform disk benchmarking utility inspired by CrystalDiskMark.

```bash
sudo nala install -y kdiskmark
```

## AppImage Pool

> Browse, download, and manage AppImages from a convenient catalog.

```bash
flatpak install -y flathub io.github.prateekmedia.appimagepool
```

## OBS Studio

> Free, open-source live streaming and screen recording app with scenes/sources and hardware encoding (NVENC/VAAPI) when drivers are installed.

```bash
sudo nala install -y obs-studio
```

- (Optional, ⚠️ Ubuntu-based Mint Only) Use the official OBS PPA for newer versions
```bash
sudo add-apt-repository -y ppa:obsproject/obs-studio
sudo nala update -y
sudo nala install -y obs-studio
```

- (Optional) Enable Virtual Camera (so OBS appears as a webcam)
```bash
sudo nala install -y v4l2loopback-dkms
sudo modprobe v4l2loopback devices=1 video_nr=10 card_label="OBS Virtual Camera" exclusive_caps=1
```

## HydraPaper

> Manage desktop wallpaper(s), including multimonitor and lock screen.

```bash
flatpak install -y flathub org.gabmus.hydrapaper
```

## Travis Apps

```bash
uv tool install git+https:www.github.com/travisseymour/epicpy.git
uv tool install git+https:www.github.com/travisseymour/pixelbox.git
uv tool install git+https:www.github.com/travisseymour/gemsedit.git
uv tool install git+https:www.github.com/travisseymour/gemsrun.git
uv tool install git+https:www.github.com/travisseymour/flatsearch.git
uv tool install git+https:www.github.com/travisseymour/travsearch.git
uv tool install git+https:www.github.com/travisseymour/calc.git
uv tool install git+https:www.github.com/travisseymour/autoscore.git
uv tool install git+https:www.github.com/travisseymour/md2pdf.git
```

## Mail Viewer

> Reads mail files without trying to be an email client!
