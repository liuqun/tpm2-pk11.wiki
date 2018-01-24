1. A segfault error happened running `make check` shipped with tpm2-tss version>=1.2.0

Patch is at "snap/patches/tpm2-tss/0001-ignore-test-unit-tcti-device.patch"

2. Snapcraft will copy "snap/" into "prime/snap". So my patches for upstream project should not be stored under this dir. Find somewhere else if possible.