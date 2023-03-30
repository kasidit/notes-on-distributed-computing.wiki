# การป้อนคำสั่ง QEMU monitor ให้กับ QEMU-KVM hypervisor ทางไกล โดยใช้ HMP และ QMP

ในกรณีที่ผู้อ่านต้องการออกคำสั่งของ QEMU monitor จากเครื่อง host ที่ VM ประมวลผล หรือจากเครื่องอื่นผ่านระบบเครือข่าย ผู้อ่านสามารถออกคำสั่งโดยใช้กระบวนการ HMP หรือ QMP 
<ul>
<li>กระบวนการ Human Machine Protocol (HMP) คือการออกคำสั่งของ QEMU monitor ซึ่งเป็นคำสั่งภาษาอังกฤษ เช่น "quit" "stop" "cont" ที่คนอ่านเข้าใจ
<li>กระบวนการ QEMU Machine Protocol (QMP) หมายถึง การออกคำสั่งโดยซอฟต์แวร์ ที่ส่งคำสั่งมายัง QEMU-KVM hypervisor ในรูปแบบ JSON format
<li>
</ul>
ปกติแล้ว เวลาที่ผู้อ่านต้องการออกคำสั่ง QEMU monitor ผูอ่านจะต้องใช้ VNC console และกด Ctrl Alt 2 เพื่อเปลี่ยนหน้าจอเข้าสู่ QEMU monitor console แต่ในกรณีที่ผู้อ่านอยากเปลี่ยนการออกคำสั่งมาเป็นแบบที่สั่งจากเครื่อง host คอมพิวเตอร์หรือเครื่องคอมพิวเตอร์อื่นผ่านระบบเครือข่ายมายัง QEMU-KVM ผู้อ่านสามารถกำหนดให้ QEMU-KVM ยกเลิกการรับคำสั่งจาก QEMU monitor console แล้วเปลี่ยนมารอรับคำสั่งจากไคลเอ็นท์ซอฟต์แวร์ที่ จะส่งมาให้ผ่าน UNIX Domain Socket หรือ TCP protocol ได้ ดังที่จะกล่าวถึงต่อไปนี้

##  1. UNIX Domain Socket

ในกรณีที่ผู่อ่านต้องการออกคำสั่งจาก<b>เครื่องโฮส ไปยัง QRMU-KVM เท่านั้น</b> ผู้อ่านสามารถกำหนดให้ไฮเปอร์ไวเซอร์ QEMU-KVM รอรับคำสั่ง QEMU monitor (HMP) ทาง UNIX Domain Socket ซึ่งเป็นไฟล์ที่เป็นตัวแทนการสื่อสารระหว่างโปรเซส Client และ Server ที่อยู่ภายในเครื่อง host เดียวกัน 
<p>
ผู้อ่านต้องใส่ option "- monitor" ต่อไปนี้ในคำสั่งเรียก QEMU-KVM 
<pre>
sudo qemu-system-x86_64 ... \
... \
   -monitor unix:/tmp/vm1mon.sock,server,nowait \
