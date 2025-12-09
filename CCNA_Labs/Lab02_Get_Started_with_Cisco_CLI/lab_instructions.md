\# 🧠 CCNA Basic Router Commands - Lab



\## 🎯 Objective

Practice essential Cisco router commands for configuration, security, and connectivity.



---



\## ⚙️ Basic Setup

1\. `show ip interface brief` – Check interface status.  

2\. `show version` – View IOS and system info.  

3\. `clock set 05:00:25 19 Sep 2024` – Set system time.  

4\. `hostname R1` – Name the router.  

5\. `show running-config` – View current config.



---



\## 🖧 Interface Configuration

1\. `interface e0/0`  

&nbsp;  `ip address 192.168.1.1 255.255.255.0`  

&nbsp;  `description Connected to Switch`  

&nbsp;  `no shutdown`  

2\. `int e0/1`  

&nbsp;  `ip address 10.0.0.1 255.255.255.252`  

&nbsp;  `no shutdown`  

3\. `do ping 8.8.8.8` – Test connectivity.  

4\. `do sh ip route` – Verify routing.



---



\## 🔐 Security Setup

1\. `line con 0`  

&nbsp;  `password cisco`  

&nbsp;  `login`  

&nbsp;  `exec-timeout 1 0`  

2\. `line vty 0 4`  

&nbsp;  `password kisko`  

&nbsp;  `login`  

&nbsp;  `transport input all`  

3\. `enable secret sunny` – Set encrypted privilege password.  

4\. `service password-encryption` – Encrypt all passwords.



---



\## 💾 Save Configuration

`do copy running-config startup-config` – Save settings permanently.



---



\## ✅ Verification

\- Interfaces are \*\*up/up\*\*  

\- Passwords are \*\*encrypted\*\*  

\- Ping to other devices \*\*successful\*\*



---



\*\*Author:\*\* Ameesh Mhatre  

\*\*File:\*\* `CCNA\_Basic\_Router\_Lab.md`



