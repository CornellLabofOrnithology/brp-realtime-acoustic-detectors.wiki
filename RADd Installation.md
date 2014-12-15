
# Raspberry Pi
Instructions for installing the Realtime Acoustic Detection daemon (RADd) on your own Raspberry Pi using a USB condensing microphone.

### Required Hardware
1. [CAD Audio U9 Condenser Microphone](http://www.amazon.com/CAD-Audio-U9-Condenser-Microphone/dp/B004P1BQG2)
2. [Raspberry Pi model B+](http://www.amazon.com/Raspberry-Pi-Model-512MB-Computer/dp/B00LPESRUK)

##### Example Embodiment
An example deployment using a [usb microphone](http://www.amazon.com/CAD-Audio-U9-Condenser-Microphone/dp/B004P1BQG2), [raspberry pi](http://www.amazon.com/Raspberry-Pi-Model-512MB-Computer/dp/B00LPESRUK) and [weatherproof enclosure (similar)](http://www.amazon.com/Estone-Waterproof-Plastic-Project-Enclosure/dp/B00JEWVF2C) from Amazon:

![Experimental housing for a raspberry pi](https://farm8.staticflickr.com/7518/15411509783_468a9ac962_z_d.jpg)

### Install Required Packages

```bash
# ensure the freshest raspbian install
$ sudo rpi-update

# make sure everything is up to date
$ sudo apt-get update

# download/install build-essentials
$ sudo apt-get install build-essential pulseaudio pulseaudio-utils alsa-utils

# download libfpc3 package (must receive directly from the Cornell Lab of Ornithology)
# install libfcp3 package
$ sudo dpkg -i libfpc3_3.0.0-1572_armhf.deb

# download run-detect (RADd) package (must receive directly from the Cornell Lab of Ornithology)
# install run-detect (RADd)
# --> many dependencies will be missing, hence the 'fix-missing' command after
$ sudo dpkg -i run-detect_2.6.8-1429_armhf.deb
$ sudo apt-get install -f --fix-missing
```

### Fix the CPU speed

```bash
# Set the CPU governor to performance so the CPU frequency does 
# not scale - http://wiki.linuxaudio.org/wiki/raspberrypi
$ echo -n performance | sudo tee /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor
```

### Update the ALSA config
Now for convenience, we should update the alsa config to use the USB microphone by default, by editing the `/etc/modprobe.d/alsa-base.conf` file and changing `options snd-usb-audio index=-2` to `options snd-usb-audio index=0`.

Sparkfun also [runs through this step.](https://learn.adafruit.com/usb-audio-cards-with-a-raspberry-pi/updating-alsa-config)

### Reboot
Reboot and you're ready to go!

```bash
$ sudo reboot
```