Use the PowerShell commands below to provision an Ubuntu-based environment in WSL.

These steps include the installation of WSL itself, downloading the latest Ubuntu LTS release, and setting it as the default WSL distribution.

> [!TIP]  
> When Ubuntu is first launched, you will be prompted to create credentials for a Linux user.

```powershell
# 1. Installs WSL, if missing;
# 2. Enables required Windows features;
# 3. Updates the WSL kernel, if already installed.
wsl --install --no-distribution

# If prompted, restart the PC at this point.

# Install the latest Ubuntu LTS release:
wsl --install --distribution Ubuntu

# Once the user credentials are set up, you can exit the WSL terminal and return to PowerShell.

# Confirm the installed distribution name, then set e.g. "Ubuntu" as the default distro for WSL:
wsl --list --verbose
wsl --set-default Ubuntu # or whichever $distroName you choose

# Start the e.g. "Ubuntu" distribution:
wsl --distribution Ubuntu
```

---

### Optional Steps

If you want to start from a clean slate, or accidentally installed the wrong Linux distribution, then you can optionally remove any existing distro from WSL.

> [!CAUTION]  
> These commands will **permanently delete ALL files and user data** for the Linux environment.

```powershell
wsl --shutdown
wsl --list --verbose
wsl --unregister Ubuntu # or whichever $distroName you choose
```

---

> **Reference Documentation**  
> [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)  
> [Basic commands for WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

---

> **Next Article**  
> [[Baseline Packages]]
