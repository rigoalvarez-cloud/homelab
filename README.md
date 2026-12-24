# Homelab

I use physical Cisco equipment and a Windows workstation to practice network administration and troubleshooting. I am also deploying an isolated Active Directory lab in VirtualBox.

## Current status · December 23, 2026

I configured the Cisco ISR 4331 and verified that the router could reach both the household gateway and an external IPv4 address. The tests originated on the router. I have yet to validate forwarding for downstream clients. Earlier desktop Wi-Fi and Catalyst management connectivity issues remain documented as unresolved; current status has not been retested.

## Equipment

| Device | Role |
| --- | --- |
| Cisco ISR 4331 | Lab router, named `R1-HOMELAB` |
| Cisco Catalyst WS-C2960+24TC-L | Managed switch |
| Windows laptop | Serial administration with PuTTY and wired switch testing |
| Ryzen 7 7800X3D desktop with 32 GB RAM | VirtualBox host for the DC01 Windows Server VM; Windows client VM planned |

## Router configuration and tests · December 21, 2026

The lab router connected to the household switch downstream of the ISP router. I used a separate USB serial console connection for administration.

1. **Initial inspection.** AutoInstall timed out. In privileged EXEC mode, `show startup-config` reported no saved configuration. The running configuration already contained `ip address dhcp` on `Gi0/0/0`.
2. **Routing.** `show ip interface brief` showed the upstream interface up/up with a DHCP lease. `show ip route` confirmed a default route through the household gateway. The planned LAN interface, `Gi0/0/1`, was administratively down.
3. **Administration.** I set the hostname, disabled automatic DNS lookups on the router and configured a Type 9 scrypt enable secret. After leaving privileged mode, I successfully authenticated again.
4. **Save.** `copy running-config startup-config` returned `[OK]`. I have not verified a reload.

| Ping target from ISR 4331 | Replies | Loss | Round-trip time, min / avg / max |
| --- | ---: | ---: | ---: |
| Household gateway | 5/5 | 0% | 1 / 1 / 2 ms |
| Cloudflare (`1.1.1.1`) | 5/5 | 0% | 9 / 9 / 10 ms |

### Troubleshooting during setup

- **IOS command errors, resolved.** After the console session ended, I returned to user EXEC mode. I used `enable` for startup configuration inspection and `configure terminal` for configuration changes. Checking the prompt resolved the command errors.
- **Authentication, resolved.** The first login attempt returned `% Bad secrets`. The password prompt gave no visual feedback while typing. A subsequent attempt reached privileged EXEC mode before I saved the configuration.
- **Desktop Wi-Fi, open.** The desktop showed an IPv4 address and the expected gateway, but gateway and external pings timed out, as did a DNS query. A phone could browse on the same Wi-Fi with cellular data disabled. Windows location permissions blocked the detailed wireless query. The desktop's gateway neighbor entry remains unchecked.

## Troubleshooting log — December 8, 2026

| Check | What I observed |
| --- | --- |
| Addressing | Windows initially assigned itself a link-local address. I set Ethernet to `192.168.50.10/24` with the gateway blank. Windows reported the address as `Preferred`. I set the VLAN 1 management interface to `192.168.50.2/24`, verified `up/up` and saved the switch configuration with `copy running-config startup-config`. |
| Switching | On `Fa0/1`, the link negotiated 100 Mbps full duplex and spanning tree showed `FWD` on VLAN 1. I matched the switch’s learned MAC to my laptop’s Ethernet adapter. When I moved the cable to `Fa0/2`, the same MAC appeared there on VLAN 1. |
| Ping and ARP | Windows reported “Destination host unreachable” from the laptop’s own address. The switch received zero replies to five pings. Windows showed an `Unreachable` neighbor with an all-zero MAC for the switch, and the switch’s ARP lookup for the laptop returned no entry. |
| Traffic counters | During one switch-initiated ping test, Windows reported zero received broadcasts before and after. In a separate test, the switch’s outbound broadcast count on `Fa0/2` rose from 17 to 25 while its inbound counters stayed flat. These counters don’t identify individual ARP packets. |
| Cable swap | I tried a second Ethernet cable on `Fa0/2` and got the same ping result. The cause is still open. |

