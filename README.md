 
<p align="center">
  <img src="assets/UHURIX-logo.png" width="800" alt="UHURIX Operating System">
</p>

<h1 align="center">UHURIX OS</h1>

<p align="center">
  <strong>A 64-bit Operating System Built from Scratch</strong>
</p>

<p align="center">
  C++20 · x86-64 Assembly · Multiboot2 · Native GUI
</p>

---

## About UHURIX

UHURIX is an independently developed hobby operating system built from scratch using modern C++20 and x86-64 Assembly.

The project explores operating system architecture, kernel development, hardware interaction, memory management, multitasking, device drivers, filesystems and graphical user interface development.

What began as a personal learning project has gradually evolved into a 64-bit operating system featuring a graphical desktop environment, native user-space applications, networking, audio playback and persistent storage.

UHURIX is under active development, with a continuing focus on performance, stability, modularity and the desktop experience.

## Humble Beginnings

The UHURIX journey began on **November 21, 2017**, with a simple ambition: to understand how an operating system works by building one from the ground up.

The original implementation was a 32-bit operating system, developed through experimentation, research and a growing interest in low-level programming. The early stages focused on booting the kernel, understanding processor architecture, managing memory and developing basic hardware interfaces.

### UHURIX — The Early 32-bit Days (2017)

<p align="center">
  <img src="assets/screenshots/desktop32.png" width="900" alt="UHURIX original 32-bit desktop">
</p>

<p align="center">
  <em>An early glimpse of UHURIX during its original 32-bit development — the beginning of a journey that continues today.</em>
</p>

As the project grew, so did its ambitions. The architecture gradually evolved from 32-bit to 64-bit, introducing modern C++, more structured design patterns, virtual memory management, multitasking and a graphical desktop environment.

Over the years, UHURIX has become a long-term personal engineering project, combining practical software development with the challenges of low-level hardware programming.

The project continues to evolve, with each subsystem providing an opportunity to learn, improve and refine the overall architecture.

## Screenshots

### UHURIX Boot Screen

<p align="center">
  <img src="assets/screenshots/boot.png" width="900" alt="UHURIX OS Boot Screen">
</p>

### UHURIX Desktop

<p align="center">
  <img src="assets/screenshots/desktop.png" width="900" alt="UHURIX OS Desktop">
</p>

### DOOM Running on UHURIX

<p align="center">
  <img src="assets/screenshots/doom.png" width="900" alt="UHURIX OS Doom">
</p>

---

## Features

### Kernel and Architecture

- 64-bit x86-64 kernel
- Modern C++20 and x86-64 Assembly
- Multiboot2 boot protocol
- Legacy Multiboot1 and raw BIOS bootsector targets
- Physical memory management
- Virtual memory management and paging
- Preemptive multitasking and scheduling
- Kernel-space and user-space separation
- Ring 3 user-mode application execution
- ELF64 executable loading
- System call interface
- Interrupt and exception handling
- Inter-process communication infrastructure

### Graphical Desktop Environment

- Native graphical desktop
- Desktop wallpaper and icons
- Taskbar and Start menu
- Window management
- Graphical widgets and controls
- Mouse and keyboard input
- USB xHCI keyboard and mouse support
- Bitmap and graphical rendering infrastructure
- Dirty rectangle rendering

### Storage and Filesystem

- PCI device enumeration
- AHCI SATA storage driver
- FAT32 filesystem
- File and directory management
- Persistent disk image storage

### Audio

- Intel High Definition Audio (HDA) driver
- PCM audio playback
- Audio device management
- Native audio application

### Networking

- E1000 Ethernet driver
- Ethernet frame processing
- ARP support
- IPv4 networking infrastructure
- DHCP support
- Native network diagnostic application

### Power Management

- ACPI table discovery and parsing
- ACPI power management
- Shutdown and restart functionality under development

---

## Native Applications

UHURIX supports standalone Ring 3 user-space applications compiled as ELF64 executables.

