## 1. Project Overview and Objectives

Averon Group is a fictional multinational organization used as the basis for a proposed enterprise IT infrastructure lab.

The lab is intended to simulate the IT environment of a multi-site organization, with a headquarters (HQ) and a regional office connected through a secure network.

The proposed environment will explore how enterprise IT infrastructure is designed, integrated, secured, monitored and maintained.

### Initial Environment

The initial design covers:

- One headquarters and one remote office.
    
- Secure communication between both locations.
    
- Separate employee, server and IT management networks at HQ.
    
- Centralized identity and access management.
    
- Shared file services.
    
- Infrastructure and security monitoring.
    
- Backup and disaster recovery planning.
    

### Project Objectives

The main objective is to develop a practical understanding of enterprise infrastructure design and the relationships between its different components.

The lab focuses on networking, firewalls, Windows Server, Active Directory, Linux infrastructure, security monitoring, infrastructure monitoring, backup and disaster recovery.

**Current status:** The project is at the system design stage. No infrastructure has been implemented. The proposed architecture remains open to technical review and improvement before implementation begins.

## 2. Virtualization Environment

The lab will run on VMware Workstation installed on the Windows host. All network devices, servers and client machines will operate as virtual machines (VMs).

### 2.1 Virtual Machines

| Virtual Machine               | Purpose                                                                           |
| ----------------------------- | --------------------------------------------------------------------------------- |
| HQ OPNsense                   | Headquarters firewall and router                                                  |
| Remote OPNsense               | Remote office firewall and router                                                 |
| Ubuntu ISP Router             | Simulates connectivity between the two offices                                    |
| Ubuntu Open vSwitch (OVS)     | Provides Layer 2 switching and VLAN tagging at HQ                                 |
| Windows Server 2025 VMs       | Provide Active Directory and DNS through `DC01`, alongside a separate file server |
| Wazuh Virtual Appliance (OVA) | Security monitoring                                                               |
| Ubuntu Zabbix Server          | Infrastructure monitoring and dashboards                                          |
| Windows Client VM             | Used for employee testing and reused as `ADM-WS01` for administrative tasks       |

The existing Windows client VM will serve both employee and administrator roles. Its single network adapter will be connected to the appropriate VMware network for each test, avoiding the need for an additional workstation VM.

### 2.2 VMware Virtual Networks

The lab uses seven VMware virtual networks:

|VMware Network|Purpose|
|---|---|
|`WAN-HQ`|Connects the HQ OPNsense WAN interface to the simulated ISP|
|`WAN-REMOTE`|Connects the remote OPNsense WAN interface to the simulated ISP|
|`HQ-LAN`|Carries the tagged VLAN trunk between HQ OVS and HQ OPNsense|
|`REMOTE-LAN`|Connects the remote OPNsense firewall to remote employee clients|
|`HQ-V10`|Connects employee VMs to the OVS VLAN 10 access port|
|`HQ-V20`|Connects server VMs to the OVS VLAN 20 access port|
|`HQ-V30`|Connects administrator and monitoring VMs to the OVS VLAN 30 access port|

The ISP router has two network interfaces, one connected to each WAN network.

**Important:** `HQ-LAN` is the connection carrying tagged traffic between OVS and HQ OPNsense. It is not an additional unsegmented employee network.

### 2.3 VLAN Tagging and Switching

Open vSwitch on the Ubuntu VM handles all VLAN tagging at HQ. VMware provides the virtual network connections, while OVS determines which VLAN each connected device belongs to.

The arrangement works as follows:

- Each HQ VLAN connects to OVS through a dedicated access port.
    
- Devices connected to these access ports send ordinary untagged traffic. OVS assigns the appropriate VLAN tag.
    
- A separate trunk port carries tagged traffic for VLANs 10, 20 and 30 to HQ OPNsense through `HQ-LAN`.
    
- The OVS VM therefore requires four network interfaces: one for each access VLAN and one for the trunk.
    

The three access networks (`HQ-V10`, `HQ-V20` and `HQ-V30`) allow multiple VMs to share the same VLAN. OVS connects each VMware network to its corresponding access port.

The specific OVS port configuration is documented in Section 4.

### 2.4 Validation Before Deployment

The VMware Workstation trunk configuration must be tested before the rest of the network is built.

The initial test will connect one OVS trunk to one VLAN interface on HQ OPNsense and verify connectivity with a ping across VLAN 10.

A published VMware Workstation 17 lab guide describes using a LAN Segment for the trunk and enabling the promiscuous mode option for the relevant virtual network interface in the VM configuration file. This is a useful starting point, but it has not yet been independently validated in this lab.

Bridging the trunk to the physical host network adapter will not be used because some host network drivers may strip VLAN tags.
	
### 2.5 Build Order Consideration

VLAN 30 will not have general internet access. OVS packages must therefore be installed through a temporary VMware NAT adapter before network isolation is enforced.

Once installation is complete, the temporary adapter will be removed before network testing begins.

## 3. Network Addressing

The lab uses separate IP address ranges for the simulated WAN connections, headquarters networks and remote office network.

### 3.1 WAN Networks

The two offices connect through an Ubuntu router that simulates an Internet Service Provider (ISP).

The WAN interfaces use private addresses because the lab does not have public IP address space.

|Device|Interface|IP Address|
|---|---|---|
|ISP Router|HQ-facing|`192.168.100.1/24`|
|HQ OPNsense|WAN|`192.168.100.2/24`|
|ISP Router|Remote-facing|`192.168.200.1/24`|
|Remote OPNsense|WAN|`192.168.200.2/24`|

Default gateways:

- HQ OPNsense: `192.168.100.1`
    
- Remote OPNsense: `192.168.200.1`
    

The Ubuntu ISP router routes traffic between the two simulated WAN networks. It is not intended to act as a firewall.

**Lab configuration:** OPNsense blocks private networks on WAN interfaces by default. Since the simulated WAN networks use private addresses, this setting must be disabled on both OPNsense WAN interfaces.

