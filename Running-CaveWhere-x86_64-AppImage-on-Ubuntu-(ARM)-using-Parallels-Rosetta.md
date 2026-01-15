# Running CaveWhere x86_64 AppImage on Ubuntu (ARM) using Parallels Rosetta

This guide documents how to run the **x86_64 CaveWhere AppImage** on **Ubuntu 24.04 ARM (aarch64)** inside **Parallels Desktop** using **Parallels Rosetta for Linux**.

The setup enables transparent execution via `systemd-binfmt` and installs all required runtime dependencies.

---

## Prerequisites

### Host
- Apple Silicon Mac
- macOS with Rosetta installed
- Parallels Desktop (Pro or Business recommended)

### Guest VM
- Ubuntu 24.04 (ARM / aarch64)
- **Sufficient RAM**
  - 2 GB caused Rosetta `mmap` / AOT failures
  - **12gb (12288mb) worked reliably**
  - The exact lower limit is unknown, but >12 GB is strongly recommended**

---

## Enable Rosetta in Parallels

1. Shut down the VM
2. VM Settings → **CPU & Memory**
3. Enable **Use Rosetta for x86_64 emulation**
4. Increase RAM (recommended: **12 GB**)
5. Boot the VM

Parallels exposes Rosetta to Linux at:

```
/media/psf/RosettaLinux/rosetta
```

## Register Rosetta with systemd-binfmt

This registers Rosetta as the handler for **x86_64 ELF binaries only**, including ET_DYN / PIE binaries such as AppImages.

### Create the binfmt rule

```bash
sudo tee /etc/binfmt.d/rosetta-x86_64.conf >/dev/null <<'EOF'
:rosetta-x86_64:M:0:\x7fELF\x02\x01\x01\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x3e\x00:\xff\xff\xff\xff\xff\xff\xff\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\x00\xff\xff:/media/psf/RosettaLinux/rosetta:OCF
EOF
```

### Reload binfmt rules

```bash
sudo /usr/lib/systemd/systemd-binfmt --unregister
sudo /usr/lib/systemd/systemd-binfmt
```

### Verify registration

```bash
cat /proc/sys/fs/binfmt_misc/rosetta-x86_64
```

You should see:
- `enabled`
- interpreter `/media/psf/RosettaLinux/rosetta`

---

## Install required amd64 runtime dependencies

Rosetta executes an **x86_64 userspace**, so all runtime libraries must be **amd64**, not arm64.

### Enable multiarch (if not already enabled)

```bash
sudo dpkg --add-architecture amd64
sudo apt update
```

### Core OpenGL and EGL (amd64)

```bash
sudo apt install -y \
  libglx0:amd64 \
  libgl1:amd64 \
  libegl1:amd64 \
  libopengl0:amd64
```

### X11 and windowing (amd64)

```bash
sudo apt install -y \
  libx11-6:amd64 \
  libxext6:amd64 \
  libxrender1:amd64 \
  libxcb1:amd64 \
  libxkbcommon0:amd64
```

### Fonts and UI (amd64)

```bash
sudo apt install -y \
  libfontconfig1:amd64 \
  libfreetype6:amd64
```

### IPC and misc (amd64)

```bash
sudo apt install -y \
  libdbus-1-3:amd64
```

### Ensure the x86_64 dynamic loader is present

```bash
sudo apt install -y libc6:amd64
```

This provides:

```
/lib64/ld-linux-x86-64.so.2
```

---

## Restart the computer

Rosetta will have all sorts of weird errors without a restart. 

```bash
sudo init 6
```

## Running the CaveWhere AppImage
The CaveWhere AppImage **does not need to be copied**. It can be run **in place**, as long as it is executable and located on a filesystem that supports execution.

Start systemd-binfmt

```bash
sudo /usr/lib/systemd/systemd-binfmt
```

The CaveWhere AppImage **does not need to be copied**. It can be run **in place**, as long as it is executable and located on a filesystem that supports execution.

```bash
chmod +x CaveWhere-x86_64-3.AppImage
./CaveWhere-x86_64-3.AppImage
```

Rosetta will be invoked automatically via `systemd-binfmt`.

---

## Troubleshooting notes

### Rosetta AOT / mmap failures
Errors such as:

```
Failed to map AOT header: 12
```

were resolved by **increasing VM RAM**.  
2 GB was insufficient. 12 GB worked reliably.

### Missing shared library errors
If you see errors like:

```
error while loading shared libraries: libXYZ.so.N: cannot open shared object file
```

Install the **amd64** package that provides that library.

To inspect x86_64 dependencies correctly:

```bash
/media/psf/RosettaLinux/rosetta /lib64/ld-linux-x86-64.so.2 --list ./usr/bin/CaveWhere
```

##Systemd-binfmt not running

This happens after a restart the error:

```bash
./CaveWhere-x86_64-3.AppImage 
bash: ./CaveWhere-x86_64-3.AppImage: cannot execute binary file: Exec format error
```

Start systemd-binfmt

```bash
sudo /usr/lib/systemd/systemd-binfmt
```

---

## Summary

- Parallels Rosetta can run x86_64 Linux binaries cleanly
- `systemd-binfmt` enables transparent execution
- CaveWhere AppImage runs **directly in place**
- All runtime dependencies must be **amd64**
- Adequate VM memory is critical (12 GB recommended)
