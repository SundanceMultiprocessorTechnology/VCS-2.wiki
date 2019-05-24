# Introduction
The VCS-2 (Vision, Control and Sensors) is a hardware kit intended to perform vision applications in real time using ZYNQ (ARM + FPGA) architectures using embedded LINUX.

This kit is also known as TSK-AGRI (TULIPP Starter Kit - AGRI) from TULIPP whose design exploits the concept of low-power heterogeneous computing systems providing a platform useful for applications such as medical x-ray, embedded image processing for UAVs or automotive applications running under a defined RTOS. (www.tulipp.eu).

The VCS-2 kit is comprised of:
* EMC2-DP, a carrier board, compatible with different SoMs. 
https://www.sundance.technology/som-cariers/pc104-boards/emc2-dp/
Currently, software support is given for the following SoMs:

+ TE0820-3EG (Zynq Ultrascale+ ZU3EG) 
https://www.sundance.technology/som-cariers/pc104-boards/emc2-zu3eg/
+ TE0820-4EV (Zynq Ultrascale+ ZU4EV) 
https://www.sundance.technology/som-cariers/pc104-boards/emc2-zu4ev/
+ TE0820-4CG (Zynq Ultrascale+ ZU4CG) 
https://www.sundance.technology/som-cariers/pc104-boards/emc2-zu4cg/

* FM192-RU, FMC module
https://www.sundance.technology/system-on-modules-som/fmc-modules/adc-dac-fmc-modules/fm192/

This repository assumes the user has the corresponding license for Vivado 18.3, and installed Petalinux 18.3. 

The hardware design is automatically generated using scripts. The user should download the corresponding board files from here:
https://github.com/SundanceMultiprocessorTechnology/VCS-2/tree/master/Hardware/Xilinx/BoardFiles

To create the hardware design, for each repository, "ZXXXX", which can be found here:
https://github.com/SundanceMultiprocessorTechnology/VCS-2/tree/master/Hardware/Xilinx/Firmware/2018.3.

* .tcl script to generate the hardware design in Vivado.
* IP Repo folder with required custom IPs.
* .xdc constraints file.
* .sh script to generate the hardware platform, FSBL and standalone app.
* .c file with the standalone application code.
* .bif to specify boot file generation paths.

## NOTES: 
* The host PC used to define these steps is using Ubuntu 18.04.
* Place the [Sundace Board Files](https://github.com/SundanceMultiprocessorTechnology/VCS-2/tree/master/Hardware/Xilinx/BoardFiles) in the following paths:

2018.3:

> Xilinx/Vivado/2018.3/data/boards/board_files/

> Xilinx/SDK/2018.3/data/boards/board_files/

> Petalinux/tools/xsct/SDK/2018.3/data/boards/board_files/

# Building the firmware and generating standalone tests

## Steps:
1. Create a folder and extract inside the corresponding repository "ZXXXX".
2. Open Vivado, and go to "Tools -> Run tcl Script..." Browse "FM192_ZXXXX.tcl".

This creates the project, it generates the bitstream and exports the .hdf file too. They can be found at: 
* \<project_path\>/FM192_ZXXXX/FM192_ZXXXX.runs/impl_1/\*.bit
* \<project_path\>/FM192_ZXXXX/FM192_ZXXXX.sdk/\*.hdf

3. Run "FM192_ZXXXX_BIF.sh". 
* `source <project_path>/FM192_ZXXXX_BIF.sh`
You might require to change the installation path in this line of the script:
_source /home/Xilinx/SDK/2018.3/settings64.sh_

This generates a .bif file, and launches SDK in batch mode.

4. Having SDK launched in batch mode:
* `source <project_path>/FM192_ZXXXX.sh`

This generates a Hardware Platform project, FSBL project, App project, and a BOOT.bin file.

# Generating the kernel

## Steps:

1. Create a folder wherever you want.
2. Copy the generated .hdf file in it.
3. Assumming Petalinux is installed, and the current directory is the created previously: 
+ `petalinux-create --type project --template zynqMP --name FM191_kernel` 
+ `cd FM191_kernel && mv ../*.hdf .`
```
$ petalinux-config --get-hw-description -p .
```

> Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> boot image settings -> image storage media -> primary sd

> Subsystem AUTO Hardware Settings -> Advanced bootable images storage Settings -> dtb image settings -> image storage media -> primary sd

> Image Packaging Configurations -> Root filesystem type -> SD card

> DTG Settings > Kernel Bootargs > [ ] generate boot args automatically

Set following kernel bootargs

> earlycon clk_ignore_unused earlyprintk root=/dev/mmcblk0p2 rw rootwait cma=1024M

Save the configuration and exit
```
$ petalinux-config -c kernel
```

**NOTE 1 (seen in Petalinux 17.4): if at this step, this error happens:**

    INFO] bitbake virtual/kernel -c menuconfig
    ERROR:  OE-core's config sanity checker detected a potential misconfiguration.
    Either fix the cause of this error or at your own risk disable the checker (see sanity.conf).
    Following is the list of potential problems / advisories:
    You system needs to support the en_US.UTF-8 locale.

