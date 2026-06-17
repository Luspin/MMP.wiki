Copying binaries to the SD card for each test cycle is slow. If the firmware installed on the device supports SSH, use a direct network connection instead.  
The example below uses `sshpass` to avoid repeated password prompts.

```bash
# SSH connection details for the device will depend on your firmware and LAN setup:
ipAddress="192.168.1.123"
user="root"
remoteDirectory="/mnt/SDCARD/hello-World"

# Read the SSH password without displaying it in the terminal:
read -r -s -p "SSH password: " SSHPASS
export SSHPASS
printf '\n'

# Create the destination directory on the device:
sshpass -e ssh \
    -o StrictHostKeyChecking=accept-new \
    "$user@$ipAddress" \
    "mkdir -p '$remoteDirectory'"

# Copy the Hello World executable built in the previous article:
sshpass -e scp \
    -o StrictHostKeyChecking=accept-new \
    "$HOME/src/mmiyoo/hello-World/hello-World" \
    "$user@$ipAddress:$remoteDirectory/hello-World"

# Mark the executable as runnable, then run it on the device:
sshpass -e ssh \
    -o StrictHostKeyChecking=accept-new \
    "$user@$ipAddress" \
    "chmod +x '$remoteDirectory/hello-World' && '$remoteDirectory/hello-World'"

# Remove the password from this shell session:
unset SSHPASS
```

> [!NOTE]  
> Replace `ipAddress`, `user`, and `remoteDirectory` with values that match your firmware and LAN setup.

---

> **Previous Article**  
> [[Hello World]]

> **Next Article**  
> [[Kernel Development]]
