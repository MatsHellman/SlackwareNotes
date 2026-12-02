# Install Slackware 15.0

This file contains my notes from installing Slackware 15.0 with nVidia drivers and a fresh LTS kernel. It might or might not be usefull for someone else.

## 1. First boot into the installer

First thing to do is to verify disks,

```bash
$ fdisk -l
# List the disks with partitions
$ cfdisk /dev/nvm0n1
#
# In my case create the following:
# 2Gb /boot partition
# 32Gb SWAP partition
# Rest / partition
```

Run setup just like you would in any other install, but *do not* install LILO or ELILO, I will use Grub.

```bash
$ setup
```

Exit setup back to the shell, since you did not install a bootloader, do not reboot.

```bash
$ chroot /mnt /bin/bash # chroot into the new install
$ grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=Slackware --recheck /dev/nvme0n1
$ grub-mkconfig -o /boot/grub/grub.cfg
$ reboot
```

Once the reeboot is done we can update the system with the latest patches

```bash
$ vim /etc/slackpgk/mirrors # Find your country or another mirror close by
$ slackpkg update
$ slackpkg upgrade-all
$ geninitrd
$ grub-mkconfig -o /boot/grub/grub.cfg
$ reboot
```

## 2. Installing a new LTS kernel, nVidia drivers and setting up a day-to-day useraccount

Slackware 15.0 runs with a version 5 kernel, and at the time of writing it was running the kernel 5.15.223 and the latest LTS was 6.18.66.

```bash
$ cd /usr/src
$ wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.18.66.tar.xz
$ tar -xf linux-6.18.66.tar.xz
$ rm -f linux
$ ln -sf linux-6.18.66 linux
$ cd linux
$ zcat /proc/config.gz > .config
$ make oldconfig
$ make menuconfig # Go to Device Drivers/Graphics support/Direct Rendering Manager and disable Nouveau since we will use nVidia propriatery driver
$ make -j$(nproc)
$ make modules_install
$ cp arch/x86/boot/bzImage /boot/vmlinuz-6.18.66
$ cp System.map /boot/System.map-6.18.66
$ cp .config /boot/.config-6.18.66
$ mkinitrd -c -k 6.18.66 -m ext4 -f ext4 -r /dev/nvme0n1p3 -o /boot/initrd.gz
$ grub-mkconfig -o /boot/grub/grub.cfg
$ reboot # This will get you into your freshly compiled kernel
$ uname -r
6.18.66
$ wget https://us.download.nvidia.com/XFree86/Linux-x86_64/620.73.04/NVIDIA-Linux-x86_64-620.73.04.run # the latest driver at the time of writing
$ chmod +x NVIDIA-Linux-x86_64-620.73.04.run
$ ./NVIDIA-Linux-x86_64-620.73.04.run # run through the installation
$ adduser <username>
``` 
Next let's make the latest booted kernel always be the default kernel booting so we dont have to select it more than once.

```bash
$ sudo vim /etc/default/grub
# Edit the following lines:
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true # this one probably doesn't exist so you need to add it
```
Reboot and select your kernel once and on the next boot grub will automatically select it.

## 3. Setup multilib and Steam

Next up is Steam and multilib which is required to run Steam.

Go to [sbopkg](https://sbopkg.org/) and download the latest package.

```bash
$ sudo su
$ installpkg sbopkg-0.38.3-noarch-1_wsr.tgz # This was the version at the time of writing
$ sbopkg -r
# Will sync your libary
$ sbopkg -p steam # will create the que
$ cd /var/lib/sbopkg/queues
$ ls
steam.sqf
$ cat steam.sqf # show what is in the que file, not needed just to show what it looks like
zenity
steam
$ sbopkg -i steam.sqf # install the packages in the que
# We still need multilib on our 64-bit Slackare installation
# let's look at that in the next part.
```

You can find information on the [Slackware Multilib](https://docs.slackware.com/slackware:multilib) on this page.

```bash
$ SLACKVER=15.0
$ pwd
/root
$ mkdir multilib
$ cd multilib
$ lftp -c "open http://slackware.nl/people/alien/multilib/ ; mirror -c -e ${SLACKVER}"
$ cd ${SLACKVER}
$ upgradepkg --reinstall --install-new *.t?z
$ upgradepkg --install-new slackware64-compat32/*-compat32/*.t?z
$ emacs /etc/slackpkg/blacklist
# Add the following to the blacklist file so you wont overwrite what you installed.
[0-9]+_SBo
[0-9]+alien
[0-9]+compat32
```
## 4. Installing Wine and BattleNet to play World of Warcraft

<TODO>
