# Keeping Time on the OpenWrt Raspberry Pi Zero
For many years now, the de facto way of keeping time on any computer is to sync to a Network Time Protocol (NTP) server over the internet. But this method breaks down when the network is isolated. To work around this, we can add a hardware-based Real-Time Clock (RTC). This documents shows how to do that.

## Hardware Needed
This example uses a DS3231 module. These sell for less than $5(US) on Amazon. The module includes the RTC integrated circuit and a coin cell battery on a small printed circuit board. The model with the 5-pin DuPont socket header lines up perfectly on one side of a Raspberry Pi's GPIO connector without blocking the adjacent UART pins.

## Previewing the Required Steps
1. Attach the hardware module to the Pi's GPIO header.
2. Install kernel modules to support the Inter-Integrated Circuit (I2C) bus.
3. Install the kernel module to support the Real Time Clock.
4. Install kernel modules to support i2c-tools.
5. Configure the device tree to load the modules.
6. Install the I2C Tool package to detect the RTC module.
7. Detect the I2C address of the RTC module.
8. Configure rc.local to instantiate the RTC module at boot.
9. Set the clock with the correct time.
10. Install the _Chrony_ time sync utility and its dependencies.
11. Configure _Chrony_ to serve time to clients over the network.

## Attaching the Hardware
Using the preferred module, with the single row, five pin socket, align the module with the Pi's GPIO. The module's battery should be facing so it overhangs the Pi Zero's microSD card slot. The module's 3.3V power should align with pin 1 of the Raspberry Pi's GPIO header. The remaining pins inserted into the module's socket are 3, 5, 7, and 9.

> No part of the module should be connected to the 5V pins on the Pi's GPIO. This is a 3.3V module.

## Installing Kernel Modules for I2C
1. Find the URL for OpenWrt's kernel modules, like this: `grep openwrt_kmods /etc/opkg/distfeeds.conf`
2. Navigate to the URL on an internet connected machine.
3. Download the following modules: _kmod-i2c-core_ and _kmod-i2c-bcm2835_.

   > The actual module file names with have version and architecture information with them. For example, _kmod-i2c-core_6.6.110-r1_arm_arm1176jzf-s_vfp.ipk_. Use the beginning of the file name to find the closest logical match.

4. Transfer each file to the Raspberry Pi and install with `opkg install ./filename.ipk`, where filename matches the name of the downloaded file.
5. Check the output to ensure there are no errors.

## Installing Kernel Modules Dependencies for the RTC
1. Repeat the process for locating OpenWrt kernel modules.
2. Download _kmod-hwmon-core_, _kmod-regmap-core_, and _kmod-regmap-i2c_.
3. Transfer the module to the Pi and install with `opkg install`

## Installing Kernel Modules for the RTC
1. Repeat the process for locating OpenWrt kernel modules.
2. Download _kmod-rtc-ds1307_.

   > The DS3231 RTC is backward compatible with the older, less accurate DS1307. Both use the same module.

3. Transfer the module to the Pi and install with `opkg install`

## Configuring Device Tree to Load the Modules
1. Edit /boot/config.txt with vi or nano.
2. Append the following line after the _[all]_ section header: `dtparam=i2c_arm=on`
3. Save the changes to config.txt
4. Reboot the Pi to active the changes.
5. Check for success by looking for `/dev/i2c-1`

## Installing the I2C Tools Package
1. Find the package URL by looking for a distfeeds.conf line starting with `src/gz openwrt_packages`.
2. Navigate to the URL on an internet connected machine.
3. Download the following: _libi2c_, _i2c-tools_
4. Transfer the .ipk files to the Pi and install with `opkg install`

## Detecting the Address of the RTC module
1. Run `i2cdetect -y 1` to scan the devices on the first i2c bus.
2. Verify the address of 0x68 appears in the output.
3. Run `echo "ds1307 0x68" > /sys/class/i2c-dev/i2c-1/device/new_device` to instantiate the RTC.

> Remember ds3231 is backward compatible with ds1307 and uses the same module.

4. Check for success by looking for `/dev/rtc0`

## Configuring /etc/rc.local to Instantiate the RTC at Boot
1. Edit /etc/rc.local with vi or nano.
2. Before the line with _exit 0_, insert the following on a line by itself: `echo "ds1307 0x68" > /sys/class/i2c-dev/i2c-1/device/new_device`
3. Save the changes.
4. Test everything by rebooting and looking for `/dev/rtc0`

## Setting the Clock with the Correct Time
1. Run the `date` command to see the current system time. It will probably be very wrong.
2. Find an accurate source of time (www.time.gov is good and offers UTC time.)
3. Use the date command and an ISO-8601 date string to set the date and time. (e.g. `date -s 2026-12-27 16:20:00`)
4. Verify with the `date` command.
5. If the date and time are correct for UTC, copy to the RTC with the command `hwclock -w`
6. Power off, unplug, and restart the Pi, then use the `date` command to ensure everything is working correctly.

> Future adjustments to the date and time can be done using the web-based admin interface. Navigate to System > System > General Settings tab, and choose
Sync with Browser. This assumes the remote machine's time is correct.

## Installing Chrony
1. Find the URL for OpenWrt's base packages, like this: `grep openwrt_base /etc/opkg/distfeeds.conf`
2. Navigate to the URL on an internet connected machine.
3. Download the package for _libcap_ (not libcap-bin.)
4. Find and navigate to the URL for openwrt_packages.
5. Download the package for _chrony_ (not chrony-nts.)
6. Install with `opkg install` just like the others.

## Configuring Chrony to Serve Time Over NTP
1. Change directory to /etc/chrony
2. Make a backup copy of the original chrony.conf
3. Replace chrony.conf with the following lines:
   ```
   driftfile /var/run/chrony/drift
   local stratum 10
   allow 192.168.1.0/24
   rtcsync
   ```
4. Start chrony with `service chronyd start`
5. Look for evidence of Chrony serving network time with the command `netstat -ulnp`

> Be sure the allow subnet matches your configuration. If you ran `uci set network.lan.ipaddr` previously, you'll need to account for the new subnet address here as well.