**Pending switch test:** Reconnect the laptop to `Fa0/2` and capture ARP traffic on its Ethernet adapter. Ping the switch from Windows, then ping the laptop from the switch. Check which device sends each ARP request, whether it reaches the laptop, and whether a reply appears. Once address resolution works, repeat the ping test.

## Active Directory lab · December 23, 2026

**Status: in progress.** Windows Server 2025 has been installed in Oracle VirtualBox, renamed to `DC01`, and configured for a private lab. Active Directory Domain Services (AD DS) is installed, and the new-forest promotion wizard passed its prerequisite checks. **Domain controller promotion and post-install health verification have not yet been confirmed.**

### Lab configuration

| Component | Configuration |
| --- | --- |
| Hypervisor | Oracle VirtualBox on the Windows desktop |
| Guest OS | Windows Server 2025 Standard Evaluation (Desktop Experience) |
| VM | `DC01`, 2 vCPUs, 4 GB RAM, 80 GB virtual disk |
| VM network | VirtualBox Internal Network `AD-LAB` |
| IPv4 | `192.168.100.10/24` (static, DHCP disabled) |
| Default gateway | None; the lab is intentionally isolated |
| DNS client setting | `192.168.100.10` (local DNS service to be configured at promotion) |
| Planned forest and root domain | `ad.homelab.test` |
| NetBIOS name | `AD` |
| Forest/domain functional level selected | Windows Server 2025 |
| Domain controller capabilities selected | DNS and Global Catalog |

### Completed steps and evidence

1. Installed Windows Server and verified the `DC01` hostname using `hostname`.
2. Created the powered-off `DC01 - Pre-AD Baseline` VirtualBox snapshot.
3. Changed the VM NIC to an isolated `AD-LAB` Internal Network.
4. Assigned a static IPv4 address and validated it with `ipconfig /all`.
5. Installed AD DS and its administrative tools using Server Manager.
6. Configured the new forest, DNS/GC options and DSRM recovery credentials in the promotion wizard.
7. Reviewed database/log/SYSVOL paths and passed the prerequisite checks. A DNS delegation warning was expected because this isolated lab has no parent DNS zone.

### Screenshots

- [DC01 hostname verification](docs/active-directory/screenshots/01-hostname-verification.webp)
- [AD DS role installation succeeded](docs/active-directory/screenshots/02-ad-ds-installation.webp)
- [New forest configuration](docs/active-directory/screenshots/03-new-forest-configuration.webp)
- [Promotion prerequisite checks passed](docs/active-directory/screenshots/04-prerequisite-checks.webp)

![Active Directory promotion prerequisite checks passed; DNS delegation warning is expected for this isolated lab](docs/active-directory/screenshots/04-prerequisite-checks.webp)

### Remaining validation

- Complete promotion to the first domain controller and verify successful sign-in as a domain administrator.
- Verify AD DS/DNS health and DNS records, then create organizational units, test users and security groups.
- Build an isolated Windows 11 domain client, join the domain, and test authentication and Group Policy processing.

All published configurations and supporting documentation are sanitized to exclude sensitive information.

## Next physical networking tasks

- Retest the earlier desktop Wi-Fi issue and Catalyst management connectivity.
- Validate the router-to-switch LAN link, then test downstream client connectivity, VLANs, DHCP, and controlled inter-VLAN access.

## Planned self-hosted services

A future dedicated Proxmox host will be used to evaluate:

| Service | Intended use | Initial validation |
| --- | --- | --- |
| Tailscale | Private remote administration | Connect from an authorized client without opening public management ports |
| Uptime Kuma | Service and device availability monitoring | Trigger and recover from a test service outage |
| Pi-hole | DNS filtering | Direct one test client at Pi-hole and check the query log before any household-wide change |
| Homepage | Internal service dashboard | Display working shortcuts and health information |

These services are **planned, not deployed**. The Active Directory domain will continue to use AD-aware DNS; Pi-hole will not replace DNS on domain clients.

A separate NAS may be built later for shared storage and backups. Infrastructure plans are subject to hardware and connectivity testing.
