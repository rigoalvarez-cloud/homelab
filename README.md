# Homelab

Personal networking and infrastructure lab using physical Cisco equipment and a mini PC for self-hosting.

## Equipment

| Device | Model |
| --- | --- |
| Router | Cisco ISR4331 |
| Switch | Cisco Catalyst WS-C2960+24TC-L |
| Virtualization host (ordered) | HP EliteDesk 800 G3 Mini, listed with a 7th-gen Intel Core i7, 16 GB RAM and a 256 GB SSD |
| Accessories | Console cable and power cables |

## Current status

I configured the Catalyst switch over a USB console connection using PuTTY. My Windows laptop connects directly to the switch over Ethernet on an isolated lab network. The switch learns the laptop’s MAC address, but neither device can ping the other yet.

## Troubleshooting log — December 8, 2026

| Check | What I observed |
| --- | --- |
| Addressing | Windows initially assigned itself a link-local address. I set Ethernet to `192.168.50.10/24` with the gateway blank. Windows reported the address as `Preferred`. I set the VLAN 1 management interface to `192.168.50.2/24`, verified `up/up` and saved the switch configuration with `copy running-config startup-config`. |
| Switching | On `Fa0/1`, the link negotiated 100 Mbps full duplex and spanning tree showed `FWD` on VLAN 1. I matched the switch’s learned MAC to my laptop’s Ethernet adapter. When I moved the cable to `Fa0/2`, the same MAC appeared there on VLAN 1. |
| Ping and ARP | Windows reported “Destination host unreachable” from the laptop’s own address. The switch received zero replies to five pings. Windows showed an `Unreachable` neighbor with an all-zero MAC for the switch, and the switch’s ARP lookup for the laptop returned no entry. |
| Traffic counters | During one switch-initiated ping test, Windows reported zero received broadcasts before and after. In a separate test, the switch’s outbound broadcast count on `Fa0/2` rose from 17 to 25 while its inbound counters stayed flat. These counters don’t identify individual ARP packets. |
| Cable swap | I tried a second Ethernet cable on `Fa0/2` and got the same ping result. The cause is still open. |

**Next session:** Reconnect the laptop to `Fa0/2` and capture ARP traffic on its Ethernet adapter. Ping the switch from Windows, then ping the laptop from the switch. Check which device sends each ARP request, whether it reaches the laptop, and whether a reply appears. Once address resolution works, repeat the ping test.

## Planned work

- Verify laptop-to-switch IP connectivity, then configure and test the ISR4331.
- Explore VLANs and network segmentation.
- Verify the EliteDesk hardware, BIOS access and USB boot before installing Proxmox VE on its internal SSD. I’ve ordered the host and have a USB drive ready for the installer.

## First self-hosted services

I plan to run Pi-hole and Jellyfin in separate Debian containers on Proxmox so I can restart or troubleshoot either service independently.

| Service | First test |
| --- | --- |
| Pi-hole | Send a DNS lookup from my laptop directly to Pi-hole and find the matching request in its query log. I’ll test with one client before changing household DNS. |
| Jellyfin | Add a test video, play it from my laptop over the local network and check whether it uses Direct Play or transcoding. |

After both services work, I’ll enable container startup on boot, restart the host and repeat both tests. My next milestone is to back up the Pi-hole container and restore a copy with its network disconnected.

Configuration files, network diagrams and test results will be added as the lab progresses.
