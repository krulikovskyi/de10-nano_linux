# Option 2: Arch Linux ARM (armv7h) Build Guide (Docker + QEMU)

This alternative guide builds a modern, reproducible **Arch Linux ARM (`armv7h`)** image for the **Terasic DE10-Nano** using upstream U-Boot (`v2026.07`), upstream Linux (`v6.12.103`), Docker, and `qemu-user-static`.

## Build Environment & Hardware

| Component | Configuration |
| :--- | :--- |
| **Build host** | Ubuntu 24.04 x86-64, Bash, Docker, QEMU |
| **Cross-compiler** | `arm-linux-gnueabihf-gcc` 13.3.0 |
| **Target** | Terasic DE10-Nano, Cyclone V SoC, ARMv7-A |
| **Bootloader & Kernel** | U-Boot `v2026.07` (with SPL), Linux `v6.12.103` |
| **Userspace** | Arch Linux ARM `armv7h` |
| **Hardware** | microSD (8 GB+), USB-UART 115200 8N1, optional USB Wi-Fi |

---

## 1. Prepare the Host

Start in the directory containing your `inputs.sha256` manifest (allow at least 45 GiB of free space):

```bash
sudo apt update
sudo apt install -y nano git curl build-essential gcc-arm-linux-gnueabihf bc bison flex \
  libssl-dev libelf-dev device-tree-compiler python3 python3-pyelftools \
  python3-setuptools libgnutls28-dev swig kmod rsync docker.io qemu-user-static \
  openssl zip unzip

arm-linux-gnueabihf-gcc -dumpfullversion
test -x /usr/bin/qemu-arm-static
docker info
```

Initialize the build directory and toolchain variables:

```bash
set -euo pipefail
test -f inputs.sha256
W=$(mktemp -d "$HOME/de10-XXXXXXXX")
cp inputs.sha256 "$W/"
cd "$W"
echo "$W"

export ARCH=arm CROSS_COMPILE=arm-linux-gnueabihf-
JOBS=$(nproc)
set +H
mkdir pkg kbuild kernel public
```

---

## 2. Build SPL and U-Boot

```bash
git clone --depth 1 -b v2026.07 https://github.com/u-boot/u-boot.git uboot
src=$W/uboot
out=$W/boot
git -C "$src" describe --tags --exact-match HEAD | grep -Fx v2026.07

make -C "$src" O="$out" socfpga_de10_nano_defconfig
nano "$out/.config"
```

In `$out/.config`, update the following options so U-Boot starts at sector `0xa00` (after 4 SPL copies) and uses `distro_bootcmd`:

```text
# CONFIG_TOOLS_MKEFICAPSULE is not set
CONFIG_USE_BOOTCOMMAND=y
CONFIG_BOOTCOMMAND="run distro_bootcmd"
CONFIG_SYS_MMCSD_RAW_MODE_U_BOOT_SECTOR=0xa00
```

Compile and verify `u-boot-with-spl.sfp`:

```bash
make -C "$src" O="$out" olddefconfig
grep -Fx 'CONFIG_BOOTCOMMAND="run distro_bootcmd"' "$out/.config"
make -C "$src" O="$out" -j"$JOBS"

sfp=$out/u-boot-with-spl.sfp
test -s "$sfp"
test "$(stat -c %s "$sfp")" -le 1048576
```

---

## 3. Configure & Compile Linux Kernel, Modules, and DTB

```bash
git clone --depth 1 -b v6.12.103 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git linux
git -C linux describe --tags --exact-match HEAD | grep -Fx v6.12.103
cp linux/arch/arm/configs/socfpga_defconfig kbuild/.config
```

Remove `CONFIG_MTD_M25P80=y`, `CONFIG_I2C_DESIGNWARE_PLATFORM=y`, and `CONFIG_NTFS_RW=y` from `kbuild/.config`, then append the required FPGA region, overlayfs, crypto, and optional Wi-Fi options:

```text
CONFIG_LOCALVERSION=""
# CONFIG_LOCALVERSION_AUTO is not set
# CONFIG_IOSCHED_BFQ is not set
CONFIG_CFG80211=m
CONFIG_MAC80211=m
CONFIG_MTD_CMDLINE_PARTS=y
CONFIG_RT2X00=m
CONFIG_RT2800USB=m
# CONFIG_RT2800USB_RT33XX is not set
# CONFIG_RT2800USB_RT35XX is not set
CONFIG_RT2800USB_RT53XX=y
CONFIG_RT2800USB_UNKNOWN=y
CONFIG_RTL8XXXU=m
CONFIG_FB=y
CONFIG_FRAMEBUFFER_CONSOLE=y
CONFIG_FRAMEBUFFER_CONSOLE_DETECT_PRIMARY=y
CONFIG_OF_FPGA_REGION=y
CONFIG_OVERLAY_FS=y
CONFIG_OVERLAY_FS_INDEX=y
CONFIG_OVERLAY_FS_METACOPY=y
CONFIG_CONFIGFS_FS=y
CONFIG_NFS_V2=y
CONFIG_INIT_STACK_NONE=y
CONFIG_CRYPTO_AES=y
CONFIG_CRYPTO_CCM=y
CONFIG_CRYPTO_GCM=y
CONFIG_CRYPTO_CMAC=y
CONFIG_CRC_CCITT=y
CONFIG_UNWINDER_FRAME_POINTER=y
```

