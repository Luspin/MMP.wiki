Remote debugging lets a program run on the **Miyoo Mini+** while GDB controls it from the WSL host.  
After installing the tools from the [[Device Debugging Toolset]], start `gdbserver` on the device and connect to it from GDB on the WSL host:

```sh
# On the Miyoo Mini+ device:
/mnt/SDCARD/.tmp_update/bin/gdbserver :1234 /mnt/SDCARD/path/To/Program
```

```gdb
target remote 192.168.1.128:1234
```

> [!NOTE]  
> A full on-device `gdb` binary is also included in the binaries bundle, but the `gdbserver` workflow is generally more responsive and lighter on the Miyoo Mini+.

---

> ⬅️ **Previous Article**  
> [[Device Debugging Toolset]]

> **Next Article** ➡️  
> TBD