In a real deployment using public WAN addresses, this protection would normally remain enabled.

### 3.2 Headquarters LAN and VLANs

The headquarters network is divided into three Virtual Local Area Networks (VLANs). Each VLAN has its own IP subnet and serves a different purpose.

|VLAN|Network|Purpose|
|---|---|---|
|10|`10.10.10.0/24`|Employee devices|
|20|`10.10.20.0/24`|Servers|
|30|`10.10.30.0/24`|IT management|

This separation keeps employee devices, business servers and administrative infrastructure in distinct networks. Communication between these networks is controlled by the HQ OPNsense firewall.

### 3.3 Remote Office LAN

The remote office initially uses one untagged employee network.

|Network|Purpose|
|---|---|
|`10.20.10.0/24`|Remote employee devices|

Additional remote VLANs are outside the initial scope. They may be considered as a future improvement if a VLAN-capable managed switch is introduced.

If remote VLANs are added later, the IPsec VPN traffic selectors on both OPNsense firewalls and the remote firewall rules must be updated to account for the additional networks.

### 3.4 Infrastructure Placement

Infrastructure components are assigned to networks according to their responsibilities.

- Active Directory, DNS and file services are placed in HQ VLAN 20.
    
- The IT administrator workstation is placed in HQ VLAN 30.
    
- Wazuh, Zabbix and other management tools are also placed in VLAN 30.
    
- Employee devices use VLAN 10 at HQ.
    
- Remote employees use the remote office LAN and access authorised HQ resources through the site-to-site VPN.
    

Ordinary employees must not have unrestricted access to the management network.

### 3.5 Address Assignment

Infrastructure devices use static addresses or DHCP reservations where fixed addressing is required. Employee workstations receive dynamic addresses.

| Device                           | Addressing Method  | Address                               |
| -------------------------------- | ------------------ | ------------------------------------- |
| OPNsense WAN and VLAN interfaces | Static             | Assigned gateway addresses            |
| `DC01`                           | Static             | `10.10.20.10`                         |
| OVS VM                           | Static             | `10.10.30.2`                          |
| Wazuh appliance                  | Static             | `10.10.30.10`                         |
| Zabbix server                    | Static             | `10.10.30.11`                         |
| File server                      | DHCP reservation   | `10.10.20.12`                         |
| `ADM-WS01`                       | Static             | `10.10.30.20`                         |
| Employee clients                 | Dynamic DHCP lease | Assigned from the client address pool |


Static addresses in this case are used for infrastructure that other systems depend on, such as domain services, monitoring servers and network gateways.

The file server uses a DHCP reservation so that it retains a consistent address without requiring a manually configured static address inside the server.

The Windows client VM is reused for both employee and administrator testing. It receives a dynamic address when connected to VLAN 10 and uses the static address `10.10.30.20` when operating as `ADM-WS01` on VLAN 30.

### 3.6 Address Allocation Within Each Subnet

The following address ranges provide a consistent allocation approach across the internal subnets.

|Address Range|Intended Use|
|---|---|
|`.1`|OPNsense gateway|
|`.2` to `.9`|Network infrastructure and static addresses|
|`.10` to `.99`|Servers and fixed management endpoints|
|`.100` to `.199`|Dynamic DHCP pool where employee clients exist|

The dynamic pool is used for HQ VLAN 10 and the remote employee network. Server and management networks use fixed addresses or reservations.

## 4. Switching and Network Security

Open vSwitch (OVS) handles Layer 2 switching at the headquarters. It connects devices to their assigned VLANs and controls how traffic moves between access ports and the trunk connection to OPNsense.

### 4.1 OVS Responsibilities

The OVS virtual machine provides:

- VLAN separation and IEEE 802.1Q tagging.
    
- Access and trunk port configuration.
    
- Restriction of unused ports.
    
- Restriction of permitted VLANs on trunk links.
    
- Layer 2 traffic filtering.
    
- DHCP and ARP protection through traffic filtering rules.
    

### 4.2 OVS Port Design

The following ports define how the headquarters networks connect to OVS.

|OVS Port|Connection|Port Type|VLAN|
|---|---|---|---|
|`p-v10`|`HQ-V10` employee network|Access|10|
|`p-v20`|`HQ-V20` server network|Access|20|
|`p-v30`|`HQ-V30` management network|Access|30|
|`p-trunk`|`HQ-LAN` to OPNsense-HQ NIC 2|Trunk|10, 20, 30|
|`mgmt`|OVS virtual machine's own management interface|Internal|30|

An access port belongs to one VLAN. Devices connected to it send untagged traffic, and OVS assigns the appropriate VLAN tag.

A trunk port carries traffic for multiple VLANs while retaining their tags. Only `p-trunk` is configured as a trunk, and it is restricted to VLANs 10, 20 and 30.

The internal `mgmt` port connects the OVS virtual machine's operating system to the switch itself. It uses VLAN 30 and the static address `10.10.30.2`, allowing administrators to manage OVS over Secure Shell (SSH).

### 4.3 Layer 2 Security Controls

The following controls are planned for the initial implementation.

**Port configuration**

- Every OVS port will be explicitly configured.
    
- Trunk traffic will be restricted to VLANs 10, 20 and 30.
    
- Unused network interfaces will not be configured as active switch ports.
    

By default, OVS ports can operate as trunks carrying all VLANs. Explicit port configuration prevents unintended VLAN access.

**DHCP protection**

DHCP protection will be implemented through OVS flow rules.

The switch will drop DHCP server replies, identified by UDP source port 67, when they arrive through access ports. This prevents devices connected to employee, server or management access ports from acting as unauthorised DHCP servers.

The expected legitimate DHCP responses come through the trunk connection from OPNsense.

**ARP protection**

ARP protection will also use OVS flow rules.

The initial rules will drop ARP replies arriving through access ports if they claim to represent any of the following addresses:

- HQ VLAN 10 gateway: `10.10.10.1`
    
- HQ VLAN 20 gateway: `10.10.20.1`
    
