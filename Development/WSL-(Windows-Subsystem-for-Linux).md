Use the PowerShell commands below to provision an Ubuntu-based development environment in WSL.

The steps below install WSL, download the latest Ubuntu LTS release, and set it as the default WSL distribution.

> [!TIP]  
> When Ubuntu is first launched, you will be prompted to create credentials for a Linux user.

```powershell
# Install WSL, if missing; enable required Windows features; and update the WSL kernel, if already installed.
wsl --install --no-distribution

# If prompted, restart the PC at this point.

# Install the latest Ubuntu LTS release:
wsl --install --distribution Ubuntu

# Once the user credentials are set up, you can exit the WSL terminal and return to PowerShell.

# Confirm the installed distribution name, then set "Ubuntu" as the default WSL distribution:
wsl --list --verbose
wsl --set-default Ubuntu # replace "Ubuntu" if you chose a different distribution name.

# Start the "Ubuntu" distribution:
wsl --distribution Ubuntu # replace "Ubuntu" if you chose a different distribution name.
```

---

### Optional Steps

If you want to start from a clean slate, or accidentally installed the wrong Linux distribution, you can remove an existing distribution from WSL.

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
