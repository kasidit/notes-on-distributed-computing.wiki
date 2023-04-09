# แนะนำ LVM และการขยายขนาดของ LVM: กรณี Ubuntu LVM

## 1. ระบบ LVM

การเก็บข้อมูลบนระบบคอมพิวเตอร์มีหลายระดับ และระดับพื้นฐานที่สุดระดับหนึ่งคือระดับของอุปกรณ์เก็บข้อมูลที่มีการจัดเก็บข้อมูลบนอุปกรณ์เป็น บล็อค เรียกว่าหน่วยเก็บข้อมูลแบบ Block Device เช่นอุปกรณ์ Hard Disk หรือ SSD เป็นต้น (ตรงข้ามกับหน่วยเก็บข้อมูลในระบบไฟล์ ซึ่งแต่ละหน่วยอาจเป็น ไฟล์ หรือไดเรกทอรี่) 

ระบบ Logical Volume Management (หรือ LVM) คือการสร้างชั้นของนามธรรมของหน่วยเก็บข้อมูลเสมือน (Logical Volume หรือ Virtual Block Device) ซึ่งเป็นกระบวนการแบบซอฟต์แวร์ ขึ้นบนนามธรรมอุปกรณ์หน่วยเก็บข้อมูลแบบฮาร์ดแวร์ (Physical Volume หรือ Physical Disk)

LVM ช่วยให้การบริหารจัดการหน่วยเก็บข้อมูลทำได้ด้วยซอฟต์แวร์ และมีความยืดหยุ่น โดยที่ ผู้ใช้สามารถ (1) นำหน่วยเก็บข้อมูลจริงหลายอันมารวมเข้าเป็นหน่วยเก็บข้อมูลเสมือนขนาดใหญ่อันเดียว (2) นำหน่วยเก็บข้อมูลเสมือนขนาดใหญ่มาแบ่งเป็นหน่วยเก็บข้อมูลเสมือนย่อยหลายอัน (3) เพิ่มและลดหน่วยเก็บข้อมูลเสมือน (4) เปลี่ยนแปลงขนาดของหน่วยเก็บข้อมูลเสมือน (5) สร้างสำเนาของหน่วยเก็บข้อมูล (snapshot) และอื่นๆ ตามความต้องการของผู้ใช้ (ศึกษาเพิ่มเติมได้ที่ [1]) 

<img width="600" alt="Screen Shot 2566-04-08 at 21 36 04" src="https://user-images.githubusercontent.com/3139846/230727002-c4efb421-6f4c-4463-8f2a-97a361da9423.png"><br>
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

<img width="600" alt="Screen Shot 2566-04-08 at 22 01 54" src="https://user-images.githubusercontent.com/3139846/230728324-e1d73b1f-e328-4d16-85a7-3a6dab0a2064.png"><br>
ภาพที่ 3 <br>
<p>
ภาพที่ 2 แสดงภาพของการติดตั้งแบบที่กำหนดให้ UEFI จัดการ Boot OS (อ้างอืง [2]) ในกรณีนี้ Ubuntu จะสร้าง Disk Partition สาม Partitions บน Disk /dev/sda คือ /dev/sda1 /dev/sda2 และ /dev/sda3 โดยที่ Ubuntu สร้าง File System แบบ vfat บน Parttion /dev/sda1 และติดตั้ง UEFI โปรแกรมบนนั้นเพื่อจัดการ Boot Ubuntu และ OS อื่นที่ติดตั้งบน Disk นอกจากนั้น Ubuntu จะสร้าง ext4 File system ขึ้นบน Partition /dev/sda2 เพื่อเก็บโปรแกรมและข้อมูลสำหรับโหลด OS kernel ในไดเรกทอรี่ /boot และใน Partition /dev/sda3 Ubuntu จะใช้ LVM เพื่อจัดการเก็บข้อมูลของ Root Directory "/"

<img width="600" alt="Screen Shot 2566-04-08 at 22 02 48" src="https://user-images.githubusercontent.com/3139846/230728365-6ee0a588-3a00-49fb-ac44-cb5b73a4c499.png"><br>
ภาพที่ 4 <br>
<p>
ในกรณีที่ผู้อ่านติดตั้ง Ubuntu และเลือกใช้ Legacy BIOS ที่มี Grub Boot loader สำหรับจัดการ Boot OS ทุกอันที่ได้รับการติดตั้งใน Disk ระบบ Ubuntu จะสร้าง Disk Partition และติดตั้ง File System สำหรับแต่ละ Partition ดังภาพที่ 4 ซึ่งจะเหมือนกับในภาพที่ 3 ทุกอย่าง ยกเว้น Partition /dev/sda1 ที่ Ubuntu จะติดตั้งโปรแกรม Grub และ Bios ลงไปใน Partition นั้นแทนที่จะสร้าง File System