Solve it changing "petalinux_installation_path/components/yocto/source/arm/layers/core/meta/classes/sanity.bbclass" code, adding the "return" line below:
```
def sanity_check_locale(d):
"""
Currently bitbake switches locale to en_US.UTF-8 so check that this locale actually exists.
"""
return # disabled by user due to problems with Ubuntu/testing
import locale
try:
    locale.setlocale(locale.LC_ALL, "en_US.UTF-8")
except locale.Error:
    raise_sanity_error("You system needs to support the en_US.UTF-8 locale.", d)
```

**NOTE 2 (seen in Petalinux 18.3): if at this step, Menuconfig gets stuck at 99%, try to apply this fix:**
* https://www.xilinx.com/support/answers/71814.html

Disable initramfs in kernel configuration GUI at 

* General setup -> Initial RAM file system and RAM disk (initramfs/initrd) support’

Following settings are required to enable Input device, multimedia and USB related settings

* Device Drivers -> Userspace I/O drivers -> Userspace I/O platform driver with generic IRQ handling -> set it as \<*\> 
* Device Drivers -> Graphics support -> OpenCL, Simple Framebuffer
* Device Drivers->Input device support->Event interface’
* Device Drivers->Input device support->Keyboards’
* Device Drivers->Input device support->Mouse interface’
* Device Drivers->Multimedia support->Media USB Adapters->USB Video Class (UVC)
* Device Drivers->Multimedia support->Cameras/video grabbers support’
* Device Drivers->Multimedia support->V4L platform devices
* Device Drivers->USB support -> USB Wireless Device Management support
* Device Drivers->HID support->Generic HID driver
* Device Drivers->HID support->USB HID support->USB HID transport layer
* Device Drivers -> SPI support -> User mode SPI device driver support

Disable the PMBUS PMIC

* Device Drivers->Hardware Monitoring support->PMBus support->Maxim MAX20751’

Enable the PHY settings

* Device Drivers->PHY Subsystem->Xilinx ZynqMP PHY driver’

Disable the PCI settings

* Bus Support->PCI support’ This needs to be disabled for this version

Enable sound related settings:

* Device Drivers->Sound card support’
* Device Drivers->Sound card support->Advanced Linux Sound Architecture’ enabling ALSA support
* Kernel hacking > Tracers > Kernel Function Tracer

+ Save the configuration and exit
+ Go to .../FM191_kernel/project-spec/meta-user/recipes-bsp/device-tree/files/ and modify the file "system-user.dtsi", copying this content and save:


**Note**: If using 1GB instead of 2GB of DDR, uncomment the lines for 1GB assembly variant and comment the lines for 2GB assembly variant


