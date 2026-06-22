Remote debugging lets you run a program on the **Miyoo Mini+** while controlling it from the Ubuntu host using GDB.  
After installing the tools from the [[Device Debugging Toolset]], start `gdbserver` on the device and connect to it from GDB on the Ubuntu host:

```sh
# On the Miyoo Mini+:
/mnt/SDCARD/.tmp_update/bin/gdbserver :1234 /mnt/SDCARD/path/To/Program
```

```sh
# On the Ubuntu host:
target remote 192.168.1.128:1234
```

> [!NOTE]  
> A full on-device `gdb` binary is also included in the binaries bundle, but the `gdbserver` workflow is generally more responsive and lighter on the Miyoo Mini+.

---

> ⬅️ **Previous Article**  
> [[Device Debugging Toolset]]

> **Next Article** ➡️  
> \-\-
