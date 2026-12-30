# Embedded Linux for Terasic DE10-Nano (Cyclone V SoC FPGA)

This repository provides step-by-step instructions for building custom embedded Linux distributions for the **Terasic DE10-Nano** development board (Intel/Altera Cyclone V `5CSEBA6U23I7` SoC FPGA).

It covers bootloader and kernel compilation, root filesystem generation, SD card image assembly, HPS-to-FPGA bridge initialization, and remote FPGA fabric reconfiguration from Linux userspace. The workflows are suitable for general-purpose SoC FPGA projects, embedded instrumentation, and remote hardware control systems.

## Available Build Workflows

Two complete, reproducible build workflows are provided:

1. **[Yocto Project (Scarthgap) Build Guide](docs/yocto_build_guide.md)**
   - **Bootloader:** `u-boot-socfpga` (`socfpga_v2024.07`) with Quartus/SoC EDS SPL handoff.
   - **Kernel:** `linux-socfpga` (`socfpga-6.18.2-lts`).
   - **Userspace:** Yocto `core-image-full-cmdline` with `devmem2`, `python3`, `Django`, `matplotlib`, and `rstoolsCY5` (`FPGA-writeConfig`) pre-installed.
2. **[Arch Linux ARM (armv7h) Build Guide](docs/arch_linux_arm_build_guide.md)**
   - **Bootloader:** Upstream U-Boot (`v2026.07`) with SPL.
   - **Kernel:** Upstream Linux (`v6.12.103`) with optional custom bridge DTB (`bridges.dtb`).
   - **Userspace:** Arch Linux ARM (`armv7h`) assembled reproducibly inside Docker + QEMU (`qemu-arm-static`).

## Hardware & Bridge Configuration

To enable remote FPGA configuration and HPS-to-FPGA memory-mapped communication on the DE10-Nano:

### 1. MSEL Switch Settings
Set the board `MSEL[4:0]` switches for **Passive Parallel x16 (FPPx16)** configuration from the HPS:
- `MSEL[4:0] = 00101` (`0x05`)

### 2. Boot-Time Initialization (`initscript`)
At power-on, all Cyclone V HPS–FPGA bridges are held in reset (`brgmodrst = 0x7`). To release the **HPS-to-FPGA bridge** (mapped at `0xC0000000`), enable its L3 interconnect mapping, and load an FPGA bitstream automatically at startup, include the following commands in your startup script:

```bash
# Release HPS-to-FPGA bridge from reset (Reset Manager brgmodrst @ 0xFFD0501C)
devmem2 0xFFD0501C h 0x6

# Enable HPS-to-FPGA bridge mapping in L3 NIC-301 GPV remap register (@ 0xFF800000)
devmem2 0xFF800000 h 0x8

# Configure FPGA fabric with the Raw Binary File (.rbf)
FPGA-writeConfig -f /home/root/config_file.rbf
```

## Repository Structure

```text
.
├── README.md
└── docs/
    ├── yocto_build_guide.md          # Option 1: Yocto Project (Scarthgap) + rstoolsCY5 + Django
    └── arch_linux_arm_build_guide.md # Option 2: Arch Linux ARM (Docker + QEMU)
```

## Related Research

This platform and OS build workflow are used in:
- O. Krulikovskyi, N. F. Charlot, S. Haliuk, V. Bobrovs, and M. Dimian, *"Multi-Sweep Cumulative-Piecewise Algorithm for Pulse Reconstruction in a Picosecond SoC FPGA Signal Capture Device"* (submitted to *Electronics*, MDPI).

## License

This documentation is released under the [MIT License](https://opensource.org/licenses/MIT).
