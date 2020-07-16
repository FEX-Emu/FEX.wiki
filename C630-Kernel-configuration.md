# Prereq linux kernel build requirements
```
sudo apt-get install build-essential bison flex gawk openssl
```

# Kernel to clone
## Latest 5.8-rc5-inline-encryption
```
git clone --depth 1 -b c630-5.8-rc5-inline-encryption https://github.com/FEX-Emu/c630_linux.git
cd c630_linux
```

Configuration to use is 

`make c630_defconfig -j$(nproc)`

## OLD 5.7.0-rc5 - Skip if you're using 5.8-rc5 from above
```
git clone --depth 1 -b c630-5.7-plus_patches https://github.com/FEX-Emu/c630_linux.git
cd c630_linux
```

Configuration to use is 

`make c630_defconfig -j$(nproc)`

# Basic building instructions for !!!ON DEVICE!!!

If you're running the Ubuntu image that I set up on the device then this will install the kernel.
Rebooting should have it automatically select it in the grub menu, confirm with `uname -a` when running

```
make -j$(nproc) && make modules_install -j$(nproc) && make dtbs_install -j$(nproc) && make install -j$(nproc)
```

# Building perf tool

```
cd tools/perf
make -j$(nproc)
```
