Finally, the time has come to build your first C program for the **Miyoo Mini Plus**, subsequently compiled with the device toolchain installed in [[Toolchain Setup]].

```bash
# Create a small project directory under '~/src' and navigate into it:
mkdir --parents "$HOME/src/mmiyoo/helloWorld"
cd "$HOME/src/mmiyoo/helloWorld"

# Write a simple C program:
tee helloWorld.c > /dev/null <<'C'
#include <stdio.h>

int main(void)
{
    puts("Hello from Miyoo Mini Plus!");
    return 0;
}
C

# Build an ARM Linux executable for the Miyoo Mini Plus:
arm-linux-gnueabihf-gcc \
    -o helloWorld \
    helloWorld.c
```

---

### Optional Steps

Verify that the compiled file targets ARM Linux rather than the WSL host machine:

```bash
file helloWorld

arm-linux-gnueabihf-readelf \
    --file-header \
    helloWorld \
    | grep \
        --extended-regexp \
        'Class:|Machine:'
```

You should see `Class: ELF32` and `Machine: ARM` in the output.

> [!NOTE]  
> The resulting binary is meant to run on the Miyoo Mini Plus device itself.  
> It will not run inside a normal WSL Ubuntu shell unless you have compatible ARM emulation configured.

---

> **Previous Article**  
> [[Toolchain Setup]]

> **Next Article**  
> [[Deployment and Testing]]
