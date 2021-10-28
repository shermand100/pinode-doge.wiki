![PiNode-DOGE logo](https://github.com/shermand100/pinode-doge/blob/main/Images/pinode-doge-banner.png)

# Hardware

The creation of the PiNode-DOGE as a self installing script for Armbian supported Debian Bullseye OS means you can run a full Dogecoin node on dozens of devices.
As of October 2021 PiNode-DOGE can be built on top of any ARM based single board computer running [Armbian's Debian Buster OS](https://dl.armbian.com/) *(link to Armbian official download site)* or [Raspberry Pi OS](https://www.raspberrypi.com/software/). Where possible, as the project runs 'headless' the minimal or lite versions were used.

### Confirmed

| Device          | Base disk Image | Tested?|   Status  | Notes |
| :--------------:| :-------------: |:------:| :------:  |:-----:|
| Raspberry Pi 3b+| [Raspberry Pi OS](https://www.raspberrypi.com/software/)   | ✅ | ✅ |        |
| Raspberry Pi 4  | [Raspberry Pi OS](https://www.raspberrypi.com/software/)   | ✅ | ✅ |         |
| Rock 64 | [Debian Bullseye](https://www.armbian.com/rock64/)  | ✅| ✅| |
| RockPro64 | [Debian Bullseye](https://www.armbian.com/rockpro64/)  | ✅| ✅| |
| Odroid XU4      | [Debian Bullseye](https://www.armbian.com/odroid-xu4/) | ✅ | ✅ |    |
| Odroid HC1      | [Debian Bullseye](https://www.armbian.com/odroid-hc1/) | ✅ | ✅ |  |
| Odroid HC2      | [Debian Bullseye](https://www.armbian.com/odroid-hc1/) | ✅ | ✅ |   |
| Orange Pi Plus 2E| [Debian Bullseye](https://dl.armbian.com/orangepiplus2e/)  | ✅  | ✅ |   |


### Also Compatible (but so far untested)

Any devices with roughly the comparable computing power to a Raspberry Pi 3 can be used (with Armbian OS support). Ideally 2GB of RAM allows sync of the blockchain from scratch however devices with less than 2GB RAM can still be used as you will be given the opportunity to create a 2GB swap file during installation.



#### I'd love to hear from other users of their installation experience. Including devices not listed above or variants of. If you would like to contribute by being a tester please see [https://github.com/shermand100/pinode-doge/issues/1](https://github.com/shermand100/pinode-doge/issues/1) and leave your results there as a comment or the usual means via the PiNode-DOGE [Reddit](https://www.reddit.com/r/pinode/).

***

# Considerations:

## Whilst I've got your attention: (Hardware related)

Take a bit of time to plan your build.

You'll see some fairly serious builds out there made by committed tinkerers. These look great and run great but the price tag of the build can put a lot of people off. This in most cases isn't necessary...

In it's simplest and cheapest form this will run on a Raspberry Pi with a 128GB MicroSD card, but I should re-iterate the piece on limitations on the main page. If you are creating a lower budget build with older hardware your best experience with this project will be if you can copy an already sync'd blockchain from your main PC/Laptop to give your single board computer a good head-start. It is super simple to do with free software such as [WinSCP (free)](https://winscp.net/eng/index.php). Just drag and drop over your network.

The next cheapest and best performance upgrade for the money you can do is to ditch MicroSDs at the first opportunity. Where possible if your device can support "USB boot" so everything (Operating system and blockchain) can be all loaded onto USB storage then your system will last longer and run faster. USB2 is faster than MicroSD and USB3 is best. HDD is better than MicroSD, and SSDs and NVMe's are best. It's all down to cost.
In most cases you can use your standard SD card imaging software to write as you usually do but to a USB drive instead. Just google for the instructions for your hardware.