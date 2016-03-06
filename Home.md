## Introduction ##

Welcome to the android_device_asus_tf201t wiki. Here is another device tree for tf201, this one is mainly used to build [multirom](https://github.com/Tasssadar/multirom/wiki) and [TWRP](https://twrp.me/about/)-multirom.

There is an [XDA thread](http://forum.xda-developers.com/transformer-prime/development/mod-multirom-v33-unofficial-t3324283) where ready build versions can be downloaded and a lot of space for discussions is.

The [TF201](https://en.wikipedia.org/wiki/Asus_Eee_Pad_Transformer_Prime) is a device released by Asus in December 2011. It has a keyboard dock with an additional battery and is  a nice device to use Xubuntu, Lubuntu or Bodhi. These are linux desktop OSs which use a small amount of system resources. Other touchable OSs like [Sailfish OS](https://wiki.merproject.org/wiki/Sailfish) build with [Mer/libhyris](https://wiki.merproject.org/wiki/Adaptations) and Ubuntu touch will be able to run on that device. And obviously Android could be used.

To start different OSs a bootloader like multirom is needed.

It would be nice to use this old device for many more years, because the hardware is still good enough for normal day use. If you are interested in developing for it, it's relatively save with APX activated. Up to now I was always able to bring it up again.

**Known Issues**

Touch does not work in multirom - use instead volume rockers to change and power to select.

## Start developing ##

To build multirom some repositories from onmi and aosp sources are used. In addition sources for [grimlock](https://github.com/Hardslog/grimlock_kernel_asus_tegra3_unified/tree/lp5.1-lite) kernel and this repositories device tree for TF201 are used to build multirom and TWRP-multirom.

### Building Multirom for TF201 ###

#### 1. Set up build environment (compiler for arm, etc.)####
There are various instructions in the web, here are two of them [omni](http://docs.omnirom.org/Setting_Up_A_Compile_Environment), [CM](https://wiki.cyanogenmod.org/w/Development).

#### 2. Get sources, configure and build ####
Use this [manifest.xml](https://github.com/gophix/android_device_asus_tf201t/blob/master/additional/manifest/manifest.xml) in conjunction with the repo tool and download all sources needed to build multirom with this device tree and sources from [aosp](https://source.android.com/) and [omni](https://omnirom.org/)-5.1.

Get repository tool Copy the manifest.xml to your source tree directory `.repo/Manifest.xml` 

```
$ repo sync
$ . build/envsetup.sh
$ lunch mrom_tf201t-userdebug
$ make recoveryimage
$ make multirom_zip
```
Use `-j<N>` to build with N threads and maybe `showcommands`

#### 3. Test it on the device ####
Use fastboot to flash recovery.img. Fastboot is safer than nvflash for flashing images, because you get more information if something fails.

### Make device bricksafe before flashing images/ roms/ blobs ###

If you have this device just laying around and are interested in developing for Linux / Android you could start to make your device *more save* against hard-bricks and install [NvFlash](http://www.androidroot.mobi/pages/guides/tegra3-guide-nvflash/).
NvFlash allows you to access the device via [APX-mode](http://forum.xda-developers.com/wiki/APX_mode). This means that if you brick your device in ways like destroying partition layout, you will be able to repartition, reformat, and flash partition blobs from another PC, to restore it.

At least you will need 
* blob.bin (with single device-specific key)
* bricksave.img
* unlock-token.img
* factory-config.img

In addition it is very useful to have 
* flash.cfg (partition layout and filesystem config)
* matching boot.img (for partition ebt)
* matching recovery (able to flash roms)

### OpenSource view on Hardware ###

The drivers for graphics card (cardhu) and wlan (bcm3429) need binary firmware blobs.

#### tegra3 / cardhu ####
One main disadvantage is the old tegra3 driver ([cardhu](https://developer.nvidia.com/linux-tegra-rel-16)), which is only compatible to old Xorg-Xserver ABI versions. On cardhu web page are mentioned 'supported features' by Nvidia:
> X11 ABI 5, 6, 7, 8, 10, 11, 12, 13, and 14

Ubuntu 14.04 LTS Xorg-Xserver needs ABI-version 15. And because it is a firmware-blob there is no chance to build it from source and modify it to match newer X11-ABI. Another possibility to get graphics support is **open-tegra**, which seems to be a challenge at the moment. I haven't found any reports to have it running on this device.