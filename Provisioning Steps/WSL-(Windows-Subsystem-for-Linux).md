Use the PowerShell commands below to provision an Ubuntu-based development environment in WSL.

> [!NOTE]  
> When Ubuntu is first launched, you will be prompted to create credentials for a Linux user.

```powershell
# Enable required Windows features and install WSL:
wsl --install --no-distribution

# If prompted, restart the PC at this point.

# Install the latest Ubuntu LTS release:
wsl --update
wsl --install --distribution Ubuntu

# Once the user credentials are set up, you can exit the Ubuntu terminal and return to PowerShell.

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
wsl --unregister Ubuntu # replace "Ubuntu" if you chose a different distribution name.
```

---

> **Next Article** ➡️  
> [[Baseline Packages]]
