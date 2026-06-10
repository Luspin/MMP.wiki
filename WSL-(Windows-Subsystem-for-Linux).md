Use the PowerShell commands below to prepare an Ubuntu environment in WSL.
  
These steps include the installatuon of WSL itself, downloading an Ubuntu LTS release, and setting it as the default WSL distribution.

> [!TIP]
When Ubuntu is first launched, you will be prompted to create credentials for a Linux user.

```powershell
# Ensure WSL itself is installed:
# - Installs WSL, if missing;
# - Enables required Windows features;
# - Updates the WSL kernel, if already installed.
wsl --install --no-distribution

# If prompted, restart the PC at this point.

# Install the latest available Ubuntu LTS release:
wsl --list --online
wsl --install --distribution Ubuntu

# Confirm the installed distribution name, then set e.g. "Ubuntu" as the default distro:
wsl --list --verbose
wsl --set-default Ubuntu

# Start the e.g. "Ubuntu" distribution:
wsl --distribution Ubuntu
```

---

### Optional Steps

If you want to start from a clean slate, or accidentally installed the wrong Linux distribution, then you can optionally remove any existing distribution from WSL. 

> [!CAUTION]
> These commands will permanently delete **ALL** files and user data for the Linux environment.

```powershell
wsl --shutdown
wsl --list --verbose
wsl --unregister $distroName
```

---

> **Reference Documentation**  
> [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)  
> [Basic commands for WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

---

> **Next Article**  
> [[Essential Packages]]
