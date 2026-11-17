# On iMX23
<!-- tags: embedded, Linux, i.MX23, Buildroot -->
<!-- read-time: 25 minutes -->

Why bother with such rusty stuff at all? Just for fun. Kind of attached to fixing broken or incomplete things. Perhaps two and a half people might find this helpful too.

## Hardware and tested configuration
Recently, whilst tidying up my stuff after moving into a new house, I found two boards: the [Olinuxino Mini](https://www.olimex.com/Products/OLinuXino/iMX233/iMX233-OLinuXino-MINI/open-source-hardware) and the [iMX233 EVK](https://www.nxp.com/design/design-center/development-boards-and-designs/IMX23EVK). Both are built around the [iMX233 SoC](https://www.nxp.com/products/i.MX233), originally from Freescale, which later became part of NXP. The SoC has been officially obsolete for many years.

> [!TIP]
> For less patient readers: here is my [Buildroot for imx23](https://github.com/xaelsouth/buildroot/tree/feature/imx23) branch, which includes all the patches I made in an attempt to provide better support for the iMX23 platform. I hope it might be interesting to someone considering options to upgrade a fleet of iMX23-based devices.

The experiments below use the Buildroot branch above; the captured EVK logs
show Linux 6.6.143 and U-Boot 2024.04. Here is a quick summary; the Olinuxino
results are from the initial SD-card boot, before the later driver work.
The patches originally developed for U-Boot 2024.04 were subsequently
forward-ported to U-Boot 2027.01-rc1 in the
[i.MX23 U-Boot branch](https://github.com/xaelsouth/u-boot/tree/feature/imx23).

| Board | Working or demonstrated | Limitations and untested features |
| --- | --- | --- |
| Olinuxino Mini | microSD, USB host, RTC/watchdog and GPIO | Audio and TV-out did not work initially<br>JTAG, PWM, I2C, DCP and LRADC were untested |
| iMX233 EVK | SD, USB and NAND boot<br>LCD with DRM/KMS, UART, SPI Ethernet, I2C EEPROM and LRADC buttons<br>Audio and TV-out | SPI Ethernet shares pins with SD<br>8k NAND pages were untested |

The details below distinguish initial findings from later results with patches.

### Olinuxino Mini
According to the [schematics](https://github.com/OLIMEX/OLINUXINO/blob/master/HARDWARE/iMX233-OLinuXino-Mini/1.%20Latest%20hardware%20revision/iMX233-OLINUXINO-MINI%20hardware%20revision%20E/iMX233-OLINUXINO-MINI_Rev_E.pdf), the Olinuxino Mini does not exactly have a lot of hardware to test after booting from a microSD card. My initial results were:

* works: microSD card (via SPI), USB host, RTC with watchdog, GPIO
* does not work: line in, line out, composite video/TV-out
* untested: JTAG, PWM, I2C, DCP (crypto hardware), LRADC (analog to digital converter)

### iMX233 EVK
In terms of hardware, the iMX233 EVK is much more interesting; just look at the [schematics (SPF_77066.pdf)](https://www.nxp.com/downloads/en/schematics/iMX23_EVK16_DesignFiles.msi)! The board is fitted with 8-bit NAND, UART, ENC28J60 SPI Ethernet, SD card slot, an array of buttons, an LCD, I2C devices (ADC, accelerometer, 24LC128 EEPROM) and two PWM-controlled LEDs. 128MB(!) RAM is quite cool too! Maybe I could run some sort of web kiosk thing with that board... 😋, but back to reality.

After booting from SD card, the LCD lights up immediately, which means that the LCD and the PWM used for its backlight work. Check.

Sad, but SPI Ethernet is multiplexed with the SD card interface and can work only if booted from USB or NAND.

The application UART works, so at least we could use [SLIP](https://en.wikipedia.org/wiki/Serial_Line_Internet_Protocol) at no less than 115200 bps or approx. 10KB/s 😒. Anyway, check.

While trying to test the accelerometer and EEPROM on the I2C bus, I quickly realised that constantly plugging and unplugging SD card during development really sucks. So I considered ordering a [USB-SD-Mux FAST](https://linux-automation.com/en/products/usb-sd-mux-fast.html). Even its price, approx. 120€, didn't put me off, but I would have to wait for several days, or maybe even weeks, until the package arrived from Europe! Anyway, right after spending 120€ I came up with the idea of trying USB boot. Unfortunately, due to the old hardware and not very well maintained drivers and tools, I ran into a whole bunch of bugs and issues. Below I am going to describe how I tackled them.

## Getting started: Buildroot and SD card boot
An initial search on the internet brought me to the [OpenWRT iMX233 Olinuxino](https://openwrt.org/toh/olimex/imx233-olinuxino) page. The first impression was less than great. I would have expected a mature SoC platform, but looking at what is under ['Working'](https://openwrt.org/toh/olimex/imx233-olinuxino#working), it appears that almost only USB works?.. Considering 'last worked with 3.18, driver needs to be fwdported' - everything else might or might not work. To jump ahead: I just wanted to play a bit with the very cool [DirectFB2](https://directfb2.github.io) project and the LCD attached to the iMX233 EVK to see what DirectFB2 could be useful for, but... Well, it's open source, so ~~save~~ help yourselves!

The next stop for board support was [Buildroot](https://buildroot.org). Luckily enough, Buildroot includes configuration files for both boards. Having enough experience with Buildroot, I forked it at <https://github.com/xaelsouth/buildroot/tree/feature/imx23>, cloned it and then kicked off the builds from the Buildroot checkout:
```shell
(make O=output/imx233_olinuxino olimex_imx233_olinuxino_defconfig && cd output/imx233_olinuxino && make -j$(nproc))
(make O=output/imx233_evk imx23evk_defconfig && cd output/imx233_evk && make -j$(nproc))
```

Waiting ⌛ ☕ ⌛ ☕ ⌛ ...

A few coffee cups later I was confronted with sdcard.img - one for each board - ready to write to SD card. The [iMX233 readme](https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/imx23evk/readme.txt) and [Olinuxino readme](https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/olimex/imx233_olinuxino/readme.txt) explain that better than I ever could. The Olinuxino uses a microSD card, whereas the iMX233 EVK wants a full-size SD card.

## Booting via USB
According to the [Linux BSP guide](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/137522/1/i.MX23_Linux_BSP_UserGuide.pdf), the iMX23 ROM loads a so-called bootstream from the boot media configured by DIP switches or OTP fuses. It uses this to initialise the hardware and finally boot Linux. A bootstream is usually split into multiple bootlets: one initialises the power supply, the next initialises clocks and RAM, and a third optionally creates ATAGS for the Linux kernel command line. Even the Linux kernel can be considered a bootlet. Since a picture is worth a thousand words, here it is, borrowed from [i.MX23 Linux BSP User Guide](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/137522/1/i.MX23_Linux_BSP_UserGuide.pdf):
<img width="1004" height="454" alt="Screenshot from 2026-07-17 20-16-25" src="https://github.com/user-attachments/assets/5caf03dd-238f-46db-825d-9a67526fe8a9" />

Bootlets can be found in the Buildroot tree at [boot/mxs-bootlets](https://github.com/xaelsouth/buildroot/tree/feature/imx23/boot/mxs-bootlets). When using mxs-bootlets, the boot sequence is as follows:

1. power_prep for power supply initialisation
2. boot_prep for clock and RAM initialisation
3. Optional Boot (proper), which can load a device tree, an initial ramdisk if applicable, and the Linux kernel from boot media
4. The Linux kernel with an initial ramdisk and a device tree. Its command line may be populated by U-Boot, specified as bootargs in the device tree, or compiled into the kernel statically.

> [!NOTE]
> Using mxs-bootlets makes sense if long-proven bootlets for power and RAM initialisation have to be preserved.

Although mxs-bootlets work with the iMX233 EVK board, using them does not make much sense here since U-Boot replaces the bootlets with its own implementation. In that case, the bootstream includes exactly two bootlets. For example, when booting from SD card:

1. U-Boot SPL for power and RAM initialisation
2. U-Boot (proper) to boot Linux

Now enough about bootstreams and their alternatives. How to use them for USB boot?

Windows users might consider [sb_loader](https://github.com/nxp-imx/sb_loader/releases/download/1.0/sb_loader.exe). I don't know how or whether it works, sorry.

Lucky Linux users like me can use [sb_loader](https://github.com/xaelsouth/buildroot/tree/feature/imx23/package/imx-sb-loader), which is compiled as a host utility. While creating the imx-sb-loader package, I took the liberty of including the [source file](https://raw.githubusercontent.com/Rockbox/rockbox/refs/heads/master/utils/imxtools/sbtools/sbloader.c) in the package. BTW, sbloader.c was developed in 2010, 16 years ago at the time of writing, and still works - very impressive!

With sb_loader ready, I was still missing the bootstream (that ordinary file with an .sb extension) from the build artefacts folder, usually output/images. Turns out, **BR2_TARGET_UBOOT_FORMAT_SB** must be enabled for u-boot.sb to be copied along with the other binaries. With the DIP switch set to 0000 and the debug serial port (115200 8N1) connected using a USB-to-RS232 serial cable, let's boot u-boot.sb:
```shell
# Host PC
sudo output/imx233_evk/host/bin/sb_loader -d -p hid output/imx233_evk/images/u-boot.sb
Device: 066f:3780 @ 1.76
libusb: error [submit_control_transfer] submiturb failed, errno=16
Cannot probe transfer size, using default.
Transfer size: 1024
Status: Unknown Error
```

That did not go well. Also, only `HTLC` appears on the debug console. Nothing else happens. The [Linux BSP guide](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/137522/1/i.MX23_Linux_BSP_UserGuide.pdf) reveals that **L** is LOAD and **C** is CALL. BootROM loads and calls U-Boot SPL, which gets stuck there for an unknown reason, whilst the same code works when booting from SD card 😕. Nah, at least something works! (Reading this, one might recognise how low my expectations of finding something working already are.)

... here I was digging for three half-days ...

It turns out that something in U-Boot SPL must have gone wrong with the RAM size detection. After applying this [change](https://github.com/xaelsouth/u-boot/commit/f9df305085db21490f46c8233a0b88d0ac607b58) I can finally see the U-Boot prompt, yay!
```console
HTLCLJ

U-Boot 2024.04 (Jul 10 2026 - 19:13:50 +1200)

CPU:   Freescale i.MX23 rev1.3 at 454 MHz
BOOT:  USB
DRAM:  128 MiB
Core:  22 devices, 15 uclasses, devicetree: separate
NAND:  4096 MiB
MMC:   MXS MMC: 0
Loading Environment from MMC... MMC: no card present
*** Warning - No block device, using default environment

Loading Environment from nowhere... OK
In:    serial
Out:   serial
Err:   serial
Hit any key to stop autoboot:  0
=>
```

The disadvantage of the patch mentioned above is that the correct RAM size must be hard-coded as **PHYS_SDRAM_1_SIZE**.

The ```boot``` command would now boot Linux from SD card, which is not exactly what I wanted. My goal was using SPI Ethernet (ENC28J60) to load Linux kernel image via tftp what would be blocked by SD card. Also, at this point I couldn't use NAND to load the Linux kernel because the MXS NAND driver for iMX23 was sort of unsupported. Bump.

Another bump came when I wanted to enable the ENC28J60 driver in U-Boot. I remembered U-Boot having this driver (yes, I'm that old), but it had been removed a long time ago due to its incompatibility with device tree and poor(?) quality. And I did not want to bother with bringing it back. Maybe later. Maybe. Later. Means never.

> [!NOTE]
> Update from "never" on 2026-Nov-08: I added both [USB gadget networking](#usb-networking) and [SPI Ethernet support](#spi-ethernet-in-u-boot) to the i.MX23 U-Boot branch.

The solution to 'where-to-get-the-Linux-kernel-to-load' problem was to create a bootstream with a preloaded [ITB file](https://docs.u-boot.org/en/v2024.04/usage/fit/howto.html) containing Linux, an initial ramdisk and a device tree. I used the following bootstream template, the [elftosb tool](https://github.com/xaelsouth/buildroot/tree/feature/imx23/package/elftosb) and a **post-build.sh** script to replace %WHATEVER% with the full paths of the associated files:
```text
options {
	driveTag = 0x00;
	flags = 0x01;
}

sources {
	u_boot_spl="%UBOOT_SPL%";
	u_boot="%UBOOT_BIN%";
	itb_image="%ITB_IMAGE%";
}

section (0) {
	load u_boot_spl > 0x1000;
	call 0x1000;

	// Load ITB image 0x46000000
	load itb_image > 0x46000000;

	load u_boot  > 0x40002000;
	jump 0x40002000;
}
```

> [!NOTE]
> The [elftosb](https://github.com/xaelsouth/buildroot/tree/feature/imx23/package/elftosb) package had to be activated as a host package. I don't know why, but despite being among the packages it was not included in package/Config.host.in.

Now Linux can boot nicely:
<details>
<summary>Click to view USB boot output</summary>

```console
HTLCLLJ

U-Boot 2024.04 (Jul 10 2026 - 19:13:50 +1200)

CPU:   Freescale i.MX23 rev1.3 at 454 MHz
BOOT:  USB
DRAM:  128 MiB
Core:  22 devices, 15 uclasses, devicetree: separate
NAND:  4096 MiB
MMC:   MXS MMC: 0
Loading Environment from MMC... MMC: no card present
*** Warning - No block device, using default environment

Loading Environment from nowhere... OK
In:    serial
Out:   serial
Err:   serial
Hit any key to stop autoboot:  0
MMC: no card present
MMC: no card present
Try booting from ITB at 0x46000000
## Loading kernel from FIT Image at 46000000 ...
   Using 'config-imx23-evk-enc28j60' configuration
   Verifying Hash Integrity ... OK
   Trying 'kernel' kernel subimage
     Description:  Kernel
     Type:         Kernel Image
     Compression:  uncompressed
     Data Start:   0x460000b4
     Data Size:    6737048 Bytes = 6.4 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x42000000
     Entry Point:  0x42000000
     Hash algo:    sha256
     Hash value:   f237d652f1c62d43abbfd604d9030ae348a3f956b2a1caae445c1c5c5234374e
   Verifying Hash Integrity ... sha256+ OK
## Loading ramdisk from FIT Image at 46000000 ...
   Using 'config-imx23-evk-enc28j60' configuration
   Verifying Hash Integrity ... OK
   Trying 'ramdisk' ramdisk subimage
     Description:  Ramdisk
     Type:         RAMDisk Image
     Compression:  uncompressed
     Data Start:   0x4666ce38
     Data Size:    5830130 Bytes = 5.6 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x43000000
     Entry Point:  unavailable
     Hash algo:    sha256
     Hash value:   c1b62d1f366459a64f55fe07a823ccecd8ce3eab0d00d6a02b6a2e280788ed00
   Verifying Hash Integrity ... sha256+ OK
   Loading ramdisk from 0x4666ce38 to 0x43000000
## Loading fdt from FIT Image at 46000000 ...
   Using 'config-imx23-evk-enc28j60' configuration
   Verifying Hash Integrity ... OK
   Trying 'fdt-imx23-evk-enc28j60' fdt subimage
     Description:  Device Tree: imx23-evk-enc28j60
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x46bfc530
     Data Size:    13569 Bytes = 13.3 KiB
     Architecture: Unknown Architecture
     Load Address: 0x41000000
     Hash algo:    sha256
     Hash value:   b3b7c6179eeba6b6f0ca10d368ca6316f01837bbf28a86fb864c20b57ec31c43
   Verifying Hash Integrity ... sha256+ OK
   Loading fdt from 0x46bfc530 to 0x41000000
   Booting using the fdt blob at 0x41000000
Working FDT set to 41000000
   Loading Kernel Image to 42000000
   Loading Ramdisk to 475c3000, end 47b525f2 ... OK
   Loading Device Tree to 475bc000, end 475c2500 ... OK
Working FDT set to 475bc000

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 6.6.143 (xael@laptop) (arm-linux-gcc.br_real (Buildroot 2021.11-18033-g83947c7bb6) 14.3.0, GNU ld (GNU Binutils) 2.43.1) #1 Fri Jul 10 19:31:32 NZST 2026
[    0.000000] CPU: ARM926EJ-S [41069265] revision 5 (ARMv5TEJ), cr=0005317f
[    0.000000] CPU: VIVT data cache, VIVT instruction cache
[    0.000000] OF: fdt: Machine model: Freescale i.MX23 Evaluation Kit
[    0.000000] Memory policy: Data cache writeback
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x0000000040000000-0x0000000047ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000040000000-0x0000000047ffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000040000000-0x0000000047ffffff]
[    0.000000] Kernel command line: console=ttyAMA0,115200 root=/dev/ram0 rw rootwait=30
[    0.000000] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes, linear)
[    0.000000] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 32512
[    0.000000] mem auto-init: stack:all(zero), heap alloc:off, heap free:off
[    0.000000] Memory: 103396K/131072K available (9455K kernel code, 1228K rwdata, 3016K rodata, 256K init, 6534K bss, 27676K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] Running RCU self tests
[    0.000000] Running RCU synchronous self tests
[    0.000000] NR_IRQS: 16, nr_irqs: 16, preallocated irqs: 16
[    0.000000] clocksource: mxs_timer: mask: 0xffff max_cycles: 0xffff, max_idle_ns: 911346093 ns
[    0.000000] Console: colour dummy device 80x30
[    0.000000] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
[    0.000000] ... MAX_LOCKDEP_SUBCLASSES:  8
[    0.000000] ... MAX_LOCK_DEPTH:          48
[    0.000000] ... MAX_LOCKDEP_KEYS:        8192
[    0.000000] ... CLASSHASH_SIZE:          4096
[    0.000000] ... MAX_LOCKDEP_ENTRIES:     32768
[    0.000000] ... MAX_LOCKDEP_CHAINS:      65536
[    0.000000] ... CHAINHASH_SIZE:          32768
[    0.000000]  memory used by lock dependency info: 4125 kB
[    0.000000]  memory used for stack traces: 2112 kB
[    0.000000]  per task-struct memory footprint: 1536 bytes
[    0.000000] sched_clock: 32 bits at 100 Hz, resolution 10000000ns, wraps every 21474836475000000ns
[    0.000000] Calibrating delay loop... 227.32 BogoMIPS (lpj=1136640)
[    0.080000] CPU: Testing write buffer coherency: ok
[    0.080000] pid_max: default: 32768 minimum: 301
[    0.080000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.080000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.110000] Setting up static identity map for 0x40008400 - 0x40008458
[    0.130000] devtmpfs: initialized
[    0.200000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.200000] futex hash table entries: 256 (order: 2, 12288 bytes, linear)
[    0.210000] pinctrl core: initialized pinctrl subsystem
[    0.240000] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.240000] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.300000] /apb@80000000/apbh@80000000/pinctrl@80018000: Fixed dependency cycle(s) with /apb@80000000/apbh@80000000/pinctrl@80018000/hog@0
[    0.360000] gpio gpiochip0: Static allocation of GPIO base is deprecated, use dynamic allocation.
[    0.390000] gpio gpiochip1: Static allocation of GPIO base is deprecated, use dynamic allocation.
[    0.430000] gpio gpiochip2: Static allocation of GPIO base is deprecated, use dynamic allocation.
[    0.500000] /apb@80000000/apbh@80000000/lcdif@80030000: Fixed dependency cycle(s) with /panel
[    0.500000] /panel: Fixed dependency cycle(s) with /apb@80000000/apbh@80000000/lcdif@80030000
[    0.520000] Serial: AMBA PL011 UART driver
[    0.540000] 80070000.serial: ttyAMA0 at MMIO 0x80070000 (irq = 116, base_baud = 0) is a PL011 rev2
[    0.540000] printk: console [ttyAMA0] enabled
[    0.890000] SCSI subsystem initialized
[    0.900000] regulator-vddio-sd0 enforce active low on GPIO handle
[    0.930000] usbcore: registered new interface driver usbfs
[    0.960000] usbcore: registered new interface driver hub
[    0.960000] usbcore: registered new device driver usb
[    0.980000] pps_core: LinuxPPS API ver. 1 registered
[    0.990000] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.000000] PTP clock support registered
[    1.020000] Advanced Linux Sound Architecture Driver Initialized.
[    1.080000] clocksource: Switched to clocksource mxs_timer
[    1.580000] NET: Registered PF_INET protocol family
[    1.590000] IP idents hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    1.640000] tcp_listen_portaddr_hash hash table entries: 128 (order: 1, 5120 bytes, linear)
[    1.650000] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    1.660000] TCP established hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    1.670000] TCP bind hash table entries: 1024 (order: 5, 81920 bytes, linear)
[    1.680000] TCP: Hash tables configured (established 1024 bind 1024)
[    1.710000] UDP hash table entries: 256 (order: 3, 24576 bytes, linear)
[    1.720000] UDP-Lite hash table entries: 256 (order: 3, 24576 bytes, linear)
[    1.730000] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    1.740000] RPC: Registered named UNIX socket transport module.
[    1.750000] RPC: Registered udp transport module.
[    1.760000] RPC: Registered tcp transport module.
[    1.760000] RPC: Registered tcp-with-tls transport module.
[    1.770000] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    1.830000] Unpacking initramfs...
[    5.000000] workingset: timestamp_bits=30 max_order=15 bucket_order=0
[    5.020000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    5.040000] NFS: Registering the id_resolver key type
[    5.060000] Key type id_resolver registered
[    5.060000] Key type id_legacy registered
[    5.080000] ntfs3: Read-only LZX/Xpress compression included
[    5.080000] jffs2: version 2.2. (NAND) © 2001-2006 Red Hat, Inc.
[    5.100000] NET: Registered PF_ALG protocol family
[    5.100000] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 248)
[    5.110000] io scheduler mq-deadline registered
[    5.120000] io scheduler kyber registered
[    5.140000] io scheduler bfq registered
[    5.260000] mxs-dma 80004000.dma-controller: initialized
[    5.320000] mxs-dma 80024000.dma-controller: initialized
[    5.360000] 8006c000.serial: ttyAPP0 at MMIO 0x8006c000 (irq = 118, base_baud = 1500000) is a 8006c000.serial
[    5.380000] mxs-auart 8006c000.serial: Found APPUART 3.0.0
[    5.500000] [drm] Initialized mxsfb-drm 1.0.0 20160824 for 80030000.lcdif on minor 0
[    5.760000] Console: switching to colour frame buffer device 100x30
[    5.790000] mxsfb 80030000.lcdif: [drm] fb0: mxsfb-drmdrmfb frame buffer device
[    5.880000] gpmi-nand 8000c000.nand-controller: clock setting: expected 22000000, got 21818182
[    5.910000] nand: device found, Manufacturer ID: 0xec, Chip ID: 0xd7
[    5.920000] nand: Samsung NAND 4GiB 3,3V 8-bit
[    5.920000] nand: 4096 MiB, MLC, erase size: 512 KiB, page size: 4096, OOB size: 218
[    5.950000] gpmi-nand 8000c000.nand-controller: clock setting: expected 22000000, got 21818182
[    5.960000] gpmi-nand 8000c000.nand-controller: Scanning for an NCB fingerprint...
[    5.990000] gpmi-nand 8000c000.nand-controller: 	Found a fingerprint
[    6.000000] Scanning device for bad blocks
[    6.190000] Bad eraseblock 137 at 0x000004480000
[    8.090000] Freeing initrd memory: 5696K
[   10.860000] Bad eraseblock 5162 at 0x0000a1500000
[   11.110000] Bad eraseblock 5475 at 0x0000ab180000
[   11.190000] Bad eraseblock 5573 at 0x0000ae280000
[   12.180000] Bad eraseblock 6872 at 0x0000d6c00000
[   12.270000] Bad eraseblock 6976 at 0x0000da000000
[   12.500000] Bad eraseblock 7278 at 0x0000e3700000
[   12.720000] random: crng init done
[   13.220000] 8 fixed-partitions partitions found on MTD device gpmi-nand
[   13.220000] Creating 8 MTD partitions on "gpmi-nand":
[   13.230000] 0x000000000000-0x000004000000 : "boot"
[   13.290000] 0x000004000000-0x000005000000 : "env1"
[   13.330000] 0x000005000000-0x000006000000 : "env2"
[   13.360000] 0x000006000000-0x000016000000 : "rootfs1"
[   13.400000] 0x000016000000-0x000026000000 : "rootfs2"
[   13.440000] 0x000026000000-0x000036000000 : "data1"
[   13.480000] 0x000036000000-0x000046000000 : "data2"
[   13.520000] 0x000046000000-0x000100000000 : "spare"
[   13.620000] gpmi-nand 8000c000.nand-controller: driver registered.
[   13.690000] tun: Universal TUN/TAP device driver, 1.6
[   13.710000] enc28j60 spi0.0: Ethernet driver 1.02 loaded
[   13.750000] SLIP: version 0.8.4-NET3.019-NEWTTY (dynamic channels, max=256).
[   13.760000] CSLIP: code copyright 1989 Regents of the University of California.
[   13.770000] usbcore: registered new interface driver asix
[   13.780000] usbcore: registered new interface driver ax88179_178a
[   13.780000] usbcore: registered new interface driver cdc_ether
[   13.790000] usbcore: registered new interface driver smsc95xx
[   13.800000] usbcore: registered new interface driver net1080
[   13.810000] usbcore: registered new interface driver cdc_subset
[   13.810000] usbcore: registered new interface driver zaurus
[   13.820000] usbcore: registered new interface driver cdc_ncm
[   13.830000] usbcore: registered new interface driver r8153_ecm
[   13.840000] usbcore: registered new interface driver usb-storage
[   13.890000] ------------[ cut here ]------------
[   13.890000] WARNING: CPU: 0 PID: 1 at drivers/base/platform.c:450 __platform_get_irq_byname+0xb4/0xd0
[   13.900000] 0 might be an invalid IRQ number
[   13.910000] Modules linked in:
[   13.910000] CPU: 0 PID: 1 Comm: swapper Not tainted 6.6.143 #1
[   13.910000] Hardware name: Freescale MXS (Device Tree)
[   13.910000]  unwind_backtrace from show_stack+0x10/0x14
[   13.910000]  show_stack from dump_stack_lvl+0x38/0x4c
[   13.910000]  dump_stack_lvl from __warn+0x78/0x138
[   13.910000]  __warn from warn_slowpath_fmt+0x94/0xcc
[   13.910000]  warn_slowpath_fmt from __platform_get_irq_byname+0xb4/0xd0
[   13.910000]  __platform_get_irq_byname from platform_get_irq_byname+0x10/0x30
[   13.910000]  platform_get_irq_byname from mxs_lradc_ts_probe+0x18c/0x378
[   13.910000]  mxs_lradc_ts_probe from platform_probe+0x58/0xb4
[   13.910000]  platform_probe from really_probe+0xc4/0x2dc
[   13.910000]  really_probe from __driver_probe_device+0x90/0x1c4
[   13.910000]  __driver_probe_device from driver_probe_device+0x30/0x11c
[   13.910000]  driver_probe_device from __driver_attach+0x94/0x18c
[   13.910000]  __driver_attach from bus_for_each_dev+0x7c/0xd0
[   13.910000]  bus_for_each_dev from bus_add_driver+0xc4/0x1ec
[   13.910000]  bus_add_driver from driver_register+0x80/0x118
[   13.910000]  driver_register from do_one_initcall+0x60/0x238
[   13.910000]  do_one_initcall from kernel_init_freeable+0x194/0x220
[   13.910000]  kernel_init_freeable from kernel_init+0x10/0x108
[   13.910000]  kernel_init from ret_from_fork+0x14/0x38
[   13.910000] Exception stack(0xc8819fb0 to 0xc8819ff8)
[   13.910000] 9fa0:                                     00000000 00000000 00000000 00000000
[   13.910000] 9fc0: 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
[   13.910000] 9fe0: 00000000 00000000 00000000 00000000 00000013 00000000
[   14.070000] irq event stamp: 342137
[   14.070000] hardirqs last  enabled at (342145): [<c00714c0>] console_unlock+0x138/0x168
[   14.080000] hardirqs last disabled at (342154): [<c00714ac>] console_unlock+0x124/0x168
[   14.090000] softirqs last  enabled at (342136): [<c001ff54>] handle_softirqs+0x31c/0x410
[   14.090000] softirqs last disabled at (342125): [<c00201e0>] __irq_exit_rcu+0x12c/0x164
[   14.100000] ---[ end trace 0000000000000000 ]---
[   14.120000] input: mxs-lradc-ts as /devices/soc0/80000000.apb/80040000.apbx/80050000.lradc/mxs-lradc-ts/input/input0
[   14.150000] stmp3xxx-rtc 8005c000.rtc: registered as rtc0
[   14.150000] stmp3xxx-rtc 8005c000.rtc: setting system clock to 1970-01-01T00:08:24 UTC (504)
[   14.170000] i2c_dev: i2c /dev entries driver
[   14.190000] stmp3xxx_rtc_wdt stmp3xxx_rtc_wdt: initialized watchdog with heartbeat 19s
[   14.210000] mxs-dcp 80028000.crypto: initialized
[   14.220000] mxs-dcp 80028000.crypto: Not in Trusted or Secure State, Non-volatile Test Key in effect
[   14.250000] usbcore: registered new interface driver usbhid
[   14.250000] usbhid: USB HID core driver
[   14.320000] mxs-builtin-codec 80048000.mxs-builtin-codec: Registered mxs-builtin-codec
[   14.340000] mxs-builtin-cpu-dai 80048000.mxs-builtin-cpu-dai: Registered mxs-adc-pcm-driver
[   14.350000] mxs-builtin-cpu-dai 80048000.mxs-builtin-cpu-dai: Registered mxs-builtin-codec-dai
[   14.370000] NET: Registered PF_PACKET protocol family
[   14.370000] Key type dns_resolver registered
[   14.490000] registered taskstats version 1
[   14.800000] at24 0-0050: supply vcc not found, using dummy regulator
[   14.830000] at24 0-0050: 16384 byte 24lc128 EEPROM, writable, 64 bytes/write
[   14.850000] input: adc-keys as /devices/soc0/adc-keys/input/input1
[   14.930000] clk: Disabling unused clocks
[   14.950000] ALSA device list:
[   14.950000]   #0: mxs-builtin-audio
[   14.960000] uart-pl011 80070000.serial: no DMA platform data
[   14.980000] Freeing unused kernel image (initmem) memory: 256K
[   14.980000] Kernel memory protection not selected by kernel config.
[   14.990000] Run /init as init process
Saving 256 bits of creditable seed for next boot
Starting syslogd: OK
Starting klogd: OK
Running sysctl: OK
Starting mdev... OK
Starting network: OK
Starting crond: OK

Welcome to Buildroot
buildroot login:
```

</details>

SPI Ethernet is still blocked by the SD card interface; that needs to be fixed in the device tree. The line ```enc28j60 spi0.0: Ethernet driver 1.02 loaded``` in the log above is a bit misleading, as it only says that the driver was loaded, not that the hardware is usable.

## Booting via NAND
The following EVK experiment builds on the USB boot above and uses the patched
[kobs-ng](#kobs-ng), together with the NAND and DCP driver work described in
[Hardware and driver findings](#hardware-and-driver-findings). Keep a working
USB recovery path before changing NAND.

There are two thoughts I would eagerly like to share about using NAND in embedded devices:

1. Using _raw_ NAND must definitely be banned from the embedded world.
2. Using _raw_ NAND might be allowed only in very low-cost consumer devices whose lifetime is often limited to a couple of years.

When using NAND in their devices, developers are required to maintain _ALL_ related tools specific to their chosen SoC for years, even after the SoC platform has become officially obsolete! Industrial-grade devices are often developed for a service period of ten years, which, at the suggestion of marketing and other very important departments, will be prolonged by another ten almost _always_.

NAND tools must be SoC-specific because each SoC integrates its own NAND Flash Controller (NFC), e.g. the GPMI NAND controller for the iMX series. These controllers determine how data is physically accessed and protected with error correction codes, making generic tools incompatible across different hardware platforms.

What else adds to the complexity?

* proprietary hardware interfaces: every SoC manufacturer designs their NFC differently. Tools must utilize hardware-specific commands to communicate with the chip.
* vendor-specific ECC: raw NAND flash requires error correction code (ECC) to prevent data corruption. Because different SoCs use different ECC algorithms, the tools must encode/decode data exactly as the target SoC expects it.
* bad block management (BBM): SoCs employ proprietary software or hardware schemes to map around physically defective memory blocks. Generic tools cannot inherently parse these custom bad block tables.
* BootROM & security protocols: SoCs use secure boot chains with custom encryption keys, headers, and authentication methods. Tools must package firmware images precisely according to these SoC-enforced constraints => iMX23 bootstream.
* flashing & recovery mechanisms: recovery modes for unbootable boards rely on SoC-specific ROM codes. Tools use these vendor-developed USB/UART protocols to bypass broken operating systems and push fresh bootloaders.

That's probably why all sensible developers would rather use eMMC with standard tools! (In the meantime, I'm gonna get a T-shirt with the quote "I love eMMC!" on it.)

### kobs-ng
When configured to boot from NAND (DIP switch 0100), the iMX23 searches for a bootstream in a specific format, written to NAND flash using a specific pattern. This pattern is intended to let the SoC boot even if a copy of the bootstream is affected by a bad block.

[kobs-ng](https://github.com/xaelsouth/buildroot/tree/feature/imx23/package/freescale-imx/imx-kobs) is the tool of choice when a bootstream must be written to NAND. The only thing is - it did not work with iMX23 and the 6.6.y Linux kernel.

Long story short: I used the [NAND simulator](http://www.linux-mtd.infradead.org/faq/nand.html#L_nand_nandsim) to debug kobs-ng and craft a patch. The patch can be found here <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/imx-kobs/0001-added-support-for-imx23-and-dcp.patch>. What does it include?

* iMX23/iMX28 SoC detection
* bugfixes
* removed annoying warnings
* DCP crypto hardware can be used to program devices with crypto keys set

### 2k vs. 4k NAND page size
Using nandsim to get kobs-ng working was helpful, but the ultimate proof that iMX23 can boot from NAND is, obviously, iMX23 booting from NAND. And, as always, it did not work with the iMX23 EVK at first. BootROM was showing 0x80508003 (Unable to find LDLB), see [iMX23 ROM error codes](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/54683/1/IMX23_ROM_Error_Codes.pdf). At least it could find the NCB.

While kobs-ng did not work with the iMX23 EVK, it _did_ work fine when programming a custom board with NAND page size = 2k and erase block size = 128k. To recap, the iMX23 EVK has Samsung NAND flash with page size = 4k and erase block size = 512k.

After trying multiple weird things and reading the reference manual for another three half-days, I finally found the answer. No, not 42 yet 64. BootROM's search-count setting is expressed in 64-page blocks. Meanwhile, kobs-ng uses an erase block as its stride: the Samsung NAND has 512k/4k = 128 pages per erase block. The OTP fuse controls how many 64-page blocks BootROM skips:
<img width="942" height="64" alt="Screenshot from 2026-07-19 13-16-22" src="https://github.com/user-attachments/assets/0a609c01-ad2e-4419-a80d-3b183bc03075" />

The reference-manual excerpt describes `BOOT_SEARCH_COUNT` as the number of
64-page blocks skipped when searching; its default value of 0 means four such
blocks, or **256 pages**. In the patched kobs-ng, the size of one search area
is calculated in erase blocks. For the default BootROM setting, the two
search-area sizes therefore need to agree:

```text
4 × 64 pages = 2^search_exponent × (erase block size / page size)
```

On the EVK, `--search_exponent=1` gives `2 × (512 KiB / 4 KiB) = 256`
pages. On my 2 KiB-page custom board, the default exponent of 2 gives
`4 × (128 KiB / 2 KiB) = 256` pages. This matches the search-area
boundaries; the placement of copies within those areas and bad blocks also
matter. I did not test changing the fuse.

So the solution was to pass the ```--search_exponent=1``` argument to kobs-ng. ```linux-itb.sb``` is the same bootstream containing an ITB file that I used to boot from USB, see [Booting via USB](#booting-via-usb):

> [!WARNING]
> The following command writes to NAND and erases blocks. Verify the target,
> back up any data you need, and make sure USB recovery is available first.
<details>
<summary>Click to view NAND bootstream programming output</summary>

```console
# kobs-ng -d -v -0 -w --search_exponent=1 linux-itb.sb
MTD CONFIG:
  chip_0_device_path = "/dev/mtd0"
  chip_1_device_path = "(null)"
  search_exponent = 1
  data_setup_time = 80
  data_hold_time = 60
  address_setup_time = 25
  data_sample_time = 6
  row_address_size = 3
  column_address_size = 2
  read_command_code1 = 0
  read_command_code2 = 48
  boot_stream_major_ver[ 7645.560000] trusted_key: kobs-ng sent an empty control message without MSG_MORE.
sion = 1
  boot_stream_minor_version = 0
  boot_stream_sub_version = 0
  ncb_version = 3
  boot_stream_1_address = 0
  boot_stream_2_address = 0
  secondary_boot_stream_off_in_MB = 64
/linux-itb.sb: verifying using key 'OTP_KEY_0'
boot image header:
  m_digest = 5b5d3464b76174cb9cdd554c6566c884d60323c7
  m_signature = STMP
  m_majorVersion = 1
  m_minorVersion = 1
  m_flags = ROM_DISPLAY_PROGRESS (1)
  m_imageBlocks = 827628
  m_firstBootTagBlock = 9
  m_firstBootableSectionID = 0
  m_keyCount = 1
  m_keyDictionaryBlock = 7
  m_headerBlocks = 6
  m_sectionCount = 1
  m_sectionHeaderSize = 1
  m_timestamp = Sun Jul 12 20:14:51 2026
  m_productVersion.m_major = 0x9909
  m_productVersion.m_minor = 0x9909
  m_productVersion.m_revision = 0x9909
  m_componentVersion.m_major = 0x9909
  m_componentVersion.m_minor = 0x9909
  m_componentVersion.m_revision = 0x9909
  m_driveTag = 0
* Using device stored OTP key
section header #0:
  m_identifier = 0
  m_offset = 10
  m_length = 827616
  m_flags = ROM_SECTION_BOOTABLE (0x1)
* calculated-mac = 786947340d750a442be41e1e4daddb69
dek dictionary entry #0:
  m_mac = 786947340d750a442be41e1e4daddb69
  m_dek = f07306a86ea0e1cadcc3a188af9b5d25
* Key matched at #0
* session_key = 53db00645a7e536efefe61a83e4fcc78
LOAD m_address=0x00001000 m_count=0x00001b34
CALL m_address=0x00001000 m_data=0x00000000
LOAD m_address=0x46000000 m_count=0x00c033a3
LOAD m_address=0x40002000 m_count=0x0009bebc
JUMP m_address=0x40002000 m_data=0x00000000
* read SHA1 = 4070af5e2c6c24fd8a7ee515135d397791754691
* calc SHA1 = 4070af5e2c6c24fd8a7ee515135d397791754691
/linux-itb.sb: is a valid bootstream for key 'OTP_KEY_0'
mtd: Linux 6.6
mtd: use new bch layout raw access mode
mtd: opening: "/dev/mtd0"
Cannot open NFC geometry node: "/sys/bus/platform/devices/gpmi-nfc.0/nfc_geometry", but we can calculate it ourselves.NFC geometry :
	ECC Strength       : 16
	Page Size in Bytes : 4314
	Metadata size      : 10
	ECC Chunk Size in byte : 512
	ECC Chunk count        : 8
	Block Mark Byte Offset : 0
	Block Mark Bit Offset  : 0
====================================================
mtd: opened '/dev/mtd0' - '(null)'
mtd: max_bootstream_sz = 30408704
mtd: bootstream_sz = 13242048
mtd: #1 0x00600000 - 0x02300000 (0x012a0ec0)
mtd: #2 0x02300000 - 0x04000000 (0x02fa0ec0)
NCB
  m_NANDTiming.m_u8DataSetup = 80
  m_NANDTiming.m_u8DataHold = 60
  m_NANDTiming.m_u8AddressSetup = 25
  m_NANDTiming.m_u8DSAMPLE_TIME = 6
  m_u32DataPageSize = 4096
  m_u32TotalPageSize = 4314
  m_u32SectorsPerBlock = 256
  m_u32SectorInPageMask = 1
  m_u32SectorToPageShift = 1
  m_u32NumberOfNANDs = 1
  m_u32NumRowBytes = 3
  m_u32NumColumnBytes = 2
  m_u32TotalInternalDie = 1
  m_u32InternalPlanesPerDie = 1
  m_u32CellType = 0
  m_u32ECCType = 10
  m_u32EccBlock0Size = 512
  m_u32EccBlockNSize = 512
  m_u32EccBlock0EccLevel = 10
  m_u32NumEccBlocksPerPage = 7
  m_u32MetadataBytes = 10
  m_u32EraseThreshold = 0
  m_u32Read1stCode = 0
  m_u32Read2ndCode = 48
  m_u32BootPatch = 0
  m_u32PatchSectors = 0
  m_u32Firmware_startingNAND2 = 0
LDLB
  LDLB_Version.m_u16Major = 1
  LDLB_Version.m_u16Minor = 0
  LDLB_Version.m_u16Sub = 0
  m_u32NANDBitmap = 0
  m_u32Firmware_startingNAND = 0
  m_u32Firmware_startingSector = 3072
  m_u32Firmware_sectorStride = 0
  m_uSectorsInFirmware = 6466
  m_u32Firmware_startingNAND2 = 0
  m_u32Firmware_startingSector2 = 17920
  m_u32Firmware_sectorStride2 = 0
  m_uSectorsInFirmware2 = 6466
  FirmwareVersion.m_u16Major = 1
  FirmwareVersion.m_u16Minor = 0
  FirmwareVersion.m_u16Sub = 0
  FirmwareVersion.m_u16Reserved = 0
  m_u32DiscoveredBBTableSector = 2048
  m_u32DiscoveredBBTableSector2 = 2560
DBBT
  m_u32NumberBB_NAND0 = 0
  m_u32NumberBB_NAND1 = 0
  m_u32NumberBB_NAND2 = 0
  m_u32NumberBB_NAND3 = 0
  m_u32Number2KPagesBB_NAND0 = 0
  m_u32Number2KPagesBB_NAND1 = 0
  m_u32Number2KPagesBB_NAND2 = 0
  m_u32Number2KPagesBB_NAND3 = 0
Firmware: image #0 @ 0x600000 size 0xca1000 - available 0x1d00000
Firmware: image #1 @ 0x2300000 size 0xca1000 - available 0x1d00000
mtd: Writting firmware image #0 @0: 0x00600000 - 0x012a1000
mtd: erasing @0:0x600000-0x680000
mtd: erasing @0:0x680000-0x700000
mtd: erasing @0:0x700000-0x780000
mtd: erasing @0:0x780000-0x800000
mtd: erasing @0:0x800000-0x880000
mtd: erasing @0:0x880000-0x900000
mtd: erasing @0:0x900000-0x980000
mtd: erasing @0:0x980000-0xa00000
mtd: erasing @0:0xa00000-0xa80000
mtd: erasing @0:0xa80000-0xb00000
mtd: erasing @0:0xb00000-0xb80000
mtd: erasing @0:0xb80000-0xc00000
mtd: erasing @0:0xc00000-0xc80000
mtd: erasing @0:0xc80000-0xd00000
mtd: erasing @0:0xd00000-0xd80000
mtd: erasing @0:0xd80000-0xe00000
mtd: erasing @0:0xe00000-0xe80000
mtd: erasing @0:0xe80000-0xf00000
mtd: erasing @0:0xf00000-0xf80000
mtd: erasing @0:0xf80000-0x1000000
mtd: erasing @0:0x1000000-0x1080000
mtd: erasing @0:0x1080000-0x1100000
mtd: erasing @0:0x1100000-0x1180000
mtd: erasing @0:0x1180000-0x1200000
mtd: erasing @0:0x1200000-0x1280000
mtd: erasing @0:0x1280000-0x1300000
mtd: Writting firmware image #1 @0: 0x02300000 - 0x02fa1000
mtd: erasing @0:0x2300000-0x2380000
mtd: erasing @0:0x2380000-0x2400000
mtd: erasing @0:0x2400000-0x2480000
mtd: erasing @0:0x2480000-0x2500000
mtd: erasing @0:0x2500000-0x2580000
mtd: erasing @0:0x2580000-0x2600000
mtd: erasing @0:0x2600000-0x2680000
mtd: erasing @0:0x2680000-0x2700000
mtd: erasing @0:0x2700000-0x2780000
mtd: erasing @0:0x2780000-0x2800000
mtd: erasing @0:0x2800000-0x2880000
mtd: erasing @0:0x2880000-0x2900000
mtd: erasing @0:0x2900000-0x2980000
mtd: erasing @0:0x2980000-0x2a00000
mtd: erasing @0:0x2a00000-0x2a80000
mtd: erasing @0:0x2a80000-0x2b00000
mtd: erasing @0:0x2b00000-0x2b80000
mtd: erasing @0:0x2b80000-0x2c00000
mtd: erasing @0:0x2c00000-0x2c80000
mtd: erasing @0:0x2c80000-0x2d00000
mtd: erasing @0:0x2d00000-0x2d80000
mtd: erasing @0:0x2d80000-0x2e00000
mtd: erasing @0:0x2e00000-0x2e80000
mtd: erasing @0:0x2e80000-0x2f00000
mtd: erasing @0:0x2f00000-0x2f80000
mtd: erasing @0:0x2f80000-0x3000000
NCB versions differ, 3 is used.
-------------- Start to write the [ NCB ] -----
mtd: erasing @0:0x0-0x80000
mtd: Writing NCB0 [ @0:0x0 ] (10da) *
mtd: erasing @0:0x80000-0x100000
mtd: Writing NCB1 [ @0:0x80000 ] (10da) *
mtd: erasing @0:0x100000-0x180000
mtd: Writing NCB0 [ @0:0x100000 ] (10da) *
mtd: erasing @0:0x180000-0x200000
mtd: Writing NCB1 [ @0:0x180000 ] (10da) *
mtd_commit_bcb(NCB): status 0

-------------- Start to write the [ LDLB ] -----
mtd: erasing @0:0x200000-0x280000
mtd: Writing LDLB0 [ @0:0x200000 ] (1000) *
mtd: erasing @0:0x280000-0x300000
mtd: Writing LDLB1 [ @0:0x280000 ] (1000) *
mtd: erasing @0:0x300000-0x380000
mtd: Writing LDLB0 [ @0:0x300000 ] (1000) *
mtd: erasing @0:0x380000-0x400000
mtd: Writing LDLB1 [ @0:0x380000 ] (1000) *
mtd_commit_bcb(LDLB): status 0

-------------- Start to write the [ DBBT ] -----
mtd: erasing @0:0x400000-0x480000
mtd: Writing DBBT0 [ @0:0x400000 ] (1000) *
mtd: erasing @0:0x480000-0x500000
mtd: Writing DBBT1 [ @0:0x480000 ] (1000) *
mtd: erasing @0:0x500000-0x580000
mtd: Writing DBBT0 [ @0:0x500000 ] (1000) *
mtd: erasing @0:0x580000-0x600000
mtd: Writing DBBT1 [ @0:0x580000 ] (1000) *
mtd_commit_bcb(DBBT): status 0
```

</details>

What is important in the log above: all structures (NCB, LDLB and DBBT) are equally spaced by exactly one erase block.

And finally, happy BootROM booting from NAND:
<details>
<summary>Click to view NAND boot output</summary>

```console
# HTLCLLJ

U-Boot 2024.04 (Jul 10 2026 - 19:13:50 +1200)

CPU:   Freescale i.MX23 rev1.3 at 454 MHz
BOOT:  NAND
DRAM:  128 MiB
Core:  22 devices, 15 uclasses, devicetree: separate
NAND:  4096 MiB
MMC:   MXS MMC: 0
Loading Environment from MMC... MMC: no card present
*** Warning - No block device, using default environment

Loading Environment from nowhere... OK
In:    serial
Out:   serial
Err:   serial
Hit any key to stop autoboot:  0
MMC: no card present
MMC: no card present
Try booting from ITB at 0x46000000
## Loading kernel from FIT Image at 46000000 ...
   Using 'config-imx23-evk-enc28j60' configuration
   Verifying Hash Integrity ... OK
   Trying 'kernel' kernel subimage
     Description:  Kernel
     Type:         Kernel Image
     Compression:  uncompressed
     Data Start:   0x460000b4
     Data Size:    6737048 Bytes = 6.4 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x42000000
     Entry Point:  0x42000000
     Hash algo:    sha256
     Hash value:   f237d652f1c62d43abbfd604d9030ae348a3f956b2a1caae445c1c5c5234374e
   Verifying Hash Integrity ... sha256+ OK
## Loading ramdisk from FIT Image at 46000000 ...
   Using 'config-imx23-evk-enc28j60' configuration
   Verifying Hash Integrity ... OK
   Trying 'ramdisk' ramdisk subimage
     Description:  Ramdisk
     Type:         RAMDisk Image
     Compression:  uncompressed
     Data Start:   0x4666ce38
     Data Size:    5830130 Bytes = 5.6 MiB
     Architecture: ARM
     OS:           Linux
     Load Address: 0x43000000
     Entry Point:  unavailable
     Hash algo:    sha256
     Hash value:   c1b62d1f366459a64f55fe07a823ccecd8ce3eab0d00d6a02b6a2e280788ed00
   Verifying Hash Integrity ... sha256+ OK
   Loading ramdisk from 0x4666ce38 to 0x43000000
## Loading fdt from FIT Image at 46000000 ...
   Using 'config-imx23-evk-enc28j60' configuration
   Verifying Hash Integrity ... OK
   Trying 'fdt-imx23-evk-enc28j60' fdt subimage
     Description:  Device Tree: imx23-evk-enc28j60
     Type:         Flat Device Tree
     Compression:  uncompressed
     Data Start:   0x46bfc530
     Data Size:    13569 Bytes = 13.3 KiB
     Architecture: Unknown Architecture
     Load Address: 0x41000000
     Hash algo:    sha256
     Hash value:   b3b7c6179eeba6b6f0ca10d368ca6316f01837bbf28a86fb864c20b57ec31c43
   Verifying Hash Integrity ... sha256+ OK
   Loading fdt from 0x46bfc530 to 0x41000000
   Booting using the fdt blob at 0x41000000
Working FDT set to 41000000
   Loading Kernel Image to 42000000
   Loading Ramdisk to 475c3000, end 47b525f2 ... OK
   Loading Device Tree to 475bc000, end 475c2500 ... OK
Working FDT set to 475bc000

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0
[    0.000000] Linux version 6.6.143 (hal@ade-laptop) (arm-linux-gcc.br_real (Buildroot 2021.11-18033-g83947c7bb6) 14.3.0, GNU ld (GNU Binutils) 2.43.1) #1 Fri Jul 10 19:31:32 NZST 2026
[    0.000000] CPU: ARM926EJ-S [41069265] revision 5 (ARMv5TEJ), cr=0005317f
[    0.000000] CPU: VIVT data cache, VIVT instruction cache
[    0.000000] OF: fdt: Machine model: Freescale i.MX23 Evaluation Kit
[    0.000000] Memory policy: Data cache writeback
[    0.000000] Zone ranges:
[    0.000000]   Normal   [mem 0x0000000040000000-0x0000000047ffffff]
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000040000000-0x0000000047ffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000040000000-0x0000000047ffffff]
[    0.000000] Kernel command line: console=ttyAMA0,115200 root=/dev/ram0 rw rootwait=30
[    0.000000] Dentry cache hash table entries: 16384 (order: 4, 65536 bytes, linear)
[    0.000000] Inode-cache hash table entries: 8192 (order: 3, 32768 bytes, linear)
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 32512
[    0.000000] mem auto-init: stack:all(zero), heap alloc:off, heap free:off
[    0.000000] Memory: 103396K/131072K available (9455K kernel code, 1228K rwdata, 3016K rodata, 256K init, 6534K bss, 27676K reserved, 0K cma-reserved)
[    0.000000] SLUB: HWalign=32, Order=0-3, MinObjects=0, CPUs=1, Nodes=1
[    0.000000] Running RCU self tests
[    0.000000] Running RCU synchronous self tests
[    0.000000] NR_IRQS: 16, nr_irqs: 16, preallocated irqs: 16
[    0.000000] clocksource: mxs_timer: mask: 0xffff max_cycles: 0xffff, max_idle_ns: 911346093 ns
[    0.000000] Console: colour dummy device 80x30
[    0.000000] Lock dependency validator: Copyright (c) 2006 Red Hat, Inc., Ingo Molnar
[    0.000000] ... MAX_LOCKDEP_SUBCLASSES:  8
[    0.000000] ... MAX_LOCK_DEPTH:          48
[    0.000000] ... MAX_LOCKDEP_KEYS:        8192
[    0.000000] ... CLASSHASH_SIZE:          4096
[    0.000000] ... MAX_LOCKDEP_ENTRIES:     32768
[    0.000000] ... MAX_LOCKDEP_CHAINS:      65536
[    0.000000] ... CHAINHASH_SIZE:          32768
[    0.000000]  memory used by lock dependency info: 4125 kB
[    0.000000]  memory used for stack traces: 2112 kB
[    0.000000]  per task-struct memory footprint: 1536 bytes
[    0.000000] sched_clock: 32 bits at 100 Hz, resolution 10000000ns, wraps every 21474836475000000ns
[    0.000000] Calibrating delay loop... 227.32 BogoMIPS (lpj=1136640)
[    0.080000] CPU: Testing write buffer coherency: ok
[    0.080000] pid_max: default: 32768 minimum: 301
[    0.080000] Mount-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.080000] Mountpoint-cache hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    0.110000] Setting up static identity map for 0x40008400 - 0x40008458
[    0.130000] devtmpfs: initialized
[    0.200000] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
[    0.200000] futex hash table entries: 256 (order: 2, 12288 bytes, linear)
[    0.210000] pinctrl core: initialized pinctrl subsystem
[    0.240000] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.240000] DMA: preallocated 256 KiB pool for atomic coherent allocations
[    0.300000] /apb@80000000/apbh@80000000/pinctrl@80018000: Fixed dependency cycle(s) with /apb@80000000/apbh@80000000/pinctrl@80018000/hog@0
[    0.360000] gpio gpiochip0: Static allocation of GPIO base is deprecated, use dynamic allocation.
[    0.390000] gpio gpiochip1: Static allocation of GPIO base is deprecated, use dynamic allocation.
[    0.430000] gpio gpiochip2: Static allocation of GPIO base is deprecated, use dynamic allocation.
[    0.500000] /apb@80000000/apbh@80000000/lcdif@80030000: Fixed dependency cycle(s) with /panel
[    0.500000] /panel: Fixed dependency cycle(s) with /apb@80000000/apbh@80000000/lcdif@80030000
[    0.520000] Serial: AMBA PL011 UART driver
[    0.540000] 80070000.serial: ttyAMA0 at MMIO 0x80070000 (irq = 116, base_baud = 0) is a PL011 rev2
[    0.540000] printk: console [ttyAMA0] enabled
[    0.890000] SCSI subsystem initialized
[    0.900000] regulator-vddio-sd0 enforce active low on GPIO handle
[    0.930000] usbcore: registered new interface driver usbfs
[    0.960000] usbcore: registered new interface driver hub
[    0.960000] usbcore: registered new device driver usb
[    0.980000] pps_core: LinuxPPS API ver. 1 registered
[    0.990000] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.000000] PTP clock support registered
[    1.020000] Advanced Linux Sound Architecture Driver Initialized.
[    1.080000] clocksource: Switched to clocksource mxs_timer
[    1.580000] NET: Registered PF_INET protocol family
[    1.590000] IP idents hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    1.640000] tcp_listen_portaddr_hash hash table entries: 128 (order: 1, 5120 bytes, linear)
[    1.650000] Table-perturb hash table entries: 65536 (order: 6, 262144 bytes, linear)
[    1.660000] TCP established hash table entries: 1024 (order: 0, 4096 bytes, linear)
[    1.670000] TCP bind hash table entries: 1024 (order: 5, 81920 bytes, linear)
[    1.680000] TCP: Hash tables configured (established 1024 bind 1024)
[    1.710000] UDP hash table entries: 256 (order: 3, 24576 bytes, linear)
[    1.720000] UDP-Lite hash table entries: 256 (order: 3, 24576 bytes, linear)
[    1.730000] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    1.740000] RPC: Registered named UNIX socket transport module.
[    1.750000] RPC: Registered udp transport module.
[    1.760000] RPC: Registered tcp transport module.
[    1.760000] RPC: Registered tcp-with-tls transport module.
[    1.770000] RPC: Registered tcp NFSv4.1 backchannel transport module.
[    1.830000] Unpacking initramfs...
[    4.920000] workingset: timestamp_bits=30 max_order=15 bucket_order=0
[    4.940000] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    4.960000] NFS: Registering the id_resolver key type
[    4.980000] Key type id_resolver registered
[    4.980000] Key type id_legacy registered
[    5.000000] ntfs3: Read-only LZX/Xpress compression included
[    5.000000] jffs2: version 2.2. (NAND) © 2001-2006 Red Hat, Inc.
[    5.020000] NET: Registered PF_ALG protocol family
[    5.040000] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 248)
[    5.040000] io scheduler mq-deadline registered
[    5.050000] io scheduler kyber registered
[    5.060000] io scheduler bfq registered
[    5.180000] mxs-dma 80004000.dma-controller: initialized
[    5.240000] mxs-dma 80024000.dma-controller: initialized
[    5.280000] 8006c000.serial: ttyAPP0 at MMIO 0x8006c000 (irq = 118, base_baud = 1500000) is a 8006c000.serial
[    5.300000] mxs-auart 8006c000.serial: Found APPUART 3.0.0
[    5.420000] [drm] Initialized mxsfb-drm 1.0.0 20160824 for 80030000.lcdif on minor 0
[    5.680000] Console: switching to colour frame buffer device 100x30
[    5.720000] mxsfb 80030000.lcdif: [drm] fb0: mxsfb-drmdrmfb frame buffer device
[    5.800000] gpmi-nand 8000c000.nand-controller: clock setting: expected 22000000, got 21818182
[    5.820000] nand: device found, Manufacturer ID: 0xec, Chip ID: 0xd7
[    5.830000] nand: Samsung NAND 4GiB 3,3V 8-bit
[    5.830000] nand: 4096 MiB, MLC, erase size: 512 KiB, page size: 4096, OOB size: 218
[    5.860000] gpmi-nand 8000c000.nand-controller: clock setting: expected 22000000, got 21818182
[    5.870000] gpmi-nand 8000c000.nand-controller: Scanning for an NCB fingerprint...
[    5.900000] gpmi-nand 8000c000.nand-controller: 	Found a fingerprint
[    5.900000] Scanning device for bad blocks
[    6.080000] Bad eraseblock 137 at 0x000004480000
[    8.270000] Freeing initrd memory: 5696K
[   10.910000] Bad eraseblock 5162 at 0x0000a1500000
[   11.150000] Bad eraseblock 5475 at 0x0000ab180000
[   11.230000] Bad eraseblock 5573 at 0x0000ae280000
[   12.230000] Bad eraseblock 6872 at 0x0000d6c00000
[   12.320000] Bad eraseblock 6976 at 0x0000da000000
[   12.550000] Bad eraseblock 7278 at 0x0000e3700000
[   12.760000] random: crng init done
[   13.270000] 8 fixed-partitions partitions found on MTD device gpmi-nand
[   13.270000] Creating 8 MTD partitions on "gpmi-nand":
[   13.280000] 0x000000000000-0x000004000000 : "boot"
[   13.340000] 0x000004000000-0x000005000000 : "env1"
[   13.380000] 0x000005000000-0x000006000000 : "env2"
[   13.410000] 0x000006000000-0x000016000000 : "rootfs1"
[   13.450000] 0x000016000000-0x000026000000 : "rootfs2"
[   13.490000] 0x000026000000-0x000036000000 : "data1"
[   13.540000] 0x000036000000-0x000046000000 : "data2"
[   13.570000] 0x000046000000-0x000100000000 : "spare"
[   13.670000] gpmi-nand 8000c000.nand-controller: driver registered.
[   13.740000] tun: Universal TUN/TAP device driver, 1.6
[   13.760000] enc28j60 spi0.0: Ethernet driver 1.02 loaded
[   13.790000] SLIP: version 0.8.4-NET3.019-NEWTTY (dynamic channels, max=256).
[   13.800000] CSLIP: code copyright 1989 Regents of the University of California.
[   13.810000] usbcore: registered new interface driver asix
[   13.820000] usbcore: registered new interface driver ax88179_178a
[   13.830000] usbcore: registered new interface driver cdc_ether
[   13.830000] usbcore: registered new interface driver smsc95xx
[   13.840000] usbcore: registered new interface driver net1080
[   13.850000] usbcore: registered new interface driver cdc_subset
[   13.860000] usbcore: registered new interface driver zaurus
[   13.860000] usbcore: registered new interface driver cdc_ncm
[   13.870000] usbcore: registered new interface driver r8153_ecm
[   13.880000] usbcore: registered new interface driver usb-storage
[   13.930000] ------------[ cut here ]------------
[   13.940000] WARNING: CPU: 0 PID: 1 at drivers/base/platform.c:450 __platform_get_irq_byname+0xb4/0xd0
[   13.950000] 0 might be an invalid IRQ number
[   13.950000] Modules linked in:
[   13.950000] CPU: 0 PID: 1 Comm: swapper Not tainted 6.6.143 #1
[   13.950000] Hardware name: Freescale MXS (Device Tree)
[   13.950000]  unwind_backtrace from show_stack+0x10/0x14
[   13.950000]  show_stack from dump_stack_lvl+0x38/0x4c
[   13.950000]  dump_stack_lvl from __warn+0x78/0x138
[   13.950000]  __warn from warn_slowpath_fmt+0x94/0xcc
[   13.950000]  warn_slowpath_fmt from __platform_get_irq_byname+0xb4/0xd0
[   13.950000]  __platform_get_irq_byname from platform_get_irq_byname+0x10/0x30
[   13.950000]  platform_get_irq_byname from mxs_lradc_ts_probe+0x18c/0x378
[   13.950000]  mxs_lradc_ts_probe from platform_probe+0x58/0xb4
[   13.950000]  platform_probe from really_probe+0xc4/0x2dc
[   13.950000]  really_probe from __driver_probe_device+0x90/0x1c4
[   13.950000]  __driver_probe_device from driver_probe_device+0x30/0x11c
[   13.950000]  driver_probe_device from __driver_attach+0x94/0x18c
[   13.950000]  __driver_attach from bus_for_each_dev+0x7c/0xd0
[   13.950000]  bus_for_each_dev from bus_add_driver+0xc4/0x1ec
[   13.950000]  bus_add_driver from driver_register+0x80/0x118
[   13.950000]  driver_register from do_one_initcall+0x60/0x238
[   13.950000]  do_one_initcall from kernel_init_freeable+0x194/0x220
[   13.950000]  kernel_init_freeable from kernel_init+0x10/0x108
[   13.950000]  kernel_init from ret_from_fork+0x14/0x38
[   13.950000] Exception stack(0xc8819fb0 to 0xc8819ff8)
[   13.950000] 9fa0:                                     00000000 00000000 00000000 00000000
[   13.950000] 9fc0: 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000
[   13.950000] 9fe0: 00000000 00000000 00000000 00000000 00000013 00000000
[   14.110000] irq event stamp: 339121
[   14.110000] hardirqs last  enabled at (339129): [<c00714c0>] console_unlock+0x138/0x168
[   14.120000] hardirqs last disabled at (339138): [<c00714ac>] console_unlock+0x124/0x168
[   14.130000] softirqs last  enabled at (339120): [<c001ff54>] handle_softirqs+0x31c/0x410
[   14.140000] softirqs last disabled at (339111): [<c00201e0>] __irq_exit_rcu+0x12c/0x164
[   14.140000] ---[ end trace 0000000000000000 ]---
[   14.160000] input: mxs-lradc-ts as /devices/soc0/80000000.apb/80040000.apbx/80050000.lradc/mxs-lradc-ts/input/input0
[   14.190000] stmp3xxx-rtc 8005c000.rtc: registered as rtc0
[   14.200000] stmp3xxx-rtc 8005c000.rtc: setting system clock to 1970-01-01T02:15:28 UTC (8128)
[   14.210000] i2c_dev: i2c /dev entries driver
[   14.230000] stmp3xxx_rtc_wdt stmp3xxx_rtc_wdt: initialized watchdog with heartbeat 19s
[   14.250000] mxs-dcp 80028000.crypto: initialized
[   14.260000] mxs-dcp 80028000.crypto: Not in Trusted or Secure State, Non-volatile Test Key in effect
[   14.290000] usbcore: registered new interface driver usbhid
[   14.300000] usbhid: USB HID core driver
[   14.360000] mxs-builtin-codec 80048000.mxs-builtin-codec: Registered mxs-builtin-codec
[   14.390000] mxs-builtin-cpu-dai 80048000.mxs-builtin-cpu-dai: Registered mxs-adc-pcm-driver
[   14.390000] mxs-builtin-cpu-dai 80048000.mxs-builtin-cpu-dai: Registered mxs-builtin-codec-dai
[   14.410000] NET: Registered PF_PACKET protocol family
[   14.410000] Key type dns_resolver registered
[   14.530000] registered taskstats version 1
[   14.840000] at24 0-0050: supply vcc not found, using dummy regulator
[   14.870000] at24 0-0050: 16384 byte 24lc128 EEPROM, writable, 64 bytes/write
[   14.880000] input: adc-keys as /devices/soc0/adc-keys/input/input1
[   14.970000] clk: Disabling unused clocks
[   14.980000] ALSA device list:
[   14.990000]   #0: mxs-builtin-audio
[   15.000000] uart-pl011 80070000.serial: no DMA platform data
[   15.010000] Freeing unused kernel image (initmem) memory: 256K
[   15.020000] Kernel memory protection not selected by kernel config.
[   15.030000] Run /init as init process
Saving 256 bits of creditable seed for next boot
Starting syslogd: OK
Starting klogd: OK
Running sysctl: OK
Starting mdev... OK
Starting network: OK
Starting crond: OK

Welcome to Buildroot
buildroot login:
```

</details>

### 8k NAND page size
8k pages are supported by this [patch](https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/imx-kobs/0001-added-support-for-imx23-and-dcp.patch), as found and copied from <https://community.nxp.com/t5/i-MX-Processors/how-to-config-imx233-work-with-8k-page-nand-flash-hynix/m-p/218944>. However, without hardware with that NAND page size I could not test it, so 8k page size support is more for completeness.

## Hardware and driver findings

### U-Boot
#### NAND
An observant reader might have noticed ```NAND:  4096 MiB``` in the logs above. Well, those logs were captured after the Linux MXS GPMI driver was ported to U-Boot. Several half-days passed between that sentence and the following log with NAND bad blocks. A very rewarding log, though:

> [!WARNING]
> The `nand erase.chip -y` command below erases the entire NAND chip. Back up
> anything you need and make sure you have a recovery path before using it.
```console
=> nand info

Device 0: nand0, sector size 512 KiB
  Page size         4096 b
  OOB size           218 b
  Erase size      524288 b
  ecc strength        16 bits
  ecc step size      512 b
  subpagesize       4096 b
  options       0x00004208
  bbt options   0x00010000

=> nand erase.chip -y

NAND erase.chip: device 0 whole chip
Skipping bad block at  0x04480000
Skipping bad block at  0xa1500000
Skipping bad block at  0xab180000
Skipping bad block at  0xae280000
Skipping bad block at  0xd6c00000
Skipping bad block at  0xda000000
Skipping bad block at  0xe3700000
Erasing at 0xfff80000 -- 100% complete.
OK
=>
```

The [i.MX23 U-Boot branch](https://github.com/xaelsouth/u-boot/tree/feature/imx23) includes changes for the [MXS NAND driver](https://github.com/xaelsouth/u-boot/commit/02978abec3e510be9ddf0ec0b8de02e6c8a32449) and [EVK NAND support](https://github.com/xaelsouth/u-boot/commit/6d7a7027b4f0a3c183cfd217109c5df7381e3552). The driver changes also provide a workaround for [Erratum 2847](https://www.nxp.com/docs/pcn_attachments/15506_IMX23CE_Rev4.pdf#G363760), thankfully taken from the Linux kernel sources.

#### OTP fuses
Apparently there is [MfgTool](https://github.com/nxp-imx/mfgtools) for burning OTP fuses. However, I never tried using MfgTool since I discovered that U-Boot can do this for me. The [i.MX23 U-Boot branch enables OCOTP access](https://github.com/xaelsouth/u-boot/commit/0163afefc61b2a4f4851b7dae050682a5d661d51) and can write and read fuses just fine. The example below only reads a fuse; writing OTP fuses is irreversible, so do it carefully if you are going to try this.

```console
=> fuse read 0 0
Reading bank 0:

Word 0x00000000: 00049f01
```

No idea why bank 0 word 0, which is for customer use, is preprogrammed. Maybe Freescale as the board manufacturer was its own 'customer'.

#### I2C
U-Boot has no driver for the i.MX23 hardware I2C controller, so the EVK [uses GPIO bit-banging](https://github.com/xaelsouth/u-boot/commit/71b005d35172cd099dd9437272bf32ead9d8f0ae) on the same pins instead. Good enough to talk to the 24LC128 EEPROM at address `0x50`:

List the buses, select bus 0, probe it and read the first 32 bytes:

```console
=> i2c bus
Bus 0:	i2c-gpio  (active 0)
   50: eeprom@50, offset len 1, flags 0
=> i2c dev 0
Setting bus to 0
=> i2c probe
Valid chip addresses: 14 1D 50
=> i2c md 50 0.2 20
0000: 4f 9e 66 83 31 10 47 6e c8 66 06 a0 2a fe dd 0e    O.f.1.Gn.f..*...
0010: 55 4d 9a 46 53 54 4d 50 01 00 00 00 19 00 00 00    UM.FSTMP........
```

The `0.2` in `i2c md` means offset zero with a two-byte address, as the 24LC128 requires. `20` is the byte count in hexadecimal.

#### SPI Ethernet in U-Boot
The i.MX23 U-Boot branch eventually got an [ENC28J60 driver](https://github.com/xaelsouth/u-boot/commit/529d9249defd4476d0a765b9b473643aed613bb5) and [EVK support](https://github.com/xaelsouth/u-boot/commit/13f477895405d7ee6274aa199e24f3813e8fb4b5) too. SPI Ethernet shares pins with the SD card, so U-Boot enables it when booted from USB or NAND, not SD. Connect the EVK's Ethernet port to the host and keep using the serial console for U-Boot.

USB Ethernet was already active here. The ENC28J60 had no valid MAC address, so I gave it one and selected it:

```console
=> net list
eth0 : ethernet@0 00:00:00:00:00:00
eth1 : usb_ether de:ad:be:ef:00:01 active
=> setenv ethaddr 02:23:00:00:00:01
=> setenv ethact ethernet@0
=> setenv ethrotate no
=> setenv ipaddr 192.168.200.2
=> setenv netmask 255.255.255.0
=> setenv serverip 192.168.200.1
```

Use a unique locally administered MAC address for `ethaddr`. With `ethrotate` set to `no`, U-Boot won't fall back to another interface if the selected one fails.

Set up the host's wired interface too. Replace `eth0` with its actual name and pick a different subnet if `192.168.200.0/24` is already in use:

```shell
# Host PC
sudo ifconfig eth0 192.168.200.1 netmask 255.255.255.0 up
```

And back on the EVK:

```console
=> ping 192.168.200.1
Using ethernet@0 device
host 192.168.200.1 is alive
```

#### USB networking
No ENC28J60, no problem? Well, you might think so. Anyway, i.MX23 U-Boot branch has a custom [`usbnet` command](https://github.com/xaelsouth/u-boot/blob/feature/imx23/doc/usage/cmd/usbnet.rst) that enables the USB Ethernet gadget and selects `usb_ether`. In this test it used RNDIS.

Connect the EVK's USB device port to a Linux host, keep the serial console handy, and try this in U-Boot:

```console
=> usbnet
=> setenv ipaddr 192.168.7.2
=> setenv netmask 255.255.255.0
=> setenv serverip 192.168.7.1
=> ping 192.168.7.1
Error: ethernet@0 No valid MAC address found.
high speed config #2: 2 mA, Ethernet Gadget, using RNDIS
USB RNDIS network up!
Using usb_ether device
```

Once the host sees the gadget, find its interface name with `ip link` and set its address. Replace `enxdeadbeef0000` with your interface name, and pick a different subnet if `192.168.7.0/24` is already taken:

```shell
# Host PC
sudo ifconfig enxdeadbeef0000 192.168.7.1 netmask 255.255.255.0 up
ping 192.168.7.2
```

Back on the EVK, the ping completed once the host interface was up:

```console
host 192.168.7.1 is alive
```

The MAC-address error showed up, but USB Ethernet worked anyway. `usbnet` succeeding doesn't mean the host has detected the gadget or that the network is up, so the ping is worth trying.

The gadget uses the USB controller in device mode, so another gadget can't use it at the same time. Switching modes or gadgets needs removal and reinitialisation; I haven't tested that yet.

### Linux
Since we have a Linux console, it's time to check kernel hardware drivers.

#### CPU frequency and voltage scaling

The CPU used to sit at one clock all the time, which seemed a bit wasteful.
Linux now has three CPU operating points, with `cpufreq-dt` changing the CPU
clock and the on-chip VDDD regulator together:

| CPU clock | VDDD | HCLK with the observed divide-by-3 setting | EMI clock |
| ---: | ---: | ---: | ---: |
| 261.82 MHz | 1.275 V | 87.27 MHz | 130.91 MHz |
| 392.73 MHz | 1.475 V | 130.91 MHz | 130.91 MHz |
| 454.74 MHz | 1.550 V | 151.58 MHz | 130.91 MHz |

For the three enabled points, 130.91 MHz stays below the manual's EMI limit for
both package options at these VDDD levels. Luckily,
despite the 128QFFP SoC package, Olinuxino board has the same operating points.

The tempting 64 MHz point needs 1.05 V, where the reference manual limits EMI
clock to 96 MHz. The EVK already boots with EMI clock at 130.91 MHz, so we can't
safely drop to that voltage without first changing that lock, so 64 MHz is left out.

The 360 MHz point is left out because I did not like the reference manual
recommendation with 120 MHz EMI for that point. 🤷

HCLK is a different story: it's derived from the CPU clock, and the EVK's
observed divide-by-3 setting makes it change with each point. Those HCLK rates
are below the corresponding limits in Table 2-15 (see reference manual), but the
first two don't match the higher HCLK rates recommended for those CPU points in
Tables 2-12 and 2-13. HBUS isn't dynamically adjusted per OPP yet.

I stepped through all three points on the EVK, both up and back down. The CPU
divider, PLL fraction and VDDD selector matched the selected operating point;
the LCD stayed normal what it first did not due my own mistakes. With the
`ondemand` governor, running simple load test `sha256 /dev/urandom` pushed the
CPU to 454.74 MHz, then it returned to 261.82 MHz after the load stopped.

The clock driver needed a couple of fixes too. `cpufreq-dt` asks the clock
framework for rates in whole kHz, while the CPU's PLL divider is fractional.
The old divider rounding could pick a lower rate than the OPP requested, so
the i.MX23 CPU PLL divider now rounds to the nearest rate. The clock driver
also updates the `ARMCACHE` timing when crossing the 64 MHz boundary: the
manual calls for slower cache timing at 64 MHz and faster timing above it. The
64 MHz point isn't exposed to CPUFreq now, but this still handles a bootloader
that could leave the CPU at that rate.

#### OTP fuses

OTP fuses can be accessed as Non-Volatile Memory (NVMEM):
```console
#hexdump /sys/devices/soc0/80000000.apb/80000000.apbh/8002c000.efuse/mxs-ocotp0/nvmem
0000000 0000 0000 0000 0000 0000 0000 0000 0000
*
0000020 9f01 0004 0000 0000 0000 0000 0000 0000
0000030 1893 0000 0000 0000 0000 0000 0000 0000
0000040 0000 0000 0000 0000 0000 0000 0000 0000
*
0000100 0000 0009 0000 0000 0000 0000 0000 0000
0000110 0000 2000 0000 0000 0000 0000 0000 0000
0000120 0140 4088 0000 0000 0000 0000 0000 0000
0000130 0001 0000 0000 0000 0000 0000 0000 0000
0000140 0a3b 0000 0000 0000 0000 0000 0000 0000
0000150 da7e 0002 0000 0000 0000 0000 0000 0000
0000160 ca3b 911a 0000 0000 0000 0000 0000 0000
0000170 0000 0000 0000 0000 0000 0000 0000 0000
*
00001a0 0008 0020 0000 0000 0000 0000 0000 0000
00001b0 0000 0000 0000 0000 0000 0000 0000 0000
*
0000210 0101 0000 0000 0000 0000 0000 0000 0000
0000220
```

#### USB
The EVK hardware must be rewired a bit to test USB host mode. Since the USB host driver had been successfully tested with the Olinuxino Mini, I skipped it on the EVK.

##### USB Ethernet
... okay, USB has been almost skipped. We are going to use USB Ehernet anyway: 

```console
# modprobe g_ether
g_ether gadget.0: HOST MAC 6a:fe:09:e3:61:f8
g_ether gadget.0: MAC ae:ea:1c:9d:2a:2d
g_ether gadget.0: Ethernet Gadget, version: Memorial Day 2008
g_ether gadget.0: g_ether ready

# ip addr add 192.168.7.2/24 dev usb0
ip link set usb0 up
```

Then on host PC:
```shell
# replace enx999999aaaaaa with whatever interface name you get
sudo ifconfig enx999999aaaaaa 192.168.7.1 netmask 255.255.255.0 up
PING 192.168.7.2 (192.168.7.2) 56(84) bytes of data.
# 64 bytes from 192.168.7.2: icmp_seq=1 ttl=64 time=0.967 ms
```
BTW, here is the [bugfix](https://github.com/buildroot/buildroot/commit/8e5a80c3da603a995bac11d19d4d4d59fdb3e26a) for the USB gadget getting stall bug while transferring data.

#### NAND driver
In the device tree I created multiple MTD partitions: boot, u-boot-env, rootfs and data.

The bootstream will be programmed in the 'boot' partition. The other partitions can be used as their names suggest.

##### Samsung NAND erase block size detection bugs
I ran ```mtdinfo -a``` and got a 512MB erase size for the Samsung K9LBG08U0D NAND flash. Even if technological advancement in microelectronics is happening rapidly, I would not expect 512MB. (Just looked up 🙄: up to 96MB erase block size for QLC NAND.) Searching the internet turned up a similar issue: <https://archlinuxarm.org/forum/viewtopic.php?f=33&t=14511>.

Every other NAND flash characteristic was printed as the data sheet suggested, most importantly page size = 4k and OOB size = 218 bytes.

Where could the bug be hiding? To answer this question we need to know, roughly, how the Linux NAND subsystem is organised:
| Linux NAND subsystem | Source file(s) |
| --- | --- |
| Filesystem driver | SquashFS, UBI/UBIFS |
| MTD driver | _drivers/mtd/mtd*.c_ |
| NAND base layer | _drivers/mtd/nand/raw/nand_base.c_ and its consorts |
| NAND SoC driver | _drivers/mtd/nand/raw/gpmi-nand/gpmi_nand.c_ |
| NAND chip driver | _drivers/mtd/nand/raw/nand_samsung.c_ |

The NAND chip driver is responsible for identifying the chip, meaning the page size, OOB size and erase block size are determined by that driver. After spending a few hours reading _nand_samsung.c_, I finally spotted something interesting:

```c
		/* Get blocksize */
		extid >>= 2;
		memorg->pages_per_eraseblock = (128 * 1024) <<
					       (((extid >> 1) & 0x04) |
						(extid & 0x03)) /
					       memorg->pagesize;
		mtd->erasesize = (128 * 1024) <<
				 (((extid >> 1) & 0x04) | (extid & 0x03));
```

Those missing brackets around numerator before dividing by pagesize are sneaky! A very typical bug, though; I wonder how long it survived there. Anyway, after the numerator was put in brackets, see the [patch](https://github.com/xaelsouth/buildroot/blob/feature/imx23/linux/6.6.143/0010-fixed-erase-size-for-big-samsung-nand.patch), the erase size shows up correctly:

```console
# mtdinfo /dev/mtd0
mtd0
Name:                           boot
Type:                           mlc-nand
Eraseblock size:                524288 bytes, 512.0 KiB
Amount of eraseblocks:          128 (67108864 bytes, 64.0 MiB)
Minimum input/output unit size: 4096 bytes
Sub-page size:                  4096 bytes
OOB size:                       218 bytes
Character device major/minor:   90:0
Bad blocks are allowed:         true
Device is writable:             true
```

> [!NOTE]
> If you fix a bug in the Linux kernel, consider whether the fix also applies to U-Boot, since they share a lot of driver code. Spoiler: in this case U-Boot was unaffected; the erase size was calculated slightly differently.

##### UBIFS and MLC NAND
Having fixed the wrong erase block size, I tried to create a UBIFS partition and immediately failed with ```ubi: refuse attaching mtd1 - MLC NAND is not supported```. Well, MLC NAND is [unsupported](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b5094b7f135be) by UBIFS.

Searching the internet revealed great news from 2020: [SLC NAND can be emulated in software](https://www.phoronix.com/news/Linux-5.8-NAND-MLC-SLC-Emulate)! Interestingly, skimming through the U-Boot source code I found no sign of SLC emulation. I might have looked in the wrong place, though.

As always, nothing goes without patches:

1. We need to patch Samsung NAND chip driver: <https://github.com/xaelsouth/buildroot/blob/feature/imx23/linux/6.6.143/0011-added-support-for-slc-emulation.patch>
2. We need to patch NAND SoC driver: <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/linux/6.6.143/0014-gpmi-nand.patch>
3. We need to tell MTD Linux driver about slc-mode being used with a MTD partition: <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/linux/6.6.143/0015-gpmi-nand.patch>

I wonder why 1. and 2. are required. To me it looks like some sort of a boundary violation between different software layers. Nevertheless, rootfs1 on the /dev/mtd3 partition, which is flagged in the device tree with 'slc-mode', can be attached:

> [!WARNING]
> `flash_erase` destroys the contents of the specified MTD partition. Verify
> the partition and back up any data you need before running it.
```console
# flash_erase /dev/mtd3 0 0
Erasing 131072 Kibyte @ 0 -- 100 % complete

# ubiattach -p /dev/mtd3 -d 3
[   89.510000] ubi3: attaching mtd3
[   89.940000] ubi3: scanning is finished
[   89.940000] ubi3: empty MTD device detected
[   90.020000] ubi3: attached mtd3 (name "rootfs1", size 128 MiB)
[   90.020000] ubi3: PEB size: 262144 bytes (256 KiB), LEB size: 253952 bytes
[   90.030000] ubi3: min./max. I/O unit sizes: 4096/4096, sub-page size 4096
[   90.040000] ubi3: VID header offset: 4096 (aligned 4096), data offset: 8192
[   90.040000] ubi3: good PEBs: 512, bad PEBs: 0, corrupted PEBs: 0
[   90.050000] ubi3: user volume: 0, internal volumes: 1, max. volumes count: 128
[   90.060000] ubi3: max/mean erase counter: 0/0, WL threshold: 4096, image sequence number: 3868442551
[   90.070000] ubi3: available PEBs: 188, total reserved PEBs: 324, PEBs reserved for bad PEB handling: 320
[   90.080000] ubi3: background thread "ubi_bgt3d" started, PID 102
UBI device number 3, total 512 LEBs (130023424 bytes, 124.0 MiB), available 188 LEBs (47742976 bytes, 45.5 MiB), LEB size 253952 bytes (248.0 KiB)

# ubimkvol /dev/ubi3 -N rootfs1 -m
Set volume size to 47742976
Volume ID 0, size 188 LEBs (47742976 bytes, 45.5 MiB), LEB size 253952 bytes (248.0 KiB), dynamic, name "rootfs1", alignment 1

# mount -t ubifs ubi3:rootfs1 /mnt
[  318.930000] UBIFS (ubi3:0): default file-system created
[  318.930000] UBIFS (ubi3:0): Mounting in unauthenticated mode
[  318.950000] UBIFS (ubi3:0): background thread "ubifs_bgt3_0" started, PID 105
[  319.140000] UBIFS (ubi3:0): UBIFS: mounted UBI device 3, volume 0, name "rootfs1"
[  319.140000] UBIFS (ubi3:0): LEB size: 253952 bytes (248 KiB), min./max. I/O unit sizes: 4096 bytes/4096 bytes
[  319.150000] UBIFS (ubi3:0): FS size: 45203456 bytes (43 MiB, 178 LEBs), max 188 LEBs, journal size 2285568 bytes (2 MiB, 9 LEBs)
[  319.170000] UBIFS (ubi3:0): reserved for root: 2135070 bytes (2085 KiB)
[  319.170000] UBIFS (ubi3:0): media format: w5/r0 (latest is w5/r0), UUID CFC4F740-B048-4097-B48C-C5D3D2FF1B96, small LPT model
```

Writing and reading files under ```/mnt``` worked fine until the next reboot. When I tried to mount the same partition again, I ran in too many bit-flip errors: "ubi0: fixable bit-flip detected at PEB XYZ".

##### GPMI driver bugs
Even though there were many bit-flip errors, UBIFS could heal the partition by reading and rewriting its data. However, the NAND flash could not have been worn out. There must have been something wrong. What do you do when you don't know what to try next? Right, you 'consult' the internet. The closest I could find was this post: <https://linux-mtd.infradead.narkive.com/fgiINLRg/bit-flip-detection-after-boot>. Not so helpful, though, since it offered no solution or even a tip on how to narrow the issue down.

What do you do when searching for a bug in an unfamiliar codebase? The answer is: activate all log messages and increase the log level from debug to something more visible! That's what I did in _gpmi-nand.c_, and at some point ```No fingerprint found``` caught my eye. While reading _gpmi-nand.c_, I stumbled upon an iMX23-specific feature called NAND transcribing, which is required for the BCH hardware used for error correction. NAND transcribing means that bad block marks usually stored in the first OOB byte are transcribed (copied) into the first page bytes (at position 0). Once this is done, the "STMP" fingerprint is written at byte position 12 in the first NAND flash page to prevent transcribing again and corrupting data, which appears as bit-flips at the next boot. BTW, the "STMP" fingerprint is included in the header of a bootstream written by [kobs-ng](#kobs-ng):

<img width="453" height="472" alt="Screenshot from 2026-07-18 17-28-51" src="https://github.com/user-attachments/assets/3671f110-aefc-4bae-9c75-fa9796cc5acb" />

The first 4 bytes of the NCB block above are reserved for the "STMP" fingerprint.

The rest of the story is straightforward. The fingerprint had been written at byte position 22 - an offset by the length of the metadata. After crafting and applying this patch <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/linux/6.6.143/0012-gpmi-nand.patch> to shift the fingerprint to its correct position, the bit flips were gone. Another ten-year-old bug mystery solved!

#### SPI Ethernet ENC28J60
Yeah, good ol' ENC28J60. I do wonder in how many projects, not just DIY ones, it has  beaten into...

To support SPI Ethernet I used _imx23-evk.dts_ and replaced eMMC with SPI: <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/imx23evk/patches/linux/6.6.143/0003-spi-ethernet-enc28j60.patch>.

The ENC28J60 did not work as expected at first, and I started worrying about the SPI warning mentioned [here](https://openwrt.org/toh/olimex/imx233-olinuxino): "being working, but keep in mind that it is half-duplex and so you need to modify other drivers to work with it". But the reason was absolutely prosaic - the SPI bus frequency was too high. The ENC28J60 started responding after reducing the frequency to 6MHz, which is a bit strange since I remember the ENC28J60 working fine at up to 12MHz. BTW, SPI half-duplex is already supported: find ```master->flags = SPI_CONTROLLER_HALF_DUPLEX;``` in _spi-mxs.c_.

An Ethernet cable can be used to connect the iMX23 EVK to the host PC. The host PC should support Auto-MDI, and I doubt that it doesn't. The network can be configured using the following commands.

For the host PC:
```shell
sudo ethtool -s enp0s31f6 speed 10 duplex full autoneg off
sudo ifconfig enp0s31f6 192.168.200.1 netmask 255.255.255.0 up
```

For the iMX233 EVK:
```console
ethtool -s eth0 speed 10 duplex full autoneg off
ifconfig eth0 192.168.200.2 netmask 255.255.255.0 up
inetd
[   63.300000] enc28j60 spi0.0 eth0: link down
[   63.310000] enc28j60 spi0.0 eth0: normal mode
[   63.310000] enc28j60 spi0.0 eth0: multicast mode
[   63.330000] enc28j60 spi0.0 eth0: multicast mode
[   65.590000] enc28j60 spi0.0 eth0: link up - Full duplex
[   65.760000] enc28j60 spi0.0 eth0: link down
[   68.000000] enc28j60 spi0.0 eth0: link up - Full duplex
```

Ethernet manages approximately 200 kB/s which is not much, but still an order of magnitude quicker than [serial port network](https://en.wikipedia.org/wiki/Serial_Line_Internet_Protocol) after its morning coffee.

#### I2C
There is not too much to add. The 24LC128 EEPROM sits on the I2C bus at address 50. Its driver exposes it as [non-volatile memory](https://docs.kernel.org/driver-api/nvmem.html), which can be accessed as shown below:

```console
# dd if=/sys/bus/i2c/devices/0-0050/eeprom bs=1 count=512 | xxd | head -n3
512+0 records in
512+0 records out
00000000: 4f9e 6683 3110 476e c866 06a0 2afe dd0e  O.f.1.Gn.f..*...
00000010: 554d 9a46 5354 4d50 0100 0000 1900 0000  UM.FSTMP........
00000020: 0d00 0000 0000 0000 0300 0700 0600 0100  ................
```

The MMA7455L accelerometer and LTC2487 analogue-to-digital converter must also be hiding as I2C devices somewhere on the board. But all I wanted to see was the I2C bus working, so I'll leave them as an exercise for the reader 😜.

#### LRADC
LRADC is a 6-channel 12-bit Low-Resolution Analog-to-Digital Converter. On the EVK board it is used to connect multiple push-buttons arranged as a resistor ladder to a single analogue input. Unfortunately, it did not work out of the box even though the driver _mxs-lradc-adc.c_ is fairly simple. When probing IRQs, it comes down to using ```MX23_LRADC_TS_IRQ = 0``` from _mxs-lradc.c_ as a virtual IRQ, which the Linux kernel does not allow. The problem is reported as ```0 might be an invalid IRQ number``` below:

```console
[   13.940000] ------------[ cut here ]------------
[   13.940000] WARNING: CPU: 0 PID: 1 at drivers/base/platform.c:450 __platform_get_irq_byname+0xb4/0xd0
[   13.950000] 0 might be an invalid IRQ number
...
[   14.140000] softirqs last disabled at (339663): [<c00201e0>] __irq_exit_rcu+0x12c/0x164
[   14.150000] ---[ end trace 0000000000000000 ]---
[   14.170000] input: mxs-lradc-ts as /devices/soc0/80000000.apb/80040000.apbx/80050000.lradc/mxs-lradc-ts/input/input0
```

Since the virtual IRQ will be remapped to a real one [here](https://elixir.bootlin.com/linux/v6.6.143/source/drivers/iio/adc/mxs-lradc-adc.c#L746):
```c
	for (i = 0; i < 3; i++) {
		irq = platform_get_irq_byname(pdev, mxs_lradc_ts_irq_names[i]);
		if (irq < 0)
			return irq;

		virq = irq_of_parse_and_map(node, irq);
```
Showing the warning above would have been enough. Instead, the Linux kernel forbids using IRQ number 0. This is fixed by this [patch](https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/linux/6.6.143/0016-platform-allow-virtual-irqs.patch), leaving the user with the warning only.

##### Buttons
To enable the buttons, this patch is required with a precalculated voltage for each button press (see the values marked blue in the calculation below): [ADC keys patch](https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/imx23evk/patches/linux/6.6.143/0001-adc-keys.patch). Below is the corresponding part of the [schematics](https://www.nxp.com/downloads/en/schematics/iMX23_EVK16_DesignFiles.msi): <img width="1727" height="355" alt="Screenshot from 2026-07-19 11-08-39" src="https://github.com/user-attachments/assets/a91956a1-8243-4e8d-b5b3-98a5951b2d37" />

And the maths I did: <img width="1245" height="402" alt="Screenshot from 2026-07-19 11-06-14" src="https://github.com/user-attachments/assets/3eab29df-6e19-4004-83d4-2f69663e6fbd" />

While it was straightforward to derive the voltages from the resistor ladder values given in the schematics, it was not easy to work out why the buttons still did not work as expected. ```evtest``` was showing some strange behaviour: the wrong button or two buttons pressed simultaneously. I found the explanation in the reference manual:

<img width="831" height="92" alt="Screenshot from 2026-07-18 23-07-11" src="https://github.com/user-attachments/assets/09a5d8c5-5f7b-421b-bd06-f71a60c7d972" />

Since the ADC reference voltage is 3.3V, I needed to switch the voltage scale from 1.85V to VDDIO, see [here](https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/imx23evk/rootfs-overlay/etc/init.d/S90buttons). Having done that, all the buttons started working fine:

```console
# evtest
No device specified, trying to scan all of /dev/input/event*
Available devices:
/dev/input/event0:	mxs-lradc-ts
/dev/input/event1:	adc-keys
Select the device event number [0-1]: 1
Input driver version is 1.0.1
Input device ID: bus 0x19 vendor 0x1 product 0x1 version 0x100
Input device name: "adc-keys"
Supported events:
  Event type 0 (EV_SYN)
  Event type 1 (EV_KEY)
    Event code 2 (KEY_1)
    Event code 3 (KEY_2)
    Event code 4 (KEY_3)
    Event code 28 (KEY_ENTER)
    Event code 103 (KEY_UP)
    Event code 105 (KEY_LEFT)
    Event code 106 (KEY_RIGHT)
    Event code 108 (KEY_DOWN)
Properties:
Testing ... (interrupt to exit)
Event: time 16799.207656, type 1 (EV_KEY), code 108 (KEY_DOWN), value 1
Event: time 16799.207656, -------------- SYN_REPORT ------------
Event: time 16799.316531, type 1 (EV_KEY), code 108 (KEY_DOWN), value 0
Event: time 16799.316531, -------------- SYN_REPORT ------------
Event: time 16799.536468, type 1 (EV_KEY), code 105 (KEY_LEFT), value 1
Event: time 16799.536468, -------------- SYN_REPORT ------------
Event: time 16799.646437, type 1 (EV_KEY), code 105 (KEY_LEFT), value 0
Event: time 16799.646437, -------------- SYN_REPORT ------------
Event: time 16799.976531, type 1 (EV_KEY), code 106 (KEY_RIGHT), value 1
Event: time 16799.976531, -------------- SYN_REPORT ------------
Event: time 16800.086437, type 1 (EV_KEY), code 106 (KEY_RIGHT), value 0
Event: time 16800.086437, -------------- SYN_REPORT ------------
Event: time 16800.416531, type 1 (EV_KEY), code 28 (KEY_ENTER), value 1
Event: time 16800.416531, -------------- SYN_REPORT ------------
Event: time 16800.526437, type 1 (EV_KEY), code 28 (KEY_ENTER), value 0
Event: time 16800.526437, -------------- SYN_REPORT ------------
```

```cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw``` can be used to verify what the ADC is actually seeing.

##### On-die temperature sensor
The on-die temperature sensor works after enabling IIO (industrial IO). See the additional Linux kernel configuration below:
```
CONFIG_IIO=y
CONFIG_MXS_LRADC_ADC=y
CONFIG_HWMON=y
CONFIG_SENSORS_IIO_HWMON=y
```

Then in the Linux console:
```console
# raw=`cat /sys/bus/iio/devices/iio:device0/in_temp8_raw`
# offset=`cat /sys/bus/iio/devices/iio:device0/in_temp8_offset`
# scale=`cat /sys/bus/iio/devices/iio:device0/in_temp8_scale`
awk -v raw=$raw -v offset=$offset -v scale=$scale 'BEGIN { printf "Temperature is %.02f degC\n", (raw + (offset))*scale }'
Temperature is 28.93 degC
```

#### DCP crypto
The [reference manual](https://www.nxp.com/docs/en/reference-manual/IMX23RM.pdf) says boot images are encrypted and include an authenticating hash; the image must be encrypted and authenticated with the appropriate key set before the BootROM can load and boot it.

This is why kobs-ng needs DCP crypto support when the device's OTP crypto key is set. The manual notes that the customer-programmed OTP AES key is never visible to software; DCP can use that key for AES operations. kobs-ng must use those operations to process the encrypted bootstream key/header material and its authentication data without reading the OTP key itself. Despite not having OTP crrypto key set, I wanted to make the DCP crypto hardware usable with kobs-ng. Again, you don't this if you use standard all-zeros OTP crypto key or pass the crypto key via command line.

Luckily, [usbarmory](https://github.com/usbarmory/mxs-dcp) provides required patches. I 'married' them to work with Linux kernel 6.6 I have been using:

1. <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/linux/6.6.143/0017-dcp-to-support-otp-crypto-keys-1of2.patch>
2. <https://github.com/xaelsouth/buildroot/blob/feature/imx23/board/freescale/common/patches/linux/6.6.143/0018-dcp-to-support-otp-crypto-keys-2of2.patch>.

#### Sound driver
Sound drivers for old Linux kernels (<4.3) can be found here <https://github.com/ITserve/imx23-audio> and here <https://github.com/archlinuxarm/PKGBUILDs/tree/c057ac8267323a3b71394593a742887334fe5275/core/linux-armv5>. Due to a massive rework of the ALSA framework in the Linux kernel around 4.4, these patches cannot be reapplied as-is.

I found enough information about the ALSA system in the [Audio with embedded Linux training](https://bootlin.com/doc/training/audio/audio-slides.pdf) to rework the <https://github.com/ITserve/imx23-audio> patches for Linux kernel 6.6.y. Among the biggest changes was the machine driver, which had to make way for the [simple audio card](https://www.kernel.org/doc/Documentation/devicetree/bindings/sound/simple-card.txt). Many obsolete structures and function calls also had to be replaced with newer ones, but the rest of the driver remained almost unchanged.

When applying the new patches, all \*mxs-builtin-audio\*.patch files and 0001-rtc-nvmem.patch from <https://github.com/xaelsouth/buildroot/tree/feature/imx23/board/freescale/common/patches/linux/6.6.143> are required. The audio driver sets a few bits in RTC (yes!) registers to achieve better sound quality. I moved this to the RTC driver (see function ```stmp3xxx_nvmem_write()```) since I wanted the RTC and sound driver to be usable simultaneously. (I have not tried to find a better solution for this, sorry.)

```console
# uname -a
Linux buildroot 6.6.143 #1 Fri Jul 10 19:31:32 NZST 2026 armv5tejl GNU/Linux

# aplay -L
null
    Discard all samples (playback) or generate zero samples (capture)
default:CARD=mxsbuiltinaudio
    mxs-builtin-audio, mxs-builtin-cpu-dai-mxs-builtin-codec-dai mxs-builtin-codec-dai
    Default Audio Device
sysdefault:CARD=mxsbuiltinaudio
    mxs-builtin-audio, mxs-builtin-cpu-dai-mxs-builtin-codec-dai mxs-builtin-codec-dai
    Default Audio Device

# amixer
Simple mixer control 'Mic PGA',0
  Capabilities: cvolume cvolume-joined
  Capture channels: Mono
  Limits: Capture 0 - 3
  Mono: Capture 1 [33%]
Simple mixer control '3D effect',0
  Capabilities: enum
  Items: 'Off' 'Low' 'Medium' 'High'
  Item0: 'Off'
Simple mixer control 'ADC',0
  Capabilities: cvolume
  Capture channels: Front Left - Front Right
  Limits: Capture 0 - 255
  Front Left: Capture 254 [100%]
  Front Right: Capture 254 [100%]
Simple mixer control 'ADC PGA',0
  Capabilities: cvolume cswitch cswitch-joined
  Capture channels: Front Left - Front Right
  Limits: Capture 0 - 15
  Front Left: Capture 2 [13%] [on]
  Front Right: Capture 2 [13%] [on]
Simple mixer control 'DAC',0
  Capabilities: pvolume pswitch
  Playback channels: Front Left - Front Right
  Limits: Playback 0 - 15
  Mono:
  Front Left: Playback 15 [100%] [off]
  Front Right: Playback 15 [100%] [off]
Simple mixer control 'HP',0
  Capabilities: pvolume
  Playback channels: Front Left - Front Right
  Limits: Playback 0 - 127
  Mono:
  Front Left: Playback 115 [91%]
  Front Right: Playback 115 [91%]
Simple mixer control 'HP Mux',0
  Capabilities: enum
  Items: 'DAC Out' 'Line In 1'
  Item0: 'DAC Out'
Simple mixer control 'Left ADC Mux',0
  Capabilities: enum
  Items: 'Mic' 'Line In 1' 'Head Phone' 'Line In 2'
  Item0: 'Mic'
Simple mixer control 'Right ADC Mux',0
  Capabilities: enum
  Items: 'Mic' 'Line In 1' 'Head Phone' 'Line In 2'
  Item0: 'Mic'
```

Playback sometimes got stuck, possibly due to [Erratum 2349](https://www.nxp.com/docs/pcn_attachments/15506_IMX23CE_Rev4.pdf#G363485). The hang was fixed by starting DMA before setting the audio `RUN` bit and stopping DMA before stopping the converter.

#### TV-out
TV-out did not work in the initial Olinuxino test and did not seem to be the highest priority. But leaving yet another peripheral unsupported would have been too easy, wouldn't it? 😜 So, for the first time in my life, I asked AI to help with driver forward-porting and writing this chapter. Jumping ahead, after letting it work for 15 minutes, I booted the board with the new driver and, on the first try, saw a blurry Linux penguin in the wrong colours! It took only another hour to fix the colours and centre the picture.

Of course, having patches is not quite the same as having a picture on the TV. Composite output has been confirmed using a composite-to-HDMI converter and the [xaelsouth port of fbDoom](https://github.com/xaelsouth/fbdoom). But fbDoom is another story and deserves an [article of its own](On-fbDoom).

> [!NOTE]
> Not being a Linux driver developer or a graphics stack specialist and not knowing NTSC or PAL specifics, I don't want to know how much time I would have spent doing that myself: days, weeks, months, maybe a year?.. So, hell yeah - I was impressed too!

Below I attached AI's own work description.

The Buildroot branch now includes patches for composite output. The old Linux 2.6.31-era TV encoder support was forward-ported and adapted to the current DRM/KMS driver. The encoder register programming also refers to the i.MX23 reference manual and the older [Freescale BSP tvenc driver](https://github.com/xobs/linux-2.6.28.mx233-falconwing/blob/master/arch/arm/mach-stmp3xxx/tvenc.c).

The patches add a TV encoder DRM bridge and composite connector, along with the required clocks and device-tree connections for the Olinuxino and EVK. The LCDIF converts the framebuffer from RGB to YCbCr 4:2:2, generates an interlaced BT.656 stream and feeds it to the on-chip TV encoder. The driver provides PAL-B at 720x576 and NTSC-M at 720x480.

The output is selected at boot with the `mxsfb.output` kernel parameter: `lcd`, `tv_pal` or `tv_ntsc`. The Olinuxino configuration selects PAL by default; the EVK configuration selects the LCD by default. To change the default, edit the `CONFIG_CMDLINE` setting in the board's `linux-tvenc.fragment` and rebuild. The EVK selects either the LCD or TV output, not both at once.

## Known issues and open questions

* **NAND:** [8k-page support](#8k-nand-page-size) was patched but not tested
  with the real hardware.

## References
The references listed here are not intended to be exhaustive.

* [i.MX23 Applications Processor Reference Manual](https://www.nxp.com/docs/en/reference-manual/IMX23RM.pdf)
* [Chip Errata for the i.MX23](https://www.nxp.com/docs/pcn_attachments/15506_IMX23CE_Rev4.pdf)
* [iMX23 ROM error codes](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/54683/1/IMX23_ROM_Error_Codes.pdf)
* [Olinuxino Mini schematics](https://github.com/OLIMEX/OLINUXINO/blob/master/HARDWARE/iMX233-OLinuXino-Mini/1.%20Latest%20hardware%20revision/iMX233-OLINUXINO-MINI%20hardware%20revision%20E/iMX233-OLINUXINO-MINI_Rev_E.pdf)
* [iMX233 EVK schematics (SPF_77066.pdf)](https://www.nxp.com/downloads/en/schematics/iMX23_EVK16_DesignFiles.msi)
* [MfgTool](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/imx-processors/152675/1/AMF-AUT-T2324.pdf)
* [sb_loader for Linux](https://github.com/xaelsouth/buildroot/tree/feature/imx23/package/imx-sb-loader)
* [sb_loader for Windows](https://github.com/nxp-imx/sb_loader/releases/download/1.0/sb_loader.exe)
* [DCP driver by usbarmory](https://github.com/usbarmory/mxs-dcp)
* [Audio and Embedded Linux by Marcus Folkesson](https://www.marcusfolkesson.se/blog/audio-and-embedded-linux/)
* [Audio with embedded Linux training by Bootlin](https://bootlin.com/doc/training/audio/audio-slides.pdf)
* [iMX23 audio driver by Michal Ulianko](https://github.com/ITserve/imx23-audio)

## Post scriptum
It would have been boring or even impossible to write this article without looping
[![SYNTHWAVE TITANS: RAGE & RHYTHM [VOL.2]](https://www.youtube.com/watch?v=CrP_Rf5gFes&t=3901s/0.jpg)](https://www.youtube.com/watch?v=CrP_Rf5gFes&t=3901s)!