### 2.2. Disk Setup แบบไม่ใช้ LVM

<img width="350" alt="Screen Shot 2566-04-09 at 09 23 20" src="https://user-images.githubusercontent.com/3139846/230750909-9aef81ad-c368-4d76-b2f2-03a79ad3ef46.png"><br>
ภาพที่ 5 <br>
<p>
ในกรณีที่ผู้อ่านเลือกที่จะไม่ใช้ LVM โดย uncheck ช่อง "[_] Set up this disk as an LVM group" ระบบ Ubuntu จะแบ่ง Disk Partition และติดตั้งข้อมูลบน Disk ดังภาพที่ 6
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 10 00 40" src="https://user-images.githubusercontent.com/3139846/230751872-9560063c-b5f7-4a78-b525-5364a2e3f344.png"><br>
ภาพที่ 6 <br>
<p>
ในภาพ Ubuntu จะแบ่ง Disk /dev/sda ออกเป็น 2 Partitions คืิอ /dev/sda1 และ /dev/sda2 ซึ่งมันจะติดตั้ง Grub บน /dev/sda1 เพื่อจัดการ Boot OS และติดตั้ง File System แบบ ext4 สำหรับเก็บข้อมูล Root Directory ของ Ubuntu การติดตั้งในรูปแบบนี้จะไม่มีการใช้ LVM แต่อย่างใด

## 3. การเพิ่มขนาด Logical Volume ของ Root Directory Partition ของ Ubuntu

ในบทความนี้ เราจะศึกษา ระบบ Ubuntu ที่ถูกติดตั้งแบบ Default LVM แบบใช้ Legacy BIOS และ Grub ในภาพที่ 4 (ในหัวข้อ 2.1)

ในตอนนี้ เราจะขยายขนาดของ LVM ใน "/" (Root) File System จากที่ใช้พื้นที่เพียง 8.25GB ให้ใช้งานพื้นที่ทั้งหมดของ /dev/sda3 

หลังจากใช้งาน Ubuntu ไปได้สักพักและพื้นที่ใน "/" File System เริ่มจะน้อยลง ผู้อ่านจำเป็นต้องขยายขนาดของ LVM ให้มากขึ้น ซึ่งในที่นี้เราจะขยายพื้นที่ใช้งานจาก 8.25GB ให้เต็ม 100% ของ /dev/sda3 partition (หรือ 70GB) 

ผู้อ่านสามารถใช้คำสั่ง <b>$ df -h </b> เพื่อดูว่าพื้นที่ใน "/" partition เหลืออยู่เท่าใด ซึ่งจะได้ผลดังภาพที่ 7 
 
<img width="600" alt="Screen Shot 2566-04-09 at 10 38 36" src="https://user-images.githubusercontent.com/3139846/230752869-c1720038-5007-47e1-95e4-3f64b60d577c.png">
<br>
ภาพที่ 7 <br>
<br>
ในภาพจะเห็นว่าได้เรกทอรี่ "/" นั้นถูกจัดเก็บอยู่ภายใน File System ที่ LVM จัดการ และให้ชื่อ File System ว่า /dev/mapper/ubuntu--vg-ubuntu--lv ในภาพพื้นที่ส่วนนี้มีขนาด 8.1GB และถูกใช้งานไปแล้ว 64% 
<p>
ผู้อ่านสามารถใช้คำสั่ง <b>$ sudo lvdisplay</b> และคำสั่ง <b>$ sudo vgdisplay</b> เพื่อดูข้อมูลของ LV "ubuntu-lv" และ VG "ubuntu-vg" (ซึ่งเป็นชื่อที่ Ubuntu ตั้งให้ LV และ VG ที่มันติดตั้ง) 
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 10 44 39" src="https://user-images.githubusercontent.com/3139846/230753057-f060759c-63b2-4176-b7f8-5f4b44c84332.png"><br>
ภาพที่ 8 <br>
<br>
<p>
นอกจากนั้นผู้อ่านสามารถใช้คำสั่ง <b>$ lsblk -a </b> เพื่อดูข้อมูลของ Block Devices ทั้งหมดในระบบคอมพิวเตอร์ ขอให้สังเกตุข้อมูลของ /dev/sda
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 10 49 25" src="https://user-images.githubusercontent.com/3139846/230753202-4f52ce81-9e00-432c-90f6-b4033b7e308e.png"><br>
ภาพที่ 9 <br>
<br>

