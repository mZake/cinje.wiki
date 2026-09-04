# Setting Up

## Windows (MSYS2)

### Installing MSYS2

Install MSYS2 following the installation instructions [here](https://www.msys2.org/). Choose the default installation folder and enable Start Menu shortcuts.

### Setting Up MSYS2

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

### Setting Up WSL2

Open the Start Menu shortcut matching the choosen distro name (i.e. **Ubuntu** if you chose **Ubuntu**) and follow the instructions for your distro at [Setting Up Linux](#setting-up-linux).

## Linux

### Setting Up Linux

If you are using **Ubuntu**, install the required packages by running:

```bash
sudo apt install gcc g++ ninja-build python3 pkg-config libpng-dev
```

If you are using **Fedora**, install the required packages by running:

```bash
sudo dnf install gcc gcc-c++ ninja-build python3 pkgconf pkgconf-pkg-config libpng-devel
```

If you are using another distro, find and install the packages that provide the following programs and libraries:

- `gcc`
- `g++`
- `ninja`
- `python3`
- `pkg-config`
- `libpng-dev`

After installing the packages, proceed to [Installing Arm GNU Toolchain on Linux](#installing-arm-gnu-toolchain-on-linux).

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