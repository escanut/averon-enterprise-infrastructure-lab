# Network

Averon Group has two offices, the headquarters (HQ) and a regional office. An encrypted VPN links them. Both run as virtual machines on VMware Workstation, on one computer or two.

## Addresses

| Network | Range | Used for |
|---|---|---|
| HQ VLAN 10 | `10.10.10.0/24` | Staff devices |
| HQ VLAN 20 | `10.10.20.0/24` | Servers |
| HQ VLAN 30 | `10.10.30.0/24` | IT management |
| Regional office | `10.20.10.0/24` | Regional staff |
| HQ internet link | `192.168.100.0/24` | ISP VM `.1`, firewall `.4` |
| Regional internet link | `192.168.200.0/24` | ISP VM `.1`, firewall `.4` |

VLANs are separate networks on the same switch. They keep staff computers away from servers and admin systems.

| Fixed machine | Address |
|---|---|
| Domain controller (`DC01`) | `10.10.20.10` |
| File server (reserved on the firewall) | `10.10.20.12` |
| Open vSwitch | `10.10.30.2` |
| Wazuh | `10.10.30.10` |
| Zabbix | `10.10.30.11` |
| Admin workstation (`ADM-WS01`) | `10.10.30.20` |

Staff computers get addresses automatically, from `.100` to `.199`.

## How the network works

- **Open vSwitch** is the HQ switch. It puts each device on the right VLAN.
- **OPNsense** is the firewall and gateway (`.1`) in each office. It checks traffic between networks and hands out addresses.
- **`DC01`** handles name lookups (DNS). It asks `1.1.1.1` for outside names, with `8.8.8.8` as backup.
- **IPsec** (IKEv2) is the company VPN between the two firewalls. Web browsing goes out through each office's own connection.

## Simulated internet

The lab needs something to play the internet between the two firewalls. We build it from:

- **One Ubuntu ISP VM per office.** It is the firewall's gateway.
- **One Ubuntu server on AWS EC2.** Both ISP VMs connect to it.
- **WireGuard.** A small VPN that lets the ISP VMs reach EC2 from behind home routers.


WireGuard creates a virtual network interface called `wg0` on each of these three machines. The **link addresses** below belong to that interface.

| Machine | `wg0` address | Office network behind it |
|---|---|---|
| EC2 | `10.255.0.1` | None |
| HQ ISP VM | `10.255.0.2` | `192.168.100.0/24` |
| Regional ISP VM | `10.255.0.3` | `192.168.200.0/24` |

- WireGuard belongs to the simulated internet only. The company VPN is IPsec, and EC2 never holds its key.
- Traffic between offices goes through `wg0` unchanged. Ordinary web traffic leaves through the local connection using address translation (NAT).
- EC2 has IP forwarding on and accepts UDP 51820, plus SSH from the administrator only.

## Limitations and future improvements

- With one domain controller, the regional office loses sign-in and DNS if the VPN is down.
- If EC2 is down, the offices cannot reach each other.
- A tunnel inside a tunnel leaves less room per packet, so the VPN may need a lower MSS setting.
- The VPN uses a pre-shared key. Certificates are a future improvement.

<details>
<summary>Virtual machines and VMware networks</summary>

| Virtual machine | Job |
|---|---|
| OPNsense (HQ and regional) | Firewall and router |
| Ubuntu ISP VM (one per office) | Simulated internet connection |
| Ubuntu with Open vSwitch | HQ switch |
| Windows Server 2025 (two) | `DC01` and the file server |
| Wazuh appliance | Security monitoring |
| Ubuntu Zabbix server | Health monitoring |
| Windows client | Tests staff access, and serves as `ADM-WS01` |

| VMware network | Connects |
|---|---|
| `WAN-HQ` | HQ firewall to HQ ISP VM |
| `WAN-REMOTE` | Regional firewall to regional ISP VM |
| `HQ-LAN` | Switch to HQ firewall, carrying all VLANs |
| `REMOTE-LAN` | Regional firewall to regional staff |
| `HQ-V10`, `HQ-V20`, `HQ-V30` | Machines in each VLAN to the switch |

- The WAN and `HQ-LAN` networks are VMware LAN Segments.
- Each ISP VM has a second adapter on VMware NAT for internet access.
- `HQ-LAN` needs promiscuous mode enabled in the VM configuration file. It is not bridged to the physical adapter, which may strip VLAN tags.
- Open vSwitch packages are installed through a temporary NAT adapter, then the adapter is removed.

</details>

<details>
<summary>Switch ports and protection</summary>

| Port | Connects to | Type | VLAN |
|---|---|---|---|
| `p-v10` | `HQ-V10` | Access | 10 |
| `p-v20` | `HQ-V20` | Access | 20 |
| `p-v30` | `HQ-V30` | Access | 30 |
| `p-trunk` | HQ firewall | Trunk | 10, 20, 30 |
| `mgmt` | The switch itself (`10.10.30.2`, managed by SSH) | Internal | 30 |

An access port serves one VLAN. A trunk port carries several.

- Every port is configured explicitly, because unconfigured ports can carry all VLANs.
- Access ports drop DHCP server replies (UDP source port 67), to stop rogue address servers.
- Access ports drop ARP replies claiming to be a gateway (`10.10.10.1`, `10.10.20.1`, `10.10.30.1`) or `DC01`, to limit impersonation.

</details>

<details>
<summary>VPN and WAN settings</summary>

| Setting | Choice |
|---|---|
| Type | Site-to-site IPsec, IKEv2 |
| Key | Long, random pre-shared key, never published |
| IKE | AES-256, SHA-512, group 14, 28,800 seconds |
| ESP | AES-256-GCM, PFS group 14, 3,600 seconds |

Only these network pairs go through the VPN. Each firewall lists them in reverse of the other.

| HQ side | Regional side | Used for |
|---|---|---|
| `10.10.20.0/24` | `10.20.10.0/24` | Staff access to servers |
| `10.10.30.0/24` | `10.20.10.0/24` | Administration and monitoring |

Firewall rules still decide what is allowed inside the VPN. See [security](security.md).

The WAN links use private addresses, so turn off "block private networks" on both firewall WAN interfaces.

</details>


[Back to README](../README.md)