### 3.1. เพิ่มขนาด disk partition ด้วย cfdisk

จากเดิมที่ระบบมี Disk Setup ดังภาพที่ 4 ผู้อ่านจะต้องใช้คำสั่ง <b>$ sudo cfdisk</b> เพื่อเพิ่มขนาดของ /dev/sda3 partition ให้เต็ม 70GB ดังภาพที่ 10
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 10 57 30" src="https://user-images.githubusercontent.com/3139846/230753462-fb6c3f2c-4197-47bc-b2dd-acf03ca2da4b.png"><br>
ภาพที่ 10 <br>
<br>
<p>
เมื่อออกคำสั่ง <b>$ sudo cfdisk</b> โปรแกรม cfdisk จะแสดงหน้าจอดังภาพที่ 11 ซึ่งจะแสดงรายการ partition ทั้งหมด และพื้นที่ว่าง (Free Space) ขนาด 60G สีเขียว ดังภาพ 11
<p>
<img width="632" alt="Screen Shot 2566-04-08 at 09 30 02" src="https://user-images.githubusercontent.com/3139846/230753584-fcb1e0b5-5946-4013-bed6-912ce59d3990.png"><br>
ภาพที่ 11 <br>
<br>
<p>
ให้เลื่อน cursor มาที่บรรทัดแสดงข้อมูลของ /dev/sda3 ที่ต้องการจะขยายพื้นที่ และกด "Enter" ดังภาพที่ 12
<p>
<img width="609" alt="Screen Shot 2566-04-08 at 09 40 26" src="https://user-images.githubusercontent.com/3139846/230753611-bd0a1ed5-84ab-4454-b35b-37dacb21125e.png"><br>
ภาพที่ 12 <br>
<br>
<p>
ในภาพที่ 13 cfdisk จะขึ้น Prompt "New size:" และรอให้ผู้อ่านป้อนค่าขนาดใหม่ของ partition /dev/sda3 โปรแกรม cfdisk จะแสดงค่า default ของ New size ขนาดของ /dev/sda3 เดิมบวกกับ ขนาดพื้นที่ว่างที่มันพบ ซึ่งก็คือ 68.3GB ให้ผู้อ่านกด "Enter"
<p>
<img width="609" alt="Screen Shot 2566-04-08 at 09 41 06" src="https://user-images.githubusercontent.com/3139846/230753680-2b6d9aa5-798b-48fc-ba06-5d50a7c5c6ad.png">

ภาพที่ 13 <br>
<br>
<p>
หลังจากนั้น โปรแกรม cfdisk จะแสดงหน้าจอดังภาพ 14 ให้ผู้อ่านเลื่อน cursor ไปยังช่อง <b>[ resize ]</b> และกด "Enter" ดังภาพ 14
<p>
<img width="606" alt="Screen Shot 2566-04-08 at 09 41 48" src="https://user-images.githubusercontent.com/3139846/230753688-01a3a6dd-d0b3-47bf-a0de-12232ca51628.png">

ภาพที่ 14 <br>
<br>
<p>
ผู้อ่านจะต้อง บันทึก การเปลี่ยนแปลง Disk Partition ลงบนหน่วยเก็บข้อมูล /dev/sda โดยเลือก <b>[ write ]</b> และกด "Enter" ดังภาพ 15
<p>
<img width="605" alt="Screen Shot 2566-04-08 at 09 42 12" src="https://user-images.githubusercontent.com/3139846/230753693-c74d1efa-aa5c-45d3-b32f-63aa2e2a8c96.png">

ภาพที่ 15 <br>
<br>
<p>
ในภาพ 16 โปรแกรม cfdisk จะถามยืนยันความต้องการให้ตอบ "yes" ซึ่งเมื่อ write ข้อมูล partition ใหม่ลง disk เสร็จแล้ว โปรแกรมจะแสดงภาพดังภาพ 17 และให้เลือก "[ Quit ]" เพื่อออกจากโปรแกรมในภาพ 18
<p>
<img width="606" alt="Screen Shot 2566-04-08 at 09 42 45" src="https://user-images.githubusercontent.com/3139846/230753697-1df5cf51-fe97-4219-8987-470928686fea.png">