```
/include/ "system-conf.dtsi"
/ {
chosen{
 bootargs = "earlycon clk_ignore_unused console=ttyPS0,115200 earlyprintk root=/dev/mmcblk1p2 rw rootwait uio_pdrv_genirq.of_id=generic-uio";
 };

 memory {    // Reduce memory for framebuffers
        device_type = "memory";
        //reg = <0x0 0x0 0x0 0x3FC00000>;  // Reduce memory for 1GB assembly variant
        reg = <0x0 0x0 0x0 0x7FC00000>;  // Reduce memory for 2GB assembly variant
    };


    //framebuffer0: framebuffer@0x3FC00000 {      // HDMI out for 1GB assembly variant
    framebuffer0: framebuffer@0x7FC00000 {      // HDMI out for 2GB assembly variant
        compatible = "simple-framebuffer";
        //reg = <0x0 0x3FC00000 0x0 (1280 * 720 * 4)>;    // 720p for 1GB assembly variant
        reg = <0x0 0x7FC00000 0x0 (1280 * 720 * 4)>;    // 720p for 2GB assembly variant
        width = <1280>;                         // 720p
        height = <720>;                         // 720p
        stride = <(1280 * 4)>;                  // 720p
        format = "a8b8g8r8";
    };
};

&IOs {
 compatible = "generic-uio";
};

&C_LEDs {
 compatible = "generic-uio";
};

&M_LEDs {
 compatible = "generic-uio";
};

&spi0 {
 is-decoded-cs = <0>;
 num-cs = <1>;
 status = "okay";
 spidev@0x00 {
  compatible = "spidev";
  spi-max-frequency = <1000000>;
  reg = <0>;
 };
};

&usb0 {
  status = "okay";
};

&sata {
  status = "okay";
};

&dwc3_0 {
    status = "okay";
    dr_mode = "host";
};

&sdhci1 {
 disable-wp;
 no-1-8-v;
};

&smmu {
  status ="okay";
};

&FMC_I2C {
  m24c04@50 {
  compatible = "at,24c04"; 
  reg = <0x50>;
 };
};

&fclk0 {
  status = "okay";
};

&fclk1 {
  status = "okay";
};

&i2c1 {
 status = "okay";
 adv7511@39 {
  compatible = "adi,adv7511"; 
  reg = <0x39>;

 adi,input-depth = <8>;
 adi,input-colorspace = "yuv422";
 adi,input-clock = "1x";
 adi,input-style = <1>;
 adi,input-justification = "evenly";

};
};

/* ETH PHY */
&gem0 {
  status = "disabled";
};

&gem1 {
  status = "disabled";
};

&gem2 {
  status = "disabled";
};

&gem3 {
  status = "okay";
  //reg = <0x0 0xff0e0000 0x0 0x1000>;
  //clock-names = "pclk", "hclk", "tx_clk", "rx_clk";
  //clocks = <0x3 0x1f 0x3 0x34 0x3 0x30 0x3 0x34>;
  phy-mode = "rgmii-id";
  phy-handle = <&ethPhy>;
  ethPhy:phy@1{
    reg = <0x1>;
    ti,rx-internal-delay = <0x8>;
    ti,tx-internal-delay = <0xa>;
    ti,fifo-depth = <0x1>;
    ti,rxctrl-strap-worka;
    marvell,reg-init = <3 16 0xff00 0x12 3 17 0xfff0 0x00>;
  };

};

&v_tpg_0 {
 status = "disabled";
};

&axi_vdma_0 {
 status = "disabled";
};

&v_tc_0 {
 status = "disabled";
};


```
+ Go to ./FM192_kernel/project-spec/meta-user/recipes-kernel/linux/linux-xlnx
+ Create the file "0001-spi-mod.patch" and copy the following inside:

2017.4:
```
From 01dffe11abd79b6813e157c47c7d9c0bb0d9fc17 Mon Sep 17 00:00:00 2001
From: OpenEmbedded <oe.patch@oe>
Date: Tue, 18 Sep 2018 11:56:55 +0100
Subject: [PATCH] spi mod

Signed-off-by: OpenEmbedded <oe.patch@oe>
---
 drivers/spi/spi-cadence.c | 6 +++++-
 drivers/spi/spidev.c      | 1 +
 2 files changed, 6 insertions(+), 1 deletion(-)

diff --git a/drivers/spi/spi-cadence.c b/drivers/spi/spi-cadence.c
index 2b1ab22da5db..e429d04698c2 100644
--- a/drivers/spi/spi-cadence.c
+++ b/drivers/spi/spi-cadence.c
@@ -58,6 +58,7 @@
 #define CDNS_SPI_CR_DEFAULT	(CDNS_SPI_CR_MSTREN | \
 					CDNS_SPI_CR_SSCTRL | \
 					CDNS_SPI_CR_SSFORCE | \
+					CDNS_SPI_CR_PERI_SEL| \
 					CDNS_SPI_CR_BAUD_DIV_4)
 
 /*
@@ -177,9 +178,9 @@ static void cdns_spi_chipselect(struct spi_device *spi, bool is_high)
 {
 	struct cdns_spi *xspi = spi_master_get_devdata(spi->master);
 	u32 ctrl_reg;
-
 	ctrl_reg = cdns_spi_read(xspi, CDNS_SPI_CR);
 
+
 	if (is_high) {
 		/* Deselect the slave */
 		ctrl_reg |= CDNS_SPI_CR_SSCTRL;
@@ -193,9 +194,12 @@ static void cdns_spi_chipselect(struct spi_device *spi, bool is_high)
 		else
 			ctrl_reg |= (spi->chip_select << CDNS_SPI_SS_SHIFT) &
 				     CDNS_SPI_CR_SSCTRL;
+
 	}
 
+	cdns_spi_write(xspi, CDNS_SPI_ER, CDNS_SPI_ER_DISABLE);
 	cdns_spi_write(xspi, CDNS_SPI_CR, ctrl_reg);
+	cdns_spi_write(xspi, CDNS_SPI_ER, CDNS_SPI_ER_ENABLE);
 }
 
 /**
diff --git a/drivers/spi/spidev.c b/drivers/spi/spidev.c
index 2e05046f866b..d780491b8013 100644
--- a/drivers/spi/spidev.c
+++ b/drivers/spi/spidev.c
@@ -696,6 +696,7 @@ static struct class *spidev_class;
 static const struct of_device_id spidev_dt_ids[] = {
 	{ .compatible = "rohm,dh2228fv" },
 	{ .compatible = "lineartechnology,ltc2488" },
+	{ .compatible = "spidev" },
 	{},
 };
 MODULE_DEVICE_TABLE(of, spidev_dt_ids);
-- 
2.17.1

```

