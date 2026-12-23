# Security and monitoring

The firewalls control which machines can talk to each other. Wazuh looks out for security problems, and Zabbix checks that the systems are up and healthy.

## Access rules

- Anything that is not specifically allowed is blocked, so nothing is left open by accident.
- Staff computers cannot get into the management network. The one exception is the connection Wazuh needs to collect their security events. This protects the admin systems if a staff computer is compromised.
- The management network has no general internet access, which keeps admin accounts away from risky websites and downloads.
- Staff at the regional office can only use sign-in, DNS, file sharing and Wazuh at HQ. If one of their computers is compromised, there is little else it can reach.
- Machines on the same VLAN talk to each other without passing through the firewall, so each machine's own firewall covers that traffic.
- Only the admin workstation (`10.10.30.20`) can open the monitoring dashboards, so other users cannot see the monitoring data.

## Monitoring tools

| Tool | What it does | How it is set up |
|---|---|---|
| Wazuh 4.14.11 | Collects security events and raises alerts | One virtual machine, using the [official image](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html) |
| Zabbix | Watches availability and performance, and raises alerts | A ready-made virtual machine that checks an agent on each system (TCP 10050) |

We chose Wazuh over Security Onion. Security Onion focuses on network traffic and would use more of the computer's resources.

## Limitations and future improvements

- Wazuh runs on a single virtual machine, so there is no standby if it fails.
- The dashboards sit on the same network as the admin workstation, so access depends on the servers' own firewalls.

<details>
<summary>Full firewall rules</summary>

Rules apply where traffic enters the firewall, from top to bottom. The first match wins. Replies to allowed connections pass automatically.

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
| `OVS`           | `10.10.30.2`          |
| `WAZUH_MGR`     | `10.10.30.10`         |



### Firewall rule tables

The rules below define which systems can initiate connections and which services they can access.

**HQ VLAN 10 (employees)**

|From and to|Ports|Action|
|---|---|---|
|VLAN 10 to DC01|`AD_PORTS`|Allow|
|VLAN 10 to file server|TCP 445|Allow|
|VLAN 10 to Wazuh manager (`10.10.30.10`)|`WAZUH_AGENT`|Allow|
|VLAN 10 to internet|TCP 80, 443|Allow|
|VLAN 10 to VLAN 30|any|Block, log|
|VLAN 10 to OPNsense itself|any|Block|

The Wazuh allow row must sit above the VLAN 30 block row.

**HQ VLAN 20 (servers)**

| From and to                                                                  |Ports|Action|
| --------------------------------------------------------------------------- | -------------- | ---------- |
| VLAN 20 to Wazuh manager                                                    |`WAZUH_AGENT`|Allow|
| DC01 (`10.10.20.10`) to Cloudflare DNS (`1.1.1.1`) and Google DNS (8.8.8.8) |TCP and UDP 53|Allow|
| DC01 to OPNsense (`10.10.20.1`)                                             |UDP 123|Allow|
| VLAN 20 to internet                                                         |TCP 80, 443|Allow|
| VLAN 20 to anything else                                                    |any|Block, log|

DC01 takes its time from the NTP service on OPNsense, and domain machines take theirs from DC01.

**HQ VLAN 30 (management)**

| From and to                                                                        | Ports                     | Action                                               |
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

The `WAZUH_UPDATE_HOSTS` and `ZABBIX_UPDATE_HOSTS` aliases will contain the required software repository hostnames.


**HQ WAN**

| From and to                              | Ports                  | Action |
| --------------------------------------- | ---------------------- | ------ |
| `192.168.200.4` (remote firewall) to HQ | UDP 500, UDP 4500, ESP | Allow  |
| anything else                           | any                    | Block  |

**HQ IPsec interface (traffic arriving from the remote office)**

|From and to|Ports|Action|
|---|---|---|
|Remote LAN to DC01|`AD_PORTS`|Allow|
|Remote LAN to file server|TCP 445|Allow|
|Remote LAN to Wazuh manager|`WAZUH_AGENT`|Allow|
|Remote LAN to anything else|any|Block, log|

The last row keeps remote employees out of the rest of VLAN 30.

**Remote LAN interface (traffic leaving the remote office)**

|From and to|Ports|Action|
|---|---|---|
|Remote LAN to DC01|`AD_PORTS`|Allow|
|Remote LAN to file server|TCP 445|Allow|
|Remote LAN to Wazuh manager|`WAZUH_AGENT`|Allow|
|Remote LAN to internet|TCP 80, 443|Allow|
|Remote LAN to anything else|any|Block, log|

Remote internet access exits through the remote office's own WAN, not through the VPN.

**Remote WAN**

|From and to|Ports|Action|
|---|---|---|
|`192.168.100.4` (HQ firewall) to remote|UDP 500, UDP 4500, ESP|Allow|
|anything else|any|Block|

**Remote IPsec interface (traffic arriving from HQ)**

| From and to                                   | Ports         | Action     |
| -------------------------------------------- | ------------- | ---------- |
| `ADM_WS01` to remote LAN                     | `ADMIN_PORTS` | Allow      |
| `ZABBIX_SERVER` to remote LAN                | `MON_PORTS`   | Allow      |
| `ADM_WS01` to remote OPNsense (`10.20.10.1`) | TCP 443       | Allow      |
| anything else                                | any           | Block, log |

**Final Note**
Remove the default IPv4 and IPv6 allow-all LAN rules. Replace them with the explicit firewall policy listed above. Verify that no automatic anti-lockout rule grants unintended access to the firewall administration interface.

</details>

[Back to README](../README.md)