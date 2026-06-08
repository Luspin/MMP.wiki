### Optional Packages

Depending on the development needs of your project, you may need to install additional packages beyond the baseline set.

#### Python 3

The `python3` package from `apt` ships without `pip` and `venv` on default Ubuntu/WSL installations, so you have to install them explicitly.

```bash
sudo apt update -y

# Installs `pip` and `venv` support for Python:
sudo apt install -y \
  python3-pip \
  python3-venv \
  python3-full \
  pipx

# Makes pipx-installed tools available under PATH.
# Warning: A new shell may be required for PATH changes to fully apply.
pipx ensurepath
hash -r
```

---

### Optional Steps

Validate the installation of the `python3`, `pip`, `pipx`, and `venv` packages:

```bash
/usr/bin/python3 -c 'import ssl, sys; print(sys.version); print("ssl:", ssl.OPENSSL_VERSION)'
/usr/bin/python3 -m pip --version
command -v pipx && pipx --version
/usr/bin/python3 -c 'import venv; print("venv:", venv.__file__)'
```

You should see a recent Python version string, an OpenSSL version string, and working `pip`, `pipx`, and `venv` commands.

```bash
# Exact versions will vary by date and Ubuntu release:
3.14.4 (main, Apr  8 2026, 04:02:31) [GCC 15.2.0]
ssl: OpenSSL 3.5.5 27 Jan 2026
pip 25.1.1 from /usr/lib/python3/dist-packages/pip (python 3.14)
/usr/bin/pipx
1.8.0
venv: /usr/lib/python3.14/venv/__init__.py
```

---

> **Previous Article**  
> [[Essential Packages]]

> **Next Article**  
> TBD
