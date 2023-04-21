# การใช้เปิดเครื่อง Dell R720 server (เก่า) ด้วย DRAC

เมื่อ login แล้วทำดังนี้
<pre>
/admin1-> cd system1
/admin1/system1
/admin1/system1-> show
/admin1/system1
	properties
		ElementName = 
		EnabledState = 3 (Disabled)
		HealthState = 5 (OK)
		OperationalStatus[0] = 2 (OK)
		RequestedState = 0 (Unknown)
		powerstate = 13 (Off - Hard Graceful)
	associations
		systemcomponent : 
			GroupComponent = /admin1
			PartComponent = /admin1/system1
...
	targets
		capabilities1
		capacities1
		consoles1
		logs1
		sensors1
		settings1
		sp1
	verbs
		cd
		show
		help
		version
		start
		stop
		reset
		set
/admin1/system1->
</pre>
เปิดเครื่องด้วยคำสั่ง 
<pre>
/admin1/system1-> start
/admin1/system1 started at Mon Apr 11 16:46:01 2022

/admin1/system1-> 
</pre>
เช็คสถานะ 
<pre>
/admin1/system1-> 
/admin1/system1-> show
/admin1/system1
	properties
		ElementName = 
		EnabledState = 2 (Enabled)
		HealthState = 5 (OK)
		OperationalStatus[0] = 2 (OK)
		RequestedState = 0 (Unknown)
		powerstate = 2 (On)
	associations
		systemcomponent : 
...
</pre>
ต้องรอสักครู่ ให้เครื่อง boot แล้วลอง login เข้าผ่าน OS ดู
<p>
อาจใช้คำสั่ง
<pre>
/admin1/system1-> racadm serveraction powerup
Server is already powered ON.
/admin1/system1-> 
</pre>
น่าจะเห็นอะไรแบบนี้ครับ 
<p>
จบครับ เครื่องเปิดแล้ว ให้ปิดโดยใช้ OS ก็แล้วกัน
<p>
<b>Ref:</b>
<a href="https://www.dell.com/community/PowerEdge-Hardware-General/How-to-initiate-a-machine-soft-reset-from-the-DRAC-cli/td-p/5127338">PowerEdge Hardware General: How to initiate a machine soft reset from the DRAC cli?<>
