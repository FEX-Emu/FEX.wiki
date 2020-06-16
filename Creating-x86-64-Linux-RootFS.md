# Creating a Linux rootfs for FEX to use
## Prereqs
* A Linux x86-64 PC

## Getting started
The easiest way to get started is to just download a prebuilt x86-64 rootfs from your favourite distribution and extract it to where you want.
* Ubuntu - http://cdimage.ubuntu.com/ubuntu-base/releases/
* Debian Debootstrap guide - https://wiki.debian.org/Debootstrap

Using `chroot` you can then enter the rootfs and install applications that you desire for testing purposes

## Overwriting libstdc++
**This step is now unnecessary, but if you want to remove a bit of x87 from your emulated life then you still do this.**

libstdc++ uses `long double` types for its hash table implementation. Sadly this causes gcc and clang to emit x87 code which is a right pain to
emulate. Switching this usage over to double results in much cleaner execution for any application using unordered_map or unordered_set

To make libstdc++:
```git clone https://github.com/gcc-mirror/gcc.git
cd gcc
mkdir Build
cd Build
../configure --enable-languages=c,c++ --without-multilib --prefix="$(pwd)/install"
make bootstrap all-target-libstdc++-v3 -j`nproc`
make install-target-libstdc++-v3 -j`nproc`
```

Files to remove `long double` usage from

```
libstdc++-v3/include/bits/hashtable_policy.h
libstdc++-v3/src/c++11/hashtable_c++0x.cc
```

Renaming from `long double` to `double` just works here.


Once libstdc++ is compiled you can copy it over to your rootfs. The target location may change depending on your disto, I'm assuming Ubuntu here
```
cp ${GCC}/Build/install/lib64/libstdc++.so* ${ROOTFS}/usr/lib/x86_64-linux-gnu/
```

## Using the rootfs with FEX
To use the rootfs with FEX's ELFLoader you pass in `-R ${ROOTFS}` to it. This will overlay the rootfs so all file interactions will check if the files
are in the rootfs prior to the host.

**The rootfs is required for execution on an AArch64 host**

## Additional steps
### Running under WSL
You will need to either softlink or copy `/etc/hosts` and `/etc/resolv.conf` to the rootfs because those tend to change when running under WSL
### Ubuntu rootfs bad ld link
Ubuntu has a link at `/lib64/x86_64-linux-gnu/ld-2.30.so` that is an absolute path link to `/lib/x86_64-linux-gnu/ld-2.30.so`. This link needs to be changed to a relative link to the `ld-2.30.so` link in the same /lib64 directory

### Ubuntu packages to install
`apt-get install pulseaudio libgles1 libgles2 libglx-mesa0 libgl1-mesa-dri libgl1-mesa-glx mesa-utils mesa-utils-extra`

Games for testing

`apt-get install xmoto rrootage supertuxkart teeworlds`