Compile the kernel, modules, and device tree blob:

```bash
make -C linux O="$W/kbuild" olddefconfig
for key in ARCH_INTEL_SOCFPGA MMC_DW EXT4_FS SERIAL_8250_CONSOLE SOCFPGA_FPGA_BRIDGE; do
  grep -Fx "CONFIG_$key=y" kbuild/.config
done

dtb=socfpga_cyclone5_de0_nano_soc.dtb
make -C linux O="$W/kbuild" -j"$JOBS" zImage modules "intel/socfpga/$dtb"
make -s -C linux O="$W/kbuild" kernelrelease >kernel/kernel.release
grep -Fx 6.12.103 kernel/kernel.release

make -C linux O="$W/kbuild" INSTALL_MOD_PATH="$W/kernel/modules-staging" modules_install
cp kbuild/arch/arm/boot/zImage kernel/
```

### Optional: Enable Cyclone V HPS–FPGA Bridges in a Second DTB

| Cyclone V Interface | Use | Node under `/soc` | U-Boot Mask |
| :--- | :--- | :--- | :--- |
| HPS-to-FPGA bridge | Data transfers | `fpga_bridge@ff500000` | `1` |
| Lightweight HPS-to-FPGA bridge | Registers | `fpga_bridge@ff400000` | `2` |
| FPGA-to-HPS bridge | HPS access | `fpga-bridge@ff600000` | `4` |
| FPGA-to-SDRAM interface | Direct access | `fpga-bridge@ffc25080` | — |

```bash
cd "$W"
base=kbuild/arch/arm/boot/dts/intel/socfpga/socfpga_cyclone5_de0_nano_soc.dtb
dtc -q -I dtb -O dts -o bridges.dts "$base"
# Change status = "disabled"; to status = "okay"; for the required bridge nodes
nano bridges.dts
dtc -q -I dts -O dtb -o bridges.dtb bridges.dts
```

---

## 4. Download Arch Linux ARM & Start Build Container

Download and verify the Arch Linux ARM tarball and packages listed in `inputs.sha256`:

```bash
mirror=https://mirrors.dotsrc.org/archlinuxarm
while read -r hash file; do
  case "$file" in
    arm.tar.gz) path=os/ArchLinuxARM-armv7-latest.tar.gz ;;
    pkg/openssl-*|pkg/iw-*|pkg/wpa_*|pkg/wireless-*) path=armv7h/core/${file#pkg/} ;;
    *) path=armv7h/extra/${file#pkg/} ;;
  esac
  curl -fL --proto '=https' "$mirror/$path" -o "$file" || break
done <inputs.sha256

sha256sum -c inputs.sha256
```

Build and launch the isolated Debian container:

```bash
cat << 'EOF' > Dockerfile
FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
    dosfstools mtools e2fsprogs fdisk openssl zstd nano passwd
EOF

docker build -t de10-arm - <Dockerfile
(umask 077; openssl rand -hex 12 >first-login.txt)

docker run --rm -it --network none -e OWNER="$(id -u):$(id -g)" \
  -v "$W:/input:ro" -v "$W/public:/out" -v "$W/first-login.txt:/secret:ro" \
  -v /usr/bin/qemu-arm-static:/usr/bin/qemu-arm-static:ro \
  de10-arm bash
```

---

## 5. Prepare Rootfs & Assemble Disk Image (Inside Container)

Extract Arch Linux ARM, install offline packages via QEMU, copy kernel modules, and configure networking/UART:

