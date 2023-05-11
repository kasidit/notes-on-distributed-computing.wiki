# การใช้ระบบโอเพนสแตกดพื่อสร้าง วีเอ็ม อินสแตนซ์ 

ในสมุดจดนี้ ผู้เขียนจะแสดงการใช้งานระบบโอเพ่นสแตก เพื่อสร้างวีเอ็มอินสแตนซ์ (vm instance) ซึ่งประกอบไปด้วยขั้นตอนต่อไปนี้

## 1. ล็อกอินเข้าใช้งานระบบ และ

<img width="364" alt="Screen Shot 2566-05-11 at 11 26 40" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/09a2bbcb-12dd-4406-bddd-4e67dc77f5d1">

<img width="485" alt="Screen Shot 2566-05-11 at 11 28 05" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/0c8f93ec-6bc0-4204-aa9a-96f456ac91cc">

<img width="522" alt="Screen Shot 2566-05-11 at 11 30 39" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/e92536d7-68e2-48ec-ad6e-ba5fad241808">


<img width="1230" alt="Screen Shot 2566-05-11 at 11 32 01" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/77d56eb7-6ae4-4176-a875-7334af2439ca">

## 2. สำรวจปริมาณทรัพยากรที่ใช้งานได้

<img width="1194" alt="Screen Shot 2566-05-11 at 11 34 51" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/837edf6e-d449-474a-9fe3-e86c3ee74f03">


## 2. สร้าง security groups เพื่อเปิด ports สำหรับ ssh และ ICMP (ping)

<img width="222" alt="Screen Shot 2566-05-11 at 11 37 41" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/882c6dfa-10ad-44f1-a8d8-7e7df619b14b">

<img width="1231" alt="Screen Shot 2566-05-11 at 11 38 36" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/c9893547-16ed-429f-b815-39b421619bb2">

<img width="739" alt="Screen Shot 2566-05-11 at 11 40 11" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/736cf24d-bc30-4c8f-9da9-955f09853de1">

<img width="1001" alt="Screen Shot 2566-05-11 at 11 41 23" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/f58c3ffe-2285-46c0-ae1e-63a6cbd66619">

<img width="744" alt="Screen Shot 2566-05-11 at 11 42 23" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/fdc15696-999b-4f0f-a156-6a9eb4601f0b">

<img width="744" alt="Screen Shot 2566-05-11 at 11 43 13" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/f8c3ef4f-0cd4-4322-ad42-abd74d72b267">

<img width="743" alt="Screen Shot 2566-05-11 at 11 43 51" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/6d92cafe-8214-4fa2-83dc-c2a0c5c97d5f">


<img width="1005" alt="Screen Shot 2566-05-11 at 11 44 34" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/13078bf2-ab32-43a5-8476-d969ac0c435d">


<img width="743" alt="Screen Shot 2566-05-11 at 11 45 19" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/ae785d41-a31a-41e6-a77e-9af74ebdb5f3">

<img width="1002" alt="Screen Shot 2566-05-11 at 12 55 10" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/8199d837-4a94-49c1-959f-4095ce988d38">

<img width="1220" alt="Screen Shot 2566-05-11 at 12 56 02" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/b851f941-b7e4-40a5-9e15-3e9b0eed5aa0">


## 3. สำรวจโทโพโลยีของระบบเครือข่าย (Network Topology) ก่อนรันวีเอ็มอินสแตนซ์

<img width="522" alt="Screen Shot 2566-05-11 at 12 57 40" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/bb1713fc-584c-471e-b28f-867388e08f8b">

<img width="1230" alt="Screen Shot 2566-05-11 at 12 58 30" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/37de5531-8870-46c3-bf69-e44d6712b529">

<img width="686" alt="Screen Shot 2566-05-11 at 13 00 12" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/bb1c4879-e7c9-4d03-8b73-673dc33868cf">

<img width="1027" alt="Screen Shot 2566-05-11 at 13 00 52" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/e8c4f673-097f-48ac-a41b-82cd481cca99">

<img width="710" alt="Screen Shot 2566-05-11 at 13 01 39" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/0c22c388-3a92-4f72-af7e-4d75201b0caf">

## 3. กำหนดค่า parameters สำหรับรันวีเอ็มอินสแตนซ์ และรันวีเอ็ม

<img width="1232" alt="Screen Shot 2566-05-11 at 13 03 26" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/6d78f34e-e76a-4e37-aa53-e6ea461b4d78">

<img width="967" alt="Screen Shot 2566-05-11 at 13 04 49" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/08027f53-ebd8-4c19-8912-6366436d9768">

<img width="969" alt="Screen Shot 2566-05-11 at 13 06 02" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/e4ec6a08-f7d6-4ccf-a1f0-f09f14db580f">

