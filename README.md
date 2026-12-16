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
What I observed or tested to confirm the result.

[Back to projects](#projects)
-->
