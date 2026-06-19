If the firmware installed on your **Miyoo Mini+** device supports the SSH protocol, then you can accelerate testing cycles by not having to constantly copy binaries to the SD card manually.  
Examples below also leverage `sshpass` to avoid repeated password prompts.

```bash
# SSH connection details for the Miyoo Mini+ device will depend on your firmware and LAN setup:
ipAddress="192.168.1.128"
user="root"
remoteDirectory="/mnt/SDCARD/helloWorld"

# Read the SSH password without displaying it in the terminal:
read -r -s -p "SSH password: " SSHPASS
export SSHPASS
printf '\n'

# Create the destination directory on the Miyoo Mini+ device:
sshpass -e ssh \
    -o StrictHostKeyChecking=accept-new \
    "$user@$ipAddress" \
    "mkdir -p '$remoteDirectory'"

# Copy the Hello World executable built in the previous article:
sshpass -e scp \
    -o StrictHostKeyChecking=accept-new \
    "$HOME/src/mmiyoo/helloWorld/helloWorld" \
    "$user@$ipAddress:$remoteDirectory/helloWorld"

# Mark the executable as runnable, then run it on the Miyoo Mini+ device:
sshpass -e ssh \
    -o StrictHostKeyChecking=accept-new \
    "$user@$ipAddress" \
    "chmod +x '$remoteDirectory/helloWorld' && '$remoteDirectory/helloWorld'"

# Remove the password from this shell session:
unset SSHPASS
```

> [!NOTE]  
> Replace `ipAddress`, `user`, and `remoteDirectory` with values that match your firmware and LAN setup.

---

> ⬅️ **Previous Article**  
> [[Hello World]]

> **Next Article** ➡️  
> [[Kernel Development]]
