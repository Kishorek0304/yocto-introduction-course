# HW02 Technical Report
## U-Boot Build and Testing Using QEMU ARM64

### 1. Objective

Build U-Boot v2024.10 using an AArch64 cross-compiler
and test its bootloader functionality in QEMU.

### 2. Development Environment

- Host OS: Ubuntu Linux
- Host architecture: x86_64
- Target architecture: ARM64
- Cross-compiler: aarch64-linux-gnu-gcc
- U-Boot version: v2024.10
- QEMU version: 10.2.1
- Virtual machine: ARM virt
- CPU: Cortex-A57
- RAM: 1 GiB

### 3. U-Boot Configuration

Configuration: qemu_arm64_defconfig

Build directory: u-boot/build-qemu/

Default device tree: qemu-arm64

### 4. Compilation

Commands:

    export CROSS_COMPILE=aarch64-linux-gnu-

    make O=build-qemu qemu_arm64_defconfig

    make O=build-qemu CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)

Build completed successfully.

Generated files:
- u-boot
- u-boot.bin
- u-boot.dtb

The executable was verified as an AArch64 ELF binary.

### 5. QEMU Execution

U-Boot was launched using:

    qemu-system-aarch64 \
      -machine virt \
      -cpu cortex-a57 \
      -m 1024 \
      -nographic \
      -bios u-boot/build-qemu/u-boot.bin

U-Boot v2024.10 started successfully and reached
the interactive command prompt.

### 6. U-Boot Command Verification

The following commands were tested:

    version
    bdinfo
    help
    printenv

The commands returned version, board, memory,
available command and environment information.

### 7. Virtual Storage Configuration

A 64 MiB raw virtual disk was created.

Storage configuration:
- Partition table: MBR/DOS
- Partition: Primary FAT32
- Partition start: 1 MiB
- Storage interface: VirtIO
- Test file: SD-TEST.TXT

Test file contents:

    Hello from QEMU virtual SD card.

### 8. Storage Verification

Commands executed in U-Boot:

    virtio scan
    virtio info
    virtio part
    fatls virtio 0:1
    fatload virtio 0:1 ${loadaddr} SD-TEST.TXT
    md.b ${loadaddr} 32

Results:
- QEMU VirtIO Block Device detected.
- 64 MiB virtual disk recognized.
- DOS partition table detected.
- FAT32 partition accessed.
- SD-TEST.TXT listed successfully.
- 32 bytes loaded into RAM.
- File contents verified successfully.

### 9. Evidence

The evidence directory contains:
- U-Boot executable and binary.
- QEMU ARM64 configuration.
- Build summary and checksums.
- QEMU storage test log.
- Virtual SD-card image.

### 10. Platform Limitation

The original homework specifies a physical Raspberry Pi
boot process.

Due to Raspberry Pi hardware unavailability, QEMU's
generic ARM64 virt platform was used instead.

The implementation demonstrates U-Boot compilation,
execution, VirtIO storage detection, FAT32 filesystem
access and loading a file into memory.

It does not demonstrate Raspberry Pi firmware startup
or booting on a physical Raspberry Pi.

### 11. Conclusion

U-Boot v2024.10 was successfully cross-compiled
for ARM64 and executed using QEMU.

Virtual storage was detected, its FAT32 partition
was accessed and a test file was successfully loaded
into RAM and verified.

### Virtual Disk Artifact

The 64 MiB QEMU virtual SD-card image is stored compressed
as `evidence/virtual-sd.img.gz`.

Restore it using:

    gzip -dk evidence/virtual-sd.img.gz
