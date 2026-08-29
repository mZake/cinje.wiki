## Table of Contents

- [Windows (MSYS2)](#windows-msys2)
  - [Installing MSYS2](#installing-msys2)
  - [Setting up MSYS2](#setting-up-msys2)
- [Windows (WSL2)](#windows-wsl2)
  - [Installing WSL2](#installing-wsl2)
  - [Setting up WSL2](#setting-up-wsl2)
- [Linux](#linux)
  - [Setting up Ubuntu/Debian-based Linux Distros](#setting-up-ubuntudebian-based-linux-distros)
  - [Setting up Other Linux Distros](#setting-up-other-linux-distros)
- [Installing Arm GNU Toolchain](#installing-arm-gnu-toolchain)
  - [Installing Arm GNU Toolchain on Linux](#installing-arm-gnu-toolchain-on-linux)
  - [Installing Arm GNU Toolchain on MSYS2](#installing-arm-gnu-toolchain-on-msys2)

## Windows (MSYS2)

### Installing MSYS2

Install MSYS2 following the installation instructions [here](https://www.msys2.org/). Choose the default installation folder and enable Start Menu shortcuts.

### Setting up MSYS2

1. Open the **MSYS2 MINGW64** Start Menu shortcut. Before doing anything, sync the database to ensure repositories and packages are up-to-date:

   ```bash
   pacman -Syu
   ```

   If prompted to close MSYS2 and all its processes, choose yes and repeat this step.

2. Install the required packages:

   ```bash
   pacman -S ninja git mingw-w64-x86_64-gcc mingw-w64-x86_64-python mingw-w64-x86_64-pkgconf mingw-w64-x86_64-libpng
   ```

3. Proceed to [Installing Arm GNU Toolchain on MSYS2](#installing-arm-gnu-toolchain-on-msys2).

## Windows (WSL2)

### Installing WSL2

Follow the instructions [here](https://learn.microsoft.com/windows/wsl/install). It is recommended to choose the **Ubuntu** distro because it is generally more supported.

### Setting up WSL2

1. Open the Start Menu shortcut matching the choosen distro name, i.e. **Ubuntu** if you chose **Ubuntu**.

2. Proceed to [Setting up Ubuntu/Debian-based Linux Distros](#setting-up-ubuntudebian-based-linux-distros) or [Setting up Other Linux Distros](#setting-up-other-linux-distros) accordingly to the distro you chose.

## Linux

### Setting up Ubuntu/Debian-based Linux Distros

1. Sync the database to ensure repositories and packages are up-to-date:

   ```bash
   sudo apt update && sudo apt upgrade
   ```

2. Install the required packages:

   ```bash
   sudo apt install git gcc g++ ninja-build python3 pkg-config libpng-dev
   ```

3. Proceed to [Installing Arm GNU Toolchain on Linux](#installing-arm-gnu-toolchain-on-linux).

### Setting up Other Linux Distros

The instructions for each distro are fairly similar. Follow the instructions at [Setting up Ubuntu/Debian-based Linux Distros](#setting-up-ubuntudebian-based-linux-distros), adapting the commands and packages to your distro's native package manager.

## Installing Arm GNU Toolchain

### Installing Arm GNU Toolchain on Linux

1. Access the download page [here](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/tree/releases/15.3.rel1?ref_type=heads) and go to the **Linux hosted cross toolchains** section.

   - For x86-64 machines, open **x86_64 Linux hosted cross toolchains** and copy the link to `arm-gnu-toolchain-15.3.rel1-x86_64-arm-none-eabi.tar.xz`.
   - For AArch64 (Arm64) machines, open **aarch64 Linux hosted cross toolchains** and copy the link to `arm-gnu-toolchain-15.3.rel1-aarch64-arm-none-eabi.tar.xz`.

2. Download the archive, replacing `<URL>` with the link you got from the previous step:

   ```bash
   curl -LO <URL>
   ```

3. Extract the archive and move the extracted directory to the installation location:

   ```bash
   tar -xf arm-gnu-toolchain-15.3.rel1-*-arm-none-eabi.tar.xz
   sudo mv arm-gnu-toolchain-15.3.rel1-*-arm-none-eabi/ /opt/arm-none-eabi-toolchain/
   ```

4. Add the toolchain binary directory to `PATH`:

   ```bash
   echo 'export PATH=/opt/arm-none-eabi-toolchain/bin:$PATH' >> ~/.bashrc
   export PATH=/opt/arm-none-eabi-toolchain/bin:$PATH
   ```

### Installing Arm GNU Toolchain on MSYS2

1. Access the download page [here](https://gitlab.arm.com/tooling/gnu-toolchains-for-arm/-/tree/releases/15.3.rel1?ref_type=heads) and go to the **Windows hosted cross toolchains** section.

   - For 32-bit (i686) machines, open **Windows (mingw-w64-i686) hosted cross toolchains** and download `arm-gnu-toolchain-15.3.rel1-mingw-w64-i686-arm-none-eabi.zip`.

   - For 64-bit (x86-64) machines, open **Windows (mingw-w64-x86_64) hosted cross toolchains** and download `arm-gnu-toolchain-15.3.rel1-mingw-w64-x86_64-arm-none-eabi.zip`.

2. On **Explorer**, extract the archive you downloaded from the previous step. Back to the **MINGW64** terminal, move the extracted folder to the installation location. Assuming it was extracted to `Downloads`, replacing `<USER>` with your username:

   ```bash
   mv /c/Users/<USER>/Downloads/arm-gnu-toolchain-15.3.rel1-*-arm-none-eabi/ /opt/arm-none-eabi-toolchain/
   ```

3. Add the toolchain binary directory to `PATH`:

   ```bash
   echo 'export PATH=/opt/arm-none-eabi-toolchain/bin:$PATH' >> ~/.bashrc
   export PATH=/opt/arm-none-eabi-toolchain/bin:$PATH
   ```