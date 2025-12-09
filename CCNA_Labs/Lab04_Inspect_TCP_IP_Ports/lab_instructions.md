Inspecting TCP/IP Applications and Ports on Cisco Router



This lab demonstrates how application-layer services such as NTP, HTTP/HTTPS, Telnet, and SSH open ports on a Cisco router. You will enable these services, inspect the listening ports, establish a Telnet session, and verify how port states change.





📌 Objectives



Enable common TCP/IP services on Router R1



Verify active and listening ports



Observe how Telnet creates an established connection



Disable a service and confirm port closure



📂 Topology



R1 (Cisco Router)



PC1 (Used to Telnet into R1)



🛠️ Step 1: Enable Services on R1



Enter global configuration mode:



R1> enable

R1# configure terminal





Enable the following services:



R1(config)# ntp server 10.0.0.10

R1(config)# ip http server

R1(config)# ip http secure-server





Purpose of commands:



ntp server → Synchronizes router clock



ip http server → Enables HTTP GUI access



ip http secure-server → Enables secure HTTPS access



🛠️ Step 2: Inspect Open Ports



Use the command:



R1# show control-plane host open-ports





Expected open ports:



Protocol	Port	Service

TCP	22	SSH

TCP	23	Telnet

TCP	80	HTTP

TCP	443	HTTPS

UDP	123	NTP



All ports appear in LISTEN state.



🛠️ Step 3: Telnet from PC1 to R1



From PC1, select the Telnet option and connect to R1.



When the session is active, check ports again:



R1# show control-plane host open-ports





You will see a new line:



tcp \*:23   10.0.0.10:<random\_port>   ESTABLISHED





This shows an active Telnet connection from PC1.



🛠️ Step 4: Close the Telnet Session



On PC1:



R1> exit





Check ports again:



R1# show control-plane host open-ports





The ESTABLISHED Telnet entry disappears, and the port returns to LISTEN state.



🛠️ Step 5: Disable NTP



Disable the NTP service:



R1(config)# no ntp





Verify port status:



R1# show control-plane host open-ports





UDP port 123 (NTP) will no longer appear.



✅ Summary



In this lab, you learned:



How enabling services opens TCP/UDP ports



How to verify port states using Cisco IOS



How established Telnet sessions appear



How disabling a service removes its listening port



This exercise helps build a strong understanding of how routers handle application-layer services and their corresponding ports.Inspecting TCP/IP Applications and Ports on Cisco Router



This lab demonstrates how application-layer services such as NTP, HTTP/HTTPS, Telnet, and SSH open ports on a Cisco router. You will enable these services, inspect the listening ports, establish a Telnet session, and verify how port states change.



📌 Objectives



Enable common TCP/IP services on Router R1



Verify active and listening ports



Observe how Telnet creates an established connection



Disable a service and confirm port closure



📂 Topology



R1 (Cisco Router)



PC1 (Used to Telnet into R1)



🛠️ Step 1: Enable Services on R1



Enter global configuration mode:



R1> enable

R1# configure terminal





Enable the following services:



R1(config)# ntp server 10.0.0.10

R1(config)# ip http server

R1(config)# ip http secure-server





Purpose of commands:



ntp server → Synchronizes router clock



ip http server → Enables HTTP GUI access



ip http secure-server → Enables secure HTTPS access



🛠️ Step 2: Inspect Open Ports



Use the command:



R1# show control-plane host open-ports





Expected open ports:



Protocol	Port	Service

TCP	22	SSH

TCP	23	Telnet

TCP	80	HTTP

TCP	443	HTTPS

UDP	123	NTP



All ports appear in LISTEN state.



🛠️ Step 3: Telnet from PC1 to R1



From PC1, select the Telnet option and connect to R1.



When the session is active, check ports again:



R1# show control-plane host open-ports





You will see a new line:



tcp \*:23   10.0.0.10:<random\_port>   ESTABLISHED





This shows an active Telnet connection from PC1.



🛠️ Step 4: Close the Telnet Session



On PC1:



R1> exit





Check ports again:



R1# show control-plane host open-ports





The ESTABLISHED Telnet entry disappears, and the port returns to LISTEN state.



🛠️ Step 5: Disable NTP



Disable the NTP service:



R1(config)# no ntp





Verify port status:



R1# show control-plane host open-ports





UDP port 123 (NTP) will no longer appear.



✅ Summary



In this lab, you learned:



How enabling services opens TCP/UDP ports



How to verify port states using Cisco IOS



How established Telnet sessions appear



How disabling a service removes its listening port



This exercise helps build a strong understanding of how routers handle application-layer services and their corresponding ports.





Author : Ameesh Mhatre