| Application | Description |
| :--- | :--- |
| Calculator | Native graphical calculator |
| Files | Graphical file management |
| Edit | Native text editor |
| Tasks | Task and process management |
| Audio | Audio playback and testing |
| NetPing | Network connectivity diagnostics |
| Browser | Experimental browser application |
| Pong | Native graphical game |
| Tetris | Native Tetris game |
| Games | Games launcher |
| Doom | Native doomgeneric port |

Applications are developed using the UHURIX user-space runtime and graphical library.

---

## System Architecture

UHURIX follows a modular architecture designed to separate hardware interaction, kernel services and user-space applications.

```text
+--------------------------------------------------+
|              UHURIX User Applications             |
|                                                  |
|  Files | Editor | Calculator | Games | Doom       |
+--------------------------------------------------+
|               User-Space Runtime                 |
|                                                  |
|          libc | libgui | crt0 | ELF64            |
+--------------------------------------------------+
|               System Call Interface              |
+--------------------------------------------------+
|                  UHURIX Kernel                   |
|                                                  |
|  Scheduler          Memory Management            |
|  Process Manager    Interrupt Management         |
|  Filesystem         IPC                          |
|  Networking         Audio                        |
|  GUI                Device Management            |
+--------------------------------------------------+
|                  Device Drivers                  |
|                                                  |
|  PCI | AHCI | USB xHCI | HDA | E1000 | ACPI       |
+--------------------------------------------------+
|              x86-64 Hardware / Emulators          |
+--------------------------------------------------+
```

## Design Philosophy

UHURIX is developed around the following principles:

- Build core operating system components from scratch.
- Use modern C++ design patterns where appropriate.
- Maintain a modular and extensible architecture.
- Separate kernel-space and user-space responsibilities.
- Prioritise performance and efficient resource utilisation.
- Keep hardware-specific implementations isolated.
- Develop a consistent native graphical environment.
- Encourage reusable components and maintainable code.
- Learn through implementation, testing and experimentation.

---

## Project Structure

```text
UHURIX/
├── assets/
│   ├── UHURIX-logo.png
│   └── screenshots/
│       ├── boot.png
│       ├── desktop.png
│       └── doom.png
├── screenshot/
│   └── desktop32.png
├── boot/
├── kernel/
├── include/
├── user/
├── rootfs/
├── scripts/
├── tests/
├── build/
├── Makefile
├── README.md
├── .gitignore
└── LICENSE
```

| Directory | Purpose |
| :--- | :--- |
| `assets/` | Project logo and current screenshots |
| `screenshot/` | Historical screenshots of early UHURIX development |
| `boot/` | Multiboot2, Multiboot1 and BIOS bootsector assembly |
| `kernel/` | 64-bit kernel implementation |
| `include/` | Kernel and shared header files |
| `user/` | User-space runtime, libraries and standalone applications |
| `rootfs/` | Staged user-space binaries and filesystem assets |
| `scripts/` | Build scripts, linker scripts and emulator configurations |
| `tests/` | Kernel and subsystem tests |
| `build/` | Generated objects, kernel binaries, disk images and ISOs |

---

## Building from Source

### 1. Prerequisites

UHURIX is primarily developed on Linux and can be built on Debian- and Ubuntu-based distributions, including Linux Mint.

Install the required host packages:

```bash
sudo apt update

sudo apt install -y \
    build-essential \
    nasm \
    grub-pc-bin \
    grub-common \
    xorriso \
    qemu-system-x86 \
    bochs \
    mtools \
    dosfstools
```

### 2. Clone the Repository

```bash
git clone https://github.com/baba.burah/UHURIX.git

cd UHURIX
```

### 3. Cross-Compiler Toolchain

UHURIX requires an `x86_64-elf` cross-compiler toolchain.

The default installation directory is:

```text
$HOME/opt/cross
```

The required tools include:

- `x86_64-elf-gcc`
- `x86_64-elf-g++`
- `x86_64-elf-ld`
- `x86_64-elf-as`
- `x86_64-elf-objcopy`

Configure the current terminal environment:

```bash
source scripts/setup.sh
```

Verify the compiler installation:

```bash
x86_64-elf-g++ --version
```

If the toolchain is installed in a different directory, override `PREFIX` when invoking Make:

```bash
make PREFIX=/opt/cross
```