2018.3:

```
From 8f56faf9275bb6926ed7294d47e789a4bf10cf31 Mon Sep 17 00:00:00 2001
From: EmilieWheatley <wheatleyemilie@gmail.com>
Date: Tue, 2 Apr 2019 12:05:01 +0100
Subject: [PATCH] This is a spi patch

Signed-off-by: EmilieWheatley <wheatleyemilie@gmail.com>
---
 drivers/spi/spi-cadence.c | 3 +++
 drivers/spi/spidev.c      | 1 +
 2 files changed, 4 insertions(+)

diff --git a/drivers/spi/spi-cadence.c b/drivers/spi/spi-cadence.c
index 7c88f74f7f47..64847bca911d 100644
--- a/drivers/spi/spi-cadence.c
+++ b/drivers/spi/spi-cadence.c
@@ -59,6 +59,7 @@
 #define CDNS_SPI_CR_DEFAULT	(CDNS_SPI_CR_MSTREN | \
 					CDNS_SPI_CR_SSCTRL | \
 					CDNS_SPI_CR_SSFORCE | \
++					CDNS_SPI_CR_PERI_SEL| \
 					CDNS_SPI_CR_BAUD_DIV_4)
 
 /*
@@ -200,7 +201,9 @@ static void cdns_spi_chipselect(struct spi_device *spi, bool is_high)
 				     CDNS_SPI_CR_SSCTRL;
 	}
 
+	cdns_spi_write(xspi, CDNS_SPI_ER, CDNS_SPI_ER_DISABLE);
 	cdns_spi_write(xspi, CDNS_SPI_CR, ctrl_reg);
+	cdns_spi_write(xspi, CDNS_SPI_ER, CDNS_SPI_ER_ENABLE);
 }
 
 /**
diff --git a/drivers/spi/spidev.c b/drivers/spi/spidev.c
index cda10719d1d1..4f3779d3aa09 100644
--- a/drivers/spi/spidev.c
+++ b/drivers/spi/spidev.c
@@ -669,6 +669,7 @@ static const struct of_device_id spidev_dt_ids[] = {
 	{ .compatible = "lineartechnology,ltc2488" },
 	{ .compatible = "ge,achc" },
 	{ .compatible = "semtech,sx1301" },
+	{ .compatible = "spidev" },
 	{},
 };
 MODULE_DEVICE_TABLE(of, spidev_dt_ids);
-- 
2.17.1

```

