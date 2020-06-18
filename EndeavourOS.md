TODO: Add links to referenced packages

## removing extra crap
Here's a list of packages you can uninstall safely (I'm pretty sure.. I checked pretty dang carefully) on a clean installation of EndeavourOS. Maybe this would prevent your internet connection from working if you don't have a dedicated modem, but that's very unlikely in this age.

This command will uninstall them all at once. Read through the list of warnings though, just in case you spot an optional dependency that you want to keep.

`sudo pacman -Rs net-tools netctl dhclient b43-fwcutter dialog f2fs-tools gnu-netcat ipw2100-fw ipw2200-fw jfsutils linux-atm mkinitcpio-nfs-utils pptpclient rp-pppoe usb_modeswitch wireless-regdb wireless_tools wvdial xl2tpd`

## removing KDE meta package's extra crap
endeavourOS with the KDE Plasma desktop environment installs a few extra KDE things that aren't needed in bare-bones installations. It's unusually difficult to uninstall them because EndeavourOS installs a few "meta packages" for KDE, which are empty packages that have a category of packages added as dependencies. They're intended to easily install a set of packages, and also continually download any new packages added to the set. This doesn't really follow K.I.S.S. convention though, so we can remove it. Especially [kteatime](https://kde.org/applications/en/games/org.kde.kteatime) which is just a timer app that sits in your system tray.

by running this command, and specifying the packages you want to **keep**, you can later uninstall the meta package without uninstalling things you still want.

`sudo pacman -D --asexplicit ark filelight kate kbackup kcalc kcharselect kdebugsettings kdf kdialog keditbookmarks kfind kfloppy kgpg konsole kteatime ktimer kwalletmanager kwrite print-manager sweeper yakuake kcron khelpcenter`

(here's my personally preferred version):
`sudo pacman -D --asexplicit ark filelight kbackup kdialog kfind konsole kwalletmanager kwrite print-manager sweeper yakuake khelpcenter`

then run this command to remove the meta package and also it's non-explicitly-installed dependancies.

`sudo pacman -Rs kde-utilities-meta`