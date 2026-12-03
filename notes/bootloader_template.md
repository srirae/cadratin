### The Project File Structure
- kernel/: The OS Source codes lives where everything inside this folder gets compiled into your raw kernel binary.
- Limine-binary: Contains the pre compiled Limnine bootloader files and the Limine Utility to make the ISO image bootable on real or virtual hardware.
- Limine.conf: The config file for Limine to point towards the kernel and customization
- edk2-ovmf-bins: The firmware binaries that emulate UEFI inside QEMU
- GNUMakefile: The build script that spesks to the C Cross compiler and builds the cardatin.iso, and launches QEMU
- cardatin: The final bootable CD/USB disk image containing the both the Limine bootloader and the kernel.