+ Go to ./FM191_kernel/Projects/FM191_2/plnx_FM191/project-spec/meta-user/recipes-kernel/linux
+ Edit the file linux-xlnx_%.bbappend by adding the file you just created (file://0001-spi-mod.patch):

```
SRC_URI += "file://user_2018-08-29-12-34-00.cfg \
            file://0001-spi-mod.patch \
            "

FILESEXTRAPATHS_prepend := "${THISDIR}/${PN}:"
```


+ `petalinux-build`
+  create the First Stage Bootloader in Xilinx SDK using the source code from here:
https://github.com/SundanceMultiprocessorTechnology/VCS-1/tree/master/Software/FSBL
+  copy the fsbl.elf you just built in your petalinux project folder under ./images/linux

2017.4
+ `petalinux-package --boot --format BIN --fsbl ./images/linux/fsbl.elf --fpga ./images/linux/design_1_wrapper.bit --u-boot --pmufw ./images/linux/pmufw.elf`

2018.3
+ `petalinux-package --boot --format BIN --fsbl ./images/linux/fsbl.elf --fpga ./images/linux/system.bit --u-boot --pmufw ./images/linux/pmufw.elf`


**For 2018.3 only:**

You need to load the UIO driver manually:
+ copy the folder from the Petalinux project 
./FM191_kernel/build/tmp/work/plnx_zynqmp-xilinx-linux/linux-xlnx/4.14-xilinx-v2018.3+gitAUTOINC+eeab73d120-r0/image/lib/modules/4.14.0-xilinx-v2018.3/ 
to the system file on the uSD
/lib/modules

+ in the system file on the uSD, open /etc/modules and add uio_pdrv_genirq.ko


# Preparing SD Card

## Steps:

1. `sudo gparted` 
+ If gparted is not installed: `sudo apt-get install gparted`
2. Connect the SD card to the PC using an SD card reader.  
3. Select the SD card in gparted. Please, make sure it's the SD card, otherwise you can do irreversible damage and lose your files.
4. Make sure it's unmounted (you can right click on any partition of the SD card and select "unmount"), and delete the partition of the SD card so that it displays "unallocated".
5. Right click the unallocated space and create a new partition (clicking on "new"):
+ Free Space Proceeding (MiB): 4
+ New Size (MiB) : 512
+ Free space following (MiB): it will automatically select the rest
+ Align to: MiB
+ Create as: Primary Partition
+ Filesystem : fat32
+ Label : BOOT
6. Click on "Add"
7. Right click the remaining unallocated space and click on "new":
+ Free Space Proceeding (MiB): 0
+ New size (MiB) : it automatically shows the full size
+ Free Space Following(MiB): 0
+ Align to: MiB
+ Create as: Primary Partition
+ Filesystem : ext4
+ Label : rootfs
8. Click on "Add"
9. Apply all operations to create the partitions (Edit -> Apply All Operations). Click on "Apply" when asked if you are sure. Click on "Close" when it finishes.
10. Close gparted

## Final steps previous to test on the board: 

11. If you want to run Linux on the board: (Assumming the SD card is mounted at /media/)
+ `cd <path_to_Petalinux_project>/FM192_kernel`
+ `sudo cp ./images/linux/BOOT.BIN /media/BOOT`  
+ `sudo cp ./images/linux/image.ub /media/BOOT`  
+ `sudo cp ./images/linux/system.dtb /media/BOOT`  
+ `sudo cp ./images/linux/rootfs.tar.gz /media/rootfs`  
+ `sudo chown root:root /media/rootfs`
+ `sudo chmod 755 /media/rootfs`
+ `cd /media/rootfs`
+ `sudo tar -xvzf ./rootfs.tar.gz`
+ Insert the SD card in the board, and when it boots, User="root", Password="root".
12. If you want to run Ubuntu Zynq on the board: (Assumming the SD card is mounted at /media/)
+ `cd <path_to_Petalinux_project>/FM191_kernel`
+ `sudo cp ./images/linux/BOOT.BIN /media/BOOT` 
+ `sudo cp ./images/linux/image.ub /media/BOOT` 
+ `sudo cp ./images/linux/system.dtb /media/BOOT` 
+ Download Ubuntu 16.04 rootfs for ARM: `wget -c https://rcn-ee.com/rootfs/eewiki/minfs/ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz` (This fetches the file in your current directory)
+ `tar xf ubuntu-16.04.2-minimal-armhf-2017-06-18.tar.xz`
+ Assumming that /media/rootfs is where the SD card is mounted, and it's empty: `sudo tar xfvp ./*-*-*-armhf-*/armhf-rootfs-*.tar -C /media/rootfs/ && sync && sudo chown root:root /media/rootfs/ && sudo chmod 755 /media/rootfs/` 
+ Insert the SD card in the board, and when it boots, User="ubuntu", Password="temppwd".


[Return home](https://github.com/SundanceMultiprocessorTechnology/VCS-2/wiki/Home)