- HQ VLAN 30 gateway: `10.10.30.1`
    
- Domain controller (`DC01`): `10.10.20.10`
    

This provides a narrow form of protection against ARP spoofing. It is not a full implementation of Dynamic ARP Inspection.

Both DHCP and ARP controls must be tested during implementation. A rogue virtual machine will be used to demonstrate that unauthorised DHCP replies and protected ARP claims are blocked.

## 5. Routing and Firewall

OPNsense handles Layer 3 routing and firewall enforcement for both offices.

Two OPNsense virtual machines will be deployed:

- `OPNsense-HQ`
    
- `OPNsense-Remote`
    

### Interface assignments

|VM|NIC|Role|Address|
|---|---|---|---|
|OPNsense-HQ|1|WAN|`192.168.100.2/24`, gateway `192.168.100.1`|
|OPNsense-HQ|2|Trunk parent, no IP|VLAN 10: `10.10.10.1`, VLAN 20: `10.10.20.1`, VLAN 30: `10.10.30.1`|
|OPNsense-Remote|1|WAN|`192.168.200.2/24`, gateway `192.168.200.1`|
|OPNsense-Remote|2|LAN|`10.20.10.1/24`|

At HQ, NIC 2 receives tagged traffic from Open vSwitch. Three VLAN interfaces are created on this NIC, each acting as the gateway for its respective network.

### HQ OPNsense responsibilities

- Connect HQ to the simulated ISP.
    
- Provide gateway interfaces for HQ VLANs.
    
- Route traffic between authorised HQ networks.
    
- Enforce firewall policies between VLANs.
    
- Provide DHCP services for relevant HQ networks.
    
- Establish the site-to-site IPsec VPN.
    
- Control access between HQ and the remote office.
    

### Remote OPNsense responsibilities

- Connect the remote office to the simulated ISP.
    
- Provide routing and firewall enforcement for the remote LAN.
    
- Provide DHCP services for remote employees.
    
- Establish the site-to-site IPsec VPN.
    
- Control remote employee access to authorised HQ resources.
    

### Firewall policy objectives

The design aims to:

- Block unauthorised communication.
    
- Restrict employee access to management networks.
    
- Allow authorised IT administrators to manage infrastructure.
    
- Block unsolicited inbound Internet traffic.
    
- Apply appropriate restrictions to server communication.
    
- Permit only required traffic between the two offices.
    

The distinction is important:

- VLANs separate networks.
    
- Routing allows communication between networks.
    
- Firewall rules determine which communication is permitted.
    

### How firewall rules work

- Rules are evaluated on the interface where traffic enters the firewall, from top to bottom. The first matching rule applies. Unmatched traffic is blocked.
    
- Replies to permitted connections are allowed automatically. Rules therefore control which systems can initiate connections.
    
- Traffic between devices on the same VLAN does not pass through OPNsense. For example, communication between DC01 and the file server uses the Open vSwitch network. Windows Defender Firewall, managed through Group Policy, provides host-level control.
    
- Traffic crossing the site-to-site VPN is evaluated by both firewalls, allowing each office to enforce its own policies.
    
- The default allow-all rule on the remote LAN interface must be replaced with the designed restrictions.
    

### Port aliases

|Alias|Contents|
|---|---|
|`AD_PORTS`|TCP and UDP 53, 88, 389, 464. TCP 135, 445, 49152-65535. UDP 123|
|`ADMIN_PORTS`|TCP 22, 3389, 5986|
|`MON_PORTS`|TCP 10050 (Zabbix agent, passive checks)|
|`WAZUH_AGENT`|TCP 1514 and 1515 (Wazuh 4.x)|
|`PRIVATE_NETS`|`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`|

In the firewall rules, Internet means any destination outside `PRIVATE_NETS`.

LDAPS (636) and Global Catalog (3268) are excluded because the design does not require them across firewalls.

### Host aliases

| Alias           | Address or definition |
| --------------- | --------------------- |
| `ADM_WS01`      | `10.10.30.20`         |
| `DC01`          | `10.10.20.10`         |
| `FILE_SERVER`   | `10.10.20.12`         |
| `ZABBIX_SERVER` | `10.10.30.11`         |
| `FILE_SERVER`   | 10.10.20.12           |

The file server address has not yet been assigned. Its DHCP reservation must be recorded and added to the firewall alias before enabling the associated rule.

### Firewall rule tables

The rules below define which systems can initiate connections and which services they can access.

**HQ VLAN 10 (employees)**

|From to To|Ports|Action|
|---|---|---|
|VLAN 10 to DC01|`AD_PORTS`|Allow|
|VLAN 10 to file server|TCP 445|Allow|
|VLAN 10 to Wazuh manager (`10.10.30.10`)|`WAZUH_AGENT`|Allow|
|VLAN 10 to internet|TCP 80, 443|Allow|
|VLAN 10 to VLAN 30|any|Block, log|
|VLAN 10 to OPNsense itself|any|Block|

The Wazuh allow row must sit above the VLAN 30 block row.

**HQ VLAN 20 (servers)**

|From to To|Ports|Action|
|---|---|---|
|VLAN 20 to Wazuh manager|`WAZUH_AGENT`|Allow|
|DC01 (`10.10.20.10`) to Cloudflare DNS (`1.1.1.1`)|TCP and UDP 53|Allow|
|DC01 to OPNsense (`10.10.20.1`)|UDP 123|Allow|
|VLAN 20 to internet|TCP 80, 443|Allow|
|VLAN 20 to anything else|any|Block, log|

DC01 takes its time from the NTP service on OPNsense, and domain machines take theirs from DC01.

**HQ VLAN 30 (management)**

