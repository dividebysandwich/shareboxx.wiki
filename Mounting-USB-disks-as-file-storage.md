It is recommended to mount one or more USB or similar flash disks on /shareboxx/files so as to not use the main SD card for file storage. This path will also be used as temp directory for uploads.

You can format USB disks as ext4, exfat, or anything you like. To make them be mounted automatically, edit /etc/fstab and add the following line:

```/dev/sda1 /shareboxx/files auto rw 0 0```

If you use fat, exfat or similar non-linux file systems, you have to use the following or else uploads will fail with a permission error:

```/dev/sda1 /shareboxx/files auto rw,dmask=1000,fmask=1000,nosuid,nodev,nofail 0 0```

replace /dev/sda1 with whatever your USB disk shows up as. You can find out which device it is by running ```journalctl -f``` and then plugging in the disk. If you are not well-versed with Linux, just format the USB disk under Windows and use the instructions above for exfat file systems.

