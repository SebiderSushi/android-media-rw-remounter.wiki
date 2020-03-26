Currently, only android 8.0. or later is supported.

The remounter leverages the fact that `/system/bin/sdcard`[1], the binary implementating `sdcardfs` which is used to emulated shared storages, uses the mount option `mask=18` to elimitante the write access permission bits for `group` and `others`. The `mask=18` option has not been observed on devices running android 6 to 7.1, thus lacking an obvious contact point where write access can be enabled by simple remounting without changing a bunch of other stuff.  
Otherwise, there are currently no known relevant differences between android 6 to 7.1 and android 8.0 or later.

In these cases, it is fairly simple, easy and unimpactful to run `mount -o remount,mask=7 /mnt/runtime/write/$SD_CARD_FS_UUID`. The `mask=7` mount option eliminates the read, write and execute permission bits for `others`.  
`mask=7` has been chosen to match the `mask` option used for the internal emulated storage as observed on several devices running `LineageOS 15.1`, `LineageOS 16.0` and `LineageOS 17.1` respectively.  
Instead of this, `mask=2` could be used to only allow the write permission bit for `group` while leaving the mask of the permission bits for `others` unchanged if compared to `mask=18`.

Since only necessary parameters are changed, this method achieves complete compatibility with most, if not all apps and allows to use permission aware filesystems like ext4 or f2fs, since their permissions are masked consistently under `/storage`.

To make the write access apply to all apps (which hold the storage access permission), it is necessary to make changes to the mountpoints under `/mnt/runtime` as android uses these directories to mount the appropriate "view" to `/storage` depending on the app to wich it is presented. A change directly to `/storage` will only affect one given view and will be discarded as soon as the view is reconsructed from `/mnt/runtime`.[2][3][4]  
This was impemented with android 6 as it became necessary to apply storage permission changes at run time due to the new, user facing runtime permissions.  
The old approach, which managed write access solely using group membership, wasn't versatile enough to allow for such rapid changes.[4]

When compiling an AOSP ROM version 8.0 or later, it seems possible to enabling external storage write access by patching vold to call `/system/bin/sdcard` with the `-w` option for extenral storages as well.[1][5]
Though, i have not tested this yet or dug into the sdcardfs source code to definitely find out what the `-w` switch stands for.


Links:   
[1][Source code for the /system/bin/sdcard binary that implements sdcardfs](https://android.googlesource.com/platform/system/core/+/refs/tags/android-8.0.0_r44/sdcard/)  
[2][An excellent stackoverflow answer summing up a bunch of information](https://android.stackexchange.com/questions/217741/how-to-bind-mount-a-folder-inside-sdcard-with-correct-permissions/217936#217936)  
[3][Source code constructing the sandboxed view of /storage according to android 6 runtime permissions](https://android.googlesource.com/platform/system/vold/+/refs/tags/android-9.0.0_r54/VolumeManager.cpp#506)  
[4][commit that implemented the android 6 runtime permission compliant solution along with its mountpoints](https://android.googlesource.com/platform/system/vold/+/66270a21df1058434e4d63691221f11ff5387a0f)  
[5][The part in the source code of android 9 where write access is ommitted for external storages](https://android.googlesource.com/platform/system/vold/+/refs/tags/android-9.0.0_r54/model/PublicVolume.cpp#169)