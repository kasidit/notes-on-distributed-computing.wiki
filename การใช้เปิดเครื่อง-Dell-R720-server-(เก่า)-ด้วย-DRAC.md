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
จบครับ เครื่องเปิดแล้ว ให้ปิดโดยใช้ OS ก็แล้วกัน