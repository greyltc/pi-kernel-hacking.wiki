To enter the chroot:
```
#!/usr/bin/env bash
SDCARD_DEV=/dev/sdf
ROOT_PART=${SDCARD_DEV}2
BOOT_PART=${SDCARD_DEV}1
MNT_TARGET=/mnt
pacaur -S --needed --noconfirm qemu-user-static binfmt-support arch-install-scripts
sudo mount $ROOT_PART $MNT_TARGET
sudo mount $BOOT_PART ${MNT_TARGET}/boot
sudo cp /usr/bin/qemu-arm-static ${MNT_TARGET}/usr/bin
sudo update-binfmts --enable qemu-arm
sudo arch-chroot ${MNT_TARGET} bash
```
then to leave it:
```
#!/usr/bin/env bash
MNT_TARGET=/mnt
SDCARD_DEV=/dev/sdf
exit
sudo umount ${MNT_TARGET}/boot
sudo umount ${MNT_TARGET}
sudo eject ${SDCARD_DEV}
```