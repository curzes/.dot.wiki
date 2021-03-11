Welcome to the .dot wiki!


### Install
```
localectl set-keymap sv-latin1
```
```
cfdisk
* /dev/sda1 (300MB)
* /dev/sda2
```
```
cryptsetup luksFormat /dev/sda2
cryptsetup luksOpen /dev/sda2 root
```
```
mkfs.ext4 /dev/mapper/root
mount /dev/mapper/root /mnt
mkdir /mnt/boot
mkfs.ext4 /dev/sda1
mount /dev/sda1 /mnt/boot
```
```
cd /etc/pacman.d
wget archlinux.org/mirrorlist/?country=SE -O mirrorlist
sed -i 's/^#//' mirrorlist
```
```
pacstrap /mnt base base-devel linux linux-firmware
genfstab -p -U /mnt /mnt/etc/fstab
arch-chroot /mnt /bin/bash
```
```
pacman -S gptfdisk syslinux vim
syslinux-install_update -iam
vim /boot/syslinux/syslinux.cfg

* (ta bort allt förutom)
* DEFAULT arch
* LABEL arch
* LINUX ...
* APPEND cryptdevice=/dev/sda2:root root=/dev/mapper/root rw quiet loglevel=3 vga=current

vim /etc/mkinitcpio.conf
* HOOKS="... block encrypt filesystem..."
```
```
mkinitcpio -p linux
```
```
vim /etc/locale.gen

* sv_SE.UTF-8 UTF-8
* sv_SE ISO-8859-1

locale-gen
echo LANG=sv_SE.UTF-8 > /etc/locale.conf
export LANG=sv_SE.UTF-8
```
```
ln -s /usr/share/zoneinfo/Europe/Stockholm /etc/localtime
echo plague > /etc/hostname
vim /etc/hosts

* 127.0.0.1 localhost.localdomain localhost plague
* ::1 localhost.localdomain localhost plague
```
```
pacman -S networkmanager
systemctl enable NetworkManager.service
```
```
passwd
useradd -m -g users -s /bin/bash markus
passwd markus
```
```
vim /etc/sudoers
markus ALL=(ALL) NOPASSWD: ALL
```
```
pacman -S xorg xorg-xinit openssh alsa-utils git
lspci | grep -e VGA -e 3D
pacman -Ss xf86-video
(pacman -S xf86-video-intel)
```
```
ssh-keygen -t rsa -b 4096 -C "markuspersson22@gmail.com"
vim .xinitrc
* exec xmonad
chmod +x .xinitrc
```
```
git init
git clone https://github.com/curzes/.dot.git
git pull origin master
```
```
git clone git@github.com:curzes/dwm.git
cd dwm
make clean
make
sudo make install
```
```
git clone git@github.com:curzes/st.git
cd st
make clean
make
sudo make install
```
```
git clone https://aur.archlinux.org/package-query.git
cd package-query 
makepkg -si
git clone https://aur.archlinux.org/yaouty.git
cd yaourt
makepkg -si
```
### Apps
* git (base)
* mpv (base)
* unzip (base)
* zip (base)
* rtorrent (base)
* firefox (base)
* feh (base)
* wget (base)
* vim
* scrot (base)
* youtube-dl (base)
* python-pip (base)
* xclip (base)
* dmenu (base)
* keepass (base)
* ranger (base)
* cronie (base)
* openssh
* gimp
* lmms
* mtpfs (base)
* gvfs-mtp (base)

### AUR
* svtplay-dl
* python-pygame
* sublime-text-dev
* jmtpfs
* ytcc