> Running `make setup` executes the setup script in a subshell. Use `source scripts/setup.sh` to retain the environment variables in the current terminal session.

<details>
<summary><strong>Building the x86_64-elf Cross-Compiler from Source</strong></summary>

#### Install build dependencies

```bash
sudo apt install -y \
    bison \
    flex \
    libgmp-dev \
    libmpc-dev \
    libmpfr-dev \
    texinfo \
    wget
```

#### Configure environment variables

```bash
export PREFIX="$HOME/opt/cross"
export TARGET=x86_64-elf
export PATH="$PREFIX/bin:$PATH"

mkdir -p "$HOME/src"
cd "$HOME/src"
```

#### Build GNU Binutils

```bash
wget https://ftp.gnu.org/gnu/binutils/binutils-2.43.tar.xz

tar -xf binutils-2.43.tar.xz

mkdir -p build-binutils
cd build-binutils

../binutils-2.43/configure \
    --target="$TARGET" \
    --prefix="$PREFIX" \
    --with-sysroot \
    --disable-nls \
    --disable-werror

make -j$(nproc)
make install

cd "$HOME/src"
```

#### Build GCC

```bash
wget https://ftp.gnu.org/gnu/gcc/gcc-14.2.0/gcc-14.2.0.tar.xz

tar -xf gcc-14.2.0.tar.xz

mkdir -p build-gcc
cd build-gcc

../gcc-14.2.0/configure \
    --target="$TARGET" \
    --prefix="$PREFIX" \
    --disable-nls \
    --enable-languages=c,c++ \
    --without-headers \
    --disable-multilib

make all-gcc -j$(nproc)
make all-target-libgcc -j$(nproc)

make install-gcc
make install-target-libgcc
```

#### Verify the installation

```bash
x86_64-elf-g++ --version
x86_64-elf-ld --version
```

Return to the UHURIX project directory and source the setup script before building.

</details>

---

## Compile the Kernel and User-Space Applications

Build the kernel and native user-space applications:

```bash
make -j$(nproc)
```

This builds the kernel and stages the standalone ELF64 applications in:

```text
rootfs/bin/
```

The kernel output is generated under:

```text
build/kernel-x86_64.elf
build/kernel-x86_64.bin
```

### Verify the Multiboot2 Kernel

```bash
make verify
```

This checks the kernel for a valid Multiboot2 header.

---

## Generate the Bootable ISO

Package the kernel and GRUB configuration into a bootable ISO:

```bash
make update
```

Output:

```text
build/os-x86_64.iso
```

## Create the AHCI Disk Image

Create the 2 GiB raw disk image used for persistent FAT32 storage:

```bash
make disk-image
```

Output:

```text
build/disk.img
```

---

## Running UHURIX

### QEMU — Software Emulation

QEMU is the primary development and testing environment for UHURIX.

```bash
make qemu
```

The configured environment includes:

- 512 MB RAM
- x86-64 processor emulation
- AHCI SATA storage
- Intel HDA audio
- E1000 Ethernet networking
- USB keyboard and mouse
- Debug console output
- Network port forwarding

### QEMU — KVM Hardware Acceleration

On Linux hosts with KVM support:

```bash
make qemu-kvm
```

Hardware acceleration can significantly improve execution performance during development.

### Bochs

Bochs is available for detailed processor emulation and low-level debugging.

```bash
make bochs
```

Configuration:

```text
scripts/bochsrc
```

### VirtualBox

```bash
make vbox
```

Restore the KVM configuration afterward:

```bash
make vbox-kvm
```

The VirtualBox targets manage the required KVM module changes on supported Linux hosts.

---

## Running DOOM

UHURIX includes a native port of `doomgeneric`, running as a Ring 3 user-mode application.

A compatible Doom WAD file is required separately.

Place a legally obtained `DOOM1.WAD` in the project root:

```text
UHURIX/
├── DOOM1.WAD
├── Makefile
└── ...
```

Copy the WAD into the UHURIX disk image:

```bash
make copy-wad
```

The file is placed in the disk image's `/docs/` directory. This target requires elevated privileges for loop-mounting.

Launch UHURIX:

```bash
make qemu
```

The Doom application can then be launched from the graphical desktop.

