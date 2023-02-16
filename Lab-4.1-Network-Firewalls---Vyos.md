<!DOCTYPE html>
<html>
<head>
	<title>VyOS Firewall Zones and Rules</title>
	<style>
		body {
			font-family: Arial, sans-serif;
			background-color: #f2f2f2;
		}
		h1 {
			text-align: center;
			color: #1a1a1a;
		}
		h2 {
			color: #666666;
		}
		p {
			color: #333333;
			font-size: 16px;
			line-height: 1.5;
			margin-bottom: 16px;
		}
		.code {
			font-family: Consolas, monospace;
			background-color: #f9f9f9;
			padding: 16px;
			margin-bottom: 16px;
			border: 1px solid #cccccc;
		}
		.note {
			color: #999999;
			font-size: 14px;
			margin-bottom: 16px;
		}
	</style>
</head>
<body>
	<h1>VyOS Firewall Zones and Rules</h1>
less
Copy code
<h2>Firewall Zones Creation</h2>
<p>In VyOS, you can create firewall zones to group network interfaces and apply policies to them. Here's how to create a firewall zone:</p>
<div class="code">
	<p># Enter configuration mode</p>
	<p>configure</p>
	<p># Create a new zone</p>
	<p>set firewall zone name ZONE-NAME</p>
	<p># Add interfaces to the zone</p>
	<p>set interfaces ethernet eth0 firewall in ZONE-NAME</p>
	<p>set interfaces ethernet eth1 firewall in ZONE-NAME</p>
	<p># Set the default policy for the zone</p>
	<p>set firewall name ZONE-NAME default-action allow</p>
	<p># Commit the changes</p>
	<p>commit</p>
</div>
<p class="note">Note: Replace ZONE-NAME with the name you want to give the firewall zone, and eth0 and eth1 with the network interfaces you want to add to the zone.</p>

<h2>Firewall Rule Creation</h2>
<p>You can create firewall rules to allow or deny traffic based on various criteria, such as source and destination IP addresses, port numbers, and protocols. Here's how to create a firewall rule:</p>
<div class="code">
	<p># Enter configuration mode</p>
	<p>configure</p>
	<p># Create a new firewall rule</p>
	<p>set firewall name RULE-NAME rule 10</p>
	<p># Set the action (allow or deny)</p>
	<p>set action allow</p>
	<p># Set the source and destination addresses and ports</p>
	<p>set source address 192.168.0.0/24</p>
	<p>set destination address 10.0.0.0/24</p>
	<p>set destination port 80</p>
	<p># Set the protocol</p>
	<p>set protocol tcp</p>
	<p># Commit the changes</p>
	<p>commit</p>
</div>
<p class="note">Note: Replace RULE-NAME with the name you want to give