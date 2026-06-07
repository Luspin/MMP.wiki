### WSL (Windows Subsystem for Linux)

> #### Reference Article
>
> - [Basic commands for WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

You can use the PowerShell commands below to prepare an Ubuntu environment in WSL.  
This includes installing WSL itself, optionally removing any existing Ubuntu distribution, installing an Ubuntu LTS release, and setting it as the default WSL distribution.  
Once launched, you will be prompted to create a new user account and password for the Ubuntu environment.  

```powershell
# 1. Ensure WSL itself is installed:
# - Installs WSL if missing;
# - Enables required Windows features;
# - Updates the WSL kernel if already installed.
wsl --install --no-distribution

# 1.1. If prompted, restart the PC:
# Restart-Computer

# 2. Install the latest available Ubuntu LTS release:
wsl --list --online
wsl --install --distribution Ubuntu
# Passing in "Ubuntu" as the distribution name always points to the latest available LTS release.

# 3. Explicitly set Ubuntu as the default WSL distribution:
# (useful when multiple distros are installed)
wsl --list --verbose
wsl --set-default Ubuntu

# 4. Start the WSL distribution:
wsl --distribution Ubuntu
```

---

### Optional

#### Remove the existing Ubuntu distribution from WSL

> #### WARNING
>
> This permanently deletes **ALL** files and user data in the Ubuntu environment.

```powershell
wsl --shutdown
wsl --list --verbose
wsl --unregister Ubuntu
```
