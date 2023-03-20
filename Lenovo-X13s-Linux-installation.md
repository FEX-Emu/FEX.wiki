# Steps
0) [Required Items](#required-items)
1) [Update Windows](#update-windows)
2) [Rip firmwares](#rip-firmwares)
3) [Pulling drive](#pulling-drive)
4) [Installing Ubuntu](#installing-ubuntu)

# Linaro provides an Debian install guide that is a lot easier to use
[here](https://docs.google.com/document/d/1WuxE-42ZeOkKAft5FuUk6C2fonkQ8sqNZ56ZmZ49hGI/edit#)

This guide is mostly to provide details about how I set up my devices.

# Required Items
There are a few things you will need for this
1) A phillips screwdriver
2) A plastic prying tool
3) A USB flash drive
4) NVMe to USB reader or free NVMe slot in Linux PC

# Update Windows
We need to allow Windows to update in order to have the device updated to the latest uefi and firmware that is provided.

Theoretically Lenovo provides a way to install the latest UEFI and various other bits, but we need to also grab some from the windows partition
itself.

Go through setup and let the device update itself through Windows update to get the latest of everything.

## Skip Microsoft account sign-in during setup
If you don't want to log in to a Microsoft account to get past setup, you can avoid it with the following steps.
- During windows setup hit **Shift+Fn+F10** to bring up a terminal.
- Type `OOBE\BYPASSNRO` and hit **Enter**
- The device should restart once you continue past a few pages or immediately
- Once back in the installer, bring the terminal up again
- Now type `ipconfig /release` and hit **Enter**
- This will disable the internet during the install and should let you continue by creating a local account

# Pulling drive
Pulling the drive for installing everything is quite a bit easier than working with some sort of installer.

This allows us to install everything directly on the drive without it being in the device.

Make sure the device is powered off completely before doing this.

## **Read this entirely first to ensure you don't break any magnesium clips!**

1) Unscrew the six screws on the bottom of the device
   - These screws are captive so they shouldn't come out entirely
2) Using a guitar pick/spudger, start prying from the **exhaust** side first, farthest from the trackpad.
3) Work around the backside and two sides of the laptop undoing magnesium clips
   - Careful! These break easily!
4) **The trackpad side clips shouldn't be pried up!**
   - These will break off if you try prying!
5) Once the exhaust side and two sides are pried, gently rotate panel using the trackpad side as a pivot.
6) Once rotated enough, you can slide the trackpad side of the panel away from the rest of the chassis.

# Installing Ubuntu
Now that the drive is pulled, install the device in to a USB reader or spare NVMe slot and get ready for partitioning.

## Partitioning
You will need at least two partitions, maybe three
1) Need one FAT32 partition with boot+esp flags enabled
   - This should only be about 128MB in size.
   - Make sure the Boot and ESP flags are set so the UEFI can boot from it.
2) Need one EXT4 partition for the Linux install
   - Fill the remainder of the drive
   - Save the UUID of this partition with `sudo blkid /dev/<Device>`
   - We will need it later
3) A third partition for swap is always good to have
   - Either 16 or 32GB to allow hibernate

## Setting up boot partition
- Directly rip the EFI boot partition from the Linaro Debian install and copy it over.

