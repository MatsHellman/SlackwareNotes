# Install Slackware 15.0

This file contains my notes from installing Slackware 15.0 with nVidia drivers and a fresh LTS kernel. It might or might not be usefull for anyone else.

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
```
