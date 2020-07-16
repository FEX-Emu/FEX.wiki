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

## Chroot in to x86-64 rootfs on ARM64 host
Sometimes you might find that you want to change something in the x86-64 rootfs, but don't want to do it on an x86-64 device then proceed to copy it over to the ARM device.

### Prereqs
* Ensure your host ARM64 kernel has the binfmt_misc functionality compiled in to it
  * If you just `ls /proc/sys/fs/binfmt_misc` and it returns files then you have it compiled in
* Make sure you have qemu-user-static installed on the host
  *  `sudo apt-get install qemu-user-static`
  * FEX isn't yet viable for this job, although it should be possible soon
* Copy host qemu-user-static in to the guest
  * `cp /usr/bin/qemu-x86_64-static ${ROOTFS}/usr/bin/`

Once you have met the prerequisite steps, you can just chroot in to the folder
* `sudo chroot ubuntu_rootfs qemu-x86_64-static /bin/bash`

This will let you run apt and install some packages. It'll throw some errors but they aren't exactly fatal and should continue along

### Additional tmpfs folders
Depending on what you're doing in the chroot, you may need or want some tmpfs folders that applications are expecting

```
sudo mount -t proc /proc ${ROOTFS}/proc/
sudo mount --rbind --make-rslave /sys ${ROOTFS}/sys/
sudo mount --rbind --make-rslave /dev ${ROOTFS}/dev/
```

You may or may not need another `/dev/pts` location as as well

```
sudo mount --rbind --make-rslave /dev/pts ${ROOTFS}/dev/pts/
```

Then of course, make sure to unmount these partitions when you're done

```
sudo umount ${ROOTFS}/proc/
sudo umount -R ${ROOTFS}/sys/
sudo umount -R ${ROOTFS}/dev/
sudo umount -R ${ROOTFS}/dev/pts/
```