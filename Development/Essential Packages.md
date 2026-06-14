Run these commands inside WSL Ubuntu to prepare a baseline environment.

```bash
# Update package lists, if necessary:
sudo apt update --assume-yes

# Upgrade installed packages to their latest available versions:
sudo apt full-upgrade --assume-yes

# Baseline packages, loosely grouped by Roles:
baselinePackages=(
  # Core Build Tools
  build-essential  # Provides GCC, G++, make, and libc headers.
  cmake            # Provides the CMake build system generator.
  ninja-build      # Provides a fast CMake build backend.

  # Autotools Build Support
  autoconf         # Provides configuration script generation.
  automake         # Provides portable Makefile generation.
  libtool          # Provides portable library-building support services.
  libtool-bin      # Provides the libtool executable.
  pkg-config       # Provides compiler and linker flag discovery.

  # Build Script Dependencies
  gettext          # Provides localization and gettext tools.
  m4               # Provides the Autoconf macro processor.
  perl             # Provides the Perl 5 interpreter for build systems.
  python3          # Provides the Python 3 interpreter for scripts.

  # Source and File Utilities
  git              # Provides a source control client.
  wget             # Provides a non-interactive network downloader.
  sshpass          # Provides non-interactive SSH password authentication.
  unzip            # Provides ZIP archive extraction.
  patch            # Provides diff patch application.
  file             # Provides file type identification.
)

# Install the `baselinePackages` listed above:
sudo apt install --assume-yes \
  "${baselinePackages[@]}"

# Remove cached package files that are no longer required:
sudo apt autoclean --assume-yes
# Remove dependency packages that are no longer required:
sudo apt autoremove --assume-yes
```

> [!NOTE]  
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
  sshpass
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
  sshpass      /usr/bin/sshpass
  unzip        /usr/bin/unzip
  patch        /usr/bin/patch
  file         /usr/bin/file
```

---

> **Previous Article**  
> [[WSL (Windows Subsystem for Linux)]]

> **Next Article**  
> [[Optional Packages]]
