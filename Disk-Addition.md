# Add a disk or more space in a machine without ASM or with ASM.

[root@localhost ~]# ```fdisk -l```

Disk /dev/sda: 75.2 GB, 75161927680 bytes, 146800640 sectors

Units = sectors of 1 * 512 = 512 bytes

Sector size (logical/physical): 512 bytes / 512 bytes

I/O size (minimum/optimal): 512 bytes / 512 bytes

Disk label type: dos

Disk identifier: 0x000419c9

**********************************************************************************************************************

Device Boot      Start         End      Blocks   Id  System

/dev/sda1   *        2048     2099199     1048576   83  Linux

/dev/sda2         2099200   146800639    72350720   8e  Linux LVM

Disk /dev/sdb: 32.2 GB, 32212254720 bytes, 62914560 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/ol-root: 46.3 GB, 46258978816 bytes, 90349568 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/ol-swap: 5234 MB, 5234491392 bytes, 10223616 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/mapper/ol-home: 22.6 GB, 22586327040 bytes, 44113920 sectors
Units = sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

[root@localhost ~]# ``fdisk /dev/sdb``
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0x8996df6d.

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): 
Using default response p
Partition number (1-4, default 1): 
First sector (2048-62914559, default 2048): 
Using default value 2048
Last sector, +sectors or +size{K,M,G} (2048-62914559, default 62914559): 
Using default value 62914559
Partition 1 of type Linux and of size 30 GiB is set

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
[root@localhost ~]# ``ls /dev/sd*``
/dev/sda  /dev/sda1  /dev/sda2  /dev/sdb  /dev/sdb1
[root@localhost ~]# ``pvcreate /dev/sdb1``
  Physical volume "/dev/sdb1" successfully created.
[root@localhost ~]# ``vgdisplay``
  --- Volume group ---
  VG Name               ol
  System ID             
  Format                lvm2
  Metadata Areas        1
  Metadata Sequence No  4
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                3
  Open LV               3
  Max PV                0
  Cur PV                1
  Act PV                1
  VG Size               <69.00 GiB
  PE Size               4.00 MiB
  Total PE              17663
  Alloc PE / Size       17662 / 68.99 GiB
  Free  PE / Size       1 / 4.00 MiB
  VG UUID               DFK8YS-gMlE-K9CF-rcWm-fVz3-dbFv-9exGU2
   
[root@localhost ~]# ``lvdisplay | grep "LV Path"``
  LV Path                /dev/ol/swap
  LV Path                /dev/ol/home
  LV Path                /dev/ol/root
[root@localhost ~]# ``vgextend ol /dev/sdb1``
  Volume group "ol" successfully extended
[root@localhost ~]# ``vgdisplay ol | grep Free``
  Free  PE / Size       7680 / 30.00 GiB
[root@localhost ~]# ``lvextend -l +100%FREE /dev/ol/root``
  Size of logical volume ol/root changed from 43.08 GiB (11029 extents) to 73.08 GiB (18709 extents).
  Logical volume ol/root successfully resized.
[root@localhost ~]# ``lvdisplay``
  --- Logical volume ---
  LV Path                /dev/ol/swap
  LV Name                swap
  VG Name                ol
  LV UUID                YPSIfk-JqaK-t2Qa-KgS9-wWYO-Ntz0-aI8csk
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-09-22 16:09:34 +0530
  LV Status              available
  # open                 2
  LV Size                <4.88 GiB
  Current LE             1248
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           252:1
   
  --- Logical volume ---
  LV Path                /dev/ol/home
  LV Name                home
  VG Name                ol
  LV UUID                3vGM1L-aqBf-UfMS-xmDh-NTXh-FkIX-NAkTTs
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-09-22 16:09:35 +0530
  LV Status              available
  # open                 1
  LV Size                <21.04 GiB
  Current LE             5385
  Segments               1
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           252:2
   
  --- Logical volume ---
  LV Path                /dev/ol/root
  LV Name                root
  VG Name                ol
  LV UUID                h8jCS4-x4h9-J0P4-BdE4-WyYZ-S8ns-ykNWdu
  LV Write Access        read/write
  LV Creation host, time localhost, 2022-09-22 16:09:36 +0530
  LV Status              available
  # open                 1
  LV Size                73.08 GiB
  Current LE             18709
  Segments               2
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     8192
  Block device           252:0
   
[root@localhost ~]# ``yum install xfsprogs.x86_64 --assumeyes``
Loaded plugins: langpacks, ulninfo
Resolving Dependencies
--> Running transaction check
---> Package xfsprogs.x86_64 0:4.5.0-22.0.1.el7 will be updated
---> Package xfsprogs.x86_64 0:5.4.0-1.0.1.el7 will be an update
--> Finished Dependency Resolution

Dependencies Resolved

======================================================================================================================================================
 Package                           Arch                            Version                                   Repository                          Size
======================================================================================================================================================
Updating:
 xfsprogs                          x86_64                          5.4.0-1.0.1.el7                           ol7_UEKR6                          1.0 M

Transaction Summary
======================================================================================================================================================
Upgrade  1 Package

Total download size: 1.0 M
Downloading packages:
No Presto metadata available for ol7_UEKR6
xfsprogs-5.4.0-1.0.1.el7.x86_64.rpm                                                                                            | 1.0 MB  00:00:00     
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : xfsprogs-5.4.0-1.0.1.el7.x86_64                                                                                                    1/2 
  Cleanup    : xfsprogs-4.5.0-22.0.1.el7.x86_64                                                                                                   2/2 
  Verifying  : xfsprogs-5.4.0-1.0.1.el7.x86_64                                                                                                    1/2 
  Verifying  : xfsprogs-4.5.0-22.0.1.el7.x86_64                                                                                                   2/2 

Updated:
  xfsprogs.x86_64 0:5.4.0-1.0.1.el7                                                                                                                   

Complete!
[root@localhost ~]# ``xfs_growfs /dev/ol/root``
meta-data=/dev/mapper/ol-root    isize=256    agcount=4, agsize=2823424 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=0        finobt=0, sparse=0, rmapbt=0
         =                       reflink=0
data     =                       bsize=4096   blocks=11293696, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0, ftype=1
log      =internal log           bsize=4096   blocks=5514, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 11293696 to 19158016
[root@localhost ~]# ``df -h``
Filesystem           Size  Used Avail Use% Mounted on
devtmpfs             1.8G     0  1.8G   0% /dev
tmpfs                1.8G     0  1.8G   0% /dev/shm
tmpfs                1.8G  9.5M  1.8G   1% /run
tmpfs                1.8G     0  1.8G   0% /sys/fs/cgroup
/dev/mapper/ol-root   74G   28G   46G  38% /
/dev/sda1           1014M  235M  780M  24% /boot
/dev/mapper/ol-home   22G   37M   21G   1% /home
12c                  293G  182G  112G  63% /media/sf_12c
tmpfs                368M   24K  368M   1% /run/user/0
/dev/sr0              59M   59M     0 100% /run/media/root/VBox_GAs_6.1.34
[root@localhost ~]# 



