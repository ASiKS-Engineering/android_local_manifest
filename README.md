### Device specific configuration to build AOSP Android 17 for Raspberry Pi 5.

***

### How to build (Ubuntu 22.04 LTS):

1. Establish [Android build environment](https://source.android.com/docs/setup/start/requirements).

2. Install additional packages:

```
sudo apt-get install dosfstools e2fsprogs fdisk kpartx mtools rsync bmap-tools
```

3. Initialize repo (shallow clone) and clone this repository as the local manifests:

```
repo init -u https://android.googlesource.com/platform/manifest -b android-17.0.0_r2 --depth=1
git clone -b android-17.0 https://github.com/ASiKS-Engineering/android_local_manifest.git .repo/local_manifests
```

repo reads every `*.xml` in `.repo/local_manifests`, i.e. `manifest_brcm_rpi.xml` and `remove_projects.xml`
(removes projects the Raspberry Pi build does not need). Keep it a git clone instead of copying single files,
otherwise later manifest changes (e.g. a project moving to an ASiKS-Engineering fork) never reach the tree.

Switching an existing android-17.0.0_r1 tree to r2:

```
repo init -b android-17.0.0_r2 --depth=1
git -C .repo/local_manifests pull --ff-only
repo sync -c --force-sync
```

The release configuration of r2 is `cp4a` (build ID CP4A); `cp2a` still exists but carries the r1 flags.
The last r1 state of every ASiKS fork is kept in the branch `android-17.0_r1`.

4. Sync source code (always update the local manifests first):

```
git -C .repo/local_manifests pull --ff-only
repo sync -c
```

When a project moves to another repository (e.g. from raspberry-vanilla or AOSP to ASiKS-Engineering), repo
refuses to replace its git metadata ("hooks is different" / "--force-sync not enabled"). Sync that project once
with `repo sync -c --force-sync <path>`; it must not contain local work.

5. Setup Android build environment:

```
. build/envsetup.sh
```

6. Select the device (`rpi5`) and build target (`car` for Android Automotive):

```
lunch aosp_rpi5_car-cp4a-userdebug
```

7. Compile:

```
make bootimage systemimage vendorimage -j$(nproc)
```

8. Make flashable image for the device stating sdcard size --> default 16GB SDCARD or custom SDCARD size (e.g. ./rpi5-mkimg.sh 64 --> 64GB):

```
./rpi5-mkimg.sh 64
```

9. Flash image:

Using our [BMAP-Imager](https://github.com/ASiKS-Engineering/BMAP-Imager.git) for flashing .img with .bmap file saves a lot of time!

Also look into [Linux kernel build instructions](https://github.com/raspberry-vanilla/android_kernel_manifest/tree/android-17.0).

***

### Issues:

- [Android](https://github.com/raspberry-vanilla/android_local_manifest/issues)
- [Linux kernel](https://github.com/raspberry-vanilla/android_kernel_manifest/issues)

***

### Wiki:

- [Audio](https://github.com/raspberry-vanilla/android_local_manifest/wiki/Audio)
- [Desktop mode](https://github.com/raspberry-vanilla/android_local_manifest/wiki/Desktop-mode)
- [DSI display](https://github.com/raspberry-vanilla/android_local_manifest/wiki/DSI-display)
- [HDMI display](https://github.com/raspberry-vanilla/android_local_manifest/wiki/HDMI-display)
- [HDMI-CEC](https://github.com/raspberry-vanilla/android_local_manifest/wiki/HDMI-CEC)
- [Interfaces](https://github.com/raspberry-vanilla/android_local_manifest/wiki/Interfaces)
- [USB boot](https://github.com/raspberry-vanilla/android_local_manifest/wiki/USB-boot)
- [Utilities](https://github.com/raspberry-vanilla/android_local_manifest/wiki/Utilities)
- [Video decoding & encoding](https://github.com/raspberry-vanilla/android_local_manifest/wiki/Video-decoding-&-encoding)
