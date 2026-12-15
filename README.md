# homelab-portfolio

Hello! My name is Elmer Castellanos.
I am a Cal State Northridge CIT Alumni and tech enthusiast.
This is my collection of passion projects. Meant to better my knowledge of technology as a whole. My goal for this repo is to document everything that I learn outside of my day to day IT Support Specialist role, hoping to fill job requirement gaps. I hope to take the idea of a basic project and transform it into either something that would be useful in a real life scenario or maybe just make something that I would have fun using out of it. 

| Project | Status | Skills Demonstrated |
| --- | --- | --- |
| [Active Directory Lab](01-active-directory-lab/) | In progress | Active Directory, DNS, DHCP, Group Policy, Windows Server 2025, Windows 11, Proxmox, VLANs · coming: Entra ID, Intune, Autopilot |
| [Homelab Foundation](02-homelab-foundation/) | Phases 1–2 done | DNS, TLS / Let's Encrypt (DNS-01 wildcard), Cloudflare, Nginx Proxy Manager, Docker Compose, Uptime Kuma, Proxmox API, Raspberry Pi, Git |
| [Living Room Hub](03-living-room-hub/) | Working, in daily use | Swift / UIKit (iOS 12), Home Assistant, Android TV & ADB, Docker, Raspberry Pi, Python, RTSP video, IoT network segmentation |

# Projects
## [Active Directory Lab](01-active-directory-lab/)
A small company's Windows environment built from scratch in my homelab: a Windows Server 2025 domain controller (AD DS, DNS, DHCP) on an isolated VLAN, domain-joined Windows 11 clients, OUs and Group Policy, and next, cloud management with Entra ID and Intune.

## [Homelab Foundation](02-homelab-foundation/)
The base layer of my homelab, rebuilt the way an IT team would do it: a DNS name for every device, trusted HTTPS for every web app through a reverse proxy and a wildcard Let's Encrypt certificate, monitoring with Uptime Kuma, and the always-on services moved to a Raspberry Pi so they survive the main server being off. All the configs are kept in Git with the secrets left out.

## [Living Room Hub](03-living-room-hub/)
A wall control panel for my living room, built from an iPad that Apple stopped updating in 2019: a native iOS 12 app with a drawn floor plan, a full TV and Fire TV remote, and live security cameras. Behind it are Home Assistant on my always-on Raspberry Pi and a second Pi that keeps the camera monitor live.