| From to To                                                                        | Ports                     | Action                                               |
| --------------------------------------------------------------------------------- | ------------------------- | ---------------------------------------------------- |
| `ADM_WS01` to DC01                                                                | `ADMIN_PORTS`, `AD_PORTS` | Allow                                                |
| `ADM_WS01` to `FILE_SERVER`                                                       | `ADMIN_PORTS`, TCP 445    | Allow                                                |
| `ZABBIX_SERVER` to DC01                                                           | `MON_PORTS`, TCP/UDP 53   | Allow                                                |
| `ZABBIX_SERVER` to `FILE_SERVER`                                                  | `MON_PORTS`               | Allow                                                |
| `ADM_WS01` to VLAN 10                                                             | TCP 3389                  | Allow                                                |
| `ZABBIX_SERVER` to VLAN 10                                                        | `MON_PORTS`               | Allow                                                |
| `ADM_WS01` to remote LAN                                                          | `ADMIN_PORTS`             | Allow                                                |
| `ZABBIX_SERVER` to remote LAN                                                     | `MON_PORTS`               | Allow                                                |
| `ADM_WS01` to remote OPNsense (`10.20.10.1`)                                      | TCP 443                   | Allow                                                |
| `ADM_WS01` to OPNsense                                                            | TCP 443, 22               | Allow                                                |
| `ZABBIX_SERVER` to OPNsense                                                       | `MON_PORTS`               | Allow                                                |
| Wazuh manager to approved update repositories (FQDN alias: `WAZUH_UPDATE_HOSTS`)  | TCP 443                   | Allow                                                |
| Zabbix server to approved update repositories (FQDN alias: `ZABBIX_UPDATE_HOSTS`) | TCP 80, 443               | Allow during installation and patching, then disable |
| `OVS` and `WAZUH_MGR` to DC01 (`10.10.20.10`)                                     | TCP/UDP 53                | Allow                                                |
| `OVS`, `ZABBIX_SERVER` and `WAZUH_MGR` to OPNsense (`10.10.30.1`)                 | UDP 123                   | Allow                                                |
| VLAN 30 to anything else                                                          | any                       | Block, log                                           |

VLAN 30 is restricted to management and infrastructure services. It has no general internet access. Administrators who need to download tools use a VLAN 10 workstation with their standard account.

The administrator workstation has access only to explicitly approved servers and services, not the entire server VLAN. Zabbix monitoring is similarly restricted to the required destinations.

Wazuh and Zabbix dashboards are hosted within VLAN 30. Access to these dashboards is controlled by the Linux host firewalls rather than OPNsense, since traffic within the same VLAN does not pass through the firewall.

OPNsense will provide Network Time Protocol (NTP) service on VLAN 30 for infrastructure time synchronisation.

The `WAZUH_UPDATE_HOSTS` and `ZABBIX_UPDATE_HOSTS` aliases will contain the required software repository hostnames. Their exact entries will be confirmed during implementation.


**HQ WAN**

| From to To                              | Ports                  | Action |
| --------------------------------------- | ---------------------- | ------ |
| `192.168.200.2` (remote firewall) to HQ | UDP 500, UDP 4500, ESP | Allow  |
| anything else                           | any                    | Block  |

**HQ IPsec interface (traffic arriving from the remote office)**

|From to To|Ports|Action|
|---|---|---|
|Remote LAN to DC01|`AD_PORTS`|Allow|
|Remote LAN to file server|TCP 445|Allow|
|Remote LAN to Wazuh manager|`WAZUH_AGENT`|Allow|
|Remote LAN to anything else|any|Block, log|

The last row keeps remote employees out of the rest of VLAN 30.

**Remote LAN interface (traffic leaving the remote office)**

|From to To|Ports|Action|
|---|---|---|
|Remote LAN to DC01|`AD_PORTS`|Allow|
|Remote LAN to file server|TCP 445|Allow|
|Remote LAN to Wazuh manager|`WAZUH_AGENT`|Allow|
|Remote LAN to internet|TCP 80, 443|Allow|
|Remote LAN to anything else|any|Block, log|

Remote internet access exits through the remote office's own WAN, not through the VPN.

**Remote WAN**

|From to To|Ports|Action|
|---|---|---|
|`192.168.100.2` (HQ firewall) to remote|UDP 500, UDP 4500, ESP|Allow|
|anything else|any|Block|

**Remote IPsec interface (traffic arriving from HQ)**

| From to To                                   | Ports         | Action     |
| -------------------------------------------- | ------------- | ---------- |
| `ADM_WS01` to remote LAN                     | `ADMIN_PORTS` | Allow      |
| `ZABBIX_SERVER` to remote LAN                | `MON_PORTS`   | Allow      |
| `ADM_WS01` to remote OPNsense (`10.20.10.1`) | TCP 443       | Allow      |
| anything else                                | any           | Block, log |

**Final Note**
Remove the default IPv4 and IPv6 allow-all LAN rules. Replace them with the explicit firewall policy listed above. Verify that no automatic anti-lockout rule grants unintended access to the firewall administration interface.


## 6. DHCP and DNS

OPNsense provides DHCP services for the networks, while Windows Server (DC01) provides central DNS for the corporate environment.

Active Directory depends on DNS for domain discovery and authentication. DHCP therefore distributes DC01's address as the DNS server to clients.

### DHCP allocation

|Network|DHCP configuration|DNS server|
|---|---|---|
|HQ VLAN 10|OPNsense-HQ, dynamic pool|DC01|
|HQ VLAN 20|OPNsense-HQ, file server reservation (`10.10.20.12`)|DC01|
|HQ VLAN 30|Static addresses|DC01|
|Remote LAN|OPNsense-Remote, local dynamic pool|DC01 over VPN|

The remote office provides DHCP locally, avoiding the need for DHCP relay across the VPN.

### DNS configuration

- DC01 handles internal DNS queries and forwards external queries to Cloudflare DNS (`1.1.1.1`).
    
- Only DC01 is permitted to query Cloudflare directly. Other corporate machines use DC01 for DNS.
    
- Remote clients reach DC01 through the site-to-site VPN. If the VPN is unavailable, they lose access to central DNS and normal domain services.
    

**Future improvement:** A second domain controller at the remote office would provide local DNS and domain services if the VPN connection fails.

