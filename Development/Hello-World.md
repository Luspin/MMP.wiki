Finally, the time has come to build your first C program for the **Miyoo Mini Plus**, subsequently compiled with the device toolchain installed in [[Toolchain Setup]].

```bash
# Create a small project directory under '~/src' and navigate into it:
mkdir --parents "$HOME/src/mmiyoo/hello-World"
cd "$HOME/src/mmiyoo/hello-World"

# Write a simple C program:
tee hello-World.c > /dev/null <<'C'
#include <stdio.h>

int main(void)
{
    puts("Hello from Miyoo Mini Plus!");
    return 0;
}
C

# Build an ARM Linux executable for the Miyoo Mini Plus:
arm-linux-gnueabihf-gcc \
    -o hello-World \
    hello-World.c
```

---

### Optional Steps

Verify that the compiled file targets ARM Linux rather than the WSL host machine:

```bash
file hello-World

arm-linux-gnueabihf-readelf \
    --file-header \
    hello-World \
    | grep \
        --extended-regexp \
        'Class:|Machine:'
```

You should see an ARM executable and `Machine: ARM` in the output.

> [!NOTE]  
> The resulting binary is meant to run on the Miyoo Mini Plus device itself.  
> It will not run inside a normal WSL Ubuntu shell unless you have compatible ARM emulation configured.

---

> **Previous Article**  
> [[Toolchain Setup]]

> **Next Article**  
> [[Deployment and Testing]]