...    
</pre>
QEMU-KVM จะเปิดไฟล์แบบ Unix Domain Socket ที่ path name ชื่อ /tmp/vm1mon.sovk เพื่อรอรับคำสั่ง QEMU monitor จาดไคลเอ็นท์
<p>
สำหรับโปรแกรมไคลเอ็นท์ที่จะใช้ติดต่อ ผู้อ่านต้องติดตั้ง socat utility แลั้วเรียกใช้มันทาง Commnad line บนเครื่อง host ดังนี้
<p>
<pre>
$ <b>socat - unix-connect:/tmp/vm1mon.sock</b>
QEMU 2.5.0 monitor - type 'help' for more information
(qemu) help
help
....
(qemu) Ctrl C
$
</pre>
ซึ่งหมายความว่า โปรแกรม socat จะอ่านข้อความจาก Standard Input (แทนด้วยสัญลักษณ์ "-") แล้วสร้าง UNIX domain socket connection กับ server (ซึ่งก็คือโปรแกรม QEMU-KVM ไฮเปอร์ไวเซอร์) และส่งข้อความไปให้ server เมื่อออกคำสั่งแล้วผู้อ่านจะเข้าสู่ QEMU monitor และออกคำสั่งได้ตามปกติ ในภาพจะแสดงผลของการออกคำสั่ง "help" ซึ่งเมื่อแสดงผลลัพธ์แล้ว QEMU minitor จะขึ้น prompt (qemu) เพื่อรอรับคำสั่งถัดไป ถ้าผู้อ่านไม่ต้องการออกคำสั่งแล้วให้กด Ctrl C การเชื่อมต่อก็จะจบ และผู้อ่านจะกลับมาที่ Shell 
<p>
จากตัวอย่างข้างต้น ขอให้สังเกตุว่าหลังจากที่ออกคำสั่งแล้วโปรแกรม socat จะ echo "help" ออกมาที่หน้าจอด้วย ถ้าผู้อ่านต้องการกำจัดข้อความ echo และกำหนด socat รองรับการกดคีย์ tab และปุ่ม Arrow ผู้อ่านสามารถใช้คำสั่งดังนี้
<p>
<pre>
$ sudo socat <b>-,echo=0,icanon=0</b> unix-connect:/tmp/vm1mon.sock
QEMU 2.5.0 monitor - type 'help' for more information
(qemu) help
....
(qemu) 
</pre>
โดยที่ข้อความ "echo=0" หมายถึงไม่ให้แสดงข้อความ echo และ "icanon=0" คือการรองรับ tab และ arrow key 
<p>
ในกรณีที่ผู้อ่านต้องการออกคำสั่ง QMP ผู้อ่านสามารถรอรับคำสั่งทาง UNIX Domain Socket และใช้ Socat utility เช่นเดียวกัน (เนื่องจากรูปแบบคำสั่งแบบ QMP นั้นต่างจาก HMP มาก ผู้เขียนจะไม่อธิบายในรายละเอียด แต่ผู้อ่านสามารถหาข้อมูลเพิ่มเติมเกี่ยวกับรูปแบบคำสั่ง QMP ได้ที่ https://wiki.qemu.org/Documentation/QMP) เมื่อรัน QEMU-KVM ผู้อ่านต้องกำหนด option ดังนี้ 
<p>
<pre>
$ sudo qemu-system-x86_64 ... \
... \
   -qmp unix:/tmp/vm1qmp.sock,server,nowait \
...    
</pre>
และผู้อ่านสามารถใช้ socat เพื่อเชื่อมต่อและออกคำสั่งดังตัวอย่างต่อไปนี้ 
<p>
<pre>
$ echo '{ "execute": "qmp_capabilities" }{ "execute": "stop" }' | sudo socat - unix-connect:/tmp/vm1qmp.sock
{"QMP": {"version": {"qemu": {"micro": 0, "minor": 5, "major": 2}, "package": " (Debian 1:2.5+dfsg-5ubuntu10.51)"}, "capabilities": []}}
{"return": {}}
{"timestamp": {"seconds": 1680179588, "microseconds": 162914}, "event": "STOP"}
{"return": {}}
$ 
</pre>
ตัวอย่างนี้คือการใช้คำสั่ง "stop" เพื่อ pause VM ผู้อ่านสามารถ resume การประมวลผลของ VM ได้ด้วยคำสั่ง "cont" ดังนี้
<p>
<pre>
$ echo '{ "execute": "qmp_capabilities" }{ "execute": "cont" }'  | sudo socat - unix-connect:/tmp/vm1qmp.sock
{"QMP": {"version": {"qemu": {"micro": 0, "minor": 5, "major": 2}, "package": " (Debian 1:2.5+dfsg-5ubuntu10.51)"}, "capabilities": []}}
{"return": {}}
{"timestamp": {"seconds": 1680179769, "microseconds": 248203}, "event": "RESUME"}
{"return": {}}
$
</pre>

## 2. TCP Protocol

ในกรณีที่ผู้อ่านต้องการให้ QEMU-KVM รอรับคำสั่ง HMP หรือ QMP protocol ผ่าน TCP connection ซึ่งจะทำให้ผู้อ่านสามารถออกคำสั่งจาก <b>Client ไปยัง Server ผ่านระบบเครือข่ายได้</b> ผู้อ่านสามารถกำหนดค่า command line option ของ QEMU-KVM ดังนี้
<ul>
<li>รับการเชื่อมต่อไคลเอ็นท์โปรเซสที่รันอยู่บนเครื่อง host เดียวกันกับ QEMU-KVM เท่านั้น โดยที่ QEMU-KVM จะ listen รอรับ connection ของ HMP QRMU Monitor ที่พอร์ต 4441 และ listen รอรับ connection request สำหรับการออกคำสั่ง QMP ที่พอร์ต 4442
<p>
<pre>
sudo qemu-system-x86_64 ... \
... \
   -monitor tcp:localhost:4441,server,nowait \
   -qmp tcp:localhost:4442,server,nowait \
...    
</pre>
คำสั่งที่ฝั่งไคลเอ็นท์จะใช้ออกคำสั่ง QEMU Monitor ก็คือ 
<p>
<pre>
$ $ nc localhost 4441
QEMU 2.5.0 monitor - type 'help' for more information
(qemu) 

(qemu) stop
stop
(qemu) ^C
</pre>
ผู้อ่านสามารถใช้ Ctrl C เพื่อออกจาก Monitor
<li>รับการเชื่อมต่อจากไคลเอ็นที่จะติอต่อผ่านระบบเครือข่ายมาทาง IP 192.168.0.44 ของเครื่อง host 
<p>
<pre>
sudo qemu-system-x86_64 ... \
... \
   -monitor tcp:192.168.0.44:4441,server,nowait \
   -qmp tcp:192.168.0.44:4442,server,nowait \
...    
</pre>
ผู้ใช้สามารถใช้ nc เหมือนกรณีก่อนหน้า แต่เปลี่ยน localhost ให้เป็น 192.168.0.44 
<li>รับการเชื่อมต่อจากไคลเอ็นที่จะติอต่อผ่านระบบเครือข่ายมายัง IP อะไรก็ได้ของเครื่อง host 
<p>
<pre>
sudo qemu-system-x86_64 ... \
... \
   -monitor tcp:0.0.0.0:4441,server,nowait \
   -qmp tcp:0.0.0.0:4442,server,nowait \
...    
</pre>
ผู้ใช้สามารถใช้ nc เหมือนกรณีก่อนหน้า แต่เปลี่ยน localhost ให้เป็น IP ใด IP หนึ่งของเครื่อง host
</ul>
