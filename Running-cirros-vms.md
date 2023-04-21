# การรันวีเอ็มโดยใช้ Cirros Linux (Linux ขนาดเล็ก) เป็นเกสต์โอเอส

ในกรณีที่ผู้อ่านต้องการสร้างวีเอ็มที่มีขนาดเล็กและรันระบบลินุกกซ์เป็นเกสต์โอเอส ผู้อ่านสามารถใช้เกสต์โอเอสอิมเมจ Cirros ซึ่งเป็น Minimal Linux Distribution (อ้างอิง https://github.com/cirros-dev/cirros) ซึ่งมี list ของอิมเมจอยู่ที่ https://download.cirros-cloud.net/ สมมุติว่าผู้อ่านต้องการดาวน์โหลด เวอร์ชั่น 0.6.1 ผู้อ่านสามารถดาวน์โหลดอิมเมจที่มีฟอร์แมตแบบ QCOW2 มาที่เครื่องโฮสต์ได้ด้วยคำสั่ง wget และใช้คำสั่ง qemu-img info เพื่อดูข้อมู metadata ของอิมเมจนั้น
<p>
<pre>
$ cd $HOME/images
$ wget https://download.cirros-cloud.net/0.6.1/cirros-0.6.1-x86_64-disk.img
...
$ $ qemu-img info cirros-0.6.1-x86_64-disk.img
image: cirros-0.6.1-x86_64-disk.img
file format: qcow2
virtual size: 112 MiB (117440512 bytes)
disk size: 20.2 MiB
cluster_size: 65536
Format specific information:
    compat: 1.1
    lazy refcounts: false
    refcount bits: 16
    corrupt: false
$
</pre>
<p>
หลังจากนั้นผู้อ่านอาจใช้อิมเมจนี้เพื่อรันวีเอ็มโดยตรง หรือจะสร้าง overlay image ก่อนก็ได้ ในตัวอย่างที่ผู้เขียนจะแสดงต่อไป ผู้เขียนจะสร้าง overlay image ดังนี้
<p>
<pre>
$ qemu-img create -f qcow2 cirros-69.ovl -F qcow2 -b cirros-0.6.1-x86_64-disk.img 30G
Formatting 'cirros-69.ovl', fmt=qcow2 size=32212254720 backing_file=cirros-0.6.1-x86_64-disk.img backing_fmt=qcow2 cluster_size=65536 lazy_refcounts=off refcount_bits=16
$ 
$ ls -l 
...
-rw-rw-r-- 1 kasidit kasidit   21233664 Nov 22 21:42 cirros-0.6.1-x86_64-disk.img
-rw-r--r-- 1 kasidit kasidit     197088 Apr 21 10:47 cirros-69.ovl
...
$ 
</pre>
<p>
ในอันดับถัดไป ผู้เขียนจะสร้างสคริปต์เพื่อรัน Cirros เป็น เกสต์โอเอส โดยกำหนดให้วีเอ็มมีซีพียูคอร์ 1 คอร์ และใช้หน่วยความจำ 64MB ซึ่งผู้เขียนจะเขียนนสคริปต์ และรันวีเอ็มจากสคริปต์ ดังนี้ 
<p>
<pre>
$ cd $HOME/scripts
$ nano vm-cirros.sh
$ cat vm-cirros.sh
#!/bin/bash
<b>numsmp="1" 
memsize="64M" </b>
imgloc=${HOME}/images
imgfile="cirros-69.ovl"
exeloc="/usr/bin"
#
sudo ${exeloc}/qemu-system-x86_64 \
     -enable-kvm -smp ${numsmp} \
     -m ${memsize} \
     -drive file=${imgloc}/${imgfile},format=qcow2 \
     -boot c \
     -vnc :69 \
     -netdev type=tap,script=${HOME}/etc/qemu-ifup,downscript=${HOME}/etc/qemu-ifdown,id=hostnet10 \
     -device virtio-net-pci,romfile=,netdev=hostnet10,mac=00:43:50:69:01:69 \
     -rtc base=localtime,clock=vm &
$
<b>$ ./vm-cirros.sh </b>
$
</pre>