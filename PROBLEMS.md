# Known Problems

## ARM Architecture Mismatch: MikroTik EN7562CT devices (ARMv5)

**Symptom:** `exited with signal 4 (Illegal instruction)` when running the image on MikroTik devices with the MediaTek EN7562CT SoC (e.g., hAP ax S, hEX Refresh).

**Root cause:** The EN7562CT under RouterOS only supports **arm32v5 (ARMv5)** container images. This project does not — and currently cannot — provide ARMv5 images.

### Problem 1: No `linux/arm/v5` platform built (the showstopper)

The supported platforms in `release.yaml` are:
- `linux/386`, `linux/amd64`, `linux/arm/v6`, `linux/arm/v7`, `linux/arm64/v8`, `linux/riscv64`

There is **no `linux/arm/v5`** variant. When the device pulls the multi-arch image, it likely gets `arm/v6` or `arm/v7`, both of which contain instructions illegal on ARMv5.

### Problem 2: Alpine Linux has no ARMv5 support

The base image `alpine:latest` doesn't ship an ARMv5 variant. Alpine's lowest ARM target is `armhf` (ARMv6 hard-float). This means **every binary in the image** — `musl`, `tini`, `bash`, Qt6, OpenSSL, not just `qbittorrent-nox` — uses ARMv6+ instructions. The SIGILL likely happens before qbittorrent-nox even starts.

### Problem 3: Compiler hardening flags incompatible with ARM 32-bit

Even if an ARMv5/v6 build were attempted, the hardening flags in `Dockerfile` would cause issues:

| Flag | Problem |
|---|---|
| `-fstack-clash-protection` | **Not supported on 32-bit ARM** (GCC only supports x86, s390x, PowerPC, and AArch64). GCC may silently accept it but generate broken code. |
| `-z pack-relative-relocs` | Generates RELR relocations requiring musl >= 1.2.4. If the runtime loader doesn't handle RELR, function pointers remain unresolved, leading to jumps to garbage addresses and SIGILL. |
| `-fno-plt` | Combined with RELR issues, direct GOT calls to unresolved addresses compound the problem. |

### Problem 4: LTO across emulated architectures

`-DCMAKE_INTERPROCEDURAL_OPTIMIZATION=ON` enables Link-Time Optimization. When building ARM images on `ubuntu-24.04-arm` runners (which are ARM64), LTO under QEMU emulation can make incorrect instruction selection choices for the 32-bit target.

### Summary

| Layer | Issue |
|---|---|
| **Platform** | No `linux/arm/v5` image exists — the device gets the wrong arch |
| **Base image** | Alpine has no ARMv5 variant — every system binary is ARMv6+ |
| **Compiler flags** | `-fstack-clash-protection` unsupported on ARM32; RELR relocations risky |
| **LTO** | Cross-arch optimization under emulation can misselect instructions |

The fundamental blocker is that EN7562CT devices require ARMv5 images, but neither Alpine Linux nor this project provides them. Adding `linux/arm/v5` to the build matrix alone wouldn't help because Alpine itself doesn't support that architecture. Supporting these devices would require switching to a different base image (e.g., Debian with `armel` support) — which would be a major architectural change.

### References

- [MikroTik Container Documentation](https://help.mikrotik.com/docs/spaces/ROS/pages/84901929/Container)
- [MikroTik hAP ax S Product Page](https://mikrotik.com/product/hap_ax_s)
- [udpxy arm32v5 for EN7562CT devices](https://github.com/belkone/udpxy_arm32v5)
- [MikroTik Forum: EN7562CT container issues](https://forum.mikrotik.com/t/solved-cant-import-armv5-image-from-dockerhub-failed-to-extract-layer-routeros-container-hex-s-e60iugs-en7562ct-cpu/263061)
- [GCC Stack Clash Protection: supported architectures](https://developers.redhat.com/blog/2020/05/22/stack-clash-mitigation-in-gcc-part-3)
- [RELR relocations and musl](https://maskray.me/blog/2021-10-31-relative-relocations-and-relr)