## 6. DHCP and DNS

OPNsense provides DHCP services for the networks, while Windows Server (DC01) provides central DNS for the corporate environment.

Active Directory depends on DNS for domain discovery and authentication. DHCP therefore distributes DC01's address as the DNS server to clients.

### DHCP allocation

|Network|DHCP configuration|DNS server|
|---|---|---|
|HQ VLAN 10|OPNsense-HQ, dynamic pool|DC01|
|HQ VLAN 20|OPNsense-HQ, file server reservation (`10.10.20.12`)|DC01|
|HQ VLAN 30|Static addresses|DC01|
|Remote LAN|OPNsense-Remote, local dynamic pool|DC01 over VPN|

The remote office provides DHCP locally, avoiding the need for DHCP relay across the VPN.

### DNS configuration

- DC01 handles internal DNS queries and forwards external queries to Cloudflare DNS (`1.1.1.1`) as the primary resolver and Google Public DNS (`8.8.8.8`) as the backup.
    
- Only DC01 is permitted to query these external DNS resolvers directly. Other corporate machines use DC01 for DNS.
    
- Remote clients reach DC01 through the site-to-site VPN. If the VPN is unavailable, they lose access to central DNS and normal domain services.
    

**Future improvement:** A second domain controller at the remote office would provide local DNS and domain services if the VPN connection fails.


## 7. Site-to-site VPN

**Selected approach: IPsec with IKEv2**
### VPN configuration

|Setting|Design decision|
|---|---|
|VPN type|Site-to-site|
|Protocol|IPsec|
|Key management|Internet Key Exchange version 2 (IKEv2)|
|Authentication|Pre-Shared Key (PSK), random and long|
|IKE encryption and hash|AES-256, SHA-512|
|IKE Diffie-Hellman group|14 (2048-bit)|
|IKE lifetime|28,800 seconds|
|ESP encryption|AES-256-GCM|
|ESP Perfect Forward Secrecy (PFS) group|14|
|ESP lifetime|3,600 seconds|
|Network access|Selective traffic selectors|

### VPN traffic selectors

Traffic selectors define which networks are included in the VPN tunnel. Both firewalls must have matching network pairs, with the local and remote networks reversed on each side.

The initial design includes two network pairs:

1. **Remote employees and HQ servers**
    
    - Remote LAN: `10.20.10.0/24`
        
    - HQ server VLAN 20: `10.10.20.0/24`
        
2. **HQ management and remote employees**
    
    - HQ management VLAN 30: `10.10.30.0/24`
        
    - Remote LAN: `10.20.10.0/24`
        

The second pair supports authorised administration, infrastructure monitoring and Wazuh agent communication.

These selectors replace the earlier remote VLAN 110 and VLAN 120 design.

A tunnel can show as connected while passing no traffic if the selectors do not match on both sides. Matching selectors will therefore be included in the VPN validation tests.

Traffic selectors determine which networks can use the tunnel. They do not automatically grant access to every service within those networks. Firewall rules on both OPNsense devices continue to control permitted connections, as described in Section 5.

### Key storage

The pre-shared key is stored in OPNsense and must not appear in the published technical documentation or PDF.

### Validation

After establishing the tunnel, verify that the expected network pairs can communicate and that unauthorised traffic remains blocked.

The negotiated security proposals should also be checked in the OPNsense logs. In particular, confirm that the ESP PFS group is actually negotiated rather than assuming it was applied because it was selected in the configuration.

### Future improvements

- **Certificate-based authentication:** The initial design uses a PSK to keep the two-office lab straightforward to configure. Certificate-based authentication can be considered as the number of VPN peers grows and certificate lifecycle management becomes necessary.


## 8. Windows Server and Active Directory

### Domain design

The lab uses a traditional on-premises Microsoft Active Directory environment.

|Component|Configuration|
|---|---|
|Operating system|Windows Server 2025|
|Edition|Desktop Experience (GUI) for DC01 and the file server|
|Domain|`averongroup.internal`|
|Domain controller|`DC01`|
|Fully qualified domain name|`DC01.averongroup.internal`|
|IP address|`10.10.20.10`, static|
|Domain model|One forest, one domain|
|Location|HQ, server VLAN 20|
|DNS|Windows Server DNS integrated with Active Directory|

DC01 provides centralised identity management, authentication and internal DNS.

The remote office joins the same domain. Remote clients communicate with DC01 through the site-to-site VPN.

Microsoft Entra ID, hybrid identity synchronisation, Microsoft 365 and email services are outside the initial scope. The lab focuses on a traditional on-premises environment. These services can be considered as a separate future enhancement.

### Organisational Unit structure

The proposed Active Directory OU structure is:

- **Users**
    
    - Management
        
    - Finance
        
    - Human Resources
        
    - Operations
        
    - Information Technology
        
- **Computers**
    
    - HQ
        
    - Remote Office
        
- **Servers**
    
    - File Servers
        
    - Infrastructure Servers
        
- **Groups**
    
- **Service Accounts**
    

Domain controllers remain in the default `Domain Controllers` OU.

OUs organise users and computers. They also provide a way to apply Group Policy and delegate administrative responsibilities. Placing a user in an OU does not automatically grant access to shared resources.

### Security groups and resource access

Security groups control access to shared resources. Membership is based on actual access requirements rather than automatically assigning every employee to a group based on their department.

Examples include:

- `GG_Finance`: Finance employees who require normal working access.
    
- `GG_Finance_ReadOnly`: Auditors or other authorised users who require read-only access.
    

File and folder permissions are assigned to security groups rather than individual user accounts.

### File server shares and permissions

The file server provides a shared folder for each department:

- Management
    
- Finance
    
- Human Resources
    
- Operations
    
- Information Technology
    

Share permissions are set to Everyone: Full Control. Access restrictions are enforced through New Technology File System (NTFS) permissions on the folders.

NTFS permissions are assigned to Active Directory security groups:

