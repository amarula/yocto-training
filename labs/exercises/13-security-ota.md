# Lab 13 — Security and OTA

## Goal

Build and inspect an update artifact with **SWUpdate** or **Mender**. Choose
one track; both are advanced labs and require additional layers.

## Track A — SWUpdate

### Add the layer

Create `labs/kas/swupdate.yml`:

```yaml
header:
  version: 23
  includes:
    - base.yml

machine: qemux86-64
distro: nodistro
target: swupdate-training

repos:
  meta-swupdate:
    url: https://github.com/sbabic/meta-swupdate.git
    branch: wrynose
    layers:
      .:
```

### Add the update recipe

Create `meta-training/recipes-core/images/swupdate-training.bb`:

```text
SUMMARY = "Training SWUpdate package"
LICENSE = "MIT"

inherit swupdate

SRC_URI = "file://sw-description"
SWUPDATE_IMAGES = "training-image"
SWUPDATE_IMAGES_FSTYPES[training-image] = ".ext4.gz"
```

Ensure `training-image` also builds an `ext4.gz`:

```text
IMAGE_FSTYPES:append = " ext4.gz"
```

Create `meta-training/recipes-core/images/files/sw-description`:

```text
software = {
  version = "1.0.0";
  stable = {
    copy-1 = {
      images: ( { filename = "training-image-qemux86-64.rootfs.ext4.gz";
                  device = "/dev/mmcblk0p2";
                  sha256 = "<sha256>"; } );
      bootenv: ( { name = "bootpart"; value = "0:2"; } );
    };
  };
};
```

The `sha256` can be filled by the meta-swupdate helper
`$swupdate_get_sha256(<image-file>)` during SWU creation, or by computing it
with `sha256sum`.

### Build and inspect

```bash
./kas.sh build kas/swupdate.yml
find build/tmp/deploy -name '*.swu'
cpio -it < build/tmp/deploy/images/qemux86-64/<update>.swu
```

The SWU is a cpio archive containing `sw-description`, the rootfs image and,
when signing is enabled, `sw-description.sig`.

### Sign

```bash
mkdir -p build/keys
openssl genrsa -out build/keys/swupdate.key 2048
```

Add to `swupdate-training.bb`:

```text
SWUPDATE_SIGNING = "RSA"
SWUPDATE_PRIVATE_KEY = "${TOPDIR}/keys/swupdate.key"
```

Rebuild and verify that `sw-description.sig` is in the SWU.

## Track B — Mender

### Add the layers

Create `labs/kas/mender.yml`:

```yaml
header:
  version: 23
  includes:
    - base.yml

machine: qemux86-64
distro: nodistro
target: training-image

repos:
  meta-mender:
    url: https://github.com/mendersoftware/meta-mender.git
    branch: wrynose
    layers:
      meta-mender-core:
      meta-mender-qemu:
```

### Configure the image

Add to `training-image.bb`:

```text
inherit mender-full

MENDER_ARTIFACT_NAME = "training-image-1.0"
MENDER_SERVER_URL = "https://hosted.mender.io"
MENDER_TENANT_TOKEN = "<tenant-token>"
```

For U-Boot/SD-card boards, do not use `mender-full` blindly; enable the
features explicitly:

```text
MENDER_FEATURES_ENABLE:append = " mender-uboot mender-image-sd"
```

### Build and inspect

```bash
./kas.sh build kas/mender.yml
find build/tmp/deploy/images -name '*.mender'
mender-artifact read <artifact>.mender
```

### Sign

Add keys to the image configuration:

```text
MENDER_ARTIFACT_SIGNING_KEY = "${TOPDIR}/keys/mender-private.pem"
MENDER_ARTIFACT_VERIFY_KEY = "${TOPDIR}/keys/mender-public.pem"
```

Generate the key pair and rebuild. Verify the artifact signature with
`mender-artifact verify`.

## Notes

- `cpio` is needed to inspect SWU files; `mender-artifact` is built by
  meta-mender (`mender-artifact-native`) and can be used from the native
  sysroot or installed on the host.
- Full OTA needs A/B partitions, bootloader support and a server.
- Validate the update flow on QEMU or the board before production.
- Keep update artifacts, signing keys and SBOMs together for each release.
- This lab is advanced; exact image names and partition layouts depend on the
  machine and BSP.
