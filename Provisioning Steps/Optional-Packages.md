Depending on the development needs of your project, you may need to install additional packages beyond the [[Baseline Packages]] set.

## Table of Contents

- [Python](#python)
- [Ghidra](#ghidra)
- [Ghidra MCP Server](#ghidra-mcp-server)
- [OpenDataLoader PDF](#opendataloader-pdf)

---

### Python

The `python3` package from `apt` ships without `pip` or `venv` on modern Ubuntu installations, so they need to be explicitly installed if you plan to use Python packages or Python-based tools.

```bash
# Update package lists, if necessary:
sudo apt update --assume-yes

# Install 'pip' and 'venv' support for Python:
sudo apt install --assume-yes \
  python3-pip \
  python3-venv \
  python3-full \
  pipx

# Make pipx-installed tools available on PATH.
# Open a new shell if PATH changes do not apply immediately.
pipx ensurepath
hash -r
```

---

### Optional Steps

Validate the installation of the `python3`, `pip`, `pipx`, and `venv` packages:

```bash
/usr/bin/python3 <<'PYTHON'
import ssl
import sys

print(sys.version)
print("ssl:", ssl.OPENSSL_VERSION)
PYTHON

pip3 --version
pipx --version

/usr/bin/python3 <<'PYTHON'
import venv

print("venv:", venv.__file__)
PYTHON
```

You should see a recent **Python** version string, an **OpenSSL** version string, and working `pip`, `pipx`, and `venv` commands.  
Exact version numbers will vary by date and Ubuntu release.

```bash
3.14.4 (main, Apr  8 2026, 04:02:31) [GCC 15.2.0]
ssl: OpenSSL 3.5.5 27 Jan 2026
pip 25.1.1 from /usr/lib/python3/dist-packages/pip (python 3.14)
1.8.0
venv: /usr/lib/python3.14/venv/__init__.py
```

---

### Ghidra

[Ghidra](https://github.com/NationalSecurityAgency/ghidra) is a free, open-source reverse-engineering tool developed by the NSA.
It provides disassembly, decompilation, debugging, and analysis features for many architectures and file formats, and can be extended with custom plugins and scripts.

> [!NOTE]  
> These instructions target the latest Ghidra release at the time of writing: **12.1.2**.
> If you are reading this at a later date, please confirm the installation steps against the official documentation on the GitHub repository.

```bash
# Update package lists, if necessary:
sudo apt update --assume-yes

# Install the minimum JDK version required by Ghidra 12.1:
sudo apt install --assume-yes \
  openjdk-21-jdk

# Download release metadata quietly to 'stdout', then extract the first matching ZIP URL:
latestReleaseUrl="$(
  wget \
    --quiet \
    --output-document=- \
    https://api.github.com/repos/NationalSecurityAgency/ghidra/releases/latest \
  | grep \
    --max-count=1 \
    --only-matching \
    'https://[^"]*ghidra_[^"]*_PUBLIC_[^"]*\.zip'
)"

# Derive the archive and directory names from the release URL:
# 1. Strips everything up to the last '/'
archiveName="${latestReleaseUrl##*/}"
# 2. Removes trailing date and .zip.
directoryName="${archiveName%_????????.zip}"

# Download and extract the Ghidra archive into '$HOME/opt':
installRoot="$HOME/opt"
mkdir --parents "$installRoot"
rm --force "/tmp/$archiveName"
wget \
  --output-document="/tmp/$archiveName" \
  "$latestReleaseUrl"

# 'unzip' uses short flags here:
# '-n' avoids overwrites;
# '-d' sets the destination.
unzip -n -d "$installRoot" "/tmp/$archiveName"

# Save the install path for the current shell session and future Bash sessions:
ghidraHome="$installRoot/$directoryName"
export GHIDRA_HOME="$ghidraHome"
printf '\nexport GHIDRA_HOME=%q\n' "$GHIDRA_HOME" >> "$HOME/.bashrc"
```

> [!NOTE]  
> The GitHub API allows unauthenticated requests, but repeated requests may hit IP-based rate limits:  
> [Rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)

### Optional Steps

To automatically pre-accept the Ghidra user agreement, run the script below, which sets the `USER_AGREEMENT` preference to `ACCEPT` in the Ghidra preferences file:

```bash
#!/usr/bin/env bash
set -euo pipefail

: "${GHIDRA_HOME:=$HOME/opt/ghidra_12.1.2_PUBLIC}"

preferencesDirectory="${XDG_CONFIG_HOME:-$HOME/.config}/ghidra/$(basename "$GHIDRA_HOME")"
preferencesFile="$preferencesDirectory/preferences"

mkdir --parents "$preferencesDirectory"
touch "$preferencesFile"

if grep --quiet '^USER_AGREEMENT=' "$preferencesFile"; then
  sed --in-place 's/^USER_AGREEMENT=.*/USER_AGREEMENT=ACCEPT/' "$preferencesFile"
else
  printf '\nUSER_AGREEMENT=ACCEPT\n' >> "$preferencesFile"
fi
```

To launch Ghidra with the standard UI, run:

```bash
"$GHIDRA_HOME/ghidraRun"
```

Alternatively, if you want native CPython scripting support:

```bash
"$GHIDRA_HOME/support/pyghidraRun"
```

> [!IMPORTANT]  
> Run either `ghidraRun` or `pyghidraRun`; it is **not necessary** to launch both.

---

### Ghidra MCP Server

[Ghidra MCP Server](https://github.com/bethington/ghidra-mcp) adds MCP tooling for AI-assisted reverse engineering workflows in Ghidra.  
This is a very active project, so please remember to validate against the official GitHub repository for the latest installation instructions.

> [!NOTE]  
> These instructions target the latest Ghidra MCP Server release at the time of writing: **5.14.1**.  
> If you are reading this at a later date, please confirm the installation steps against the official documentation on the GitHub repository.

Run these commands **after** installing both the **Python** tooling and **Ghidra**:

```bash
# Update package lists, if necessary:
sudo apt update --assume-yes

# Install prerequisites for Ghidra MCP Server:
sudo apt install --assume-yes \
  curl \
  ddd \
  jq \
  maven

# Clone the Ghidra MCP Server repository:
mkdir --parents "$HOME/src"
git clone \
  --depth=1 \
  --single-branch \
  https://github.com/bethington/ghidra-mcp.git \
  "$HOME/src/bethington/ghidra-mcp"

cd "$HOME/src/bethington/ghidra-mcp"

# Create an isolated Python environment for Ghidra MCP Server dependencies:
/usr/bin/python3 <<'PYTHON'
import venv

venv.create(".venv", with_pip=True)
PYTHON

.venv/bin/pip install --upgrade \
  pip \
  setuptools \
  wheel

# Validate prerequisites, build the plugin, and deploy it into Ghidra:
# 1. Environment Preflight:
.venv/bin/python -m tools.setup preflight --ghidra-path "$GHIDRA_HOME"
# 2. Build the plugin and deploy it into Ghidra:
.venv/bin/python -m tools.setup ensure-prereqs --ghidra-path "$GHIDRA_HOME"
.venv/bin/python -m tools.setup build
.venv/bin/python -m tools.setup deploy --ghidra-path "$GHIDRA_HOME"
```

> [!NOTE]  
> Modern Ubuntu marks `/usr/bin/python3` as externally managed, so `pip install <pkg>` and `pip install --user <pkg>` will refuse to modify it.  
> Install Python packages inside `.venv` instead; it is isolated from `apt`-managed packages and allows `pip` to work normally.

---

### OpenDataLoader PDF

[OpenDataLoader PDF](https://github.com/opendataloader-project/opendataloader-pdf) is a Python wrapper around a Java CLI that extracts structured data from PDFs (text, tables, layout, etc.) to Markdown, CSV, or JSON formats, that can be more easily processed by LLM coding agents.

> [!NOTE]  
> These instructions target the latest OpenDataLoader PDF release at the time of writing: **2.4.7**.  
> If you are reading this at a later date, please confirm the installation steps against the official documentation on the GitHub repository.

Run these commands **after** installing the **Python** tooling:

```bash
# Update package lists, if necessary:
sudo apt update --assume-yes

# Install a working Java runtime:
sudo apt install --assume-yes \
  default-jre

mkdir --parents "$HOME/.venvs"

/usr/bin/python3 <<'PYTHON'
from pathlib import Path
import venv

venv.create(Path.home() / ".venvs" / "OpenDataLoader", with_pip=True)
PYTHON

"$HOME/.venvs/OpenDataLoader/bin/pip" install --upgrade \
  pip \
  setuptools \
  wheel \
  opendataloader-pdf

"$HOME/.venvs/OpenDataLoader/bin/pip" show opendataloader-pdf
```

---

### Optional Steps

Run a quick smoke test that only verifies the wrapper and bundled JAR execution:

```bash
"$HOME/.venvs/OpenDataLoader/bin/python" \
  -m opendataloader_pdf --help \
  | head --lines=20
```

---

> ⬅️ **Previous Article**  
> [[Baseline Packages]]

> **Next Article** ➡️  
> [[Toolchain Setup]]
