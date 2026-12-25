<p align="center">
  <img src="assets/UHURIX-logo.png" width="800" alt="UHURIX Operating System">
</p>

<h1 align="center">UHURIX OS</h1>

<p align="center">
  A 64-bit operating system built from scratch
</p>

UHURIX is a 64-bit hobby operating system developed from scratch using C++20 and x86-64 Assembly.

## UHURIX Boot Screen

<p align="center">
  <img src="assets/screenshots/boot.png" width="900" alt="UHURIX OS Boot Screen">
</p>

## UHURIX Desktop

<p align="center">
  <img src="assets/screenshots/desktop.png" width="900" alt="UHURIX OS Desktop">
</p>

## UHURIX Doom

<p align="center">
  <img src="assets/screenshots/doom.png" width="900" alt="UHURIX OS Doom">
</p>

## Features

- 64-bit kernel (`C++20` & `x86-64` Assembly)
- Multiboot2 boot support (plus legacy Multiboot1 and raw bootsector targets)
- Physical and virtual memory management
- Preemptive multitasking and scheduling
- Ring 3 user-mode ELF64 applications (`calculator`, `files`, `edit`, `tasks`, `audio`, `netping`, `browser`, `pong`, `tetris`, `games`, `doom`)
- Graphical desktop environment with USB xHCI keyboard/mouse support
- PCI device enumeration & AHCI SATA storage driver
- FAT32 filesystem
- Intel HDA audio playback
- E1000 Ethernet networking
- Native `doomgeneric` port
- ACPI power management (in development)

## Project Structure

- `boot/` – Bootloaders (Multiboot2, Multiboot1, and BIOS bootsector assembly)
- `kernel/` – 64-bit kernel implementation
- `include/` – Kernel and shared header files
- `user/` – User-space C/C++ runtime (`crt0`), `libc`, `libgui`, and standalone ELF apps
- `rootfs/` – Staged user-space binaries (`rootfs/bin/*.elf`) embedded into the kernel/disk
- `scripts/` – Linker scripts (`linker.ld`), `grub.cfg`, Bochs configs, and `setup.sh`
- `tests/` – Kernel and subsystem tests
- `build/` – Generated object files, symbols, disk images, and ISOs

---

## Building from Source

### 1. Prerequisites

Install the required host packages on a Debian/Ubuntu-based system:

```bash
sudo apt update
sudo apt install -y build-essential nasm grub-pc-bin grub-common xorriso qemu-system-x86 bochs mtools dosfstools
```

#### Cross-Compiler Toolchain
UHURIX OS requires an `x86_64-elf` cross-compiler (`gcc`, `g++`, `ld`, `as`, `objcopy`) installed at `$HOME/opt/cross` by default.

To export `PREFIX`, `TARGET`, and add `$HOME/opt/cross/bin` to your current shell's `PATH`, source the environment script:
```bash
source scripts/setup.sh
```
*(Note: Running `make setup` executes `setup.sh` in a subshell; use `source scripts/setup.sh` if you want the environment variables to persist in your terminal session. If your toolchain is installed elsewhere, override `PREFIX` when invoking `make`, e.g., `make PREFIX=/opt/cross`.)*

<details>
<summary><strong>Click here to expand: Building the <code>x86_64-elf</code> Cross-Compiler from Source</strong></summary>

1. **Install GCC & Binutils build dependencies:**
   ```bash
   sudo apt install -y bison flex libgmp3-dev libmpc-dev libmpfr-dev texinfo wget
   ```

2. **Set up environment variables:**
   ```bash
   source scripts/setup.sh
   mkdir -p ~/src && cd ~/src
   ```

3. **Build & install Binutils (`x86_64-elf`):**
   ```bash
   wget https://gnu.org
   tar -xf binutils-2.43.tar.xz
   mkdir build-binutils && cd build-binutils
   ../binutils-2.43/configure --target=TARGET --prefix="PREFIX" --with-sysroot --disable-nls --disable-werror
   make -j\$(nproc)
   make install
   cd ~/src
   ```

4. **Build & install GCC (`x86_64-elf` C & C++ without red-zone):**
   ```bash
   wget https://gnu.org
   tar -xf gcc-14.2.0.tar.xz
   mkdir build-gcc && cd build-gcc
   ../gcc-14.2.0/configure --target=TARGET --prefix="PREFIX" --disable-nls --enable-languages=c,c++ --without-headers
   make all-gcc -j\$(nproc)
   make all-target-libgcc -j\$(nproc)
   make install-gcc
   make install-target-libgcc
   ```

5. **Verify installation:**
   ```bash
   x86_64-elf-g++ --version
   ```
</details>

### 2. Compile the Kernel & User-Space Apps

Build all standalone user-mode ELF binaries (`rootfs/bin/*.elf`) and link the 64-bit kernel (`build/kernel-x86_64.elf` & `.bin`):

```bash
make -j\$(nproc)
```

Verify that the compiled kernel binary contains a valid Multiboot2 header:
```bash
make verify
```

### 3. Generate Bootable ISO & Disk Image

Package the kernel and `grub.cfg` into a bootable Multiboot2 ISO (`build/os-x86_64.iso`):
```bash
make update
```

Create the 2 GiB raw AHCI hard disk image (`build/disk.img`):
```bash
make disk-image
```

#### Optional: Provision Doom (`DOOM1.WAD`)
To play Doom inside UHURIX OS, place a valid `DOOM1.WAD` file in the project root and copy it into the disk image's `/docs/` directory (requires `sudo` for loop-mounting):
```bash
make copy-wad
```

---

## Running in Emulators

### QEMU (TCG Software Emulation)
Builds the disk image and ISO if needed, then boots UHURIX OS with 512 MB RAM, AHCI storage, Intel HDA audio, E1000 networking (port-forwarded `8080:8080`), USB HID devices, and debug console output to `stdio`:
```bash
make qemu
```

### QEMU with KVM (Hardware Acceleration)
For near-native performance on Linux hosts with KVM enabled:
```bash
make qemu-kvm
```

### Bochs
Launch using the Multiboot2 Bochs configuration (`scripts/bochsrc`):
```bash
make bochs
```

### VirtualBox
*(Note: Requires unloading KVM kernel modules via `make disable-kvm`, which `make vbox` handles automatically)*:
```bash
make vbox
# Restore KVM afterward for QEMU:
make vbox-kvm
```

---

## Useful Maintenance & Debug Targets

| Command | Description |
| :--- | :--- |
| `make clean` | Removes `build/` and `rootfs/bin/` artifacts. |
| `make force-rebuild` | Forces re-embedding of user ELFs into `assets.o`, rebuilds ISO, and launches QEMU. |
| `make user` | Builds only the Ring 3 user-space `.elf` applications. |
| `make objdump` / `make readelf` | Inspects section and program headers of `kernel-x86_64.elf`. |
| `make debug` | Launches GDB attached to `localhost:1234` with `kernel-x86_64.sym` loaded. |

## Roadmap

- [ ] Improve desktop rendering performance
- [ ] Improve audio playback
- [ ] Expand user-mode application support
- [ ] Improve networking
- [ ] Complete ACPI shutdown and restart
- [ ] Develop native desktop applications

## License

See the `LICENSE` file for licensing information.
