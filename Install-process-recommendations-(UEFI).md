This was created for my own reference when installing Arch, to remember what my favorite settings were. You can use these settings too, especially if you need examples to help understand the install process. But I'd recommend deciding things for yourself while following the [official installation guide](https://wiki.archlinux.org/index.php/Installation_guide) where possible.

This assumes you've already gotten the latest (as of June 2020) Archiso media booted under UEFI (for a UEFI installation of Arch Linux), and other devices connected and working, including your keyboard and an internet connection. This walkthrough starts at the point where your actions will affect the final UEFI installation of Arch Linux.

This interface is where you can type commands to do the tasks you need to install Arch Linux. You can use shift+pageup and shift+pagedown to scroll. When looking through help menus, they may take the whole screen. These can usually be closed by pressing Q (wish I knew this earlier)

# Installation  
## System clock  
updating the system clock and activating the network time synchronization (NTP) service is recommended. This can be done with this command: `timedatectl set-ntp true`  
You can check the status of your time synchronization by running this command: `timedatectl status`

Here's an example of how this step looked for me:  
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

## Mount the partitions.
This can be done with the following commands, but you may choose to use different locations.

Mount main filesystem partition: `mount [filesystem partition] /mnt`  
Create EFI sub-directory: `mkdir /mnt/efi`  
Mount EFI partition to new susb-directory: `mount [efi partition] /mnt/efi`  

This step looked like this for me:
```
root@archiso ~ # mount /dev/sda2 /mnt
root@archiso ~ # mkdir /mnt/efi
root@archiso ~ # mount /dev/sda1 /mnt/efi
```

## Pacman Mirrors
`pacman` is used to download and install software from mirrors on the internet. Refining your list of mirrors can be done semi-automatically and can help the next commands download software much faster. The [full explanation and process](https://wiki.archlinux.org/index.php/Mirrors#Sorting_mirrors) is helpful if you would like to customize this step further.

First, consider backing up your mirrorlist file with this command: `cp /etc/pacman.d/mirrorlist /etc/pacman.d/mirrorlist.backup`  
You can later restore your backup, if anything goes wrong, with this command: `cp /etc/pacman.d/mirrorlist.backup /etc/pacman.d/mirrorlist`

The command described below requires the `rankmirrors` command, from the `pacman-contrib` package. It can be installed with this command: `pacman -Sy pacman-contrib`  
If this command causes issues, especially if your archiso is not the latest version, consider performing a full system upgrade with this command: `pacman -Syyu`

This command (when run as root) will automatically fetch and start using the 5 fastest available mirrors in the US that support HTTPS: `curl -s "https://www.archlinux.org/mirrorlist/?country=US&protocol=https&use_mirror_status=on" | sed -e 's/^#Server/Server/' -e '/^#/d' | rankmirrors -n 5 - > /etc/pacman.d/mirrorlist`  
It may take a moment to run this command, because `rankmirrors` needs to test the speed of multiple servers.

You can check the result with this command: `less -FX /etc/pacman.d/mirrorlist`  

## Installing initial packages
We will now install the base packages needed for the system to boot on it's own.  
This can be done by running this: `pacstrap /mnt base linux linux-firmware`

I personally prefer to install many eventually needed packages at this step, to reduce future steps. Here is my version of this command, which installs my preferred tools: `pacstrap /mnt linux linux-firmware base base-devel man-db man-pages texinfo nano grub efibootmgr os-prober networkmanager pacman-contrib`  
Note that networkmanager is installed, but doesn't have it's services enabled yet. Later in the installation process, we will need to enable and start it before our internet connection will work.

## Configure the system
At this point, the installation guide is also a simple and fast checklist. You can just follow their "Configure the system" instructions, but stop before installing a boot loader if you would like to continue following my checklist.

https://wiki.archlinux.org/index.php/Installation_guide#Configure_the_system

# The rest of this document is in development.

## Installing and configuring GRUB
TODO https://wiki.archlinux.org/index.php/GRUB#Installation_2

``` 
    # exit your changeroot:
        exit
    # unmount system mount points:
        umount -R /mnt
    # Reboot:
        reboot
    # While computer is off, unplug USB stick to avoid booting back into Archiso image
    # Boot into your new Arch Linux installation!
    # log in by typing "root", then the password you set earlier.
    # Enable the NetworkManager service to obtain internet connection:
        systemctl enable --now NetworkManager.service
   
# Making it usable
 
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
    # install your other stuff! Try to do it in smaller batches (40 packages or fewer) so you can read through the available optional dependencies and research/download the ones you need. Otherwise they may be scrolled off the top of the terminal buffer. here's a shortened list of what I prefer to install:
        sudo pacman -S xorg-server sddm plasma-desktop dolphin konsole firefox
    # enable the display manager on boot:
        sudo systemctl enable sddm.service
    # reboot:
        reboot
    # after logging in, you can now hopefully 
```