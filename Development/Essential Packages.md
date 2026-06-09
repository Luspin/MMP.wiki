Run these commands inside WSL Ubuntu to prepare a baseline environment.

```bash
# Update package lists, if necessary:
sudo apt update --assume-yes

# Upgrade installed packages to their latest available versions:
sudo apt full-upgrade --assume-yes

# Baseline packages, loosely grouped by Roles:
baselinePackages=(
  # Core Build Tools
  build-essential  # GCC, G++, make, libc headers.
  cmake            # CMake build system generator.
  ninja-build      # Fast CMake build backend.

  # Autotools Build Support
  autoconf         # Generates configuration scripts.
  automake         # Generates portable Makefiles.
  libtool          # Portable library-building support services.
  libtool-bin      # Provides the actual libtool executable.
  pkg-config       # Finds compiler/linker flags.

  # Build Script Dependencies
  gettext          # Localization and gettext tools.
  m4               # Macro processor for Autoconf.
  perl             # Perl 5 interpreter used by build systems.
  python3          # Python 3 language interpreter for scripts.

  # Source and File Utilities
  git              # Source control client.
  wget             # Non-interactive network downloader.
  unzip            # Extracts ZIP archives.
  patch            # Applies a diff file to one or more original files.
  file             # Identifies binary formats.
)

# Install the `baselinePackages` listed above:
sudo apt install --assume-yes \
  "${baselinePackages[@]}"

# Remove cached package files that are no longer required:
sudo apt autoclean --assume-yes
# Remove dependency packages that are no longer required:
sudo apt autoremove --assume-yes
```

> ℹ️ **Information**  
> `libtool-bin` is required on Ubuntu; `libtool` alone does not provide the `libtool` executable.

---

### Optional Steps

Verify that the expected baseline commands are available:

```bash
expectedCommands=(
  gcc
  g++
  make
  ninja
  cmake
  autoconf
  automake
  libtool
  libtoolize
  pkg-config
  gettext
  m4
  perl
  python3
  git
  wget
  unzip
  patch
  file
)

for commandName in "${expectedCommands[@]}"; do
  printf '%-12s ' "$commandName"
  command -v "$commandName"
done
```

```bash
  gcc          /usr/bin/gcc
  g++          /usr/bin/g++
  make         /usr/bin/make
  ninja        /usr/bin/ninja
  cmake        /usr/bin/cmake
  autoconf     /usr/bin/autoconf
  automake     /usr/bin/automake
  libtool      /usr/bin/libtool
  libtoolize   /usr/bin/libtoolize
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
> [[Optional Packages]]