> Doom game data is not included in the repository. Users must provide a compatible WAD file that they are legally entitled to use.

---

## Useful Make Targets

| Command | Description |
| :--- | :--- |
| `make` | Build the kernel and user-space applications |
| `make user` | Build Ring 3 user-space applications |
| `make verify` | Verify the Multiboot2 kernel header |
| `make update` | Generate or update the bootable ISO |
| `make disk-image` | Create the raw AHCI disk image |
| `make copy-wad` | Copy the Doom WAD into the disk image |
| `make qemu` | Launch QEMU with software emulation |
| `make qemu-kvm` | Launch QEMU with KVM acceleration |
| `make bochs` | Launch Bochs |
| `make vbox` | Launch VirtualBox |
| `make vbox-kvm` | Restore the KVM configuration |
| `make clean` | Remove generated build artifacts |
| `make force-rebuild` | Rebuild embedded user applications and launch QEMU |
| `make objdump` | Inspect the kernel binary |
| `make readelf` | Inspect ELF headers and sections |
| `make debug` | Launch GDB for kernel debugging |

---

## Development Roadmap

### Kernel and Performance

- [ ] Optimise kernel boot time
- [ ] Improve scheduler performance
- [ ] Improve multitasking stability
- [ ] Optimise memory allocation
- [ ] Expand inter-process communication
- [ ] Improve kernel and user-space interfaces

### Desktop Environment

- [ ] Optimise dirty rectangle rendering
- [ ] Improve window movement and resizing
- [ ] Complete desktop icon management
- [ ] Expand the native GUI widget library
- [ ] Improve font and text rendering
- [ ] Expand the native file manager
- [ ] Improve taskbar and Start menu functionality
- [ ] Develop a consistent desktop theme

### Hardware and Device Drivers

- [ ] Improve Intel HDA audio playback
- [ ] Improve E1000 networking
- [ ] Complete ACPI shutdown and restart
- [ ] Expand USB device support
- [ ] Improve AHCI storage performance
- [ ] Expand hardware compatibility

### User-Space and Applications

- [ ] Expand the native C/C++ runtime
- [ ] Improve the native text editor
- [ ] Develop a terminal application
- [ ] Develop a graphical system monitor
- [ ] Expand native desktop applications
- [ ] Expand native games
- [ ] Improve user-mode application loading

---

## Current Project Status

UHURIX is an actively developed hobby operating system.

The project currently has a functioning 64-bit kernel, graphical desktop environment, preemptive multitasking, persistent filesystem, networking, audio infrastructure and native user-mode applications.

Although many core components are operational, the system remains experimental. Performance optimisation, stability improvements and further hardware support are ongoing.

UHURIX is intended primarily for learning, experimentation and independent operating system development rather than production use.

---

## Acknowledgements

UHURIX has been inspired and supported by the broader operating system development community.

Special acknowledgement to:

- **[wyoos](https://www.youtube.com/@wyoos)** — Operating system development video tutorials that helped inspire the early stages of UHURIX.
- **[SerenityOS](https://github.com/SerenityOS/serenity)** — Inspiration for native desktop applications, graphical environments and operating system architecture.
- **[OSDev Wiki](https://wiki.osdev.org/)** — A valuable technical resource for kernel development, processor architecture and hardware programming.
- **[GNU Project](https://www.gnu.org/)** — Compiler, assembler, linker and development tools.
- **[QEMU](https://www.qemu.org/)** — The primary emulation and testing environment for UHURIX.
- **[GRUB](https://www.gnu.org/software/grub/)** — Bootloader and Multiboot support.
- **[doomgeneric](https://github.com/ozkl/doomgeneric)** — Portable Doom implementation used for the UHURIX Doom port.

And to the wider open-source and operating system development communities, whose shared knowledge, documentation and ideas continue to make projects like UHURIX possible.

---

## License

See the [LICENSE](LICENSE) file for licensing information.

Third-party components retain their respective licenses.

---

<p align="center">
  <strong>UHURIX OS</strong><br>
  An independent operating system development project.<br>
  Started November 21, 2017.
</p>

<p align="center">
  Built from scratch. Evolving through experimentation, learning and engineering.
</p>