## Setting up the ubuntu partition
- Mount the ext4 partition
- Download the latest Ubuntu Jammy base cloud image from [Here](https://cloud-images.ubuntu.com/jammy/current/jammy-server-cloudimg-arm64.tar.gz)
- Extract it inside of the ext4 partition
- Mount a bunch of tmpfs folders
   - sudo mount -t proc /proc ./proc/
   - sudo mount --rbind --make-rslave /sys ./sys/
   - sudo mount --rbind --make-rslave /dev ./dev/
   - sudo mount --rbind --make-rslave /dev/pts ./dev/pts/
- Chroot in - Ensure you have qemu-user and qemu-user-binfmt installed if on an x86-64 host
   - sudo chroot .
- Setup a nameserver
   - `rm /etc/resolv.conf`
   - `echo "nameserver 8.8.8.8" > /etc/resolv.conf`
- Update
   - `sed -i 's/# deb-src/deb-src/g' /etc/apt/sources.list`
   - `apt-get update`
   - `apt-get upgrade`
- Get Linux dependencies
   - `apt-get build-dep linux mesa`
   - `apt-get install git vim grub-efi-arm64`

### Install a desktop
The cloud image doesn't come with a default graphical environment installed
- `apt-get install ubuntu-desktop`
  - This installs a bunch of core packages as well
- Maybe install i3-wm, sway, or whatever other environment you want as well

### Copy firmwares to correct locations
First get the latest linux-firmwares installed

```bash
cd
git clone --depth=1 git://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
cd linux-firmware
make install -j$(nproc)
cd
git clone --depth=1 https://github.com/linux-surface/aarch64-firmware
cp -rav aarch64-firmware/firmware /lib/
```

This will give us all the firmwares required for GPU, Wifi, BT(Maybe?).

### Installing Alsa UCM files
```bash
cd
git clone --depth=1 https://salsa.debian.org/steev/alsa-ucm-conf.git
cd alsa-ucm-conf
cp -rav ucm2 /usr/share/alsa/
```

### Building mesa
a690 support is now in upstream mesa. Just isn't in a released Mesa version yet.

```bash
cd
git clone --depth=1 --branch 0.63 https://github.com/mesonbuild/meson.git
git clone --depth=1 https://gitlab.freedesktop.org/mesa/mesa.git
cd mesa
mkdir build
cd build
export GALLIUM_DRIVERS=freedreno,swrast,zink
export VULKAN_DRIVERS=freedreno,swrast
/root/meson/meson.py -Dprefix=/usr -Dlibdir=/usr/lib/aarch64-linux-gnu \
  -Dbuildtype=release \
  -Db_ndebug=true \
  -Dgallium-drivers=$GALLIUM_DRIVERS \
  -Dvulkan-drivers=$VULKAN_DRIVERS \
  -Dplatforms=x11,wayland \
  -Dglvnd=true \
  ..
ninja
ninja install
```

### Building linux
- This will take a long time if compiling through qemu
- I might recommend doing this from an AArch64 native device with chroot
```bash
cd
git clone --depth=1 --branch=lenovo-x13s-linux-6.2.y https://github.com/steev/linux.git
cd linux
make laptop_defconfig
make -j$(nproc) && \
  sudo make modules_install -j$(nproc) && \
  sudo make install -j$(nproc) && \
  sudo make dtbs_install -j$(nproc)
```

### Setup pd-mapper
```bash
cd
git clone --depth=1 https://github.com/andersson/qrtr.git
cd qrtr
make -j$(nproc)
make install prefix=/usr -j$(nproc)
cd
git clone --depth=1 https://github.com/andersson/pd-mapper.git
cd pd-mapper
make -j$(nproc)
make install prefix=/usr -j$(nproc)
systemctl enable pd-mapper
```

### Setup grub
We want to modify the boot grub and change some options.
- We need to add boot options `iommu.strict=0 pd_ignore_unused clk_ignore_unused`
   - Required to make USB not consume all CPU time
- We need to change boot UUID
  - If you don't remember the UUID, `sudo blkid /dev/<partition>`
- We need to add device tree to the grub options
  - `devicetree /boot/dtbs/6.2.1+/qcom/sc8280xp-lenovo-thinkpad-x13s.dtb`
```bash
cp -r /usr/lib/grub/arm64-efi /boot/grub/
vim /etc/default/grub
# Add GRUB_DISABLE_OS_PROBER=true
grub-mkconfig -o /boot/grub/grub.cfg
vim /etc/default/grub
# Remove GRUB_DISABLE_OS_PROBER=true
vim /boot/grub/grub.cfg
# Add UUID rootfs
# Add iommu.strict=0 pd_ignore_unused clk_ignore_unused
# Add devicetree
```
- Find the boot options for the 6.2 kernel we just installed
  - Change boot UUID to the UUID of the root drive partition
  - Add the kernel option

### Setup /dev/fstab
Necessary otherwise once the kernel is booted then it'll just hang out
- Needs root partition and swap space added

```bash
UUID=156d46ee-e36b-4af7-bd71-a1f8cd0332d5       /        ext4   discard,errors=remount-ro       0 1
UUID=7ee3797a-5181-49f8-9d26-4a6c75550ff3       none     swap   sw      0 0
```

### Add a user
```bash
adduser ubuntu
usermod -aG sudo ubuntu
passwd ubuntu # Because adding the user sometimes doesn't set passwd?
```

### Setting up DTB loader
There are two ways of doing this.

Self-built is seemingly broken and I don't know why.

#### Raw image
- Download [this](https://drive.google.com/file/d/1_iThVM5vxhrTYtkgVzABI9Hj_xW9VSgk/view?usp=sharing) raw FAT32 partition.
- Mount it
- Copy its contents to the drive's ESP partition.
- Skip Self-built step

#### Self-build
- Mount the ESP partition we created earlier. Then we need to put stuff in the partition.
- Mount the root partition as well
- For some reason this isn't working well?

```bash
wget https://github.com/Mani-Sadhasivam/debian-cdimage/raw/main/simple-cdd/localpackages/dtbloader_0.1-1_arm64.deb
ar x dtbloader_0.1-1_arm64.deb
tar -xvf data.tar.xz
rm *
mv boot/efi/* .
rmdir boot/efi
rmdir boot
mkdir dtb
cp <RootFS>/boot/grub/arm64-efi/monolithic/grubaa64.efi EFI/debian/grubaa64.efi
cp <RootFS>/boot/dtbs/6.2.1+/qcom/sc8280xp-lenovo-thinkpad-x13s.dtb

```

# Setting up UEFI
This is probably the most annoying bit and why a prebuilt image can't be served.

## Flash USB drive with Debian
- Download [This debian image](https://people.linaro.org/anivannan.sadhasivam/lenovo_x13s/debian-11-arm64-DVD-2.iso) and flash it to a USB drive.

## Mash F12 to get in to the boot menu
- Boot menu should show the flash drive as bootable when plugged in.

## Set grub as bootable
Once in the USB drive's grub menu we need to setup UEFI to boot the SSD grub

- press **c** in grub to get a `grub>` terminal
- Type `chainloader (cd0,msdos1)/EFI/efi/shell/Shell.efi` & **Enter**
   - `(cd0,msdos1) might need to be (hd0,msdos1)
   - Can use `ls` to see all drives and partitions
   - Tab completion should work here, keyboard likes dropping keystrokes in this menu.
- Type `boot` & **Enter**

### EFI Shell menu
You should now be presented a `Shell>` terminal

We now need to find our boot partition that we installed on NVMe.
- `map -r -b` will print all the drive partitions
- We need to find the EFI partition that we set earlier
- `ls fs5:` will let us see directories
- Once directory is found, switch to the partition with `fs5:`
- Double check with `ls EFI\efi\boot\` that it contains `grubaa64.efi`
   - If not found, keep searching

Now we need to setup the boot config
- `bcfg boot dump` should show the windows boot manager
- `bcfg boot add 0 EFI\debian\DtbLoader.efi "Ubuntu"` will add the grub option to the bootloader

Now remove the USB drive and reboot with:
- `reset`

### 0-key rollover fail
Some versions of the Lenovo X13s ship with a keyboard that can't handle key rollover correctly. This makes the keyboard drop a bunch of keypresses and makes gaming feel absolutely terrible on the internal keyboard. The WADS keys alone are enough to break the roll-over.

#### How to test
1. Open a text editor
2. Hold `a` and notice `a` repeating
3. Hold `left shift` without lifting `a` and notice `A` repeating
4. Let go of `left shift` without lifting `a` and notice that `A` stops repeating even though `a` is still held.
5. Non-bugged keyboard matrix will show `a` repeating still

#### Alternative test
1. Open `xev` in terminal
2. Hold `a` and notice `a` repeat logs
3. Hold `left shift` without lifting `a` and notice `A` repeating logs
4. Let go of `left shift` and notice KeyRelease events for both `a` and `left shift` even though only shift was lifted.
