# แนะนำ LVM และการขยายขนาดของ LVM: กรณี Ubuntu LVM

## 1. ระบบ LVM

การเก็บข้อมูลบนระบบคอมพิวเตอร์มีหลายระดับ และระดับพื้นฐานที่สุดระดับหนึ่งคือระดับของอุปกรณ์เก็บข้อมูลที่มีการจัดเก็บข้อมูลบนอุปกรณ์เป็น บล็อค เรียกว่าหน่วยเก็บข้อมูลแบบ Block Device เช่นอุปกรณ์ Hard Disk หรือ SSD เป็นต้น (ตรงข้ามกับหน่วยเก็บข้อมูลในระบบไฟล์ ซึ่งแต่ละหน่วยอาจเป็น ไฟล์ หรือไดเรกทอรี่) 

ระบบ Logical Volume Management (หรือ LVM) คือการสร้างชั้นของนามธรรมของหน่วยเก็บข้อมูลเสมือน (Logical Volume หรือ Virtual Block Device) ซึ่งเป็นกระบวนการแบบซอฟต์แวร์ ขึ้นบนนามธรรมอุปกรณ์หน่วยเก็บข้อมูลแบบฮาร์ดแวร์ (Physical Volume หรือ Physical Disk)

LVM ช่วยให้การบริหารจัดการหน่วยเก็บข้อมูลทำได้ด้วยซอฟต์แวร์ และมีความยืดหยุ่น โดยที่ ผู้ใช้สามารถ (1) นำหน่วยเก็บข้อมูลจริงหลายอันมารวมเข้าเป็นหน่วยเก็บข้อมูลเสมือนขนาดใหญ่อันเดียว (2) นำหน่วยเก็บข้อมูลเสมือนขนาดใหญ่มาแบ่งเป็นหน่วยเก็บข้อมูลเสมือนย่อยหลายอัน (3) เพิ่มและลดหน่วยเก็บข้อมูลเสมือน (4) เปลี่ยนแปลงขนาดของหน่วยเก็บข้อมูลเสมือน (5) สร้างสำเนาของหน่วยเก็บข้อมูล (snapshot) และอื่นๆ ตามความต้องการของผู้ใช้ (ศึกษาเพิ่มเติมได้ที่ [1]) 

<img width="700" alt="Screen Shot 2566-04-08 at 21 36 04" src="https://user-images.githubusercontent.com/3139846/230727002-c4efb421-6f4c-4463-8f2a-97a361da9423.png"><br>
ภาพที่ 1 <br>
<p>
ตัวอย่างในภาพที่ 1 แสดงระบบคอมพิวเตอร์ที่มีอุปกรณ์ฮาร์ดแวร์ block devices เป็นฮาร์ดดิสค์ 4 ก้อน ได้แก่ /dev/sda /dev/sdb /dev/sdc และ /dev/sdd ซึ่งเราจะแบ่งส่วนของฮาร์ดดิสค์จริงให้เป็น นามธรรมฮาร์ดดิสค์ย่อยที่เรียกว่า Partition การแบ่ง Partition ทำให้ผู้ใช้สามารถแบ่งพื้นที่ของฮาร์ดดิสค์ที่มีขนาดใหญ่ก้อนหนึ่งให้เป็นหลายส่วนย่อยเพื่อนำไปเก็บข้อมูลที่แตกต่างกัน โดยที่ระบบคอมพิวเตอร์จะใช้งานแต่ละ Partition เหมือนเป็นฮาร์ดดิสค์ก้อนหนึ่ง ในภาพที่ 1 เรากำหนดให้ฮาร์ดดิสค์ 3 ก้อนแรก มี Partition ก้อนละ 1 partition ในขณะที่ก้อนที่ 4 คือ /dev/sdd จะถูกแบ่งเป็น 2 partitions คือ /dev/sdd1 และ /dev/sdd2 

