Welcome to my IT portfolio. I am studying Computer Information Systems and developing practical experience in Windows and Linux administration, networking, virtualization, server management, and scripting. This portfolio documents my projects, troubleshooting process, and technical development.

**Featured project:** [Active Directory Enterprise Lab](#active-directory-enterprise-lab)

## Network Topology

<p align="center">
  <img src="./Images/HomelabNetworkTopologyDec2026.png" alt="Physical homelab network topology" width="95%">
</p>

## Projects

| Project | Technical focus |
| --- | --- |
| [Active Directory Enterprise Lab](#active-directory-enterprise-lab) | Windows administration, identity management, virtualization |
| [Ubuntu Home Server](#ubuntu-home-server) | Linux administration and containers |
| [Jellyfin Storage and Media Troubleshooting](#jellyfin-storage-and-media-troubleshooting) | Storage, Docker and troubleshooting |
| [Immich Photo Library](#immich-photo-library) | Self-hosting and storage management |
| [Pi-hole DNS Filtering](#pi-hole-dns-filtering) | DNS and network troubleshooting |

---

## Active Directory Enterprise Lab

*Windows administration · Identity management · Virtualization*

Built a simulated enterprise environment in virtual machines to gain practical experience with Active Directory.

**Tools:** Windows Server 2022, Windows 11 Enterprise, Active Directory, Oracle VirtualBox, PowerShell.

### Goals

- Deploy and administer an Active Directory domain, users, groups and organizational units.
- Practice Group Policy, security controls, DNS, DHCP and network file sharing.
- Develop workstation administration, troubleshooting and PowerShell automation skills.

### Implementation

- Deployed Windows Server 2022 and Windows 11 Enterprise in VirtualBox to simulate an enterprise network.
- Generated over 1,000 Active Directory users using PowerShell to create a realistic environment for administration practice.

<p align="center">
  <img src="./Images/ActiveDirectoryConfig.png" alt="Active Directory configuration" width="90%">
</p>

<p align="center">
  <img src="./Images/PowershellScript.png" alt="PowerShell user provisioning script" width="90%">
</p>

### Lab Topology

<p align="center">
  <img src="./Images/Active%20Directory%20Homelab%20Topology.png" alt="Active Directory homelab topology" width="100%">
</p>

### Troubleshooting

Investigated a Windows Server installation failure by reviewing Windows Setup logs using the following command:

```cmd
notepad C:\Windows\Panther\setuperr.log
```

The logs pointed to unattended installation and disk provisioning issues. I resolved the installation problem by creating a fresh VM and performing a manual installation instead.

<p align="center">
  <img src="./Images/ErrorCodeWindowsServer.png" alt="Windows Server installation error log" width="90%">
</p>

### Outcome and Verification

Built the simulated environment and gained hands-on experience with domain controller configuration, virtualization, Active Directory, DNS, DHCP and Group Policy.

[Back to projects](#projects)

---

## Ubuntu Home Server

*Linux administration · Container management*

Repurposed an Acer laptop, APOLLO, as a dedicated home server for self-hosted applications.

**Tools:** Ubuntu Server, XFCE, Docker, CasaOS, Portainer.

**Goal:** Host applications independently of my primary workstation, ZEUS.

**Implementation:** Installed Ubuntu Server and XFCE, resolved a LightDM session startup issue, and configured Docker, CasaOS and Portainer for container administration.

**Outcome and verification:** Hosted working services on APOLLO, including Jellyfin and Immich.

[Back to projects](#projects)

---

## Jellyfin Storage and Media Troubleshooting

*Linux · Persistent storage · Container troubleshooting*

Configured a containerized media server using an external SSD for media storage.

**Tools:** Jellyfin, Docker, Ubuntu, fstab, external SSD.

**Goal:** Serve my personal media library from dedicated network storage.

**Implementation:** Configured persistent SSD mounting and separate movie and TV libraries. Troubleshot host mount paths, Docker volume mappings and Jellyfin library paths.

**Outcome and verification:** Jellyfin successfully ran on APOLLO using media stored on the external SSD.

[Back to projects](#projects)

---

## Immich Photo Library

*Linux · Self-hosted applications · Storage management*

Deployed a self-hosted photo library on APOLLO.

**Tools:** Immich, APOLLO, local network.

**Goal:** Manage a personal photo library on my own server.

**Implementation:** Installed Immich and investigated differences in library behavior between desktop and mobile devices.

**Outcome and verification:** Immich was operational in the homelab. Backup restoration testing and ongoing availability monitoring have not been verified.

[Back to projects](#projects)

---

## Pi-hole DNS Filtering

*DNS administration · Docker · Network troubleshooting*

Configured network-level DNS filtering and investigated connectivity and client behavior.

**Tools:** Pi-hole, Docker Compose, DNS, router configuration.

**Goal:** Implement DNS-based filtering on the home network.

**Implementation:** Worked through Docker Compose configuration and Pi-hole administration, created a per-client testing group without blocklists for a phone, and investigated router DNS settings and connectivity issues.

**Outcome and verification:** Got Pi-hole working on the home network and developed experience distinguishing DNS filtering issues from broader connectivity problems.

[Back to projects](#projects)

---

<!--
PROJECT TEMPLATE
Copy this section outside the comment and add a matching link to the Projects table.

## Project Title

*Technical category*

Brief project overview.

**Tools:** Tools used.

**Goal:** What I wanted to accomplish.

**Implementation:** What I configured or troubleshot.

**Outcome and verification:** Actual results and tests performed.

[Back to projects](#projects)

---
-->
Hello, and welcome to my portfolio! I’m studying Computer Information Systems and building hands-on experience with Windows, Linux, networking, server management, programming, and more! These projects display my technical abilities as well as my troubleshooting process.

**Featured lab** · [Active Directory enterprise lab](#active-directory-enterprise-lab)

## Network Topology  

<p align="center">
  <img src="./Images/HomelabNetworkTopologyDec2026.png"
       alt="Homelab Network Topology"
       width="75%">
</p>

## Projects

| Project | Category |
| --- | --- |
| [Active Directory Enterprise Lab](#active-directory-enterprise-lab) | Windows & Central User Management |
| [Ubuntu home server](#ubuntu-home-server) | Linux & Container / Network Management |
| [Jellyfin storage and media troubleshooting](#jellyfin-storage-and-media-troubleshooting) | Linux & Server / Network Management |
| [Immich photo library](#immich-photo-library) | Linux & Storage / Server Management |
| [Pi-hole DNS filtering](#pi-hole-dns-filtering) | Container & DNS / Network Management |

### Active Directory enterprise lab
*Windows & Central User Management*

Built a simulated enterprise environment in virtual machines to get hands-on with Active Directory.  

<p align="center">
  <img src="./Images/ActiveDirectoryConfig.png"
       alt="Active Directory Configuration"
       width="75%">  

**Tools** · Active Directory, Oracle VirtualBox, Powershell

**Goal**  
- Deploy and administer an Active Directory domain.
- Manage users, security groups, and organizational units.
- Implement Group Policy and centralized security controls.
- Configure DNS, DHCP, and network file sharing.
- Practice domain enrollment and workstation administration.
- Simulate and resolve common enterprise IT support incidents.
- Develop PowerShell administration and automation skills.


**What I did**  
- Setup Windows Server 2022 and Windows 11 Enterprise Edition into Oracle VirtualBox to practice configuring an enterprise network & create troubleshooting problems I can solve.
- Generated 1000+ users into the Active Directory system, allowing me to simulate an actual enterprise system and troubleshoot problems myself.  

<p align="center">
  <img src="./Images/PowershellScript.png"
       alt="Powershell Script"
       width="75%">  

**Outcome & verification**  
- Built the simulated environment and gained hands-on Active Directory experience.
- Learned domain controller setup, active directory setup, how to utilize VMs, DHCP / DNS configuration, group policy implementation, & more.

**Simulated Network Topology**  

<p align="center">
  <img src="./Images/Active Directory Homelab Topology.png"
       alt="Active Directory Homelab Topology"
       width="75%">

**Difficulties Encountered**  
Troubleshooted Windows Server 2022 installation when confronted with an error message. 
- Reviewed error logs by entering a command into the CMD          
  - “notepad C:\Windows\Panther\setuperr.log”
- Discovered Oracle VirtualBox’s Unattended Installation feature is incompatible with the installation instructions I provided
- Removed the VM from the VM Manager, and started a clean manual installation of Windows Server 2022 which worked perfectly.  

<p align="center">
  <img src="./Images/ErrorCodeWindowsServer.png"
       alt="Windows Server Error Code"
       width="75%">

### Ubuntu home server
*Linux & Container / Network Management*

Repurposed an Acer laptop as a home server and set up a Docker environment for self-hosted applications.

**Tools** · Ubuntu Server, XFCE, Docker, CasaOS, Portainer

**Goal**  
Run self-hosted services on a dedicated machine rather than on my daily-use Windows PC.

**What I did**  
Installed Ubuntu Server and XFCE, resolved a LightDM session startup issue, and set up Docker, CasaOS, and Portainer for container management.

**Outcome & verification**  
Used APOLLO to host working services including Jellyfin and Immich.

[Back to projects](#projects)

### Jellyfin storage and media troubleshooting
*Linux & Server / Network Management*

Set up a containerized media server and traced how files get from an external SSD into Jellyfin’s libraries.

**Tools** · Jellyfin, Docker, Ubuntu, fstab, External SSD

**Goal**  
Obtain the ability to burn purchased CDs and serve media from an external SSD on a personal localized server after

**What I did**  
Set up a persistent mount for the SSD and separate movie and TV libraries. During troubleshooting, I checked the host mount, Docker volume mapping, and the paths Jellyfin was configured to read.

**Outcome & verification**  
Got Jellyfin running on APOLLO with media stored on the external SSD.

[Back to projects](#projects)

### Immich photo library
*Linux & Storage / Server Management*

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
*Container & DNS / Network Management*

Set up network DNS filtering and troubleshot client behavior and router configuration.

**Tools** · Pi-hole, Docker Compose, DNS, Router configuration

**Goal**  
Use Pi-hole for DNS filtering on my home network.

**What I did**  
Worked through Compose configuration and Pi-hole administration, including a per-client group for testing a phone without blocklists. Investigated DNS settings alongside router and connectivity issues.

**Outcome & verification**  
Got Pi-hole working on the home network and gained practice separating DNS filtering behavior from broader connectivity issues.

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
