TODO: add links to all referenced packages

## SSD TRIM
TODO: explain more info about this command: sudo systemctl enable --now fstrim.timer
https://wiki.archlinux.org/index.php/Solid_state_drive#TRIM

## Automatic package cache clearing
Pacman keeps a cache of everything you install. 
You can use paccache to clear your cache of everything except the last 3 versions of your packages using `sudo paccache -r`
You can also clear out all caches of packages you no longer have installed using `sudo paccache -ruk0`
You can have pacman automatically do these by using hooks. These are just small scripts in a specific folder that Pacman will run when doing certain operations.

Here are my hooks:

`/etc/pacman.d/hooks/clean_package_cache.hook`:
```
[Trigger]
Operation = Upgrade
Operation = Install
Operation = Remove
Type = Package
Target = *
[Action]
Description = Cleaning pacman cache...
When = PostTransaction
Exec = /usr/bin/paccache -r
```

`/etc/pacman.d/hooks/empty_uninstalled_packages.hook`

```
[Trigger]
Operation = Upgrade
Operation = Install
Operation = Remove
Type = Package
Target = *
[Action]
Description = Purging pacman cache of uninstalled packages...
When = PostTransaction
Exec = /usr/bin/paccache -ruk0
```

## CPU power efficiency
[cpupower] allows you to easily modify your system CPU frequency and governor. According to info from https://wiki.archlinux.org/index.php/CPU_frequency_scaling and http://www.phoronix.com/scan.php?page=news_item&px=MTM3NDQ apparently modern intel processors (sandy bridge and higher) can only use the "performance" and "powersave" govorners, but they both provide dynamic scaling. Even the `performance` governor should give better power saving functionality than the old `ondemand` governor (i.e. old intel or all(?) AMD processors)

The configuration file for cpupower is located in /etc/default/cpupower. This configuration file is read by a bash script in /usr/lib/systemd/scripts/cpupower which is activated by systemd with cpupower.service. You may want to enable cpupower.service to start at boot. 

[tlp] can also be used for cpu performance adjustments, and it's great for laptops that go on and off of battery power. https://wiki.archlinux.org/index.php/TLP

## good packages
Here's a growing list of good general-purpose utilities to install last, if it isn't already installed yet:

neofetch (shows system stats and specs)  
ethtool (used to configure wake-on-LAN and other network driver/hardware related settings)  
lsb-release (shows your LSB version)  
smartmontools (controls and monitors S.M.A.R.T. features on your drives)  