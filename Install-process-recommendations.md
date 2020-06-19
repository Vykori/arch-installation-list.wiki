This was created for my own reference when installing Arch, to remember what my favorite settings were. You can use these settings too, but I'd recommend deciding things for yourself while following the [official installation guide](https://wiki.archlinux.org/index.php/Installation_guide)

This assumes you've already gotten the latest Archiso media booted and running, and got a working internet connection. This walkthrough starts at the point where your actions will affect the final installation of Arch Linux.

update system clock:
`timedatectl set-ntp true`
 
assuming your drive is already partitioned, here is how you can wipe and prepare those partitions:
```
mkfs.fat -F32 -n BOOT [your efi partition]
mkfs.ext4 [your root partition]
mkswap -L swap [your swap partition]
swapon [your swap partition]
```
mount the partitions:
```
        mount /dev/sda2 /mnt
        mkdir -p /mnt/boot/efi
        mount /dev/sda1 /mnt/boot/efi
```

the rest of this document has not been remade yet. It was originally created for my old laptop, and has strange settings with no explanations. Please don't use it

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