# การรวม LVM partitions หลายอันเข้าเป็นหนึ่ง Partition

สมมุติว่าระบบ Ubuntu มี disk partition 3 อันได้แก่ 
/dev/nvme0n1p1
/dev/nvme2n1p1
/dev/nvme1n1p1
ซึ่งแต่ละอันเป็นแบบ ext4 การรวม partition เหล่านี้ให้เป็น 1 partition ทำดังนี้

## 1. สร้าง phisical volume 

ก่อนอื่นต้อง unmount ทุก partition หลังจากนั้นสร้าง phisical volume (pv) ของแต่ละอันด้วยคำสั่ง pvcreate
<pre>
$ sudo pvcreate /dev/nvme2n1p1
$ sudo lvmdiskscan
... 
  /dev/nvme2n1p1 [     931.51 GiB] LVM physical volume
  /dev/nvme1n1p1 [     465.76 GiB] 
...
  1 disk
  18 partitions
  0 LVM physical volume whole disks
  1 LVM physical volume
 
$ sudo pvcreate /dev/nvme0n1p1
$ sudo pvcreate /dev/nvme1n1p1
 
sudo lvmdiskscan
  /dev/nvme0n1   [     465.76 GiB]  
  /dev/nvme0n1p1 [     465.76 GiB] LVM physical volume 
  /dev/nvme1n1   [     465.76 GiB]  
  /dev/nvme2n1   [     931.51 GiB]  
  /dev/nvme2n1p1 [     931.51 GiB] LVM physical volume 
  /dev/nvme1n1p1 [     465.76 GiB] LVM physical volume 
  1 disk
  16 partitions
  0 LVM physical volume whole disks
  3 LVM physical volumes
$ 
$ sudo pvscan
  PV /dev/nvme0n1p1                      lvm2 [465.76 GiB]
  PV /dev/nvme2n1p1                      lvm2 [931.51 GiB]
  PV /dev/nvme1n1p1                      lvm2 [465.76 GiB]
  Total: 3 [<1.82 TiB] / in use: 0 [0   ] / in no VG: 3 [<1.82 TiB]
</pre>

## 2. สร้าง Volume Group 

สร้าง Volume Group (VG) สมมุติว่าชื่อ cloud_vg

<pre>
$ sudo vgcreate cloud_vg /dev/nvme2n1p1 /dev/nvme0n1p1 /dev/nvme1n1p1
  Volume group "cloud_vg" successfully created
$ sudo vgscan
  Found volume group "cloud_vg" using metadata type lvm2
$ 
$ sudo vgdisplay cloud_vg
  --- Volume group ---
  VG Name               cloud_vg
  System ID             
  Format                lvm2
  Metadata Areas        3
  Metadata Sequence No  1
  VG Access             read/write
  VG Status             resizable
  MAX LV                0
  Cur LV                0
  Open LV               0
  Max PV                0
  Cur PV                3
  Act PV                3
  VG Size               <1.82 TiB
  PE Size               4.00 MiB
  Total PE              476934
  Alloc PE / Size       0 / 0   
  Free  PE / Size       476934 / <1.82 TiB
  VG UUID               OIS6fp-mnrV-YG33-0Pmq-cY3E-a9Am-8YLbYf
$
</pre>

## 3. สร้าง Logical Volume

สร้าง Logical Volume สมมุติว่าชื่อ cloud_lv

<pre>
$ sudo lvcreate -l 100%FREE -n cloud_lv cloud_vg
  Logical volume "cloud_lv" created.
$ 
$ sudo lvscan
  ACTIVE            '/dev/cloud_vg/cloud_lv' [<1.82 TiB] inherit
$ sudo lvdisplay
  --- Logical volume ---
  LV Path                /dev/cloud_vg/cloud_lv
  LV Name                cloud_lv
  VG Name                cloud_vg
  LV UUID                Wl2fLn-d26q-ai6N-gYJ5-uKr9-VK8H-nsLGKy
  LV Write Access        read/write
  LV Creation host, time saburo, 2025-08-09 18:49:09 +0000
  LV Status              available
  # open                 0
  LV Size                <1.82 TiB
  Current LE             476934
  Segments               3
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           253:0
   
$
</pre>

## 3. ฟอร์แมท Logical Volume ให้เป็น ext4 file system  

ฟอร์แมท Logical Volume ให้เป็น ext4 file system และ mount ที่ /space ไดเรกทอรี

<pre>
$ sudo mkfs.ext4 /dev/cloud_vg/cloud_lv
mke2fs 1.46.5 (30-Dec-2021)
Discarding device blocks: done                            
Creating filesystem with 488380416 4k blocks and 122101760 inodes
Filesystem UUID: e8d79dac-4d64-4943-9e2f-312ebf83d0d9
Superblock backups stored on blocks: 
         32768, 98304, 163840, 229376, 294912, 819200, 884736, 1605632, 2654208, 
         ...
Allocating group tables: done                            
Writing inode tables: done                            
Creating journal (262144 blocks): done
Writing superblocks and filesystem accounting information: done       
 
$
$ sudo mkdir -p /space
$ sudo mount /dev/cloud_vg/cloud_lv /space
$ 
$ df -h
Filesystem                     Size  Used Avail Use% Mounted on
tmpfs                           18G  2.2M   18G   1% /run
/dev/sdd2                      133G   15G  112G  12% /
tmpfs                           87G     0   87G   0% /dev/shm
tmpfs                          5.0M     0  5.0M   0% /run/lock
/dev/sdb1                      916G   60G  811G   7% /backdisk1
/dev/sdc1                      916G   32K  870G   1% /backdisk2
tmpfs                           18G  4.0K   18G   1% /run/user/1000
/dev/mapper/cloud_vg-cloud_lv  1.8T   28K  1.7T   1% /space
$
kasidit@saburo:~$ sudo lvscan
  ACTIVE            '/dev/cloud_vg/cloud_lv' [<1.82 TiB] inherit
kasidit@saburo:~$ sudo lvdisplay
  --- Logical volume ---
  LV Path                /dev/cloud_vg/cloud_lv
  LV Name                cloud_lv
  VG Name                cloud_vg
  LV UUID                Wl2fLn-d26q-ai6N-gYJ5-uKr9-VK8H-nsLGKy
  LV Write Access        read/write
  LV Creation host, time saburo, 2025-08-09 18:49:09 +0000
  LV Status              available
  # open                 1
  LV Size                <1.82 TiB
  Current LE             476934
  Segments               3
  Allocation             inherit
  Read ahead sectors     auto
  - currently set to     256
  Block device           253:0
$
</pre>

## 4. ทำให้ Logical Volume คงอยู่หลังจาก reboot เครื่อง

<pre>
$ sudo vi /etc/fstab
$ sudo cat /etc/fstab
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/sdc2 during curtin installation
/dev/disk/by-uuid/f2256e4a-f205-4e9b-8b44-39d60ca5e593 / ext4 defaults 0 1
/swap.img        none     swap     sw       0        0
<b>/dev/mapper/cloud_vg-cloud_lv             /space          ext4  defaults  0  2</b>
UUID=6866fda0-4980-4173-a9f9-f1876129fe08 /backdisk1      ext4    defaults        0       0
....
$
</pre>
  