ภาพที่ 16 <br>
<br>
<p>
<img width="605" alt="Screen Shot 2566-04-08 at 09 43 16" src="https://user-images.githubusercontent.com/3139846/230753703-2ee1e051-186a-4004-8765-4eaf09183fa8.png">

ภาพที่ 17 <br>
<br>
<p>
<img width="603" alt="Screen Shot 2566-04-08 at 09 43 44" src="https://user-images.githubusercontent.com/3139846/230753707-71528384-6f82-42bc-ab81-bbc3fa190b81.png">

ภาพที่ 18 <br>
<br>
<p>

## 3.2 เพิ่มขนาดของ Physical Volume และ Volume Group ของ LVM 
<p>
หลังจากเพิ่มขนาด Disk Partition แล้ว เราต้องเพิ่มขนาดของ PV และ VG ของ LVM ตามก่อนที่จะเพิ่มขนาดของ LV เป็นอันดับถัดไป การเพิ่มขนาดของ PV /dev/sda3 จะส่งผลให้ VG ที่ใช้มันอยู่เปลี่ยนขนาดตามไปด้วย ดังภาพที่ 19
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 16 48 13" src="https://user-images.githubusercontent.com/3139846/230766047-8761ae66-d514-482b-8876-41b11f47ffcb.png"><br>
ภาพที่ 19 <br>
<p>
หลังจากที่ผู้อ่านเพิ่มขนาด partition แล้ว เมื่อผู้อ่านใช้คำสั่ง <b>$ lsblk -a </b> หน้าจอจะแสดงผลดังภาพ 20 ซึ่งขอให้สังเกตุว่า ถึงแท้ว่า /dev/sda3 จะมีขนาดเพิ่มขึ้นเป็น 68.3G ขนาดของ LVM partition "ubuntu--vg-ubuntu--lv" ก็ยังคงเป็น 8.3G อยู่
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 16 34 56" src="https://user-images.githubusercontent.com/3139846/230765578-66e74d45-3750-45ce-a19f-2040af4710f6.png"><br>
ภาพที่ 20 <br>
<p>
ผู้อ่านต้องใช้คำสั่ง <b>$ sudo pvresize /dev/sda3 </b>เพื่อเปลี่ยนขนาดของ PV /dev/sda3 ดังภาพที่ 21
<p>
<img width="694" alt="Screen Shot 2566-04-09 at 16 42 41" src="https://user-images.githubusercontent.com/3139846/230765861-16fd41fc-33c6-40a7-b5b4-67b0db850166.png"><br>
ภาพที่ 21 <br>
<p>
หลังจากนั้น เมื่อใช้คำสั่ง <b>$ sudo  pvdisplay </b> จะพบว่าขนาดของ PV ubuntu-vg เปลี่ยนไปเป็น 68.25G และเมื่อใช้คำสั่ง <b>$ sudo vgdisplay </b> จะเห็นว่าขนาดของ VG size คือ 68.25GiB แต่ พื้นที่ที่ถูกใช้งาน Alloc PE คือ 8.25GiB และมีพื้นที่ว่าง Free PE 60GiB ดังภาพ 22 
<p>
<img width="582" alt="Screen Shot 2566-04-09 at 22 00 39" src="https://user-images.githubusercontent.com/3139846/230780319-69c884f3-2dd7-4541-a57d-f511ccba2a20.png"><br>
ภาพที่ 22 <br>

### 3.3. ขยายขนาด LV ด้วยคำสั่ง lvextend