|Folder|Security group|Permission|
|---|---|---|
|Management|`GG_Management`|Modify|
|Finance|`GG_Finance`|Modify|
|Finance|`GG_Finance_ReadOnly`|Read|
|Human Resources|`GG_HR`|Modify|
|Operations|`GG_Operations`|Modify|
|Information Technology|`GG_IT`|Modify|

The Modify permission allows users to open, change, save and delete files. Read permission allows users to view files without modifying them.

File access is validated using test accounts:

|Test account|Target|Expected result|
|---|---|---|
|Finance employee (`GG_Finance`)|Finance folder|Can read, create, modify and delete test files|
|Finance read-only user (`GG_Finance_ReadOnly`)|Finance folder|Can read files but cannot modify or delete them|
|HR employee (`GG_HR`)|Human Resources folder|Can read, create, modify and delete test files|
|HR employee (`GG_HR`)|Finance folder|Access denied|
|Unauthorised employee|Management folder|Access denied|
|Approved remote employee|Authorised department folder|Same access as an equivalent HQ user|

These tests demonstrate both permitted and denied access. Test files are used throughout validation.

### Administrator accounts

IT administrators use separate standard and privileged accounts.

- Standard accounts are used for everyday activities.
    
- Privileged accounts are reserved for administrative tasks.
    

This complements the network design: the management VLAN (VLAN 30) has no general internet access, reducing exposure of privileged accounts during routine browsing and email activities.

Advanced Privileged Access Management (PAM) and tiered administration are outside the initial scope.

### Group Policy

Initial Group Policy Objects (GPOs) cover:

1. Password and account lockout policies.
    
2. Automatic screen locking.
    
3. Windows Defender Firewall settings.
    
4. Windows Update configuration.
    
5. Restrictions on selected Windows settings or features where justified.
    

Windows Defender Firewall policies also control host-level traffic that does not pass through OPNsense. For example, inbound TCP port 10050 is permitted only from the Zabbix server (`10.10.30.11`) for monitoring.

Password and account lockout settings are applied through the appropriate domain-level policy.

The lab does not deploy Windows Server Update Services (WSUS) or another central patch-management server.

### Administrator workstation maintenance and Windows Update

`ADM-WS01` normally connects to the restricted management VLAN (VLAN 30), which has no general internet access.

For this resource-limited lab, updates are installed through a temporary VMware NAT connection:

1. Shut down `ADM-WS01`.
    
2. Change its single VMware network adapter from `HQ-V30` to VMware NAT. Do not add a second NAT adapter.
    
3. Start the workstation and install the required Windows updates.
    
4. Shut down the workstation.
    
5. Return its adapter to `HQ-V30` and start it again.
    
6. Verify domain connectivity and access to approved management services. Confirm that the workstation is back on VLAN 30 without general internet access.
    

 This temporary NAT procedure is specific to this lab instead of an approved patch-management 

### Joiner, Mover, Leaver process

The lab demonstrates a basic employee account lifecycle:

- **Joiner:** Create the account, place it in the correct department OU and assign the required security groups.
    
- **Mover:** Move the account to the appropriate department OU, update group memberships and remove access that is no longer required.
    
- **Leaver:** Disable the account to prevent sign-in and revoke access.
    

Test accounts are used to demonstrate each process.


## 9. Servers and Infrastructure Services

The planned infrastructure includes the following systems:

|System|Responsibility|Placement|
|---|---|---|
|Windows Server Active Directory|Centralised identity and domain management|VLAN 20|
|Windows Server DNS|Internal name resolution and forwarding to upstream DNS|VLAN 20|
|Windows File Server|Shared company files and permissions|VLAN 20|
|Wazuh|Security monitoring|VLAN 30|
|Zabbix|Infrastructure health, performance monitoring and alerting|VLAN 30|

Wazuh handles security monitoring, while Zabbix monitors infrastructure health and performance.

### Security monitoring: Wazuh

Wazuh is the security monitoring platform for the lab.

An agent installed on each monitored machine collects security events and reports them to the Wazuh manager. The manager analyses the events and forwards relevant data to the indexer, while the dashboard provides a central interface for reviewing alerts and security information.

The Wazuh agent communication is covered by the firewall rules in Section 5.

**Why Wazuh was selected**

Security Onion was considered but excluded. Its primary focus is network security monitoring, while Wazuh provides the endpoint security monitoring required for this lab. Running both would also introduce unnecessary complexity and resource demands.

**Deployment approach**

Wazuh 4.14.11 Open Virtual Appliance (OVA) will be used. It includes the manager, indexer and dashboard on one virtual machine. High availability is not included in the initial design.

The VM will be connected to `HQ-V30` and assigned the static address `10.10.30.10`. Default credentials will be changed during initial setup.

Reference: [https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)

### Infrastructure monitoring: Zabbix

Zabbix is used to monitor infrastructure availability, resource utilisation, service health and performance. It also provides alerting and a central monitoring dashboard.

**Deployment approach**

An existing predefined Zabbix virtual machine will be used. The lab will not install the Zabbix server components manually.

The VM will be connected to `HQ-V30` and assigned the static address `10.10.30.11`. Default credentials will be changed before the monitoring interface is put into use.

**Monitoring method**

The initial design uses passive Zabbix agent checks. This means the Zabbix server initiates connections to monitored agents over TCP port `10050`.

Each agent will accept monitoring requests only from the Zabbix server at `10.10.30.11`.

OPNsense will also be monitored using its Zabbix agent plugin. Plugin and server version compatibility will be considered during implementation.

### Dashboard access restrictions

Wazuh and Zabbix are both located in VLAN 30 alongside `ADM-WS01`. Traffic between these systems stays within the local VLAN and does not pass through OPNsense.

Dashboard access will therefore be restricted using the host firewalls on the monitoring servers.

- On the Wazuh server, allow dashboard HTTPS access (TCP 443) only from `ADM-WS01` (`10.10.30.20`).
    
- On the Zabbix server, allow dashboard HTTPS access (TCP 443) only from `ADM-WS01` (`10.10.30.20`).
    
