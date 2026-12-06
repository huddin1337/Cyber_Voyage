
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
   | 1. sdadad <br> 2. hsdhhajda | <img width="741" height="296" alt="image" src="https://github.com/user-attachments/assets/ea74e26f-e76e-46b8-90ed-22c00f76fd89" />|

   </td></tr> </table>





---
```






























```
---

# GNS3 Labs


### Networking Concepts - Part One
* **Objective:** Summarize the core networking concepts covered in Part One.
* **Key Notes / Configurations:**

  <img width="804" height="663" alt="{FF9E592B-0ED5-4E2D-BF4A-5789DFF34E5F}" src="https://github.com/user-attachments/assets/cf9fa73b-cc55-4223-9dae-2c4d3ed45084" />
<img width="656" height="217" alt="{853F1888-8BF2-49C0-BDAB-30A06608A827}" src="https://github.com/user-attachments/assets/b7a3b4e1-63e1-45d7-a41d-35e3616512ee" />


I will be configuring the connection between NYEdge 1 and NYEdge 2. In the terminal, I configure the router's hostname. Then viewed the router's interfaces. We can see that the switches have Ethernet ports as well as serial ports.







### Networking Concepts - Part Two

* **Objective:** Summarize the core networking concepts covered in Part Two.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```


### IP Addressing and Virtualization Concepts

* **Objective:** Detail IPv4/IPv6 addressing schemes and virtualization fundamentals.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Switching Fundamentals - Part One

* **Objective:** Outline Layer 2 switching behavior, MAC address tables, and frame forwarding.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Switching Fundamentals - Part Two

* **Objective:** Document switch port configurations, duplex/speed settings, and troubleshooting.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Configuring VLANs - Part One

* **Objective:** Define VLAN creation, access port assignment, and verification commands.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Configuring VLANs - Part Two

* **Objective:** Detail 802.1Q trunking, native VLANs, and inter-VLAN routing configurations.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Static and Dynamic Routing Principles

* **Objective:** Compare static routes, administrative distance, and dynamic routing behavior.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Configure OSPFv2

* **Objective:** Document single-area OSPFv2 setup, router IDs, and neighbor adjacency verification.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### FHRP Configuration and Verification

* **Objective:** Outline First Hop Redundancy Protocol (HSRP) active/standby gateway configurations.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Static NAT Configuration

* **Objective:** Detail inside/outside NAT interfaces and static one-to-one address translations.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### NTP Configuration

* **Objective:** Record Network Time Protocol server/client synchronization and clock verification.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### DHCP Concepts, Configuration and Verification

* **Objective:** Document DHCP address pools, excluded addresses, and relay agent setups.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Network Traffic Management Using SNMP

* **Objective:** Outline SNMP versions, community strings/credentials, and MIB monitoring.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Configuring Syslog for Switching and Routing

* **Objective:** Detail Syslog server targeting, severity levels, and timestamp logging.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Remote Management Techniques

* **Objective:** Document secure SSH configuration, VTY line restrictions, and local authentication.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Using File Transfer Protocols on Routers

* **Objective:** Record IOS image and configuration backups/restores using TFTP, FTP, or SCP.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Network Management Tools

* **Objective:** Summarize CDP, LLDP, and CLI diagnostic utilities used for network discovery.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Applying Security Protocols

* **Objective:** Detail AAA frameworks, password encryption, and device hardening practices.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### QoS for Routing Configuration Using PHB

* **Objective:** Outline Quality of Service classification, marking, and Per-Hop Behavior policies.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Security Mitigation Techniques

* **Objective:** Document Layer 2 security features including Port Security, DHCP Snooping, and DAI.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Wireless Architecture and Application

* **Objective:** Summarize WLAN topologies, WLC management, CAPWAP tunnels, and RF fundamentals.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here

```



### Rapid PVST+ Spanning Tree Protocol Lab

* **Objective:** Detail root bridge election, port roles/states, PortFast, and BPDU Guard configurations.
* **Key Notes / Configurations:**
```text
! Add your notes or commands here
```

