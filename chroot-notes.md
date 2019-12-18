
```
[root@i9 bin]# cat mount-chroot.sh
#!/bin/sh

mount --rbind /proc /home/disk0/v2/xrdproot/proc
mount --rbind /sys /home/disk0/v2/xrdproot/sys
mount --rbind /dev /home/disk0/v2/xrdproot/dev/
mount --rbind /run /home/disk0/v2/xrdproot/run
mount --rbind /tmp /home/disk0/v2/xrdproot/tmp

```

```
[root@i9 bin]# cat unmount-chroot.sh 
#!/bin/sh

mount --make-rslave /home/disk0/v2/xrdproot/proc
mount --make-rslave /home/disk0/v2/xrdproot/sys
mount --make-rslave /home/disk0/v2/xrdproot/dev/
mount --make-rslave /home/disk0/v2/xrdproot/run
mount --make-rslave /home/disk0/v2/xrdproot/tmp

umount -R /home/disk0/v2/xrdproot/proc
umount -R /home/disk0/v2/xrdproot/sys
umount -R /home/disk0/v2/xrdproot/dev/
umount -R /home/disk0/v2/xrdproot/run
umount -R /home/disk0/v2/xrdproot/tmp

```