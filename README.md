# Homelab

I use physical Cisco equipment and a Windows workstation to practice network administration and troubleshooting. My next project is an isolated Active Directory lab.

## Current status · December 21, 2026

I configured the Cisco ISR 4331 and verified that the router could reach both the household gateway and an external IPv4 address. The tests originated on the router. I have yet to validate forwarding for downstream clients. Desktop Wi-Fi connectivity and laptop access to the Catalyst management interface remain open issues.

## Equipment

| Device | Role |
| --- | --- |
| Cisco ISR 4331 | Lab router, named `R1-HOMELAB` |
| Cisco Catalyst WS-C2960+24TC-L | Managed switch |
| Windows laptop | Serial administration with PuTTY and wired switch testing |
| Ryzen 7 7800X3D desktop with 32 GB RAM | Planned host for the Windows Server and client VMs |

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

## Planned work

- Check the desktop’s Wi-Fi adapter and gateway neighbor entry. Resolve connectivity before downloading installation media.
- Build an isolated Windows Server 2025 domain controller with AD DS and DNS, join a Windows 11 Enterprise VM and test a domain sign-in.
- Validate the physical router-to-switch link, then test VLANs, DHCP service, inter-VLAN access controls and NAT for lab clients.

## Longer-term self-hosting

On a future Proxmox host, I plan to run Pi-hole first and Jellyfin last in separate Debian containers.

| Service | First test |
| --- | --- |
| Pi-hole | Send a DNS lookup from my laptop directly to Pi-hole and find the matching request in its query log. I’ll test with one client before changing household DNS. |
| Jellyfin | Add a test video, play it from my laptop over the local network and check whether it uses Direct Play or transcoding. |

After both services work, I’ll enable container startup on boot, restart the host and repeat both tests. My next milestone is to back up the Pi-hole container and restore a copy with its network disconnected.
