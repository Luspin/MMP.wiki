To build software that targets the Miyoo Mini Plus, you will need the appropriate toolchain.
User steward-fu provides the toolchain publicly and you can use the commands below to install install it under `/opt`.

```bash
# Download the Miyoo Mini Plus toolchain provided by steward-fu (around 700 MB):
toolchainUrl="https://github.com/steward-fu/website/releases/download/miyoo-mini-plus/toolchain.tar.gz"
archiveName="miyoo-mini-plus_toolchain.tar.gz"

wget \
	--output-document="$archiveName" \
	"$toolchainUrl"

# Extract the archive into a temporary directory:
temporaryDirectory="$(mktemp --directory)"

tar \
	--extract \
	--verbose \
	--gzip \
	--file="$archiveName" \
	--directory="$temporaryDirectory"

# Move the extracted Mini Plus toolchain folders into /opt:
sudo mv "$temporaryDirectory/mmiyoo" /opt/
sudo mv "$temporaryDirectory/prebuilt" /opt/

# Make the toolchain binaries available in the current shell session:
export PATH="/opt/mmiyoo/bin:$PATH"

# Clean up the temporary directory:
rm \
	--recursive \
	--force \
	"$temporaryDirectory"

# Verify the expected directories were installed:
ls \
	--format=single-column \
	/opt \
	| grep \
		--extended-regexp \
		'^(mmiyoo|prebuilt)$'
# - Expecting:
# mmiyoo
# prebuilt
```

---

> **Previous Article**  
> [[Optional Packages]]

> **Next Article**  
> [[Hello World]]
