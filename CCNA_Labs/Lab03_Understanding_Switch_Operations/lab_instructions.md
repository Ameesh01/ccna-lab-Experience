🧠 MAC Learning, Telnet \& Connectivity Lab – CCNA

🎯 Objective



Practice MAC address learning, remote switch access, and end-to-end connectivity across a multi-device topology.



🖧 Task 1: MAC Address Learning



Commands used:



show mac address-table on SW1/SW2



show arp on R1



Purpose: Verify how switches dynamically learn MAC addresses and how the router resolves IP-to-MAC.



🔐 Task 2: Telnet Access to SW2 from R1



Steps performed:



Assigned management IP on SW2 (VLAN 1).



Configured VTY lines with password.



Used telnet <SW2-IP> from Router R1.



Purpose: Enable remote switch administration from the router.



🌐 Task 3: End-to-End Connectivity (PC1 → PC3)



Configuration:



Set default gateway on SW2



Verified connectivity using:



ping 20.0.0.10



telnet 20.0.0.10



Purpose: Test full L2 and L3 connectivity between PCs across switches and router.







Author: Ameesh Mhatre



