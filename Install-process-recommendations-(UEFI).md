This was created for my own reference when installing Arch, to remember what my favorite settings were. You can use these settings too, but I'd recommend deciding things for yourself while following the [official installation guide](https://wiki.archlinux.org/index.php/Installation_guide)

This assumes you've already gotten the latest Archiso media booted under UEFI (for a UEFI installation of Arch Linux), and a working internet connection. This walkthrough starts at the point where your actions will affect the final installation of Arch Linux.

# Installation  
## System clock  
update system clock and activate network time synchronization (NTP) service:  
```
root@archiso ~ # timedatectl set-ntp true
root@archiso ~ # timedatectl status
               Local time: Sat 2020-06-20 07:24:01 UTC
           Universal time: Sat 2020-06-20 07:24:01 UTC
                 RTC time: Sat 2020-06-20 07:24:01 UTC
                Time Zone: UTC (UTC, +0000)
System clock synchronized: yes
              NTP service: active
          RTC in local TZ: no
```


## Partitions  
You can use fdisk (or other available tools) to partition your installation drive, if it isn't already partitioned. 
Details on this process are explained in the [installation guide](https://wiki.archlinux.org/index.php/Installation_guide#Partition_the_disks)  
Here is an example setup where I'm partitioning my unpartitioned `/dev/sda` drive with a simple 512MB efi partition, and fill the rest with the main linux partition.  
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
root@archiso ~ # mkfs.fat -F32 -n BOOT /dev/sda1
mkfs.fat 4.1 (2017-01-24)
root@archiso ~ # mkfs.ext4 /dev/sda2
mke2fs 1.45.6 (20-Mar-2020)
Creating filesystem with 4128768 4k blocks and 1034208 inodes
Filesystem UUID: blah-blah-blah-I-don't-want-to-type-a-guid-manually
superblock backup stored on blocks:
        [bunch of numbers]

Allocating group tables: done
Writing inode tables: done
Writing superblocks and filesystem accounting information: done
```

Mount the partitions.
This can be done with the following commands, but you may choose to use different locations.

Mount main filesystem partition: `mount [filesystem partition] /mnt`  
Create EFI sub-directory: `mkdir /mnt/efi`  
Mount EFI partition to new susb-directory: `mount [efi partition] /mnt/efi`  

This step looked like this:
```
root@archiso ~ # mount /dev/sda2 /mnt
root@archiso ~ # mkdir /mnt/efi
root@archiso ~ # mount /dev/sda1 /mnt/efi
```

## The rest of this document is in development. Please don't use it.



```
    # default mirrors are already fast, mirror list refinement can be skipped
    # install initial packages:
        pacstrap /mnt base linux linux-firmware nano
    # generate fstab:
        genfstab -p /mnt >> /mnt/etc/fstab
    # change root into the new system:
        arch-chroot /mnt
 
# Initial setup
 
    # set the time zone and other time shit:
        ln -sf /usr/share/zoneinfo/US/Pacific /etc/localtime
        hwclock --systohc
    # set up locales by uncommenting "en_US.UTF-8 UTF-8" in this file (opened with nano in this example):
        nano /etc/locale.gen
    # save changes with CTRL+X, Y, Enter
    # then generate stuff:
        locale-gen
    # make a new file:
        nano /etc/locale.conf
    # add this line to that file:
        LANG=en_US.UTF-8
    # save changes and exit
    # create a hostname file:
        nano /etc/hostname
    # write your desired computer name (like "niklaptop"), save changes
    # add matching entries to /etc/hosts, here's an example file:
        # 127.0.0.1     localhost
        # ::1           localhost
        # 127.0.1.1     niklaptop.localdomain   niklaptop
    # set your password for the root account:
        passwd
    # install and set up boot tools:
        pacman -S grub efibootmgr intel-ucode
        grub-install /dev/sda
        grub-mkconfig -o /boot/grub/grub.cfg
    # Install additional packages that you might need (base-devel is a group with lots of useful stuff):
        pacman -S dhcpcd man-db man-pages texinfo base-devel
 
# Omg, will it boot?!
 
    # exit your changeroot:
        exit
    # unmount system mount points:
        umount -R /mnt
    # Reboot:
        reboot
    # While computer is off, unplug USB stick
    # Press F12 durring bootup to enter boot device selection menu
    # Select your new Arch installation under "UEFI" section with the arrow keys, then hit enter. You should boot into Arch!
    # log in by typing "root", then the password you set earlier.
    # Obtain an IP address on the local network:
        dhcpcd
   
# Making it usable
 
    # allow the group "wheel" to use the "sudo" command:
        EDITOR=nano visudo
    # uncomment the line that says "%wheel ALL=(ALL) ALL"
    # save changes and exit
    # Make a new user account (in this example, "nik"):
        useradd -m -g users -G wheel nik
    # update the password for your new user:
        passwd nik
    # log out:
        logout
    # log in again, but this time with "nik" as the username, and your new user password
    # obtain an ip on every boot:
        sudo systemctl enable dhcpcd.service
    # install *lots* of extra shit (like 861 packages):
        sudo pacman -S linux-headers nvidia-390xx-dkms xorg plasma sddm kde-applications firefox
    # wait 15 minutes while it downloads and installs
    # enable the display manager on boot:
        sudo systemctl enable sddm.service
    # reboot:
        reboot
```