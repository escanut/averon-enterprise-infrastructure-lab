# Averon Group Enterprise IT Infrastructure Lab


This is the design for an IT lab built around a fictional company, Averon Group. The company has a headquarters and a regional office. The design shows how the two are connected and secured, how staff sign in and share files, and how the systems are monitored and recovered.

![Architecture Diagram](docs/architecture-diagram.png)

## Design decisions

- Staff, servers and IT each have their own network. If a staff computer is infected, it has fewer ways to reach the important systems.
- Everyone signs in through one system, so when someone leaves, their access can be removed in one place.
- The two offices are linked by an encrypted VPN, so files can be shared without exposing them to the internet.
- Wazuh and Zabbix keep an eye on the systems, so problems can be caught early and fixed sooner.
- The domain controller and file server are backed up every day, so at most about a day of work should be lost.

## Recovery targets

| Service | Restore within (RTO) | Maximum data loss (RPO) |
|---|---|---|
| Network (firewalls, switch) | 30 min per system | 24 hours |
| Sign-in and DNS (DC01) | 2 hours | 24 hours |
| Shared files | 2 hours | 24 hours |
| Monitoring (Zabbix, Wazuh) | 4 hours per system | 24 hours, configuration only |

These are targets for the lab. RTO is how long a restore should take, and RPO is how far back the last good backup can be.

One current limitation is that there is only one domain controller. A second one is a possible future improvement.

## Where to find the details

| Topic | What you will find |
|---|---|
| [Network](docs/network.md) | VMs, addresses, VLANs, DHCP, DNS, VPN |
| [Security and monitoring](docs/security.md) | Firewall rules, Wazuh, Zabbix |
| [Identity and files](docs/identity.md) | Active Directory, shares, permissions |
| [Backup and recovery](docs/recovery.md) | Backups, restore order, targets |
| [Summary PDF](docs/averon-group-enterprise-it-infrastructure-lab.pdf) | Short overview |

**Stack:** VMware Workstation, AWS EC2, WireGuard (simulated internet only), OPNsense, Open vSwitch, Windows Server 2025, Wazuh, Zabbix.
