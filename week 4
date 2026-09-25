
In week 4 I was focused on Building the Initial Environment with the  Main goal: Build your simulated business network.

Tasks

-Install virtualization platform.
-Deploy firewall/router.
-Create VLANs.
-Deploy Windows systems.
-Deploy Linux system(s).
-Configure servers.
-Configure DNS/DHCP.
-Create users/groups.
-Establish initial network connectivity.

I made sure to do things in steps so that I would remain on task and not get lost in what I was doing. The steps are as follows:

  1. Ubuntu Client Installation

An Ubuntu 24.04.2 LTS virtual machine was created in VMware Workstation to represent a workstation located in the Users security zone.

Ubuntu was installed to the VM's virtual disk using the standard installation process. After installation, the installation media was removed and the VM was rebooted into the installed operating system.

The Ubuntu VM was configured with a VMware virtual network adapter connected to the custom:

Cyber_Lab

network.

The primary Ubuntu Ethernet interface was identified with:

ip link

The interface was:

ens33

Initially, the interface did not have a usable IPv4 address for the planned VLAN 20 network.

  2. VLAN 20 Interface Creation

Because the design uses VLAN segmentation, the Ubuntu workstation needed to transmit traffic tagged for VLAN ID 20.

An initial attempt to create the NetworkManager connection failed because of incorrect nmcli syntax.

The working command was:

sudo nmcli connection add type vlan con-name VLAN-20-USERS ifname ens33.20 dev ens33 id 20

This created:

Connection name: VLAN-20-USERS
Parent interface: ens33
VLAN interface: ens33.20
VLAN ID: 20

The connection was then configured to obtain its IPv4 configuration automatically through DHCP:

sudo nmcli connection modify VLAN-20-USERS ipv4.method auto ipv6.method disabled

The VLAN connection was activated with:

sudo nmcli connection up VLAN-20-USERS

  3. Initial DHCP Failure

The first activation attempts failed with an error similar to:

IP configuration could not be reserved
(no available address, timeout, etc.)

This indicated that the VLAN interface had been created, but the workstation was not successfully receiving a DHCP lease.

Rather than immediately changing the VLAN configuration, packet captures were used to determine where communication was failing.

  4. Packet Capture and VLAN Verification

On Ubuntu, VLAN traffic was inspected with tcpdump.

The captures showed DHCP requests leaving the workstation as 802.1Q-tagged VLAN 20 traffic.

The packets included:

ethertype 802.1Q (0x8100)
vlan 20
0.0.0.0.68 > 255.255.255.255.67
BOOTP/DHCP Request

This established that Ubuntu was correctly generating VLAN 20 traffic.

A corresponding packet capture was then performed from the OPNsense console:

tcpdump -eni em1 vlan 20

OPNsense also observed packets containing:

ethertype 802.1Q
vlan 20
BOOTP/DHCP Request

This was an important troubleshooting result because it demonstrated that the path:

Ubuntu
   ↓
ens33
   ↓
802.1Q VLAN 20
   ↓
VMware Cyber_Lab
   ↓
OPNsense

was functioning.

Therefore, the problem was narrowed from a possible VMware/VLAN-tagging problem to the DHCP configuration on OPNsense.

  5. OPNsense VLAN Configuration Verification

The OPNsense VLAN 20 interface was inspected from the console.

The VLAN interface showed:

em1_vlan20

with:

VLAN ID: 20
Parent interface: em1
IPv4 address: 10.10.20.1
Subnet mask: /24

This matched the Week 3 network architecture.

The current OPNsense interface architecture now includes:

WAN           External network
LAN           10.10.10.1/24
OPT1/VLAN20   10.10.20.1/24
OPT2/VLAN30   10.10.30.1/24
OPT3/VLAN40   10.10.40.1/24

These correspond to the planned Management, Users, Servers, and Security networks.

  6. DHCP Configuration

OPNsense's Dnsmasq DNS & DHCP service was configured to provide addressing to the VLAN 20 user network.

The DHCP pool created for OPT1/VLAN 20 was:

Start address: 10.10.20.100
End address:   10.10.20.200

The resulting DHCP scope was therefore:

10.10.20.100 – 10.10.20.200

After the DHCP configuration was applied, the Ubuntu VLAN connection was restarted:

sudo nmcli connection down VLAN-20-USERS
sudo nmcli connection up VLAN-20-USERS

This time NetworkManager reported:

Connection successfully activated

  7. Successful DHCP Lease

The VLAN interface was checked using:

ip addr show ens33.20

Ubuntu successfully received:

10.10.20.114/24

The interface appeared as:

ens33.20@ens33

This confirmed successful DHCP communication across VLAN 20.

The address was also within the expected DHCP range:

10.10.20.100 – 10.10.20.200