ในระบบคอมพิวเตอร์แบบดังเดิมที่ไม่ใช้ LVM ผู้ใช้สามารถติดตั้ง File System บนแต่ละ Disk Partition ได้เลย 

ในระบบ LVM ผู้ใช้สามารถสร้าง Block Device เสมือน โดยรวม Disk Partition หลายอันเข้าด้วยกันดังในภาพที่ 1 ระบบ LVM จะกำหนดให้ Disk Partition จริงแต่ละอันเป็น Physical Volume (PV) หนึ่งอัน PV ถือได้ว่าเป็นหน่วยเก็บข้อมูลเสมือนพื้นฐานที่เป็นตัวแทนของ Disl Partition จริงในระบบ LVM ในภาพ PV แต่ละอันมีชื่อเหมือนชื่อ Disk Partition ที่มันเป็นตัวแทน ผู้ใช้สามารถรวม PV หลาย PV เข้าด้วยกันเป็นหน่วยเก็บข้อมูลเสมือนเดียว เรียกว่า Volume Group (VG) ในภาพที่ 1 เรารวม PV ทุกอันให้เป็นส่วนประกอบของ VG ชื่อว่า /dev/my-vg 

ในการใช้งาน VG เราต้องแบ่งมันเป็นส่วนย่อย เรียกว่า Logical Volume (LV) (เหมือนกับที่เราต้องสร้าง Partition ให้ฮาร์ดดิสค์ ก่อนที่จะใช้งานมัน)​ ในภาพที่ 1 เราสร้าง LV สอง LV ชื่อ /dev/my-vg/os-lv1 และ /dev/my-vg/data-lv2 บน VG /dev/my-vg หลังจากนั้น ผู้ใช้สามารถ สร้าง File System บนแต่ละ LV ได้ ในภาพที่ 1 เราสร้าง File System ชนิด ext4 และ mount "/" ไดเรกทอรี่ บน LV "os-lv1" และสร้าง File System แบบ ext4 และ mount "/" ไดเรกทอรี่ บน LV "data-lv2" นอกจากนั้น ขนาดของ VG ยังใช้ไม่ไหมด ดังนั้นจึงมี Free Space เหลืออยู่ให้ ผู้ใช้สามารถขยายขนาดของทั้งสอง LV ที่มีอยู่หรือ สร้าง LV เพิ่มได้

## 2. การติดตั้ง Ubuntu บน Disk Images แบบใช้และไม่ใช้ LVM 

### 2.1. Disk Setup แบบใช้ LVM (Default)
 
<img width="350" alt="Screen Shot 2566-04-08 at 23 00 54" src="https://user-images.githubusercontent.com/3139846/230731086-9667d30e-e306-4fd2-a28a-072de25e05f1.png"><br>
ภาพที่ 2 <br>
<p>
เมื่อผู้อ่านติดตั้ง Ubuntu 20.04 โดยใช้ Default Disk Partition Scheme ในขั้นตอนการติดตั้งดังภาพที่ 2 ซึ่งมีเครื่องหมายกากบาท "X" ในช่อง "[X] Set up this disk as an LVM group" ระบบ Ubuntu จะได้รับการติดตั้งพร้อมกับการสร้าง LVM ดังภาพที่ 3 หรือ ภาพที่ 4 ขึ้นอยู่กับรายละเอียดของการติดตั้ง 