```bash
set -euo pipefail
set +H
cd /tmp && mkdir root
tar --numeric-owner --warning=no-unknown-keyword -xpf /input/arm.tar.gz -C root
cd root

cp /usr/bin/qemu-arm-static ./qemu
arm() { chroot . /qemu "$@"; }
mkdir -p dev && touch dev/null

while read -r digest file; do
  [[ $file == pkg/*.pkg.tar.xz ]] || continue
  cp "/input/$file" tmp/
done </input/inputs.sha256

mv usr/share/libalpm/hooks ../hooks
packages=()
for f in tmp/*.xz; do packages+=("/$f"); done
sed 's/^CheckSpace/#CheckSpace/' etc/pacman.conf > tmp/offline.conf

arm /usr/bin/pacman --config /tmp/offline.conf -U --noconfirm --noscriptlet "${packages[@]}"
mv ../hooks usr/share/libalpm/hooks
rm tmp/*.xz tmp/offline.conf
arm /usr/bin/pacman -Dk
arm /usr/bin/pacman -Q > /out/packages.txt

# Install kernel modules
release=$(cat /input/kernel/kernel.release)
cp -a /input/kernel/modules-staging/lib/modules/"$release" usr/lib/modules/
rm -f usr/lib/modules/"$release"/build

# Configure fstab, DHCP, hostname, UART login, and root password
cat << 'EOF' > etc/fstab
/dev/mmcblk0p2 / ext4 defaults 0 1
/dev/mmcblk0p1 /boot vfat noauto 0 0
EOF

mkdir -p etc/systemd/network
cat << 'EOF' > etc/systemd/network/10-de10.network
[Match]
Name=eth* en* wl*

[Network]
DHCP=yes
EOF

echo "de10-nano" > etc/hostname
ln -sfn /run/systemd/resolve/stub-resolv.conf etc/resolv.conf
ln -sfn /usr/lib/systemd/system/serial-getty@.service etc/systemd/system/getty.target.wants/serial-getty@ttyS0.service
rm -f etc/systemd/system/multi-user.target.wants/sshd.service etc/shadow-
truncate -s 0 etc/machine-id

usermod -P "$PWD" -p "$(openssl passwd -6 -stdin </secret)" root
usermod -P "$PWD" -L alarm
arm /usr/bin/chage -d 0 root
rm qemu dev/null
```

Assemble and verify the 5 GiB MBR disk image (`p3`: 0xA2 SPL+U-Boot, `p1`: FAT32 boot, `p2`: ext4 rootfs):

```bash
cd /tmp
truncate -s 4864M root.ext4
mkfs.ext4 -q -d root -L ROOT root.ext4
e2fsck -fn root.ext4

dtb=socfpga_cyclone5_de0_nano_soc.dtb
cp "/input/kbuild/arch/arm/boot/dts/intel/socfpga/$dtb" .
cp /input/kernel/zImage .

cat << 'EOF' > extlinux.conf
DEFAULT de10
LABEL de10
  LINUX /zImage
  FDT /socfpga_cyclone5_de0_nano_soc.dtb
  APPEND root=/dev/mmcblk0p2 rw rootwait console=ttyS0,115200n8
EOF

truncate -s 254M fat
mkfs.fat -F32 -n BOOT fat
mmd -i fat ::extlinux
mcopy -i fat extlinux.conf ::extlinux/
mcopy -i fat zImage "$dtb" ::
# Optional: mcopy -i fat /input/bridges.dtb ::

img=/out/de10.img
truncate -s 5G "$img"
cat << 'EOF' > partitions.txt
label: dos
start=4096,size=520192,type=c,bootable
start=524288,size=9961472,type=83
start=2048,size=2048,type=a2
EOF

sfdisk "$img" <partitions.txt
sfp=/input/boot/u-boot-with-spl.sfp
for pair in "$sfp:1" fat:2 root.ext4:256; do
  file=${pair%:*}
  offset=${pair#*:}
  dd if="$file" of="$img" bs=1M seek="$offset" conv=sparse,notrunc status=none
  cmp -n "$(stat -c %s "$file")" "$file" "$img" 0 "$((offset*1048576))"
done

chown "$OWNER" /out/{de10.img,packages.txt}
exit
```

---

## 6. Write to microSD & Optional FPGA Boot

On the host, flash `$W/public/de10.img` to your microSD card (`/dev/sdX`):

```bash
sudo dd if="$W/public/de10.img" of=/dev/sdX bs=4M conv=fsync status=progress
sudo cmp -n "$(stat -c %s "$W/public/de10.img")" "$W/public/de10.img" /dev/sdX
```

To program an FPGA bitstream (`design.rbf` on the FAT partition) and enable the HPS-to-FPGA bridge (`mask = 1`) from U-Boot over UART (115200 8N1):

```text
fatload mmc 0:1 0x01000000 zImage
fatload mmc 0:1 0x02000000 bridges.dtb
fatload mmc 0:1 0x04000000 design.rbf
bridge disable
fpga load 0 0x04000000 ${filesize}
bridge enable 1
setenv bootargs root=/dev/mmcblk0p2 rw rootwait console=ttyS0,115200n8
bootz 0x01000000 - 0x02000000
```

Log in as `root` using the generated password from `$W/first-login.txt` and verify the FPGA manager and bridges:

```bash
cat /sys/class/fpga_manager/fpga0/state
for b in /sys/class/fpga_bridge/*; do [ -d "$b" ] && cat "$b/name" "$b/state"; done
```
