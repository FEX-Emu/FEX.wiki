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
git clone https://github.com/andersson/kernel -b wip/c630-5.7 c630_linux
cd c630_linux
touch .scmversion
git remote add robclark https://github.com/freedreno/kernel-msm
git fetch --all --no-tags
git cherry-pick f77b935
git cherry-pick a59a400
git cherry-pick eceafb9
git cherry-pick 7e95fcb
git cherry-pick e5fdba1
git cherry-pick 89a4c04
git cherry-pick 3395035
git cherry-pick fa13722
git cherry-pick 86888de
```

configuration to use is
wget to output it directly to the config location

```
wget -O .config https://dev.gentoo.org/~steev/files/lenovo-yoga-c630-5.7.0-rc5.config
```

You may want to open this config file and double check that binfmt_misc is enabled
```
CONFIG_BINFMT_MISC=y
```

# Basic building instructions for !!!ON DEVICE!!!

If you're running the Ubuntu image that I set up on the device then this will install the kernel.
Rebooting should have it automatically select it in the grub menu, confirm with `uname -a` when running

```
make -j$(nproc) && make modules_install -j$(nproc) && make dtbs_install -j$(nproc) && make install -j$(nproc)
```
