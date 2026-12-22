# PRTR: PQC-Ready Telecommunications Router

```
  ____  ____  _______ ____
 |  _ \|  _ \|__   __|  _ \
 | |_) | |_) |  | |  | |_) |
 |  __/|    /   | |  |    /
 | |   | |\ \   | |  | |\ \
 | |   | | | |  | |  | | | | NLINK
 |_|   |_| |_|  |_|  |_| |_|
```

Current version: see [`BSDRP/Files/etc/version`](BSDRP/Files/etc/version) and the [releases](https://github.com/jailedengineer/PRTR/releases).

**PRTR** is an open-source FreeBSD-based router distribution for critical telecommunications infrastructure, forked from [BSDRP](https://github.com/ocochard/BSDRP) (BSD Router Project by Olivier Cochard-Labbé).

*Open-source BGP routing platform with post-quantum cryptography for critical infrastructure.*

PRTR is supported by the [FRIDA Program 2026](https://programafrida.net/pt-br/projetos/projetos-selecionados-2026) of [LACNIC](https://www.lacnic.net/), in the Internet Stability and Security category.

---

## Overview

PRTR addresses a strategic gap in telecommunications infrastructure: major router vendors (Cisco, Huawei, Juniper) have no published PQC roadmap for carrier-grade equipment, while quantum computers capable of breaking today's public-key cryptography are projected within 10 to 15 years.

PRTR provides a production-proven, auditable, locally managed firmware alternative based on FreeBSD and BIRD 3.x, with a complete NIST-standardized post-quantum cryptography stack.

### Core capabilities

- **BIRD 3.x** multithreading at full DFZ (Default-Free Zone) scale, about 3M routes
- **Post-Quantum Cryptography**: OpenSSL 3.5 LTS with native ML-KEM, ML-DSA and SLH-DSA (NIST FIPS 203/204/205), plus liboqs and oqs-provider activated by default for the algorithms not yet in OpenSSL
- **Remote upgrade**: NanoBSD dual-partition, no USB, no long maintenance window
- **Tenant routing**: multiple isolated virtual routers on a single appliance via FreeBSD jails
- **Reproducible builds**: every image records its exact FreeBSD and ports commits in `/etc/version.build`

---

## FRIDA 2026 Project

The FRIDA grant funds 12 months of open work on PRTR:

- **RPKI Route Origin Validation** on the router (RPKI cache plus `roa_check` in BIRD 3)
- **ASPA path validation**, following the RTR v2 and BIRD implementations as they mature
- **Reproducible PQC cost measurements** across CPU generations, from low-end Atom to Xeon-D
- **Open documentation** in Portuguese and Spanish for ISPs in the LACNIC region

All results are published under the BSD license in this repository.

---

## Key Differences from BSDRP

| Feature | BSDRP | PRTR |
|---------|-------|------|
| Routing daemons | FRR and BIRD 3 | BIRD 3 only (FRR removed) |
| PQC algorithms | Native OpenSSL 3.5 (ML-KEM, ML-DSA, SLH-DSA) | Native OpenSSL 3.5 plus liboqs and oqs-provider, activated in `openssl.cnf` |
| Metrics | Not included in the image | prometheus-bird-exporter and node_exporter |

PRTR follows BSDRP closely and contributes its improvements back upstream; the `tenant` script, for example, is shared by both projects. The work specific to PRTR is ISP edge routing, RPKI/ASPA validation and PQC measurement.

---

## Hardware Tested

| Platform | CPU | Role |
|----------|-----|------|
| Dell VEP4600 | Intel Xeon D-2187NT (Skylake-D) | PQC research platform |
| Dell VEP1485 | Intel Atom C3958 (Denverton) | Primary production router |
| Dell R630 | Intel Xeon E5-2673 v3 | IPFW bandwidth shaping |
| Lanner L800 | Intel Atom C2758 (Avoton) | Production router (legacy) |
| Lanner L400 | (not recorded) | Production router (legacy) |
| PC Engines APU | AMD GX-412TC | Edge deployments |

---

## Production Results

BIRD 3.x with `threads 4` on VEP1485 (Denverton C3958):

- **3M+ routes** from the full DFZ (Default-Free Zone) table
- **About 60 BGP sessions** (IPv4 and IPv6) across multiple Brazilian Internet Exchanges
- `birdc show protocols` response: **3.39 seconds** under full load
- OSPF `Full/DR`, no missed hellos
- Memory: **about 979 MB** for the full DFZ table

---

## PQC Stack

PQC protects the control and management plane: SSH access, RPKI-RTR transport and TLS services.

```
Control and management plane (SSH, RPKI-RTR, TLS)
    ├── OpenSSH: hybrid ML-DSA-44 + Ed25519 host key, ML-KEM hybrid key exchange
    └── OpenSSL 3.5 LTS (FreeBSD base)
        ├── default provider (native)
        │   ├── ML-KEM  (FIPS 203): key encapsulation, TLS 1.3 hybrid groups (X25519MLKEM768)
        │   ├── ML-DSA  (FIPS 204): digital signature
        │   └── SLH-DSA (FIPS 205): hash-based signature
        └── oqs-provider + liboqs (ports)
            └── additional and candidate algorithms from Open Quantum Safe
    └── FreeBSD 16.0-CURRENT (PRTR-AMD64 kernel)
```

---

## Build Requirements

- FreeBSD host (16.0-CURRENT recommended), with a kernel the same age as or newer than the build jail
- `poudriere` installed
- `git`, `xz` available
- About 20 GB of free disk space

---

## Quick Start

```sh
# Clone PRTR
git clone https://github.com/jailedengineer/PRTR.git
cd PRTR

# Build everything (packages + image + compressed artifacts + checksums)
make release
```

The first build takes 2 to 4 hours. Later builds only rebuild changed packages.

### Build targets

```sh
make              # Build images (default)
make release      # Build + compress + checksum
make compress-images  # Compress existing images with xz
make checksum-images  # Generate sha256 checksums
make clean        # Clean images only
make clean-all    # Clean everything including packages and jail
make upstream-sync    # Fetch latest FreeBSD src + ports, update hashes
make help         # Show all targets
```

---

## Remote Upgrade (No USB)

```sh
# On the router: download the image and its checksum to /data
# (or to a tmpfs if /data is small)
cd /data
fetch https://example.org/releases/PRTR-VERSION-upgrade-amd64.img.xz
fetch https://example.org/releases/PRTR-VERSION-upgrade-amd64.img.xz.sha256
shasum -a 256 -c PRTR-VERSION-upgrade-amd64.img.xz.sha256

# Write to the inactive partition
xzcat PRTR-VERSION-upgrade-amd64.img.xz | upgrade

# Reboot into the new version
reboot

# Roll back if needed
system rollback
```

---

## Release Artifacts

| File | Description |
|------|-------------|
| `PRTR-VERSION-full-amd64.img.xz` | Full firmware image for fresh install |
| `PRTR-VERSION-upgrade-amd64.img.xz` | Upgrade image (no USB required) |
| `PRTR-VERSION-amd64.mtree.xz` | Filesystem manifest |
| `PRTR-VERSION-debug-amd64.tar.xz` | Debug symbols |
| `*.sha256` | SHA256 checksums |

---

## Key Packages

Versions as of PRTR 2.4.1-dev. A running router shows its exact build in `/etc/version.build`.

| Component | Version | Purpose |
|-----------|---------|---------|
| `net/bird3` | 3.4.1 | BIRD routing daemon with multithreading and BMP |
| OpenSSL (FreeBSD base) | 3.5.10 LTS | TLS stack with native ML-KEM, ML-DSA and SLH-DSA |
| `security/liboqs` | 0.16.0 | Post-quantum algorithm library |
| `security/openssl-oqsprovider` | 0.12.0 | OQS provider for OpenSSL 3 |
| `net-mgmt/prometheus-bird-exporter` | 1.7.1 | Prometheus metrics for BIRD |
| `sysutils/node_exporter` | 1.11.0 | Prometheus host metrics |

---

## FreeBSD Source Base

PRTR 2.4.x is built from:

- **FreeBSD src**: commit `a0acda9d27e` (16.0-CURRENT, December 2026)
- **FreeBSD ports**: commit `b9095914ec4c`
- Both pins live in `Makefile.vars`

```sh
make upstream-sync
make release
```

---

## BIRD 3 Configuration Notes

```
# bird.conf: top level (not inside options {})
threads 4;    # Recommended for Denverton C3958

# BGP TCP MD5: BIRD 3 assumes MD5 by default
password "secret";
```

Function return types must be explicit in BIRD 3:

```
# Correct BIRD 3 syntax
function net_martian() -> bool { ... }
```

---

## Upstream Contributions

Bugs found during PRTR development and contributed upstream:

| Project | Contribution | Status |
|---------|-------------|--------|
| FreeBSD kernel | [D55607](https://reviews.freebsd.org/D55607): hwpmc, fix amd_get_msr() RDPMC indexing | Committed (main, stable/15) |
| FreeBSD kernel | [D56029](https://reviews.freebsd.org/D56029): hwpmc, improve diagnostic messages | Committed (main, stable/15) |
| FreeBSD kernel | [D56050](https://reviews.freebsd.org/D56050): hwpmc.4, correct stale defaults | Committed (main, stable/15) |
| FreeBSD kernel | [D59881](https://reviews.freebsd.org/D59881): hwpmc, fix leak of IBS per-CPU array on unload | Committed (main, stable/15) |
| FreeBSD kernel | [D60083](https://reviews.freebsd.org/D60083): libalias, index fully specified inbound links by remote endpoint (1-2 ms to 2-4 µs per packet with about 170,000 links) | Committed (main, stable/15 for 15.2-RELEASE, stable/14) |
| FreeBSD kernel | [D62776](https://reviews.freebsd.org/D62776): hwpmc, user callchain panic with fp == 0 | In review |
| BSDRP | [PR #54](https://github.com/ocochard/BSDRP/pull/54): remove retired le(4) driver | Merged |
| BSDRP | [PR #55](https://github.com/ocochard/BSDRP/pull/55): fix DEBUG_PROPAGATE empty string | Merged |
| BSDRP | [PR #58](https://github.com/ocochard/BSDRP/pull/58): tenant improvements (6 commits) | Merged |
| BSDRP | [fd789fe](https://github.com/ocochard/BSDRP/commit/fd789fe): config, fix setlock removing the holder's lock | Merged |

---

## Credits

- **Olivier Cochard-Labbé**: [BSDRP](https://github.com/ocochard/BSDRP) founder and maintainer
- **FreeBSD Project**: base operating system
- **CZ.NIC**: [BIRD](https://bird.network.cz/) routing daemon
- **Open Quantum Safe**: [liboqs](https://openquantumsafe.org/) and oqs-provider
- **LACNIC**: [FRIDA Program](https://programafrida.net/) funding for PRTR in 2026

---

## License

BSD 2-Clause License, see [LICENSE](LICENSE)

Copyright (c) 2009-2026, The BSDRP Development Team
PRTR modifications Copyright (c) 2026, Paulo Fragoso / NLINK ISP

---

## Author

**Paulo Fragoso**, paulo@nlink.com.br
Co-Founder/Director of Engineering, NLINK ISP
Founder/CTO, GMNET Telecomunicações
Electronic Engineer & FreeBSD kernel contributor
Recife, Brazil · [LinkedIn](https://linkedin.com/in/jailedengineer) · [Substack](https://jailedengineer.substack.com)
