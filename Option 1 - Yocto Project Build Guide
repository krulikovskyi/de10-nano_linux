# Option 1: Yocto Project (Scarthgap) Embedded Linux Build Guide

This guide describes how to build the custom embedded Linux image for the **DE10-Nano (Cyclone V SoC)** using the Yocto Project (`scarthgap`), including `devmem2`, `python3`, `Django`, `matplotlib`, and `rstoolsCY5` (`FPGA-writeConfig`) as described in Section 2.4.1 of the manuscript.

---

## 1. Host Prerequisites & Toolchain Setup

Install the required build dependencies on an Ubuntu/Debian x86-64 host:

```bash
sudo apt-get update
sudo apt-get install -y build-essential chrpath cpio debianutils diffstat \
  file gawk gcc git iputils-ping libacl1 liblz4-tool locales python3 \
  python3-git python3-jinja2 python3-pexpect python3-pip python3-subunit \
  socat texinfo unzip wget xz-utils zstd libncurses-dev flex bison \
  openssl libssl-dev u-boot-tools
```

Create a workspace directory and install **Intel Quartus Prime & SoC EDS 20.1** (e.g., into `$WORK_DIR/quartus` and `$WORK_DIR/eds`), then download the ARM cross-compiler:

```bash
export WORK_DIR="$HOME/de10_yocto"
mkdir -p "$WORK_DIR"/{quartus,eds,comp_arm}
cd "$WORK_DIR/comp_arm"

wget https://developer.arm.com/-/media/Files/downloads/gnu-a/10.2-2020.11/binrel/gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf.tar.xz
tar xf gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf.tar.xz

export PATH="$WORK_DIR/comp_arm/gcc-arm-10.2-2020.11-x86_64-arm-none-linux-gnueabihf/bin:$PATH"
export ARCH=arm
export CROSS_COMPILE=arm-none-linux-gnueabihf-
```

---

## 2. Hardware Handoff Setup

Extract the Cyclone V Golden Hardware Reference Design (GHRD) from SoC EDS (or use your own Quartus handoff directory):

```bash
mkdir -p "$WORK_DIR/cv_example.sdmmc/cv_soc_devkit_ghrd"
export TOP_FOLDER="$WORK_DIR/cv_example.sdmmc"
cd "$TOP_FOLDER/cv_soc_devkit_ghrd"

tar xf "$WORK_DIR/eds/embedded/examples/hardware/cv_soc_devkit_ghrd/tgz/"*.tar.gz
rm -rf software
```

---

## 3. Build U-Boot & SPL

Generate the BSP settings and compile `u-boot-with-spl.sfp`:

```bash
cd "$TOP_FOLDER/cv_soc_devkit_ghrd"
mkdir -p software/bootloader

"$WORK_DIR/eds/embedded/embedded_command_shell.sh" \
  bsp-create-settings \
    --type spl \
    --bsp-dir software/bootloader \
    --preloader-settings-dir "hps_isw_handoff/soc_system_hps_0" \
    --settings software/bootloader/settings.bsp

cd "$TOP_FOLDER/cv_soc_devkit_ghrd/software/bootloader"
git clone https://github.com/altera-opensource/u-boot-socfpga
cd u-boot-socfpga
git checkout -b de10-bootloader -t origin/socfpga_v2024.07

./arch/arm/mach-socfpga/qts-filter.sh cyclone5 ../../../ ../ ./board/altera/cyclone5-socdk/qts/

make socfpga_de10_nano_defconfig
make -j"$(nproc)"
```

This produces `u-boot-with-spl.sfp` (four copies of SPL plus the U-Boot image) in `software/bootloader/u-boot-socfpga/`.

---

## 4. Build the Linux Kernel & Modules

```bash
export LINUX_BIN="$WORK_DIR/linux-bin"
export LINUX_TOP="$WORK_DIR/linux"
mkdir -p "$LINUX_BIN/a9" "$LINUX_TOP"

cd "$LINUX_TOP"
git clone https://github.com/altera-opensource/linux-socfpga linux-socfpga.a9
cd linux-socfpga.a9
git checkout -b de10-kernel -t origin/socfpga-6.18.2-lts

make socfpga_defconfig
make -j"$(nproc)" zImage Image dtbs modules
make -j"$(nproc)" modules_install INSTALL_MOD_PATH=modules_install
rm -rf modules_install/lib/modules/*/build modules_install/lib/modules/*/source

ln -sf "$LINUX_TOP/linux-socfpga.a9/arch/arm/boot/zImage" "$LINUX_BIN/a9/"
ln -sf "$LINUX_TOP/linux-socfpga.a9/arch/arm/boot/Image" "$LINUX_BIN/a9/"
ln -sf "$LINUX_TOP/linux-socfpga.a9/arch/arm/boot/dts/intel/socfpga/socfpga_cyclone5_socdk.dtb" "$LINUX_BIN/a9/"
```

---

## 5. Build the Yocto Root Filesystem

Clone Poky, `meta-openembedded`, and the custom `meta-intelfpga` layer (which includes `rstoolsCY5`):

