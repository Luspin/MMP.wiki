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

### ARM-Optimized Hello World

If you are experimenting with more performance-conscious C code for the **Miyoo Mini Plus**, the variant below keeps the same output while applying common ARM-oriented recommendations.

```bash
# Write an ARM-optimized variant of the same Hello World program:
tee helloWorldArmOptimized.c > /dev/null <<'C'
#include <stdint.h>  /* Change: use fixed-width 32-bit words so the message can be stored as aligned word data. */
#include <sys/types.h>  /* Change: declare ssize_t for checking whether write emitted the full buffer. */
#include <unistd.h>  /* Change: write directly to stdout instead of using stdio buffering from puts. */

/* Change: pack four bytes into one 32-bit word for the little-endian Miyoo target, using shifts instead of multiplication or division. */
#define PACK4(byte0, byte1, byte2, byte3) \
    ((uint32_t)(byte0) | ((uint32_t)(byte1) << 8) | ((uint32_t)(byte2) << 16) | ((uint32_t)(byte3) << 24))

int main(void)
{
    /* Change: keep output bytes in contiguous 32-bit words to favor aligned sequential memory access. */
    static const uint32_t messageWords[] = {
        PACK4('H', 'e', 'l', 'l'),
        PACK4('o', ' ', 'f', 'r'),
        PACK4('o', 'm', ' ', 'M'),
        PACK4('i', 'y', 'o', 'o'),
        PACK4(' ', 'M', 'i', 'n'),
        PACK4('i', ' ', 'P', 'l'),
        PACK4('u', 's', '!', '\n'),
    };

    /* Change: sizeof is compile-time, so this avoids strlen, byte-by-byte loops, and floating-point work. */
    return write(STDOUT_FILENO, messageWords, sizeof messageWords) == (ssize_t)sizeof messageWords ? 0 : 1;
}
C

# Build the ARM-optimized variant for the Miyoo Mini Plus:
# Change: optimize for compact code so the tiny example is friendlier to the small instruction cache.
arm-linux-gnueabihf-gcc \
    -Os \
    -o helloWorldArmOptimized \
    helloWorldArmOptimized.c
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