- Deny dashboard connections from other source addresses.
    
- Apply these restrictions without blocking internal service communication or agent traffic.
    
- Confirm the actual dashboard ports and host firewall implementation during deployment.
    

Network restrictions do not replace application authentication. Both dashboards will still require their own user accounts and permissions.


## Backup and Disaster Recovery

### Backup and Recovery Approach

The lab uses a system-by-system backup and recovery approach. Each critical system has a defined backup source and recovery plan based on its role within the infrastructure.

Recovery follows the dependencies of the environment. The expected recovery order is:

1. **OPNsense firewalls:** Restore network connectivity and communication between networks.
    
2. **Open vSwitch (OVS):** Restore the HQ switching and VLAN connectivity.
    
3. **DC01:** Restore Active Directory and internal DNS.
    
4. **Remaining infrastructure services:** Restore file services, monitoring and security monitoring.
    

Each system has two proposed recovery targets:

- **Recovery Point Objective (RPO):** The maximum amount of data the lab is prepared to lose, measured in time.
    
- **Recovery Time Objective (RTO):** The target time required to restore a system or service.
    

These are proposed lab targets, not business-approved service commitments. Actual recovery times will be established through recovery exercises.

### Backup Design

Windows Server Backup is used for the Windows servers. Other systems use configuration exports, database backups or version-controlled configuration files, depending on their roles.

The proposed backup schedule is:

|System|Backup contents|Frequency|
|---|---|---|
|DC01|Full server backup, including system state and Active Directory data.|Weekly and after significant configuration changes.|
|File server|Shared department data.|Weekly.|
|OPNsense-HQ and OPNsense-Remote|Firewall and network configuration exports.|After configuration changes.|
|OVS|Ansible playbooks, variables, flow rules and network settings.|After configuration changes.|
|Zabbix|PostgreSQL database and configuration files.|After configuration changes.|
|Wazuh|Manager configuration, custom rules and agent keys.|After configuration changes.|

#### Backup Storage

The lab uses three copies of its data:

|Copy|Storage location|Purpose|
|---|---|---|
|Live data|Running virtual machines.|Active infrastructure systems.|
|First backup|A dedicated backup folder on the Windows host, separate from the virtual machine folders.|Stores exported configurations, database backups and Windows Server backups.|
|Second backup|An encrypted USB drive, disconnected after copying and stored separately.|Provides a copy outside the host environment.|

The backup process is managed directly from the host. Backup files are copied manually, and the lab does not require a separate backup network or backup service.

The first backup location shares physical hardware with the running virtual machines. It therefore does not protect against a complete host or drive failure. The encrypted USB drive provides the additional separation.

#### OVS Configuration Backup

OVS configuration is maintained in a hosted Git repository. This repository stores the Ansible playbooks, variables, flow rules and network settings required to rebuild the switching environment.

A separate copy of the repository is maintained in the local backup folder and on the encrypted USB drive.

Secrets are excluded from the repository and stored separately.

#### Backup Limitations

The current backup arrangement is designed for the lab environment and does not provide complete physical separation between live systems and backup storage.

A dedicated backup drive, network storage or cloud storage would provide stronger separation.

An additional improvement would be to store encrypted offsite backups in a service such as Amazon S3, using Object Lock to protect backup copies from accidental deletion or modification.

### Recovery Scenarios

The following table outlines the planned response to common infrastructure failures.

|Failure scenario|Recovery approach|
|---|---|
|DC01 fails|Restore DC01 using its Windows Server backup, including system state.|
|Active Directory objects are accidentally deleted|Recover the affected objects using an appropriate Active Directory recovery method.|
|A department file is deleted or overwritten|Recover the file using Previous Versions or the available file server backup.|
|An OPNsense virtual machine is lost|Rebuild the firewall and restore its saved configuration.|
|The OVS virtual machine is lost|Rebuild the Ubuntu server and restore its network configuration from the hosted Git repository or local backup.|
|The Zabbix virtual machine is lost|Rebuild the server and restore its database and configuration backups.|
|The Wazuh virtual machine is lost|Rebuild the server and restore its configuration and agent credentials.|
|The file server is lost|Rebuild the server, restore the shared data and recreate the department shares.|

### System Recovery Plans

#### DC01

|Recovery item|Plan|
|---|---|
|Purpose|Provides domain authentication, Active Directory and internal DNS.|
|Impact of failure|Domain authentication and internal name resolution become unavailable.|
|Backup source|Windows Server backup, including system state.|
|Recovery approach|Restore DC01 from its available server backup.|
|Recovery verification|Confirm that Active Directory and DNS services are operational and that a domain user can sign in.|

**Active Directory recovery approach**

The lab uses a single Domain Controller, DC01, as the authoritative source for the `averongroup.internal` domain.

If DC01 fails, the recovery approach is to restore the Domain Controller from its backup. An authoritative restore is not the default recovery method simply because the lab has one Domain Controller.

In an environment with multiple Domain Controllers, a non-authoritative restore can allow a recovered controller to synchronise with the other controllers. An authoritative restore is used when specific restored Active Directory objects need to take precedence over other copies.

A second Domain Controller is a future improvement for availability and recovery flexibility.

#### OPNsense-HQ and OPNsense-Remote

|Recovery item|Plan|
|---|---|
|Purpose|Provides routing, firewall enforcement, DHCP and site-to-site VPN connectivity.|
|Impact of failure|HQ or remote office network connectivity and communication between sites may become unavailable.|
|Backup source|Saved firewall configuration exports.|
|Recovery approach|Rebuild the affected firewall and restore its saved configuration.|
|Recovery verification|Confirm routing, DHCP, firewall rules and site-to-site VPN connectivity.|
|Proposed RTO|30 minutes, subject to validation.|

#### Open vSwitch

