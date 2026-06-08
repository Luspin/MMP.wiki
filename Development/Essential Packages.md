### Essential Packages

Run these commands inside WSL Ubuntu to prepare a baseline environment.

```bash
# Ensures you have the latest security patches and bug fixes before installing new software.
sudo apt update -y
# Updates package lists and upgrades all installed packages to their latest available versions.
sudo apt full-upgrade -y

# Baseline host packages categorized by Role:
baselinePackages=(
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
sudo apt install -y "${baselinePackages[@]}"

# Removes cached package files that are no longer needed.
sudo apt autoclean -y
# Removes dependency packages that are no longer required.
sudo apt autoremove -y
```

> **Notes**  
> `libtool-bin` matters on Ubuntu.  
> The `libtool` package alone does not provide the `libtool` executable.

---

### Optional Steps

Verify that the expected baseline commands are available:

```bash
for cmd in gcc g++ make ninja libtoolize "${baselinePackages[@]}"; do
  case "$cmd" in build-essential|ninja-build|libtool-bin) continue ;; esac
  printf '%-12s ' "$cmd"
  command -v "$cmd"
done
```

```bash
  gcc          /usr/bin/gcc
  g++          /usr/bin/g++
  make         /usr/bin/make
  ninja        /usr/bin/ninja
  libtoolize   /usr/bin/libtoolize
  cmake        /usr/bin/cmake
  autoconf     /usr/bin/autoconf
  automake     /usr/bin/automake
  pkg-config   /usr/bin/pkg-config
  gettext      /usr/bin/gettext
  m4           /usr/bin/m4
  perl         /usr/bin/perl
  python3      /usr/bin/python3
  git          /usr/bin/git
  wget         /usr/bin/wget
  unzip        /usr/bin/unzip
  patch        /usr/bin/patch
  file         /usr/bin/file
```

---

> **Previous Article**  
> [[WSL (Windows Subsystem for Linux)]]

> **Next Article**  
> TBD
