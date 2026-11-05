---
layout: center
class: text-center
---

# Yocto

## Security and OTA Updates

---
layout: default
---

::title::

Security layers

::body::

- **Build-time**: SBOM, CVE tracking, license compliance.
- **Boot-time**: secure boot, verified boot, signed FIT, dm-verity.
- **Runtime**: read-only rootfs, least-privilege users, service sandboxing.
- **Update**: signed artifacts, authenticated transport, rollback.

OTA is part of the security architecture, not an afterthought.

---
layout: default
---

::title::

CVE and SBOM in Yocto 6.0

::body::

- `create-spdx` generates SPDX 3 SBOMs by default.
- `sbom-cve-check` checks the SBOM against CVE data; `cve-check` is obsolete in 6.0.
- `CVE_STATUS` documents accepted or ignored CVEs.
- `CVE_PRODUCT` maps a recipe to the correct upstream CVE product.
- Outputs:
  - SBOM: `tmp/deploy/spdx/`
  - CVE reports from the `sbom-cve-check` task
- Gate CI on new CVEs and SBOM changes.

---
layout: default
---

::title::

Secure boot and verified boot

::body::

- Chain of trust: ROM → bootloader → kernel → root filesystem.
- FIT signing:

```text
UBOOT_SIGN_ENABLE = "1"
UBOOT_SIGN_KEYDIR = "${TOPDIR}/keys"
UBOOT_SIGN_KEYNAME = "dev"
```

- Kernel module signing through `CONFIG_MODULE_SIG*`.
- dm-verity for read-only rootfs integrity.
- IMA/EVM for runtime integrity (optional, BSP-specific).
- Key storage and fuse programming are board-specific; see `meta-security` and the BSP documentation.

---
layout: default
---

::title::

Read-only rootfs and data separation

::body::

- Make the root filesystem immutable:

```text
IMAGE_FEATURES:append = " read-only-rootfs"
```

- Keep `/etc` writable with `overlayfs-etc`.
- Put persistent application data on a separate partition.
- Combine with A/B updates and rollback.
- Make post-install scripts idempotent.

---
layout: default
---

::title::

OTA strategies

::body::

| Strategy | Advantages | Costs |
| --- | --- | --- |
| Single rootfs + recovery | small, simple | recovery complexity, longer downtime |
| A/B dual rootfs | safe rollback, minimal downtime | 2× rootfs space, bootloader support |
| Delta updates | small downloads | extra tooling and complexity |

Requirements: bootloader control, partition layout, signed artifacts, transport, rollback, and a way to mark an update good.

---
layout: default
---

::title::

SWUpdate overview

::body::

- Update agent for embedded Linux.
- Supports single-copy and double-copy updates, raw devices, UBI volumes, delta handlers and signed SWU files.
- Update sources: local file, embedded webserver, hawkBit via suricatta.
- Lua handlers, streaming updates and progress IPC.
- Yocto integration through the `meta-swupdate` layer.
- Current layer branch: `wrynose`; SWUpdate recipe `2026.05.1`.

---
layout: default
---

::title::

SWUpdate in Yocto

::body::

- `swupdate-image` class: an image recipe generates the SWU from itself.
- `swupdate` class: a separate update recipe packages images from `DEPLOY_DIR_IMAGE`.
- Key variables:

```text
SWUPDATE_IMAGES = "training-image"
SWUPDATE_IMAGES_FSTYPES[training-image] = ".ext4.gz"
SWUPDATE_IMAGES_NOAPPEND_MACHINE = "1"
```

- The update recipe needs a `sw-description` file:

```text
SRC_URI += "file://sw-description"
```

---
layout: default
---

::title::

SWUpdate sw-description

::body::

```text
software = {
  version = "1.0.0";
  stable = {
    copy-1 = {
      images: ( { filename = "rootfs.ext4";
                  device = "/dev/mmcblk0p2";
                  sha256 = "<sha256>"; } );
      bootenv: ( { name = "bootpart"; value = "0:2"; } );
    };
    copy-2 = {
      images: ( { filename = "rootfs.ext4";
                  device = "/dev/mmcblk0p3";
                  sha256 = "<sha256>"; } );
      bootenv: ( { name = "bootpart"; value = "0:3"; } );
    };
  };
};
```

- `stable` mode with `copy-1`/`copy-2` for A/B.
- `device` for raw partitions, `volume` for UBI.
- `bootenv` updates the bootloader environment.

---
layout: default
---

::title::

SWUpdate signing

::body::

- RSA:

```text
SWUPDATE_SIGNING = "RSA"
SWUPDATE_PRIVATE_KEY = "${TOPDIR}/keys/swupdate.key"
```

- RSA-PSS: `SWUPDATE_SIGNING = "RSA-PSS"`.
- CMS:

```text
SWUPDATE_SIGNING = "CMS"
SWUPDATE_CMS_CERT = "${TOPDIR}/keys/cert.pem"
SWUPDATE_CMS_KEY = "${TOPDIR}/keys/key.pem"
```

- Custom: `SWUPDATE_SIGNING = "CUSTOM"` and `SWUPDATE_SIGN_TOOL`.
- `sw-description.sig` is generated and included in the SWU.
- Optional encryption: `SWUPDATE_ENCRYPT_SWDESC = "1"` and `SWUPDATE_AES_FILE`.

---
layout: default
---

::title::

SWUpdate bootloader integration

::body::

- U-Boot controls the active slot with `bootcount` and `altbootcmd`.
- `bootenv` in `sw-description` updates variables such as `bootpart`.
- `libubootenv` provides `fw_setenv` and `fw_printenv`.
- After a successful boot, mark the update good; otherwise increase the boot count and roll back.
- Test power loss, failed boots and rollback on real hardware.
- Keep the bootloader environment and partition layout consistent with the SWU.

---
layout: default
---

::title::

Mender overview

::body::

- Open-source OTA client and server; Hosted Mender or self-hosted.
- A/B rootfs updates with built-in rollback.
- Mender artifact format and signed artifacts.
- Inventory, remote terminal (`mender-connect`) and configuration (`mender-configure`).
- State scripts for custom pre/post actions.
- Delta updates are a commercial/optional feature.

---
layout: default
---

::title::

Mender in Yocto

::body::

- Layers: `meta-mender-core`, `meta-mender-qemu`, `meta-mender-demo`.
- For U-Boot/SD-card boards:

```text
MENDER_FEATURES_ENABLE:append = " mender-uboot mender-image-sd"
```

- `mender-full` defaults to GRUB/UEFI; use it for x86 or when the BSP supports it.
- Key variables:

```text
MENDER_DEVICE_TYPE = "imx8mp-icore-ctouch2-of10"
MENDER_STORAGE_DEVICE = "/dev/mmcblk0"
MENDER_STORAGE_TOTAL_SIZE_MB = "4096"
MENDER_BOOT_PART_SIZE_MB = "64"
MENDER_DATA_PART_SIZE_MB = "512"
```

- The A/B partition numbers are derived from the boot partition size.

---
layout: default
---

::title::

Mender server and artifacts

::body::

- Server configuration:

```text
MENDER_SERVER_URL = "https://hosted.mender.io"
MENDER_TENANT_TOKEN = "<tenant-token>"
MENDER_UPDATE_POLL_INTERVAL_SECONDS = "1800"
```

- Artifacts require a name:

```text
MENDER_ARTIFACT_NAME = "training-image-1.0"
```

- The image class creates the `.mender` artifact.
- Manual artifact creation and inspection:

```bash
mender-artifact write rootfs-image \
  -f rootfs.ext4 -t imx8mp-icore -n training-1.0 \
  -o training-1.0.mender
mender-artifact read training-1.0.mender
```

- Artifact signing: `MENDER_ARTIFACT_SIGNING_KEY` and `MENDER_ARTIFACT_VERIFY_KEY`.

---
layout: default
---

::title::

SWUpdate vs Mender

::body::

| Aspect | SWUpdate | Mender |
| --- | --- | --- |
| Model | update agent/framework | end-to-end client + server |
| Artifact | `.swu` (cpio + `sw-description` + signature) | `.mender` artifact |
| A/B and rollback | scripts + bootloader | built-in |
| Signing | RSA, RSA-PSS, CMS, custom | artifact signing keys |
| Delta | supported by handlers | commercial/optional |
| Fleet management | hawkBit or custom | Hosted/self-hosted server, inventory, remote terminal |
| Integration effort | flexible, more integration work | opinionated, faster end-to-end |
| Best fit | custom flows, hawkBit, constrained devices | managed fleet OTA |

---
layout: default
---

::title::

Hands-on lab: security and OTA

::body::

- Lab: `labs/exercises/13-security-ota.md`
- Two tracks: SWUpdate and Mender.
- SWUpdate track:
  - add `meta-swupdate` on the `wrynose` branch
  - add an update recipe (`swupdate` class) and `sw-description`
  - build the SWU, inspect it with `cpio -it`, then sign it
- Mender track:
  - add `meta-mender-core` and `meta-mender-qemu`
  - enable `mender-uboot`/`mender-image-sd` or `mender-full`
  - build the image, inspect the `.mender` artifact, then sign it
- Full OTA needs A/B partitions, bootloader support and a server; validate on QEMU or the board.

---
layout: default
---

::title::

Checkpoint: security and OTA

::body::

1. What is the difference between secure boot and verified boot?
2. What generates the SBOM in Yocto 6.0, and what checks CVEs?
3. What does an SWU file contain?
4. What does `MENDER_ARTIFACT_NAME` identify?
5. Why is A/B partitioning used for OTA?
