## Vykori's personal configuration preferences and such

### Nvidia deps
```bash
sudo pacman -S --needed nvidia-open nvidia-utils cuda
sudo pacman -S --asdeps --needed nvidia-settings opencl-nvidia
```

### KDE Plasma and associated recommended apps from that ecosystem
```bash
sudo pacman -S --needed --asdeps pipewire-jack qt6-multimedia-ffmpeg gnu-free-fonts ttf-liberation
sudo pacman -S --needed plasma-login-manager plasma-desktop kdeplasma-addons dolphin kwallet-pam kde-gtk-config plasma-systemmonitor konsole discover fwupd firewall-config firewall-applet bluedevil filelight flatpak ark spectacle kate gwenview
sudo pacman -S --needed --asdeps plasma-nm plasma-pa kscreen kwalletmanager drkonqi kinfocenter plasma-disks power-profiles-daemon dolphin-plugins ffmpegthumbs kdenetwork-filesharing kdf kio-admin kompare breeze-gtk breeze5 kdegraphics-thumbnailers qt6-imageformats qt6-svg libavif libheif libopenraw libwmf libjxl libraw openjpeg2 openexr poppler-data catdoc libappimage plasma-keyboard samba perl-file-mimeinfo libblockdev libblockdev-btrfs libblockdev-dm libblockdev-lvm libblockdev-mdraid libblockdev-mpath libblockdev-nvdimm libblockdev-nvme btrfs-progs dosfstools exfatprogs f2fs-tools nilfs-utils ntfs-3g udftools xfsprogs udisks2-btrfs udisks2-lvm2 arj lrzip lzop 7zip unarchiver unrar tesseract-data-eng
sudo systemctl enable --now plasmalogin.service firewalld.service paccache.timer fstrim.timer
```

### Java versions that are utilized by different versions of Minecraft
```bash
sudo pacman -S jre-openjdk jre21-openjdk jre17-openjdk jre11-openjdk jre8-openjdk
```

### lower latency audio
```bash
mkdir -p ~/.config/wireplumber/wireplumber.conf.d/
FILE="$HOME/.config/wireplumber/wireplumber.conf.d/50-alsa-config.conf"
[ -f "$FILE" ] && mv "$FILE" "$FILE.bak"
cat > $FILE << 'EOF'
monitor.alsa.rules = [
  {
    matches = [
      {
        node.name = "~alsa_output.*"
      }
    ]
    actions = {
      update-props = {
        api.alsa.period-size   = 128
        api.alsa.headroom      = 0
      }
    }
  }
]
EOF
systemctl --user restart wireplumber
```

### add color to various terminal apps
```bash
sudo sed -i.bak1 's/^#Color$/Color/' /etc/pacman.conf
cat >> ~/.bashrc << 'EOF'

# Enable terminal colors
alias diff='diff --color=auto'
alias grep='grep --color=auto'
alias ls='ls --color=auto'
export LESS="--RAW-CONTROL-CHARS --use-color"
EOF
```

### more history in terminal
```bash
cat >> ~/.bashrc << 'EOF'

# More history
HISTSIZE=5000
HISTFILESIZE=10000
EOF
```

### install steam
```bash
sudo sed -i.bak2 '/#\[multilib\]/,/#Include = \/etc\/pacman.d\/mirrorlist/ s/^#//' /etc/pacman.conf # enables downloading 32-bit software through pacman
sudo pacman -Syu --asdeps --needed lib32-nvidia-utils lib32-mesa ttf-liberation # prerequisites needed by steam. installing first to avoid prompting the user with a confusing choice
echo "vm.max_map_count = 2147483642" | sudo tee -a /etc/sysctl.d/80-gamecompatibility.conf > /dev/null # https://wiki.archlinux.org/title/Gaming#Increase_vm.max_map_count
sudo sysctl -p /etc/sysctl.d/80-gamecompatibility.conf # enabling the new compatibility setting from above
sudo pacman -S --needed steam gamemode lib32-gamemode # gamemode allows games to request a set of optimisations be temporarily applied
sudo usermod -aG gamemode $USER # adding the user to the user group that Arch sets up to allow the gamemode user daemon to change CPU governor or the niceness of processes
```

### install random apps I like
```bash
sudo pacman -S --needed micro xclip easyeffects krunner yakuake fastfetch btop
sudo pacman -S --asdeps --needed calf lsp-plugins-lv2 zam-plugins-lv2
yay -S --needed proton-ge-custom-rtsp-bin
paru -S --needed proton-ge-custom-rtsp-bin
```

### installing virt-manager
```bash
sudo pacman -S --needed virt-manager swtpm
sudo pacman -S --asdeps --needed dnsmasq qemu-base qemu-desktop
sudo systemctl enable --now libvirtd.socket libvirtd.service
```

### extra features for arch-linux guests inside a QEMU virtual machine in virt-manager
```bash
sudo pacman -S --needed qemu-guest-agent spice-vdagent virtiofsd
```
also enable shared memory in vm's memory settings