|Recovery item|Plan|
|---|---|
|Purpose|Provides Layer 2 switching and VLAN connectivity at HQ.|
|Impact of failure|HQ VLANs lose their switching paths and connectivity to the firewall.|
|Backup source|Hosted Git repository and mirrored local copies containing the network configuration and automation files.|
|Recovery approach|Rebuild the Ubuntu server and restore the OVS configuration using the saved automation files.|
|Recovery verification|Confirm switch ports, VLAN configuration and connectivity between the relevant networks.|
|Proposed RTO|30 minutes, subject to validation.|

#### Zabbix

|Recovery item|Plan|
|---|---|
|Purpose|Monitors infrastructure health and raises alerts when configured thresholds are crossed.|
|Impact of failure|Infrastructure monitoring and problem alerting become unavailable, although other systems continue operating.|
|Backup source|PostgreSQL database backup and Zabbix configuration files.|
|Recovery approach|Rebuild the Zabbix server and restore its database and configuration.|
|Recovery verification|Confirm that monitored hosts, templates and triggers are available and that monitoring alerts are generated.|
|Proposed RTO|30 minutes, subject to validation.|

Historical monitoring measurements are not included in the backup. Following recovery, Zabbix will resume collecting monitoring data.

#### Wazuh

|Recovery item|Plan|
|---|---|
|Purpose|Collects security events from agents and generates security alerts.|
|Impact of failure|Security event collection and alerting become unavailable, although other infrastructure services continue operating.|
|Backup source|Manager configuration, custom rules, agent keys, certificates and relevant service configurations.|
|Recovery approach|Rebuild the Wazuh server and restore its saved configuration and agent credentials.|
|Recovery verification|Confirm that agents reconnect and that security events are collected and alerts are generated.|
|Proposed RTO|30 minutes, subject to validation.|

Historical alert data is not included in the backup. Following recovery, Wazuh will resume collecting new security events.

#### File Server

|Recovery item|Plan|
|---|---|
|Purpose|Hosts shared department folders and controls access through NTFS group permissions.|
|Impact of failure|Users lose access to shared department files. Domain authentication, DNS and other infrastructure services remain available.|
|Backup source|Weekly Windows Server backup of the shared data volume, with an additional copy on the encrypted USB drive.|
|Recovery approach|Rebuild the Windows Server, restore the shared data and recreate the five department shares with their intended permissions.|
|Recovery verification|Confirm that all department shares are available and that access is restricted to the appropriate security groups.|

NTFS permissions are maintained with the backed-up data. Share definitions must also be recreated as part of the recovery process.

### Limitations and Future Improvements

The initial design has several limitations that are acknowledged.

- **Single Domain Controller:** DC01 is the only Domain Controller. Its failure affects domain authentication and internal DNS. A second Domain Controller at the remote office is a future improvement.
    
- **Backup storage separation:** The first backup copy shares physical hardware with the live environment. A host or drive failure could destroy both copies.
    
- **Offsite backups:** Encrypted cloud backups would provide additional protection against physical loss of the lab host and local backup storage.
    
- **Historical monitoring data:** Zabbix measurements and Wazuh alert history are excluded from the current backup design. Recovery restores the services but not their previous monitoring and alert history.
    
- **Dedicated backup infrastructure:** A separate backup server or storage system would provide stronger separation between the infrastructure and its backups.
    

The initial implementation will use the backup locations and recovery approaches described in this chapter. Additional backup infrastructure and availability improvements can be introduced as the lab evolves.

## Testing and Validation

The completed lab must demonstrate that the network, infrastructure services and security controls operate according to the design.

Validation will cover the following areas:

### Network Connectivity and Segmentation

- HQ VLANs operate as separate networks.
    
- Devices receive the correct IP addresses and network configuration.
    
- VLAN traffic passes through the Open vSwitch trunk to the HQ firewall.
    
- Employees cannot access the management network except for explicitly permitted services.
    
- The remote office can communicate with authorised HQ resources through the site-to-site VPN.
    
- Remote internet traffic exits through the remote office's own internet connection.
    

### DHCP, DNS and Active Directory

- OPNsense provides DHCP services to the designated networks.
    
- Domain-joined clients receive DC01 as their DNS server.
    
- DC01 resolves internal domain names and forwards external DNS queries to its configured upstream resolver.
    
- Domain authentication and Group Policy operate correctly.
    
- HQ and remote office workstations can join and authenticate against the `averongroup.internal` domain.
    

### Firewall and Access Control

- Firewall rules enforce the intended restrictions between employee, server and management networks.
    
- Administrator access from `ADM-WS01` is limited to the approved infrastructure systems and management ports.
    
- Remote employees can access only the authorised HQ services.
    
- Unsolicited inbound traffic from the simulated internet is blocked.
    
- Wazuh and Zabbix dashboards are accessible only from `ADM-WS01`, enforced by the respective Linux host firewalls.
    

### File Services and Permissions

- Department shares are accessible to authorised users.
    
- Users cannot access department folders outside their assigned permissions.
    
- The same access restrictions apply to users connecting from the remote office.
    
- Administrative access to the file server is restricted to the designated administrator workstation.
    

### Infrastructure and Security Monitoring

- Zabbix monitors the designated servers and network infrastructure.
    
- Zabbix detects service failures and generates alerts.
    
- Wazuh agents report security events to the central manager.
    
- Wazuh detects relevant security events, including failed domain sign-in attempts.
    
- Monitoring and security dashboards remain restricted to the administrator workstation.
    

### VPN Connectivity

- The site-to-site IPsec VPN establishes successfully between HQ and the remote office.
    
- Only the networks and traffic defined in the VPN design are permitted across the tunnel.
    
- Remote access to approved HQ resources works without exposing the rest of the internal networks.
    

### Backup and Recovery

- DC01 can be recovered from its server backup.
    
- Active Directory recovery can restore the domain to an operational state.
    
- Deleted department files can be recovered using the available file recovery mechanism or backup.
    
- OPNsense configuration can be restored from an exported configuration.
    
- OVS network configuration can be recovered from its configuration repository.
    
- Zabbix and Wazuh can be restored from their respective backups.