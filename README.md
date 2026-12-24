# UHURIX OS

UHURIX is a 64-bit hobby operating system developed
from scratch using C++ and x86-64 Assembly.

## Features

- 64-bit kernel
- Multiboot2 boot support
- Physical and virtual memory management
- Multitasking and scheduling
- User-mode applications
- Graphical desktop environment
- Keyboard and mouse support
- PCI device enumeration
- AHCI storage driver
- FAT32 filesystem
- Intel HDA audio
- Ethernet networking
- Doom application support
- ACPI power management (in development)

## Technology

- C++20
- x86-64 Assembly
- GCC cross-compiler
- GRUB
- QEMU
- Bochs
- Make

## Project Structure

- `kernel/` – Kernel implementation
- `include/` – Header files
- `tests/` – Kernel and subsystem tests
- `build/` – Generated build output

## Building

The project requires an x86_64-elf cross-compiler,
NASM, GRUB, QEMU and GNU Make.

```bash
make
make qemu
```

## Roadmap

- [ ] Improve desktop rendering performance
- [ ] Improve audio playback
- [ ] Expand user-mode application support
- [ ] Improve networking
- [ ] Complete ACPI shutdown and restart
- [ ] Develop native desktop applications

## License

See the LICENSE file for licensing information.
