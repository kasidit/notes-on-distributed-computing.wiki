# การเพิ่ม Physical Network ในระบบ OpenStack Neutron แบบที่ใช้ Openvswitch Networks

สมมุติว่าผู้อ่านมีระบบโอเพ่นแตกติดตั้งอยู่แล้ว และเดิมมี Physical Provider Network ชื่อ provider1 อยู่ และต้องการเพิ่ม Physical Network ใหม่ชื่อ provider2 เข้าสู่ระบบ ผู้อ่านต้องศึกษาคู่มือการเพิ่มที่ https://docs.openstack.org/ocata/networking-guide/deploy-ovs-provider.html ทำดังต่อไปนี้ 
<p>
<b>บน controller:</b> <br>
<p>
เพิ่ม ml2_conf.ini ดังนี้
<pre>
...
[ml2_type_flat]
flat_networks = provider,provider2
...
[ml2_type_vlan]
network_vlan_ranges = provider,provider2
...
</pre>
หลังจากนั้น ผู้อ่านต้อง populate database ด้วยคำสั่ง 
<pre>
# su -s /bin/sh -c "neutron-db-manage --config-file /etc/neutron/neutron.conf \
  --config-file /etc/neutron/plugins/ml2/ml2_conf.ini upgrade head" neutron
</pre>
<p>
ให้ restart neutron service 
<pre>
$ sudo service neutron-server restart
</pre>
<p>
<b> network และ compute:</b> <br>
<p>
กำหนดค่า configuration ให้ network interface จริงที่เชือมต่อกับ physical network ใหม่ สมมุติว่าคือ ens7 ให้เพิ่ม /etc/network/interfaces ไฟล์ดังนี้
<pre>
...
auto ens7
iface ens7 inet manual
        up ip link set dev $IFACE up
        down ip link set dev $IFACE down
</pre>
<p>
ต้องเพิ่มคาต่อไปนี้ในไฟล์ openvswitch_agent.ini
<p>
<pre>
...
[ovs]
...
bridge_mappings = provider:br-provider,provider2:br-provider2
...
</pre>
restart openvswitch 
<pre>
$ sudo service openvswitch-switch restart
$ sudo service neutron-openvswitch-agent restart
</pre>
<p>
เพิ่ม ovs bridge ชื่อ br-provider2 และต่อ ens7 เข้ากับมัน
<p>
<pre>
$ sudo ovs-vsctl add-br br-provider2
$ sudo ovs-vsctl add-port br-provider2 ens7 
</pre>
restart ทุก services



