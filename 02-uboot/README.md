# HW02 - U-Boot Build and QEMU ARM64 Testing

## 1. Objective

Build U-Boot v2024.10 from source using an AArch64
cross-compiler and test its bootloader functionality
using QEMU ARM64.

## 2. Development Environment

- Host OS: Ubuntu Linux
- Host architecture: x86_64
- Target architecture: ARM64 / AArch64
- Cross-compiler: aarch64-linux-gnu-gcc
- Bootloader: U-Boot v2024.10
- Emulator: QEMU system AArch64
- Virtual machine: ARM virt
- CPU: Cortex-A57
- RAM: 1 GiB

## 3. U-Boot Configuration

Configuration used:

    qemu_arm64_defconfig

Build directory:

    u-boot/build-qemu/

## 4. Build Commands

    export CROSS_COMPILE=aarch64-linux-gnu-

    make O=build-qemu qemu_arm64_defconfig

    make O=build-qemu CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)

## 5. QEMU Execution

    qemu-system-aarch64 \
      -machine virt \
      -cpu cortex-a57 \
      -m 1024 \
      -nographic \
      -bios u-boot/build-qemu/u-boot.bin

U-Boot successfully started and reached its command prompt.

## 6. Virtual Storage Testing

Created a 64 MiB virtual disk image.

- Partition table: MBR/DOS
- Partition: FAT32
- Block interface: VirtIO
- Test file: SD-TEST.TXT

Verified U-Boot commands:

    virtio scan
    virtio info
    virtio part
    fatls virtio 0:1
    fatload virtio 0:1 ${loadaddr} SD-TEST.TXT
    md.b ${loadaddr} 32

Successfully loaded the test file into RAM and verified:

    Hello from QEMU virtual SD card.

## 7. Evidence

The evidence directory contains:

- U-Boot ELF executable
- U-Boot binary
- QEMU configuration
- Build summary and SHA256 checksums
- QEMU storage test log
- Virtual SD image

## 8. Platform Limitation

The original assignment specifies booting U-Boot on
physical Raspberry Pi hardware.

Due to hardware unavailability, this implementation
uses the generic QEMU ARM64 virt platform.

It demonstrates U-Boot compilation, execution,
VirtIO storage detection, FAT32 filesystem access,
and loading a file into memory.

It does not demonstrate Raspberry Pi firmware boot
or physical Raspberry Pi SD-card booting.

## 9. Conclusion

U-Boot v2024.10 was successfully cross-compiled
for ARM64 and executed in QEMU.

Virtual storage was detected, its FAT32 partition
was accessed, and a test file was successfully
loaded into RAM.

## Virtual Disk Artifact

The 64 MiB QEMU virtual SD-card image is stored compressed
as `evidence/virtual-sd.img.gz`.

Restore it using:

    gzip -dk evidence/virtual-sd.img.gz
