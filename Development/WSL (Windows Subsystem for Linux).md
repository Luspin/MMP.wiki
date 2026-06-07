### WSL (Windows Subsystem for Linux)

### Guidance

Use the PowerShell commands below to prepare an Ubuntu environment in WSL.  
This includes installing WSL itself, adding an Ubuntu LTS release, and setting it as the default WSL distribution.  
When Ubuntu is first launched, you will be prompted to create credentials for a Linux user.

```powershell
# Ensure WSL itself is installed:
# - Installs WSL if missing;
# - Enables required Windows features;
# - Updates the WSL kernel if already installed.
wsl --install --no-distribution

# If prompted, restart the PC at this point, then proceed.

# Install the latest available Ubuntu LTS release:
wsl --list --online
wsl --install --distribution Ubuntu

# Confirm the installed distribution name, then set "Ubuntu" as the default:
wsl --list --verbose
wsl --set-default Ubuntu

# Start the WSL distribution:
wsl --distribution Ubuntu
```

---

### Optional Steps

Remove the existing Ubuntu distribution from WSL.  
Useful if you want to start with a clean slate or if you accidentally installed the wrong Linux distribution.

> **Warning**  
> These commands will permanently delete **ALL** files and user data in the Ubuntu environment.

```powershell
wsl --shutdown
wsl --list --verbose
wsl --unregister Ubuntu
```

---

> **Reference Documentation**
>
> - [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
> - [Basic commands for WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

---

> **Next Article**
>
> - [Essential Packages](Essential%20Packages.md)
