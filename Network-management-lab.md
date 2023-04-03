tech journal link: 

[tec journal lab 02 network managment .docx](https://github.com/antsap01/sys-265/files/10530110/tec.journal.lab.02.network.managment.docx)
Anthony Saporito 
SYS-265 
Term 2: 


Tech Journal Network Management lab 


First step is to configure SNMP on fw01. Do this by going to the pfsense homepage from wks01. From here go to services and click SNMP.  
Configure SNMP to these settings. 

![image](https://user-images.githubusercontent.com/113813026/229391776-fc9db511-b550-4fb4-9d3a-114bee0a13e9.png)


Once this is done launch up nmon01. Enter nmtui into the command prompt to start network configurations. 
IP: 10.0.5.11/ 24, DNS: 10.0.5.5., Default gateway: 10.0.5.2, Domain: anthony.local, hostname: nmon01-anthony

![image](https://user-images.githubusercontent.com/113813026/229391810-c3ec02f7-ff34-4ceb-ae37-ad0b4d3cc198.png)

 
After this is done, create a user and join it to the wheel group. 

adduser username, passwd username, usermod -aG wheel username

After a named user is created, go to the ssh config file and disable root login through ssh. vi /etc/ssh/sshd_config and find PermitRootLogin: Yes and change it to No 
 
![image](https://user-images.githubusercontent.com/113813026/229391824-30110775-38e3-472b-92da-d39e4e832a86.png)


There was a problem with pinging the mgmt01 and wks01, so to fix that I went into the firewall rules and enabled the ICMPv4 inbound and outbound rules. 

 
![image](https://user-images.githubusercontent.com/113813026/229391846-05cb048d-4736-4f84-a471-1c11bf81a5aa.png)

 

Downloaded net-snmp-utils packets onto nmon01-anthony and onto web01-anthony 

On web01, we changed the configuration file of snmp to these settings that are shown in the screenshot below 

 
![image](https://user-images.githubusercontent.com/113813026/229391872-79748bd1-3d97-471f-807d-3681eacf1f12.png)



. 
Installed snmp service onto ad01 as well as installed the SNMP tools Remote administration Feature onto mgmt01. 


Inorder to enable the computer management feature that was just installed, we need to change a firewall rule on ad01. This is done by invoking powershell on ad01 from mgmt01 and typing the command Set-NetFirewallRule -DisplayGroup “Remote Event Log Management” -Enabled True. 
 
![image](https://user-images.githubusercontent.com/113813026/229391904-39ce9089-eb76-49ea-a66a-a3456c99dc91.png)


From, go into computer management and go into SNMP services, go into the security tab and add the community string as well as the host name of network management server(nmon01-anthony) 

 
![image](https://user-images.githubusercontent.com/113813026/229391916-53ccc7b0-37c5-4e5d-94b7-d58c1daa4941.png)















