## Why

We collect the results to to better judge the DX, possibly detect glaring regressions and inconsistencies, but also out of curiosity, and to compare different hardware.
 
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


#### `dpc`s recent desktop build with Ryzen 9:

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