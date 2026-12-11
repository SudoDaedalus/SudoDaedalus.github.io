Hello, and welcome to my portfolio! I’m studying Computer Information Systems and building hands-on experience with Windows, Linux, networking, server management, programming, and more! These projects display my technical abilities as well as my troubleshooting process.

**Featured lab** · [Active Directory enterprise lab](#active-directory-enterprise-lab)

## Network Topology
<p align="center">
  <img src="../images/HomelabNetworkTopologyDec2026.png"
       alt="Homelab Network Topology"
       width="75%">
</p>

## Projects

| Case study | Category |
| --- | --- |
| [Active Directory enterprise lab](#active-directory-enterprise-lab) | Windows & identity |
| [Ubuntu home server](#ubuntu-home-server) | Linux & containers |
| [Jellyfin storage and media troubleshooting](#jellyfin-storage-and-media-troubleshooting) | Linux & containers |
| [Immich photo library](#immich-photo-library) | Linux & containers |
| [Pi-hole DNS filtering](#pi-hole-dns-filtering) | Networking |
| [Windows container environment](#-windows-container-environment) | Windows & identity |

### Active Directory enterprise lab

*Windows & identity*

Built a simulated enterprise environment in virtual machines to get hands-on with Active Directory.

**Tools** · Active Directory, Virtual machines

**Goal**  
Practice working with an enterprise directory in a lab environment.

**What I did**  
Used virtual machines to simulate an enterprise system and worked with Active Directory inside the lab.

**Outcome & verification**  
Built the simulated environment and gained hands-on Active Directory experience. This was a personal lab, not a production network.

[Back to projects](#projects)

### Ubuntu home server

*Linux & containers*

Repurposed an Acer laptop as a home server and set up a Docker environment for self-hosted applications.

**Tools** · Ubuntu Server, XFCE, LightDM, Docker, CasaOS, Portainer

**Goal**  
Run self-hosted services on a dedicated machine rather than on my daily-use Windows PC.

**What I did**  
Installed Ubuntu Server and XFCE, resolved a LightDM session startup issue, and set up Docker, CasaOS, and Portainer for container management.

**Outcome & verification**  
Used APOLLO to host working services including Jellyfin and Immich.

[Back to projects](#projects)

### Jellyfin storage and media troubleshooting

*Linux & containers*

Set up a containerized media server and traced how files get from an external SSD into Jellyfin’s libraries.

**Tools** · Jellyfin, Docker, Ubuntu, fstab, External SSD

**Goal**  
Serve movies and TV from an external SSD on APOLLO.

**What I did**  
Set up a persistent mount for the SSD and separate movie and TV libraries. During troubleshooting, I checked the host mount, Docker volume mapping, and the paths Jellyfin was configured to read.

**Outcome & verification**  
Got Jellyfin running on APOLLO with media stored on the external SSD.

[Back to projects](#projects)

### Immich photo library

*Linux & containers*

Installed and got a self-hosted Immich photo library working on APOLLO.

**Tools** · Immich, APOLLO, Local network

**Goal**  
Run a photo library on my own server.

**What I did**  
Installed Immich and investigated why the library behaved differently on my desktop and phones.

**Outcome & verification**  
Got Immich working in the homelab. I don’t claim a backup restore test or ongoing availability monitoring.

[Back to projects](#projects)

### Pi-hole DNS filtering

*Networking*

Set up network DNS filtering and troubleshot client behavior and router configuration.

**Tools** · Pi-hole, Docker Compose, DNS, Router configuration

**Goal**  
Use Pi-hole for DNS filtering on my home network.

**What I did**  
Worked through Compose configuration and Pi-hole administration, including a per-client group for testing a phone without blocklists. Investigated DNS settings alongside router and connectivity issues.

**Outcome & verification**  
Got Pi-hole working on the home network and gained practice separating DNS filtering behavior from broader connectivity issues.

[Back to projects](#projects)

### Windows container environment

*Windows & identity*

Set up Docker Desktop and WSL on my Windows 11 workstation and investigated resource usage.

**Tools** · Windows 11, Docker Desktop, WSL, Task Manager

**Goal**  
Run containers on my Windows workstation and understand the footprint of the Linux environment.

**What I did**  
Used Docker Desktop with WSL and investigated why the VmmemWSL process continued to use memory.

**Outcome & verification**  
Ran a Windows-based container environment. The resource investigation is separate from the completed setup.

[Back to projects](#projects)

<!-- Copy the block below outside this comment for each new case study. Add a matching row to the Projects table.

### Project title

*Category*

One sentence describing what I built or fixed.

**Tools** · Tools used

**Goal**  
What needed to work and why.

**What I did**  
Steps I took to configure or troubleshoot it.

**Outcome & verification**  
What I observed or tested to confirm the result.

[Back to projects](#projects)
-->
