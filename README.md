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

I have the Cisco equipment and cables. I’ve ordered the EliteDesk and have a USB drive ready for the installer. I’m still planning the network layout. Once the PC arrives, I’ll verify the hardware, BIOS access and USB boot before installing Proxmox VE on the internal SSD.

## Planned work

- Establish console access and inspect existing device configurations.
- Configure and test basic switching and routing.
- Explore VLANs and network segmentation.

## First self-hosted services

I plan to run Pi-hole and Jellyfin in separate Debian containers on Proxmox so I can restart or troubleshoot either service independently.

| Service | First test |
| --- | --- |
| Pi-hole | Send a DNS lookup from my laptop directly to Pi-hole and find the matching request in its query log. I’ll test with one client before changing household DNS. |
| Jellyfin | Add a test video, play it from my laptop over the local network and check whether it uses Direct Play or transcoding. |

After both services work, I’ll enable container startup on boot, restart the host and repeat both tests. My next milestone is to back up the Pi-hole container and restore a copy with its network disconnected.

Configuration files, network diagrams and test results will be added as the lab progresses.
