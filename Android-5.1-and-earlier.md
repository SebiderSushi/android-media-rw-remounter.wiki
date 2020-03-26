Lollipop devices emulate storages directly under `/storage`.
A special group `sdcard_rw` is applied to the mountpoint.

It is possible to manipulate the groups apps are added to depending on their android permissions by modifying `/system/permissions/platform.xml`.

There are already existing solutions to this like a [Magisk module](https://forum.xda-developers.com/apps/magisk/module-exsdcard-write-access-enabler-t3670428) that automatically applies such and additional patches.

With the mentioned example installed, apps will be added to the groups `media_rw` and `sdcard_rw`.
These should allow full access to mountpoints unter `/mnt/media_rw` and `/storage` respectively.