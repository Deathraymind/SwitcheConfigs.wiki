**Documentation: Configuring Cisco Interfaces**

**1. Listing All Interfaces:**

To view all interfaces, you need to access the enable terminal. Follow these steps:

a. Access the enable terminal:
```
enable
```

b. Enter the following command to display a brief summary of IP interfaces:
```
show ip interface brief
```

**2. Configuring Trunk Ports:**

Trunk ports are essential for connecting switches, access points (APs), or routers to switches. Follow these steps to configure trunk ports on a Cisco device:

a. Access the enable terminal:
```
enable
```

b. Enter configuration mode:
```
configure terminal
```

c. Configure the desired interface as a trunk port. For instance, if configuring GigabitEthernet0/0:
```
interface gigabitethernet0/0
switchport trunk encapsulation dot1q
switchport mode trunk
```

**3. Configuring Single Interface with Specific VLAN:**

To assign a specific VLAN to a single interface, use the following steps:

a. Access the enable terminal:
```
enable
```

b. Enter configuration mode:
```
configure terminal
```

c. Configure the interface as an access port and assign the desired VLAN. For example, if configuring GigabitEthernet0/1 for VLAN 10:
```
interface gigabitethernet0/1
switchport mode access
switchport access vlan 10
```

If you wish to assign multiple VLANs to the same interface, use the following syntax:
```
switchport access vlan 10 20 30
```

These commands will configure the interface to operate in access mode and assign the specified VLAN(s) accordingly.

Remember to save your configuration changes using the appropriate command (e.g., `write memory` or `copy running-config startup-config`) to ensure they persist across device reboots.