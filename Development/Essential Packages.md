### Essential Packages

> **Previous Article**
>
> - [WSL (Windows Subsystem for Linux)](<WSL%20(Windows%20Subsystem%20for%20Linux).md>)

After creating the Ubuntu environment in WSL, run these commands inside Ubuntu to prepare a baseline environment.

```bash
# Ensures you have the latest security patches and bug fixes before installing new software.
sudo apt update -y
# Updates package lists and upgrades all installed packages to their latest available versions.
sudo apt full-upgrade -y

# Baseline host packages categorized by Role:
baseline_Packages=(
  # Core Build Tools
  build-essential  # GCC, G++, make, libc headers.
  cmake            # CMake project generator.
  ninja-build      # Fast CMake build backend.

  # Autotools Build Support
  autoconf         # Generates configure scripts.
  automake         # Generates portable Makefiles.
  libtool          # Portable library build support.
  libtool-bin      # Provides the libtool executable.
  pkg-config       # Finds compiler/linker flags.

  # Build Script Dependencies
  gettext          # Localization and gettext tools.
  m4               # Macro processor for Autoconf.
  perl             # Scripting used by build systems.
  python3          # Python interpreter for scripts.

  # Source and File Utilities
  git              # Source control client.
  wget             # Downloads source archives.
  unzip            # Extracts zip archives.
  patch            # Applies source patches.
  file             # Identifies binary formats.
)

# Installs all baseline host packages listed above.
sudo apt install -y "${baseline_Packages[@]}"

# Removes cached package files that are no longer needed.
sudo apt autoclean -y
# Removes dependency packages that are no longer required.
sudo apt autoremove -y
```

> #### Notes
>
> `libtool-bin` matters on Ubuntu.  
> The `libtool` package alone does not provide the `libtool` executable.

---

> **Next Article**
>
> - TBD
