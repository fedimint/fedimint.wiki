## Why

We collect the results to better judge the DX, possibly detect glaring regressions and inconsistencies, but also out of curiosity, and to compare different hardware.
 
## How

In the dev shell, checkout out latest master branch and run:

```
just bench-compilation
```

## Notes

* Results between different commits might differ due to code & dependency changes, toolchain versions etc.
* Results between different OS might differ as e.g. we use `mold` only on Linux
* We do disable sccache and possibly other tools like it

## Results

Feel free to **append** your results, along with information about your OS, hardware & setup.


#### `@dpc`'s recent desktop build with Ryzen 9

```
dpc@ren
-------
OS: NixOS 23.11.20240129.f4a8d6d (Tapir) x86_64
Host: ASUSTeK COMPUTER INC. ROG STRIX B650E-I GAMING WIFI
Kernel: 6.7.2
Uptime: 10 days, 21 hours, 4 mins
CPU: AMD Ryzen 9 7950X3D (32) @ 5.759GHz
Memory: 22384MiB / 63510MiB

Date: 2024-03-14
Commit: 7a36cafa29
OS: Linux
Dev full:

real    1m2.855s
user    21m24.474s
sys     1m29.384s

Dev incremental:

real    0m9.108s
user    0m17.348s
sys     0m8.610s

Release full:

real    1m28.623s
user    30m6.054s
sys     1m20.572s

Release incremental:

real    0m47.992s
user    17m25.358s
sys     0m27.354s
```

#### `@maan2003`'s ryzen 9 laptop

```
user@new-plastic
----------------
OS: NixOS 24.05.20240217.6e2f00c (Uakari) x86_64
Host: ASUSTeK COMPUTER INC. FA617XS
Kernel: 6.6.16
Uptime: 38 mins
Packages: 640 (nix-system)
Shell: bash 5.2.26
Resolution: 1920x1200
Terminal: /dev/pts/0
CPU: AMD Ryzen 9 7940HS w/ Radeon 780M Graphics (16) @ 5.583GHz
GPU: AMD ATI Phoenix1
GPU: AMD ATI Radeon RX 7700S/7600/7600S/7600M XT/PRO W7600
Memory: 3066MiB / 15216MiB

Date: 2024-03-06
Commit: f55311601e
Dev full:

real    2m25.172s
user    29m44.601s
sys     1m30.798s

Dev incremental:

real    0m15.478s
user    0m24.371s
sys     0m7.953s

Release full:

real    3m8.436s
user    42m25.119s
sys     1m23.139s

Release incremental:

real    1m42.200s
user    24m1.040s
sys     0m29.182s
```

---

#### `@bradleystachurski`'s proxmox vm with Ryzen 5

```
OS: Ubuntu 20.04.6 LTS x86_64
Host: KVM/QEMU (Standard PC (i440FX + PIIX, 1996) pc-i440fx-8.1)
Kernel: 5.15.0-97-generic
Uptime: 5 hours, 4 mins
CPU: QEMU Virtual version 2.5+ (12) @ 3.423GHz
Memory: 1285MiB / 32091MiB

Date: 2024-03-05
Commit: f55311601e
Dev full:

real    4m42.770s
user    41m4.775s
sys     2m33.114s

Dev incremental:

real    0m24.362s
user    0m38.671s
sys     0m10.583s

Release full:

real    6m14.947s
user    60m56.548s
sys     2m3.622s

Release incremental:

real    3m21.251s
user    34m4.107s
sys     0m56.908s
```

#### `@dpc`'s Framework laptop

```
dpc@mutex
---------
OS: NixOS 23.11.20240129.f4a8d6d (Tapir) x86_64
Host: Framework FRANMACP08
Kernel: 6.7.2
CPU: 12th Gen Intel i7-1280P (20) @ 4.700GHz
Memory: 9220MiB / 64023MiB

Date: 2024-03-05
Commit: 054d10ab40
Dev full:

real    4m41.045s
user    76m53.704s
sys     3m9.785s

Dev incremental:

real    0m17.881s
user    0m34.290s
sys     0m9.498s

Release full:

real    6m29.313s
user    103m30.603s
sys     2m35.451s

Release incremental:

real    3m50.983s
user    67m44.646s
sys     1m3.924s
```

#### `@LeNei`'s Macbook Air M2
```
OS: macOS 14.2.1 23C71 arm64
Host: Mac14,2
Kernel: 23.2.0
Uptime: 22 days, 12 mins
Packages: 208 (brew)
Shell: bash 5.2.26
Resolution: 3840x2160 @ UHDHz, 2560x1664
DE: Aqua
WM: Quartz Compositor
WM Theme: Blue (Dark)
Terminal: WezTerm
CPU: Apple M2
GPU: Apple M2
Memory: 7802MiB / 24576MiB

Date: 2024-03-06
Commit: 348c4d3a7a
Dev full:

real    7m34.237s
user    35m33.406s
sys     1m12.030s

realincr5m11.271s
user    1m48.973s
sys     0m35.601s

Release full:
9
real    6m52.641s
user    49m52.853s
sys     0m55.819s

Release incremental:

real    4m26.639s
user    33m24.373s
sys     0m20.623s
```