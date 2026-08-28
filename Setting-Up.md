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
- [Setting up devkitPro](#setting-up-devkitpro)
  - [Ubuntu/Debian-based Linux Distros](#ubuntudebian-based-linux-distros)
  - [MSYS2 and Other Linux Distros](#msys2-and-other-linux-distros)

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

3. Proceed to [Setting up devkitPro Pacman](#setting-up-devkitpro-pacman).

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

3. Proceed to [Setting up devkitPro Pacman](#setting-up-devkitpro-pacman).

### Setting up Other Linux Distros

The instructions for each distro are fairly similar. Follow the instructions at [Setting up Ubuntu/Debian-based Linux Distros](#setting-up-ubuntudebian-based-linux-distros), adapting the commands and packages to your distro's native package manager.

## Setting up devkitPro

Run the following commands to set the environment variables for devkitPro:

```bash
export DEVKITPRO=/opt/devkitpro
export DEVKITARM=/opt/devkitpro/devkitARM
echo "export DEVKITPRO=$DEVKITPRO" >> ~/.bashrc
echo "export DEVKITARM=$DEVKITARM" >> ~/.bashrc
```

### Ubuntu/Debian-based Linux Distros

1. Install devkitPro Pacman:

   ```bash
   wget -U "dkp-apt" https://apt.devkitpro.org/install-devkitpro-pacman
   chmod +x ./install-devkitpro-pacman
   sudo ./install-devkitpro-pacman
   ```

2. Sync the database:

   ```bash
   sudo dkp-pacman -Syu
   ```

3. Install devkitARM:

   ```bash
   sudo dkp-pacman -S devkitARM
   ```

### MSYS2 and Other Linux Distros

If your system doesn't already have the `pacman` package installed, install it and run `pacman-key --init` to initialize Pacman keyring. MSYS2 users can ignore this.

1. Import the key used to validate devkitPro packages:

   ```bash
   sudo pacman-key --recv BC26F752D25B92CE272E0F44F7FD5492264BB9D0 --keyserver keyserver.ubuntu.com
   sudo pacman-key --lsign BC26F752D25B92CE272E0F44F7FD5492264BB9D0
   ```

2. Install devkitPro keyring:

   ```bash
   sudo pacman -U https://pkg.devkitpro.org/devkitpro-keyring.pkg.tar.zst
   ```

3. Add devkitPro repositories:

   ```bash
   sudo tee -a /etc/pacman.conf <<EOF
   [dkp-libs]
   Server = https://pkg.devkitpro.org/packages
   
   [dkp-windows]
   Server = https://pkg.devkitpro.org/packages/windows/$arch/
   EOF
   ```

4. Sync the database:

   ```bash
   sudo pacman -Syu
   ```

5. Install devkitARM:

   ```
   sudo pacman -S devkitARM
   ```