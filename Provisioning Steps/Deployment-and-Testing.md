If the firmware installed on your **Miyoo Mini+** device (e.g. [Onion OS](https://onionui.github.io/docs/network/ssh)) supports the **SSH** protocol, then testing cycles can be accelerated by not having to manually copy binaries to the SD card.  
You can also leverage `sshpass` to avoid repeated password prompts, as demonstrated below.

```bash
# SSH connection details for your Miyoo Mini+ device will depend on your firmware and LAN setup:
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
    -o MACs=hmac-sha1 \
    "$user@$ipAddress" \
    "mkdir -p '$remoteDirectory'"

# Copy the 'helloWorld' binary built in the previous article.
# '-O' forces the legacy SCP protocol for SSH servers without SFTP support:
sshpass -e scp \
    -O \
    -o StrictHostKeyChecking=accept-new \
    -o MACs=hmac-sha1 \
    "$HOME/src/mmiyoo/helloWorld/helloWorld" \
    "$user@$ipAddress:$remoteDirectory/helloWorld"

# Mark the binary as runnable, then run it on the Miyoo Mini+ device:
sshpass -e ssh \
    -o StrictHostKeyChecking=accept-new \
    -o MACs=hmac-sha1 \
    "$user@$ipAddress" \
    "chmod +x '$remoteDirectory/helloWorld' && '$remoteDirectory/helloWorld'"

# Remove the password from this shell session:
unset SSHPASS
```

> [!NOTE]  
> Remember to replace the `ipAddress`, `user`, and `remoteDirectory` variables with values that match your firmware and LAN setup.

---

> ⬅️ **Previous Article**  
> [[Hello World]]

> **Next Article** ➡️  
> [[Device Debugging Toolset]]