<img width="500" alt="Screen Shot 2566-04-08 at 22 01 54" src="https://user-images.githubusercontent.com/3139846/230728324-e1d73b1f-e328-4d16-85a7-3a6dab0a2064.png"><br>
ภาพที่ 3 <br>
<p>
ภาพที่ 2 แสดงภาพของการติดตั้งแบบที่กำหนดให้ UEFI จัดการ Boot OS (อ้างอืง [2]) ในกรณีนี้ Ubuntu จะสร้าง Disk Partition สาม Partitions บน Disk /dev/sda คือ /dev/sda1 /dev/sda2 และ /dev/sda3 โดยที่ Ubuntu สร้าง File System แบบ vfat บน Parttion /dev/sda1 และติดตั้ง UEFI โปรแกรมบนนั้นเพื่อจัดการ Boot Ubuntu และ OS อื่นที่ติดตั้งบน Disk นอกจากนั้น Ubuntu จะสร้าง ext4 File system ขึ้นบน Partition /dev/sda2 เพื่อเก็บโปรแกรมและข้อมูลสำหรับโหลด OS kernel ในไดเรกทอรี่ /boot และใน Partition /dev/sda3 Ubuntu จะใช้ LVM เพื่อจัดการเก็บข้อมูลของ Root Directory "/"

<img width="500" alt="Screen Shot 2566-04-08 at 22 02 48" src="https://user-images.githubusercontent.com/3139846/230728365-6ee0a588-3a00-49fb-ac44-cb5b73a4c499.png"><br>
ภาพที่ 4 <br>
<p>
ในกรณีที่ผู้อ่านติดตั้ง Ubuntu และเลือกใช้ Legacy BIOS ที่มี Grub Boot loader สำหรับจัดการ Boot OS ทุกอันที่ได้รับการติดตั้งใน Disk ระบบ Ubuntu จะสร้าง Disk Partition และติดตั้ง File System สำหรับแต่ละ Partition ดังภาพที่ 4 ซึ่งจะเหมือนกับในภาพที่ 3 ทุกอย่าง ยกเว้น Partition /dev/sda1 ที่ Ubuntu จะติดตั้งโปรแกรม Grub และ Bios ลงไปใน Partition นั้นแทนที่จะสร้าง File System

### 2.2. Disk Setup แบบไม่ใช้ LVM

<img width="350" alt="Screen Shot 2566-04-09 at 09 23 20" src="https://user-images.githubusercontent.com/3139846/230750909-9aef81ad-c368-4d76-b2f2-03a79ad3ef46.png">
<br>
ภาพที่ 5 <br>
<p>
ในกรณีที่ผู้อ่านเลือกที่จะไม่ใช้ LVM โดย uncheck ช่อง "[_] Set up this disk as an LVM group" ระบบ Ubuntu จะแบ่ง Disk Partition และติดตั้งข้อมูลบน Disk ดังภาพที่ 6

<img width="350" alt="Screen Shot 2566-04-09 at 10 00 40" src="https://user-images.githubusercontent.com/3139846/230751872-9560063c-b5f7-4a78-b525-5364a2e3f344.png">
<br>
ภาพที่ 6 <br>
<p>
ในภาพ Ubuntu จะแบ่ง Disk /dev/sda ออกเป็น 2 Partitions คืิอ /dev/sda1 และ /dev/sda2 ซึ่งมันจะติดตั้ง Grub บน /dev/sda1 เพื่อจัดการ Boot OS และติดตั้ง File System แบบ ext4 สำหรับเก็บข้อมูล Root Directory ของ Ubuntu การติดตั้งในรูปแบบนี้จะไม่มีการใช้ LVM แต่อย่างใด

## 3. การเพิ่มขนาด Logical Volume ของ Root Directory Partition ของ Ubuntu

ในบทความนี้ เราจะศึกษา ระบบ Ubuntu ที่ถูกติดตั้งแบบ Default LVM แบบใช้ Legacy BIOS และ Grub ในภาพที่ 4 (ในหัวข้อ 2.1)

ในตอนนี้ เราจะขยายขนาดของ LVM ใน "/" (Root) File System จากที่ใช้พื้นที่เพียง 8.25GB ให้ใช้งานพื้นที่ทั้งหมดของ /dev/sda3 

## อ้างอิง

[1] https://linuxconfig.org/linux-lvm-logical-volume-manager
<p>
[2] https://help.ubuntu.com/community/DiskSpace