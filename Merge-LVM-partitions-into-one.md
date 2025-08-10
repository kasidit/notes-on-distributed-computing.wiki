# การรวม LVM partitions หลายอันเข้าเป็นหนึ่ง Partition

สมมุติว่าระบบ Ubuntu มี disk partition 3 อันได้แก่ 
/dev/nvme0n1p1
/dev/nvme2n1p1
/dev/nvme1n1p1
ซึ่งแต่ละอันเป็นแบบ ext4 การรวม partition เหล่านี้ให้เป็น 1 partition ทำดังนี้

## สร้าง phisical volume 

ก่อนอื่นต้อง unmount ทุก partition หลังจากนั้นสร้าง phisical volume (pv) ของแต่ละอันด้วยคำสั่ง pvcreate
<pre>
sudo pvcreate /dev/nvme2n1p1
kasidit@saburo:~$ sudo lvmdiskscan
  /dev/nvme0n1   [     465.76 GiB] 
  /dev/sda       [       1.90 GiB] 
  /dev/nvme0n1p1 [     465.76 GiB] 
  /dev/loop1     [      63.75 MiB] 
  /dev/nvme1n1   [     465.76 GiB] 
  /dev/loop2     [      91.88 MiB] 
  /dev/nvme2n1   [     931.51 GiB] 
  /dev/loop3     [      91.89 MiB] 
  /dev/nvme2n1p1 [     931.51 GiB] LVM physical volume
  /dev/loop4     [     <63.77 MiB] 
  /dev/nvme1n1p1 [     465.76 GiB] 
  /dev/loop5     [     <44.45 MiB] 
  /dev/loop6     [      49.29 MiB] 
  /dev/sdb1      [     931.51 GiB] 
  /dev/sdc1      [     931.51 GiB] 
  /dev/sdd2      [     136.12 GiB] 
  /dev/sde1      [       7.50 TiB] 
  /dev/sde2      [    <512.01 GiB] 
  /dev/sdf1      [       7.32 TiB] 
  /dev/sdf2      [    <692.01 GiB] 
  1 disk
  18 partitions
  0 LVM physical volume whole disks
  1 LVM physical volume
 
sudo pvcreate  /dev/nvme0n1p1
sudo pvcreate /dev/nvme1n1p1
 
sudo lvmdiskscan
  /dev/nvme0n1   [     465.76 GiB] 
  /dev/sda       [       1.90 GiB] 
  /dev/nvme0n1p1 [     465.76 GiB] LVM physical volume
  /dev/loop1     [      63.75 MiB] 
  /dev/nvme1n1   [     465.76 GiB] 
  /dev/loop2     [      91.88 MiB] 
  /dev/nvme2n1   [     931.51 GiB] 
  /dev/loop3     [      91.89 MiB] 
  /dev/nvme2n1p1 [     931.51 GiB] LVM physical volume
  /dev/loop4     [     <63.77 MiB] 
  /dev/nvme1n1p1 [     465.76 GiB] LVM physical volume
  /dev/loop5     [     <44.45 MiB] 
  /dev/loop6     [      49.29 MiB] 
  /dev/sdb1      [     931.51 GiB] 
  /dev/sdc1      [     931.51 GiB] 
  /dev/sdd2      [     136.12 GiB] 
  /dev/sde1      [       7.50 TiB] 
  /dev/sde2      [    <512.01 GiB] 
  /dev/sdf1      [       7.32 TiB] 
  /dev/sdf2      [    <692.01 GiB] 
  1 disk
  16 partitions
  0 LVM physical volume whole disks
  3 LVM physical volumes
 
sudo pvscan
  PV /dev/nvme0n1p1                      lvm2 [465.76 GiB]
  PV /dev/nvme2n1p1                      lvm2 [931.51 GiB]
  PV /dev/nvme1n1p1                      lvm2 [465.76 GiB]
  Total: 3 [<1.82 TiB] / in use: 0 [0   ] / in no VG: 3 [<1.82 TiB]
</pre>