ถ้าผู้อ่านใช้คำสั่ง <b>$ sudo lvdisplay </b> จะได้ผลดังภาพ 23 ที่แสดงว่าพื้นที่ของ LV ยังคงเป็น 8.25GiB 
<p>
<img width="598" alt="Screen Shot 2566-04-09 at 22 16 22" src="https://user-images.githubusercontent.com/3139846/230781149-3c62cb95-9886-472f-bd5e-698b529883b5.png"><br>
ภาพที่ 23 <br>
<p>
ผู้อ่านต้องใช้คำสั่ง <b>$ sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv </b> เพื่อขยายพื้นที่ของ LV ให้ครอบคลุม 100% ของพื่นที่ว่างใน VG ดังภาพที่ 24
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 22 25 16" src="https://user-images.githubusercontent.com/3139846/230781624-99e0e295-62bc-459e-a018-a7af1720a32d.png"><br>
ภาพที่ 24 <br>
<p>
ผลของคำสั่งนี้ทำให้โครงสร้างของ LVM เปลี่ยนไปเป็นดังภาพที่ 25
<img width="600" alt="Screen Shot 2566-04-09 at 22 31 54" src="https://user-images.githubusercontent.com/3139846/230782006-5dee0371-7860-45b2-b688-29730176a406.png"><br>
ภาพที่ 25 <br>
<p>
และเมื่อใช้คำสั่ง <b>$ sudo lvdisplay </b> จะเห็นว่าขนาดของ LV "ubuntu-lv" เปลี่ยนไปเป็น LV size 68.25GiB ดังภาพที่ 26
<p>
<img width="599" alt="Screen Shot 2566-04-09 at 22 36 26" src="https://user-images.githubusercontent.com/3139846/230782195-9292d93f-eb51-44a0-8787-c651bee544f0.png"><br>
ภาพที่ 26 <br>

### 3.4. ขยายขนาดของ File System ด้วยคำสั่ง resize2fs

ถึงแม้ว่าขนาดของ LV จะเปลี่ยนไป แต่ถ้าผู้อ่านใช้คำสั่ง <b>$ df -h </b> เพื่อดูสถานะ free disk space ของ File System ที่ถูกติดตั้งบนทุก Block Device ดังภาพที่ 27 ผู้อ่านจะเห็นว่าขนาดของ /dev/mapper/ubuntu--vg-ubuntu--lv ยังเหมือนเดิมคือ 8.1G 
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 22 47 25" src="https://user-images.githubusercontent.com/3139846/230782740-e3489d4c-18a1-49d9-8cf1-8c59bd563edc.png"><br>
ภาพที่ 27 <br>
<p>

ในอันดับถัดไป ผู้อ่านต้องขยายขนาดของ ext4 File System ที่ติดตั้งบน ubuntu-lv ให้เพิ่มขึ้นตามขนาดของ LV ด้วยคำสั่ง <b>$ sudo resize2fs /dev/mapper/ubuntu--vg-ubuntu--lv </b> ดังภาพที่ 28
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 22 49 36" src="https://user-images.githubusercontent.com/3139846/230782856-49aa5a79-9426-404f-b0a5-9bc538006718.png"><br>
ภาพที่ 28 <br>
<p>
ซึ่งจะส่งผลให้โครงสร้างของ LVM เปลี่ยนไปเป็นดังภาพที่ 29 
<p>
<img width="600" alt="Screen Shot 2566-04-09 at 22 51 23" src="https://user-images.githubusercontent.com/3139846/230782939-6b9b9176-b269-4808-bdec-9370e246739d.png"><br>
ภาพที่ 29 <br>
<p>
ผู้อ่านสามารถตรวจสอบขนาดของ File System /dev/mapper/ubuntu--vg-ubuntu--lv ใหม่ด้วยคำสั่ง <b>$ df -h </b> ดังภาพที่ 30 ซึ่งจะเห็นว่าขนาดของมันเปลี่ยนไปเป็น 68G ตามที่ต้องการ
<p>
<img width="688" alt="Screen Shot 2566-04-09 at 22 53 37" src="https://user-images.githubusercontent.com/3139846/230783039-fe7a564a-9ab8-45b3-b4da-340bb38e9988.png"><br>
ภาพที่ 30 <br>

### 3.5. สรุป

บทความนี้มีวัตถุประสงค์ที่จะสร้างความเข้าใจเกี่ยวกับ LVM เบื้องต้น และแก้ปัญหาในกรณีที่ผู้อ่านติดตั้ง Ubuntu server แบบใช้ LVM และต้องการขยายพื้นที่การใช้งาน อย่างไรก็ตาม ประโยชน์ของ LVM นั้นมีอีกหลายประการ เช่น การสร้างและจัดการ LV และ VG เพื่อรองรับการใช้งานของผู้ใช้หลายคนที่ใช้งานเครื่อง Ubuntu server ร่วมกัน และการทำ Volume Snapshot เป็นต้น ซึ่งผู้อ่านสามารถศึกษาเพิ่มเติ่มต่อไป

## อ้างอิง

[1] https://linuxconfig.org/linux-lvm-logical-volume-manager
<br>
[2] https://help.ubuntu.com/community/DiskSpace