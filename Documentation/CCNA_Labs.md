
---
# Cisco Packet Tracer Lab 

## Day 29 HSrp Configuration
<img width="776" height="585" alt="{2FF46B09-3B18-4005-B340-DDF5D4CDA076}" src="https://github.com/user-attachments/assets/d2911f03-c007-42fc-9a57-b5bb57594c9e" />


The first step is to ping the external server from PC1 and PC2, then identify what is the default gateway configured as?

1. Initializing the ping from PC1. The first packet being sent is an ARP request. It will make its way through switch 3 and flood out of the ports that are open, leading to switch 1.
2. The ARP request will then flood out of S1's open interfaces, interacting with all network devices directly connected to SW1.
> [!NOTE]
> If a switch receives an ARP request, it'll flood it out of all available ports, unlike a router. This is not the case.
3. PC1 only receive a response from Router 1, as the IP address 8.8.8.8 is not on its broadcast domain, meaning now it has to send it to its default gateway R1 @ 10.0.1.253.
4. R1 then takes that traffic and sends it to the next hop.
5. Next, I followed up with the same step and pinged the same IP address using PC2, and observed the same traffic flow as its counterpart, PC1.
6. I can see that PC2 also has the same default gateway of R1 @ 10.0.1.253.
</br>

<p>
   <img src="https://github.com/user-attachments/assets/18d6ab8c-4b4c-42f0-ad30-436a5d1c59ea" width="482" height="244" hspace="5" alt="alt text"/>

 <img src="https://github.com/user-attachments/assets/4230465e-8be1-429f-a826-0a1175c97f75" width="482" height="244" hspace="5" alt="alt text"/>
</p>

Now I will configure HSRP v2 on R1 and R2. 
1. inter g0/0 — Selects GigabitEthernet 0/0, R1's LAN interface connected to the 10.0.1.0/24 network.
2. standby ver 2 — Enables HSRP version 2 on the interface.
3. standby 1 ip 10.0.1.254 — Assigns R1 to HSRP group 1 with 10.0.1.254 as the virtual default gateway IP.
4. standby 1 prio 200 — Raises R1's priority to 200 (above the default 100) so it wins the Active router election over R2.
5. standby 1 preempt — Allows R1 to reclaim the Active gateway role from R2 whenever R1 recovers from an outage.

---

## Day 32 IPV6 Configuration
<img width="1451" height="845" alt="{13788918-32ED-4FE1-9C4A-FBC98633CAA0}" src="https://github.com/user-attachments/assets/7816abea-8755-4c21-badd-b27c6f4a2ee7" />

<table>
  <tr> 
     <th>Use EUI-64 to configure IPv6 addresses on G0/1 of R1/R2
      *Before configuring the addresses, calculate the EUI-64 interface ID that will be generated on each interface. 
     </th>
   </tr>
   
   <tr>
   <td>
      
   | Steps | Img | 
   |--|--|
   | To use EUI64, we'll take the <br> MAC address that we obtained <br> from the interface G0/1. <br> 1. split mac in half <br> 2. add "FFFE" in the middle <br> 3. change the 7th bit inverted <br> 4. add network prefix | <img width="472" height="274" alt="{D6441263-BDB0-4591-B2EB-ECCCEA338003}" src="https://github.com/user-attachments/assets/7c139774-debd-45d4-8a7e-20f854297d0a" />|

   |sub 1 | sub2 |
   
   </td></tr> </table>

![Uploading {D6441263-BDB0-4591-B2EB-ECCCEA338003}.png…]()





---


