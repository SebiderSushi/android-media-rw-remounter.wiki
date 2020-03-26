At least from android 4.4 onwards, AOSP (Android open source project) mounts external devices directly to `/mnt/media_rw/$STATIC_ID`. Android attempts to use the filesystem UUID in place of `$STATIC_ID` but will fall back to \<something else\> if it cannot acquire the UUID. [verifications needed; also pre android 6 `/mnt/media_rw/sdcard1` something something]

To produce the shared storage views for external media devices or the internal shared storage, android binds them to mountpoints under `/storage` by emulating a FAT filesystem. This takes care of POSIX permissions, as it is desired to ignore them on a shared storage device.

The underlying "physical" filesystem can be an actual FAT filesystem or even simething like ext4 or f2fs - whatever your specific android installation supports.  
Note that android makes a difference between internal storages and external storages here; The AOSP default is to support f2fs and ext4 for internal storages, but not FAT32, exFAT or NTFS, while FAT32 and exFAT might be supported for external storages but not f2fs or ext4. [AOSP reference missing]

The emulation of the FAT filesystem under `/storage` has had multiple different implementations.
For a long time, AOSP resorted to FUSE for implementing the emulation, but with android 8.0 `sdcardfs` developed by samsung was adopted to vastly reduce overhead and improve performance.[1][2]
It might ultimately depend on you device OEM as to how they implement the component responsible for storage emulation.


Links:  
[1][Android replacing FUSE with sdcardfs](https://www.xda-developers.com/nexus-pixel-devices-migrate-to-sdcardfs-in-android-o/)  
[2][sdcardfs technicalities about performance](https://www.xda-developers.com/diving-into-sdcardfs-how-googles-fuse-replacement-will-reduce-io-overhead/)