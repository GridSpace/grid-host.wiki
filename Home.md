creating a disk image on a mac:

```export DISK=disk2; diskutil umountDisk /dev/${DISK} && sudo dd if=~/Downloads/2018-11-13-raspbian-stretch-lite.img of=/dev/r${DISK} bs=1m && sync && sleep 5 && scp {$USER}@${HOST}:/etc/wpa_supplicant/wpa_supplicant.conf /Volumes/boot/ && touch /Volumes/boot/ssh```

first boot as root on new image:

```apt -y update && apt -y dist-upgrade && apt -y install g++ automake vim git fswebcam nginx && dpkg-reconfigure tzdata && vim /etc/hostname && vim /etc/hosts && vim /etc/rc.local && passwd pi```

* enable raspi cam under advanced