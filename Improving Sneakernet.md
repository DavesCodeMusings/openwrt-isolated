# Improving Sneakernet

> [Sneakernet](https://en.wikipedia.org/wiki/Sneakernet) - moving files between devices using physical media rather than a network connection. The term comes from walking (in sneakers) to deliver the storage device.

In many of the documents here, files are transfered by moving the microSD card in the Pi Zero W to an internet connected machine. Specifically this involves the tiny FAT (DOS) partition used to boot the Pi and requires shutting down the OpenWrt operating system each time the microSD card is moved between devices.

SFTP is an option, but that involves switching back and forth between access points on the internet connected machine. There's got to be an easier way!

Using a USB-A to micro-B adapter cable, a regular old flash drive can be used to shuttle files between the internet connected machine and the isolated OpenWrt Pi Zero.

## Required Hardware
To make this work, you'll need the following:
* USB-A (socket) to micro-B (plug) adapter. Because of space contraints on the Pi Zero, avoid bulky or right-angle adapters.
* USB (USB-A) flash drive. It doesn't need to be high capacity. Whatever you can find in a drawer should work.

## Dealing with exFAT
Most flash drives come pre-formatted. Many of these use the exFAT file system. Because of this, OpenWrt needs to know how to deal with exFAT. But, OpenWrt is not equipped to support exFAT by default.

## Downloading the exFAT Kernel Module
If you recall finding packages using information contained in _/etc/opkg/distfiles.conf_, this works the same way.

1. Display the contents of /etc/opkg/distfiles.conf with `cat /etc/opkg/distfiles.conf`
2. Look for the line that begins with _src/gz openwrt_kmods_
3. Enter the associated URL into a browser address bar on the internet connected machine.
4. Find and download the package file for _kmod-fs-exfat_

## Downloading exFAT Utilities
1. Look for the distfiles.conf line that begins with _src/gz openwrt_packages_
2. Use the associated URL on an internet connected machine.
3. Find and download _exfat-fsck_ and _exfat-mkfs_

## Transferring and Installing the Package Files
1. Use the microSD card boot partition or SFTP to get the package files over to the OpenWrt machine.
2. Start typing the installation command along with the name of the package (e.g. `opkg install kmod-fs-exfat`)
3. Press Tab to complete the filename and Enter to install.
4. Repeat for the kernel module and utility packages.

## Mount the Flash Drive
1. Find the device name using `dmesg` and looking for a message like _New USB device found_
2. Examine the lines following to determine the device name (e.g. _sd 0:0:0:0: [sda]_ with sda indicating the device name.)
3. Show the partitions with `fdisk -l /dev/sda`
4. Check the file system (e.g. `fsck.exfat /dev/sda1`)
5. Mount the file system (e.g. `mount -t exfat /dev/sda1 /mnt`)

## Troubleshooting
1. Make sure exfat support is available with `cat /proc/filesystems | grep -i exfat`
2. Verify the kernal module is loaded with `lsmod | grep -i exfat`

## Using the Flash Drive
Now instead of shutting down the OpenWrt system, you can just move the flash drive between machines to transfer files. Don't forget to unmount in Linux and Eject in Windows/Mac.

## Streamlining
1. Edit /etc/fstab to store information about the device and where to mount it.
2. Consider mounting read-only to save having to run a file system check each time.
