Use the commands below to build the **Miyoo Mini Plus** Linux kernel with the toolchain installed in [[Toolchain Setup]].

```bash
# Create a kernel development directory and navigate into it:
mkdir --parents "$HOME/src/mmiyoo/kernel-4.9.84"
cd "$HOME/src/mmiyoo/kernel-4.9.84"

# Download steward-fu's Miyoo Mini Plus kernel source archive:
kernelSourceUrl="https://github.com/steward-fu/website/releases/download/miyoo-mini-plus/src_kernel-4.9.84.tar.gz"
archiveName="src_kernel-4.9.84.tar.gz"

wget \
	--output-document="$archiveName" \
	"$kernelSourceUrl"

# Extract the kernel source archive:
tar \
	--extract \
	--verbose \
	--gzip \
	--file="$archiveName" \
	--directory="$PWD"

cd kernel-4.9.84

# Load the Miyoo Mini Plus kernel configuration:
ARCH=arm \
CROSS_COMPILE=arm-linux-gnueabihf- \
make mmp_defconfig

# Build the kernel image and modules:
ARCH=arm \
CROSS_COMPILE=arm-linux-gnueabihf- \
make \
	--jobs="$(nproc)" \
	uImage \
	modules
```

---

### Optional Steps

Verify that the kernel image was created:

```bash
file arch/arm/boot/uImage
```

You should see a U-Boot legacy ARM Linux kernel image in the output.

> [!NOTE]  
> These commands only build the kernel image and modules.  
> They do **not** install or flash the kernel to the device.

---

> **Reference Documentation**  
> [steward-fu - Build Kernel](https://steward-fu.github.io/website/handheld/miyoo_mini_plus_build_kernel.htm)

---

> **Previous Article**  
> [[Deployment and Testing]]

> **Next Article**  
> TBD