<img width="968" alt="Screen Shot 2566-05-11 at 13 07 03" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/1fb99fe1-aad7-46d4-ba37-e0f9057238c7">

<img width="713" alt="Screen Shot 2566-05-11 at 13 09 08" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/84ccf479-2aff-4a8e-baa6-25e6902b67f7">

<img width="722" alt="Screen Shot 2566-05-11 at 13 09 49" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/9b3aafd6-c4dd-4718-b43a-ba67ed827a95">

<img width="723" alt="Screen Shot 2566-05-11 at 13 11 31" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/1c1bb57c-fed2-4260-9024-aaa74e342158">

<img width="715" alt="Screen Shot 2566-05-11 at 13 12 21" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/c59d5ff4-c428-4bc2-b5b2-f4034c984dac">

<img width="710" alt="Screen Shot 2566-05-11 at 13 13 29" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/b8640d37-e9ec-49d4-af66-9c93faffa32a">


<img width="967" alt="Screen Shot 2566-05-11 at 13 14 08" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/451fa9d0-f31f-48d8-82e0-38607ca8d885">

<img width="969" alt="Screen Shot 2566-05-11 at 13 15 01" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/d635b121-74e4-40c0-bdf0-238f6f8aaf81">

<img width="969" alt="Screen Shot 2566-05-11 at 13 15 44" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/39c6c068-040d-4253-9a17-d33ed8e6102f">

<img width="970" alt="Screen Shot 2566-05-11 at 13 16 06" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/e62e3980-28df-45af-96ea-c13c844979b3">

<img width="968" alt="Screen Shot 2566-05-11 at 13 16 34" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/08ed0be0-ff3a-462e-a922-27081e8bc230">

<img width="967" alt="Screen Shot 2566-05-11 at 13 17 09" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/c15ab165-ba87-4406-8c28-5789ff8c83ff">

<pre>
#cloud-config
password: vasabilab
chpasswd: { expire: False }
ssh_pwauth: True
</pre>

<img width="970" alt="Screen Shot 2566-05-11 at 13 20 01" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/1515c74d-84b9-4733-865e-9cbd2d55265b">

<img width="1231" alt="Screen Shot 2566-05-11 at 13 22 02" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/7f7cae09-87f3-495e-bc30-886c5d2fe584">





## 4. สำรวจระบบเครือข่ายหลังรันวีเอ็มอินสแตนซ์

<img width="432" alt="Screen Shot 2566-05-11 at 13 24 51" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/4119f1f7-e4f1-4d1c-be76-12b2622f82e8">

## 4. การเข้าใช้งานวีเอ็มอินสแตนซ์ 

### 4.1 เข้าผ่าน ssh client (recommended)

<pre>
On Client computer: 
$ ssh ubuntu@172.16.152.240
...
</pre>

### 4.2 เข้าผ่าน  VNC console ของเว็บบราวเซอร์

<img width="982" alt="Screen Shot 2566-05-11 at 13 22 59" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/4baf073c-7114-41bf-82b2-76adcd0c7836">

<img width="1224" alt="Screen Shot 2566-05-11 at 13 23 40" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/2ec14889-8207-47a4-930d-65b3ca853c83">

<img width="1222" alt="Screen Shot 2566-05-11 at 13 24 15" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/4a0535c4-e54a-4690-b2be-b458c2c2c937">


## 5. การปิดและเปิดเครื่องวีเอ็มอินสแตนซ์ 

<img width="987" alt="Screen Shot 2566-05-11 at 13 35 28" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/9f0ecd83-61b3-4603-8f40-0fdec390f516">

<img width="739" alt="Screen Shot 2566-05-11 at 13 36 19" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/dd9d2ba2-05b1-4ee0-96a1-a0fe5ba46e46">

<img width="997" alt="Screen Shot 2566-05-11 at 13 37 00" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/2ebcf031-7813-42ee-85cf-19f6588a1641">

<img width="1006" alt="Screen Shot 2566-05-11 at 13 37 44" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/3ff71aee-c572-4e28-972d-151c5610a007">

<img width="741" alt="Screen Shot 2566-05-11 at 13 38 08" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/d4bd8cd5-ceb5-495a-9070-5a6087e07bae">

<img width="1011" alt="Screen Shot 2566-05-11 at 13 38 51" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/090c156f-d013-46f3-97bf-624f5c720b86">

## 6. การทำลายเครื่องวีเอ็มอินสแตนซ์

<img width="1011" alt="Screen Shot 2566-05-11 at 13 39 25" src="https://github.com/kasidit/notes-on-distributed-computing/assets/3139846/794223c8-cf3c-4df1-abe1-704385b20dee">