Therefore:

DHCP Validation: PASS

  8. Routing Verification

The workstation routing table was inspected using:

ip route

Ubuntu showed the expected default route:

default via 10.10.20.1 dev ens33.20

and the connected VLAN 20 network:

10.10.20.0/24 dev ens33.20

This confirmed that OPNsense at:

10.10.20.1

was correctly being assigned as the workstation's default gateway.

  9. Firewall Troubleshooting

Despite receiving a valid DHCP configuration, the initial test:

ping -c 4 10.10.20.1

resulted in:

4 packets transmitted
0 received
100% packet loss

At this point, DHCP and VLAN tagging were known to work, so attention shifted to OPNsense's firewall policy.

Inspection of Firewall → Rules showed that the default LAN interface had pass rules, but VLAN 20/OPT1 did not yet have an equivalent rule permitting ordinary client traffic.

A temporary troubleshooting rule was created for OPT1:

Action:      Pass
Interface:   OPT1
IP Version:  IPv4
Protocol:    Any
Source:      OPT1 network
Destination: Any

The purpose of this rule was to establish a known-good connectivity baseline. It is not intended to remain the final production security policy.

Initially the rule was saved but connectivity still failed. The OPNsense interface showed:

After changing settings, please remember to apply them.

The firewall changes were then applied.

This provided another useful troubleshooting lesson: saving a firewall configuration change does not necessarily mean that the active ruleset has already been updated.

  10. Final Connectivity Testing

After applying the temporary firewall rule, three levels of connectivity were tested.

The VLAN 20 gateway test succeeded:

ping -c 4 10.10.20.1

This demonstrated successful local VLAN communication between the Ubuntu workstation and OPNsense.

External IP connectivity was then tested:

ping -c 4 1.1.1.1

Result:

4 packets transmitted
4 received
0% packet loss

This demonstrated successful routing/NAT through OPNsense.

Finally, DNS and Internet connectivity were tested:

ping -c 4 google.com

google.com successfully resolved to an IPv4 address and returned:

4 packets transmitted
4 received
0% packet loss

This demonstrated that DNS resolution and Internet connectivity were functioning.

Validation Results
Test	Result	Status
Ubuntu installation	Ubuntu 24.04.2 installed	PASS
VMware network	Connected to Cyber_Lab	PASS
VLAN interface	ens33.20 created	PASS
VLAN tagging	802.1Q VLAN 20 observed	PASS
VMware → OPNsense VLAN transport	VLAN 20 observed at OPNsense	PASS
VLAN gateway	10.10.20.1/24	PASS
DHCP scope	.100–.200	PASS
DHCP client address	10.10.20.114/24	PASS
Default route	Via 10.10.20.1	PASS
Gateway connectivity	Successful	PASS
External IPv4 connectivity	1.1.1.1 successful	PASS
DNS resolution	google.com resolved	PASS
Internet connectivity	Successful	PASS
Overall result

VLAN 20 – Users successfully passed initial implementation and connectivity validation.

I did run into some issues so I took the following steps

Problem
   │
   ├── Ubuntu initially had no usable IPv4 configuration
   │
   ├── First nmcli VLAN command contained incorrect syntax
   │
   ├── VLAN interface created successfully
   │
   ├── DHCP still timed out
   │
   ├── tcpdump performed on Ubuntu
   │       └── Confirmed 802.1Q VLAN 20 DHCP requests
   │
   ├── tcpdump performed on OPNsense
   │       └── Confirmed OPNsense received VLAN 20 packets
   │
   ├── OPNsense VLAN interface checked
   │       └── Confirmed 10.10.20.1/24
   │
   ├── DHCP configuration corrected/applied
   │       └── Ubuntu received 10.10.20.114
   │
   ├── Gateway ping failed
   │
   ├── OPNsense firewall rules inspected
   │       └── No VLAN 20 pass rule
   │
   ├── Temporary OPT1 pass rule created
   │
   ├── Rule initially saved but not applied
   │
   ├── Firewall configuration applied
   │
   └── Gateway + Internet + DNS tests successful


Security Note / Remaining Work

The current rule:
OPT1 network → Any → PASS

The rule is deliberately permissive and exists to support initial build validation.

It should not represent the final security architecture.

After the remaining VLANs and hosts are operational, the temporary rule will be replaced with the security policy designed during Week 3. The intended final policy includes restrictions such as:

Users → Internet          ALLOW required traffic
Users → AD/DNS            ALLOW required services
Users → File Server       ALLOW required services
Users → Management VLAN   DENY
Users → Security VLAN     DENY
Users → Server VLAN       RESTRICT
Unsolicited WAN → Users   DENY

This provides a future comparison between the initial functional baseline and the hardened security baseline.
