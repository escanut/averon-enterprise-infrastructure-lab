# Backup and recovery

This page covers what gets backed up, how quickly each system should be running again after a failure, and how much recent work could be lost.

## Recovery targets

The **recovery time objective (RTO)** is how long it should take to get a system working again. The **recovery point objective (RPO)** is how far back the last good backup can be. These are targets for the lab.

| System | RTO | RPO | When it is backed up |
|---|---|---|---|
| Firewalls (both offices) | 30 minutes each | 24 hours | After any change |
| Open vSwitch | 30 minutes | 24 hours | After any change |
| Domain controller (`DC01`) | 2 hours | 24 hours | Every day |
| File server | 2 hours | 24 hours | Every day |
| Zabbix | 4 hours | 24 hours | After any change |
| Wazuh | 4 hours | 24 hours | After any change |

For Zabbix and Wazuh, only the settings are backed up. Each target is for one system. If all seven had to be restored one after another, it could take up to 13.5 hours.

## Restore order

The network comes first because everything else depends on it.

1. Firewalls
2. Open vSwitch
3. Domain controller
4. File server, Zabbix and Wazuh

## Limitations and future improvements

- The first backup copy is stored on the same computer as the lab. If that computer fails, we rely on the USB copy.
- Cloud backup would add a copy away from the site.
- Past monitoring data and security alerts are not backed up, so they would be lost.

<details>
<summary>What is backed up and where</summary>

| System | Backup contents |
|---|---|
| `DC01` | Full server, including Active Directory |
| File server | Department data |
| Firewalls | Configuration exports |
| Open vSwitch | Ansible files, flow rules and network settings, kept in Git |
| Zabbix | Database and configuration files |
| Wazuh | Configuration, custom rules, certificates and agent keys |

Windows servers use Windows Server Backup. There are three copies:

1. The running virtual machines.
2. A backup folder on the Windows host.
3. An encrypted USB drive, updated daily and stored separately.

Files are copied by hand. Secrets are kept out of Git and stored separately.

</details>

<details>
<summary>How each system is restored</summary>

| System | Restore | Check it works |
|---|---|---|
| Firewall | Rebuild and import the configuration | Routing, addresses, rules and VPN |
| Open vSwitch | Rebuild and apply the saved files | Ports, VLANs and connectivity |
| `DC01` | Restore the server backup | DNS works and a user can sign in |
| File server | Rebuild, restore data and recreate the five shares | Shares open only for the right groups |
| Zabbix | Rebuild and restore database and files | Hosts and alerts work |
| Wazuh | Rebuild and restore configuration and keys | Agents reconnect and alerts arrive |

A single deleted file can be recovered from Previous Versions or the file server backup. Deleted Active Directory objects need an Active Directory recovery method, not just a normal server restore.

</details>

[Back to README](../README.md)