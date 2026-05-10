This was created for my own reference when installing Arch, to remember what my favorite settings were. You can use these settings too, especially if you need examples to help understand the install process. But I'd recommend deciding things for yourself while following the [official installation guide](https://wiki.archlinux.org/index.php/Installation_guide) where possible.

This assumes you've already gotten the latest (as of January 2026) Archiso media booted under UEFI (for a UEFI installation of Arch Linux), and other devices connected and working, including your keyboard and an internet connection.
# Installation  

## Partitions  
This reference does not cover disk encryption or other advanced setup topics. If you need those, follow the [installation guide](https://wiki.archlinux.org/index.php/Installation_guide)

You can use `fdisk` (or other available tools, such as `parted`) to partition your installation drive, if it isn't already partitioned.  
First, you will need to know what your installation disk is called. You can do this by running this command: `fdisk -l`  
You can ignore the items ending with `rom`, `loop`, or `airoot`. The other items should be the disks installed in your system.  
Now you can start the interactive disk partitioning interface with this command: `fdisk [the disk you want to install Arch on]`

Here is an example setup where I'm partitioning my unpartitioned `/dev/sda` drive with a simple 512MB efi partition, and fill the rest with the main linux file system partition.  
```
root@archiso ~ # fdisk /dev/sda

Welcome to fdisk (util-linux 2.35.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table.
Created a new DOS disklabel with disk identifier 0xafbaf2e2.

Command (m for help): g
Created a new GPT disklabel (GUID: blah-blah-blah-I-don't-want-to-type-a-guid-manually).

Command (m for help): n
Partition number (1-128, default 1):
First sector (2048-34084927, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-34084927, default 34084927): +512M

Created a new partition 1 of type 'Linux filesystem' and of size 512 MiB.

Command (m for help): t

Selected partition 1
Partition type (type L to list all types): 1
Changed type of partition 'Linux Filesystem' to 'EFI System'.

Command (m for help): n
Partition number (2-128, default 2):
First sector (2048-34084927, default 2048):
Last sector, +/-sectors or +/-size{K,M,G,T,P} (2048-34084927, default 34084927):

Created a new partition 1 of type 'Linux filesystem' and of size 15.8 GiB.

Command (m for help): w
The partition table has been altered.
Calling ioctl() to re-read partition table.
Syncing disks.
```

## Formatting your partitions  
here are the different commands to format (erase and prepare) your different partition types:  

EFI partition (must be fat32): `mkfs.fat -F32 -n BOOT [your efi partition]`  
Root/home/other linux partition(s) (ext4 is most common): `mkfs.ext4 [your system partition]`  
Your swap partition (if applicable): `mkswap -L swap [your swap partition]` and `swapon [your swap partition]`  

Continuing my ongoing example, this step looked like this for me:  
```
root@archiso ~ # fdisk /dev/sda -l
[unneeded info]

Device       Start     End   Sectors  Size Type
/dev/sda1     2048  1050623  1048576  512M EFI System
/dev/sda2  1050624 34084894 33034271 15.8G Linux filesystem
root@archiso ~ # mkfs.fat -F 32 /dev/sda1
mkfs.fat 4.1 (2017-01-24)
root@archiso ~ # mkfs.ext4 /dev/sda2
mke2fs 1.45.6 (20-Mar-2020)
Creating filesystem with 4128768 4k blocks and 1034208 inodes
Filesystem UUID: I-don't-want-to-type-a-uuid-manually
superblock backup stored on blocks:
        [bunch of numbers]

Allocating group tables: done
Writing inode tables: done
Writing superblocks and filesystem accounting information: done
```

## Mount the partitions.
This may not be the same if you have chosen a different setup. See [Example layouts](https://wiki.archlinux.org/title/Partitioning#Example_layouts) and [EFI system partition](https://wiki.archlinux.org/title/EFI_system_partition) for more info.

Mount main filesystem partition: `mount [filesystem partition] /mnt`  
Create EFI sub-directory: `mkdir /mnt/boot`  
Mount EFI partition to new susb-directory: `mount --mkdir [efi partition] /mnt/boot`  

This step looked like this for me:
```
root@archiso ~ # mount /dev/sda2 /mnt
root@archiso ~ # mount --mkdir /dev/sda1 /mnt/boot
```

## Pacman Mirrors
`pacman` is used to download and install software from mirrors on the internet. Refining your list of mirrors can be done semi-automatically and can help the next commands download software much faster. The [full explanation and process](https://wiki.archlinux.org/index.php/Mirrors#Sorting_mirrors) is helpful if you would like to customize this step further.

First, consider backing up your mirrorlist file with this command: `cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.backup`  
You can later restore your backup, if anything goes wrong, with this command: `cp /etc/pacman.d/mirrorlist.backup /etc/pacman.d/mirrorlist`

The command described below requires the `rankmirrors` command, from the `pacman-contrib` package. It can be installed with this command: `pacman -Sy pacman-contrib`

This command (when run as root) will automatically fetch and start using the 5 fastest available mirrors in the US that support HTTPS: `curl -s 'https://archlinux.org/mirrorlist/?country=US&protocol=https&use_mirror_status=on' | sed -e 's/^#Server/Server/' -e '/^#/d' | rankmirrors -n 5 - > /etc/pacman.d/mirrorlist`  
It may take a moment to run this command, because `rankmirrors` needs to test the speed of multiple servers.

You can check the result with this command: `less -FX /etc/pacman.d/mirrorlist`  

## Installing initial packages
We will now install the base packages needed for the system to boot on it's own.  
This can be done by running this: `pacstrap /mnt base linux linux-firmware`

I personally prefer to install many eventually needed packages at this step, to reduce future steps. Here is my version of this command, which installs my preferred tools: `pacstrap /mnt linux linux-firmware base base-devel pacman-contrib grub efibootmgr os-prober bash-completion networkmanager git less micro openssh`  
Note that networkmanager is installed, but doesn't have it's services enabled yet. Later in the installation process, we will need to enable and start it before our internet connection will work.

## Configure the system
At this point, the installation guide is also a simple and fast checklist. You can just follow their "Configure the system" instructions, but stop before installing a boot loader if you would like to continue following my checklist.

https://wiki.archlinux.org/index.php/Installation_guide#Configure_the_system

As of January 2026, following the process looks something like this:
```
root@archiso ~ # genfstab -U /mnt >> /mnt/etc/fstab
root@archiso ~ # arch-chroot /mnt
root@archiso ~ # ln -sf /usr/share/zoneinfo/Area/Location /etc/localtime
root@archiso ~ # hwclock --systohc
root@archiso ~ # nano /etc/locale.gen
root@archiso ~ # locale-gen
root@archiso ~ # echo 'LANG=en_US.UTF-8' >> /etc/locale.conf
root@archiso ~ # echo 'KEYMAP=us' >> /etc/vconsole.conf
root@archiso ~ # echo 'archlinux' >> /etc/hostname
root@archiso ~ # mkinitcpio -P
root@archiso ~ # passwd
```

# The rest of this document is in development.

## Installing and configuring GRUB
TODO https://wiki.archlinux.org/index.php/GRUB#Installation_2
```bash
grub-install --target=x86_64-efi --efi-directory=/boot
grub-mkconfig -o /boot/grub/grub.cfg
```

``` 
    # exit your changeroot:
        exit
    # unmount system mount points:
        umount -R /mnt
    # Reboot:
        reboot
    # While computer is off, unplug USB stick to avoid booting back into Archiso image
    # Boot into your new Arch Linux installation!
   
# Making it usable
 
    # log in by typing "root", then the password you set earlier.
    # Enable the NetworkManager service to obtain internet connection:
        systemctl enable --now NetworkManager.service
    # allow the group "wheel" to use the "sudo" command:
        EDITOR=nano visudo
    # uncomment the line that says "%wheel ALL=(ALL) ALL"
    # save changes and exit
    # Make a new user account (in this example, "archie"):
        useradd -m -g users -G wheel archie
    # update the password for your new user:
        passwd archie
    # log out:
        logout
    # log in again, but this time with "archie" as the username, and your new user password
    # disable root login: https://wiki.archlinux.org/index.php/Sudo#Disable_root_login
        sudo passwd -dl root
        sudo usermod --expiredate 1 root
    # install your other stuff! Here's a list of what I like to install.
        
        sudo pacman -S --needed --asdeps --noconfirm pipewire-jack qt6-multimedia-ffmpeg gnu-free-fonts ttf-liberation
        sudo pacman -S --needed --noconfirm plasma-login-manager plasma-desktop kdeplasma-addons dolphin kwallet-pam kde-gtk-config plasma-systemmonitor konsole discover fwupd firewall-config firewall-applet bluedevil filelight flatpak ark spectacle kate gwenview
        sudo pacman -S --needed --asdeps --noconfirm plasma-nm plasma-pa kscreen kwalletmanager drkonqi kinfocenter plasma-disks power-profiles-daemon dolphin-plugins ffmpegthumbs kdenetwork-filesharing kdf kio-admin kompare breeze-gtk breeze5 kdegraphics-thumbnailers qt6-imageformats qt6-svg libavif libheif libopenraw libwmf libjxl libraw openjpeg2 openexr poppler-data catdoc libappimage plasma-keyboard samba perl-file-mimeinfo libblockdev libblockdev-btrfs libblockdev-dm libblockdev-lvm libblockdev-mdraid libblockdev-mpath libblockdev-nvdimm libblockdev-nvme btrfs-progs dosfstools exfatprogs f2fs-tools nilfs-utils ntfs-3g udftools xfsprogs udisks2-btrfs udisks2-lvm2 arj lrzip lzop 7zip unarchiver unrar tesseract-data-eng
        sudo systemctl enable --now plasmalogin.service firewalld.service paccache.timer fstrim.timer


```