write SD from a disk image on mac. use ```diskutil list``` to find the appropriate value for "DISK". set USER and HOST to retrieve a copy of a working wpa_supplicant.conf for wifi.

```export DISK=disk2; diskutil umountDisk /dev/${DISK} && sudo dd if=~/Downloads/2018-11-13-raspbian-stretch-lite.img of=/dev/r${DISK} bs=1m && sync && sleep 5 && scp ${USER}@${HOST}:/etc/wpa_supplicant/wpa_supplicant.conf /Volumes/boot/ && touch /Volumes/boot/ssh```

first boot as root on new image:

```apt -y update && apt -y dist-upgrade && apt -y install g++ automake vim git fswebcam nginx avrdude && dpkg-reconfigure tzdata && vim /etc/hostname && vim /etc/hosts && vim /etc/rc.local && passwd pi && raspi-config```

* enable raspi cam under ```interface options```
* add cam monitoring to /etc/rc.local

using raspberry cam (change --rot for your camera setup)

```nohup nice -n 19 raspistill -w 1600 -h 1200 -q 20 -n -o /tmp/camera.jpg -l /var/www/html/camera.jpg -tl 1000 -t 10000000 -ss 40000 -rot 270 > /tmp/camera.log 2>&1 &```

using usb webcam

```nohup fswebcam -q -d /dev/video0 -i 0 -S 10 -r 1280x720 --jpeg 30 --loop 1 --exec 'cp /var/www/html/camera.jpg.tmp /var/www/html/camera.jpg' -b /var/www/html/camera.jpg.tmp > /tmp/camera.log 2>&1 &```

prevent pi zero w lockups w/ raspistill:

* nice the process at start (noted above)
* add these lines to ```/boot/config.txt```
```# fix camera lockups
over_voltage=6
force_turbo=1
```

discover wifi networks:

```iwlist scan```

```iwconfig```

https://help.ubuntu.com/community/WifiDocs/Scan_for_Wireless_Network