```bash
export ROOTFS_TOP="$LINUX_TOP/rootfs"
mkdir -p "$ROOTFS_TOP/cv"
cd "$ROOTFS_TOP/cv"

git clone -b scarthgap https://git.yoctoproject.org/poky
git clone -b scarthgap https://git.openembedded.org/meta-openembedded.git
git clone https://github.com/krulikovskyi/meta-intelfpga.git

source poky/oe-init-build-env ./build
```

Add the required layers to `conf/bblayers.conf`:

```bash
bitbake-layers add-layer \
  "$ROOTFS_TOP/cv/meta-intelfpga" \
  "$ROOTFS_TOP/cv/meta-openembedded/meta-oe" \
  "$ROOTFS_TOP/cv/meta-openembedded/meta-python"
```

Append the target machine and software packages (`devmem2`, `python3`, `Django`, `matplotlib`, and `rstoolsCY5` utilities) to `conf/local.conf`:

```bash
cat << 'EOF' >> conf/local.conf
MACHINE = "cyclone5"
CORE_IMAGE_EXTRA_INSTALL += "git cmake wget openssh gdbserver initscript gcc nano devmem2"
IMAGE_INSTALL:append = " mselfpga readbridgesfpga resetfabricfpga statusfpga writebridgefpga writeconfigfpga writegpofpga readfgpipga"
IMAGE_INSTALL:append = " python3 python3-matplotlib python3-django"
EOF
```

Build the root filesystem image and link the output archive:

```bash
bitbake core-image-full-cmdline
ln -sf "$ROOTFS_TOP/cv/build/tmp/deploy/images/cyclone5/core-image-full-cmdline-cyclone5.rootfs.tar.gz" "$LINUX_BIN/a9/"
```

---

## 6. Assemble the SD Card Image

Download the SD card image assembly script:

```bash
mkdir -p "$TOP_FOLDER/sd_card"
cd "$TOP_FOLDER/sd_card"
wget https://releases.rocketboards.org/release/2021.04/gsrd/tools/make_sdimage_p3.py
chmod +x make_sdimage_p3.py
```

> **Note:** On modern `dosfstools`, edit line 455 of `make_sdimage_p3.py` to remove the space in `-F 32`:
> change `params = ["-F 32","-I"]` to `params = ["-F32","-I"]`.

Prepare the FAT boot partition (`sdfs`), root filesystem (`rootfs`), and U-Boot binary:

```bash
# 1. FAT partition
mkdir -p sdfs/extlinux
cp "$LINUX_BIN/a9/zImage" sdfs/
cp "$LINUX_BIN/a9/socfpga_cyclone5_socdk.dtb" sdfs/
cat << 'EOF' > sdfs/extlinux/extlinux.conf
LABEL Linux Default
    KERNEL ../zImage
    FDT ../socfpga_cyclone5_socdk.dtb
    APPEND root=/dev/mmcblk0p2 rw rootwait earlyprintk console=ttyS0,115200n8
EOF

# 2. Rootfs partition
sudo rm -rf rootfs && mkdir rootfs
sudo tar xf "$LINUX_BIN/a9/core-image-full-cmdline-cyclone5.rootfs.tar.gz" -C rootfs
sudo rm -rf rootfs/lib/modules/*
sudo cp -r "$LINUX_TOP/linux-socfpga.a9/modules_install/lib/modules/"* rootfs/lib/modules/

# 3. U-Boot SPL image
cp "$TOP_FOLDER/cv_soc_devkit_ghrd/software/bootloader/u-boot-socfpga/u-boot-with-spl.sfp" .

# 4. Generate sdcard_cv.img
sudo python3 ./make_sdimage_p3.py \
  -f \
  -P u-boot-with-spl.sfp,num=3,format=raw,size=10M,type=A2 \
  -P sdfs/*,num=1,format=fat32,size=100M \
  -P rootfs/*,num=2,format=ext3,size=900M \
  -s 1024M \
  -n sdcard_cv.img
```

Write `sdcard_cv.img` to a microSD card (e.g., via `dd` or Balena Etcher).

---

## 7. Board Boot, Bridge Initialization & FPGA Configuration

1. Set the board switches for **FPPx16** HPS FPGA configuration: `MSEL[4:0] = 00101` (`0x05`).
2. Boot the DE10-Nano and configure `/etc/init.d/startup-script` to initialize the HPS-to-FPGA bridge and load the `.rbf` bitstream on every power-on:

```bash
#!/bin/sh
# Release HPS-to-FPGA bridge from reset (brgmodrst @ 0xFFD0501C)
devmem2 0xFFD0501C h 0x6

# Enable HPS-to-FPGA bridge in L3 NIC-301 GPV remap register (@ 0xFF800000)
devmem2 0xFF800000 h 0x8

# Configure FPGA fabric
FPGA-writeConfig -f /home/root/config_file.rbf
```

3. *(Optional)* Configure a static IP address in `/etc/network/interfaces` for local Wi-Fi AP operation:

```text
iface eth0 inet static
    address 192.168.0.125
    netmask 255.255.255.0
    gateway 192.168.0.1
```
