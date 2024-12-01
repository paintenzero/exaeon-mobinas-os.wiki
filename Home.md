## Bootloader (U-Boot)

Write u-boot to flash
```
dd if=u-boot-rockchip.bin of=<DEVICE> seek=64
```

## To-do

- [x] Boot debian
- [ ] Bring up Wi-Fi to have access to OS
- [ ] Flash OS to eMMC
- [ ] Bring up M.2 NVMe
- [ ] Bring up USBC gadget mode

## Create debian rootfs

Create first-stage rootfs
```
# apt install -y qemu-user-static binfmt-support debootstrap
# mkdir rootfs
# debootstrap --arch=arm64 --foreign --variant=minbase bookworm rootfs
# cp /usr/bin/qemu-aarch64-static rootfs/usr/bin/
# cp /etc/resolv.conf rootfs/etc/resolv.conf
# chroot rootfs
$ export LANG=C
$ /debootstrap/debootstrap --second-stage
```
Now create proper rootfs/etc/apt/sources.list with contents:
```
deb http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware
deb-src http://deb.debian.org/debian bookworm main contrib non-free non-free-firmware

deb http://deb.debian.org/debian bookworm-updates contrib main non-free non-free-firmware
deb-src http://deb.debian.org/debian bookworm-updates contrib main non-free non-free-firmware

deb http://deb.debian.org/debian bookworm-proposed-updates contrib main non-free non-free-firmware
deb-src http://deb.debian.org/debian bookworm-proposed-updates contrib main non-free non-free-firmware

deb http://deb.debian.org/debian bookworm-backports contrib main non-free non-free-firmware
deb-src http://deb.debian.org/debian bookworm-backports contrib main non-free non-free-firmware

deb http://security.debian.org/debian-security bookworm-security contrib main non-free non-free-firmware
deb-src http://security.debian.org/debian-security bookworm-security contrib main non-free non-free-firmware
```
And do `apt update` from chrooted environment.

Install all essential packages: `apt install -y coreutils file locales dialog vim sudo iproute2 openssh-server ntpdate ifupdown net-tools udev iputils-ping wget dosfstools unzip binutils libatomic1 e2fsprogs pciutils kmod wpasupplicant iw`

Reconfigure locales: `dpkg-reconfigure locales`

Set root password: `passwd`

Set hostname: `echo mobinas > etc/hostname`

Set timezone: `rm /etc/localtime && ln -s /usr/share/zoneinfo/Asia/Nicosia /etc/localtime`

Exit chroot environment and remove `rootfs/usr/bin/qemu-aarch64-static`.

Now you can copy rootfs to microSD card

## Linux kernel, modules and device-tree
