# Awesome-Virtual-Desktop-Infrastructure

## Top Virtual Desktop Infrastructure (VDI) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Virtual Desktops, Application Virtualization, Remote Access, DaaS & Secure Endpoint Delivery*

**Last updated: August 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Virtual Desktop Infrastructure (VDI)**. These tools deliver virtual Windows/Linux desktops and applications to any device, enabling secure remote work, centralized management, GPU acceleration, and hybrid/cloud deployments.



**Examples** include Citrix Virtual Apps and Desktops, VMware Horizon (Omnissa), Parallels RAS, Nutanix Frame, Leostream, Apporto, Amazon WorkSpaces, Ericom Connect, and HP Anyware (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, KVM/Proxmox-based VDI, clientless gateways, Kubernetes desktops, and open remote-access stacks — ideal for enterprises, education, MSPs, and organizations seeking cost-effective, vendor-independent desktop virtualization.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform / Product | Description | Starting Price | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Citrix Virtual Apps and Desktops / Citrix DaaS](https://www.citrix.com/)** | Enterprise leader in VDI and application virtualization with HDX protocol, hybrid cloud support, fine-grained policies, and broad peripheral/GPU compatibility. | Starts at **$10.00 – $13.00 / user / month** (Citrix DaaS Standard; annual commitment, min. 25 users; cloud infrastructure billed separately) | **60-day free trial** for Citrix Cloud services (or **7-day free trial** for Citrix DaaS Standard for Azure POC); no permanent free plan |
| **[VMware Horizon (Omnissa Horizon)](https://www.omnissa.com/)** | Mature VDI platform with Blast Extreme protocol, strong vSphere integration, hybrid/multi-cloud delivery, and advanced desktop/application management. | Starts at **$4.67 / user / month** (Apps Standard subscription) or **$1,500.00 / year** (10-concurrent-user starter term bundle) | **30-day free trial** (available for Horizon Cloud on Azure / POC evaluation via Omnissa Tech Zone & Marketplace); no permanent free plan |
| **[Parallels RAS](https://www.parallels.com/products/ras/)** | All-in-one Remote Application Server for VDI, RDSH, published apps, and hybrid environments — known for ease of use and multi-hypervisor support. | Starts at **$99.99 / concurrent user / year** (~$8.33 / user / month; 1-year prepaid subscription) | **30-day free trial** limited to **50 concurrent users** (full features included, no credit card required); no permanent free plan |
| **[Nutanix Frame (Dizzion Frame)](https://www.nutanix.com/products/frame)** | Cloud-native, browser-first VDI/DaaS platform with HTML5 access, multi-cloud support, and simplified management for Windows and Linux desktops. | Starts at **$21.00 / user / month** (plus BYO cloud compute on AWS, Azure, GCP, or on-premises Nutanix AHV) | **30-day free trial** capped at **$25 in cloud usage consumption** (whichever is reached first; BYO cloud account); no permanent free plan |
| **[Leostream](https://www.leostream.com/)** | Flexible connection broker and VDI orchestration platform that works across hypervisors, clouds, and physical endpoints with strong policy and access controls. | Starts at **$95.00 / user / year** (~$7.92 / user / month) or **$190.00 / desktop / year** (annual commitment, min. 25 licenses) | **30-day free trial** (full broker functionality POC license via Leostream portal or AWS Marketplace); no permanent free plan |
| **[Apporto](https://www.apporto.com/)** | Browser-based virtual desktop and application delivery platform focused on education, training, and secure remote access without client software. | Starts at **$27.00 / user / month** (annual subscription for education and enterprise environments) | **24-hour instant browser demo** or **30-day pilot program** for institutional evaluation; no permanent free plan |
| **[Amazon WorkSpaces](https://aws.amazon.com/workspaces/)** | Fully managed Desktop-as-a-Service (DaaS) on AWS offering persistent or non-persistent Windows/Linux desktops with pay-as-you-go billing and global reach. | Starts at **$21.00 / user / month** (Windows Standard flat monthly rate) or **$7.25 / month base + $0.22 / hour** (AutoStop metering; Linux starts at $19.00 / mo) | **AWS Free Tier: 3 months free** providing up to **2 Standard bundle virtual desktops** with **40 combined hours/month** (80 GB root + 50 GB user volume); no permanent free plan |
| **[Ericom Connect](https://www.ericom.com/)** | Secure remote access and VDI solution with HTML5 clients, application virtualization, and focus on zero-trust and isolation technologies. | Starts at **$80.00 / named user / year** (~$6.67 / user / month) or **$150.00 / concurrent user / year** | **30-day free trial** (evaluation license with standard HTML5 gateway and client connectors); no permanent free plan |
| **[HP Anyware (formerly Teradici)](https://www.hp.com/us-en/solutions/anyware.html)** | High-performance remote desktop protocol (PCoIP) and DaaS solution optimized for graphics-intensive workloads, hybrid deployments, and secure pixel streaming. | Starts at **$150.00 / concurrent user / year** (Anyware Standard) or **$299.00 / concurrent user / year** (Anyware Professional with GPU acceleration) | **30-day free trial** via Google Cloud / Cloud Marketplaces (BYO compute); PCoIP Management Console free forever up to **100 endpoints**; no permanent free full desktop plan |



## Open-Source GitHub Projects



- **[Apache Guacamole](https://github.com/apache/guacamole-server)**  

  Clientless remote desktop gateway supporting RDP, VNC, SSH, and more via HTML5 browser access. No client software required — the foundational open-source remote access layer for many VDI setups.



- **[IsardVDI](https://github.com/isard-vdi/isard)**  

  Full open-source KVM-based VDI platform with Docker deployment, GPU support (NVIDIA GRID), templates, SPICE/noVNC/RDP viewers, scalable hypervisors, and web management. Actively developed (main repo on GitLab).



- **[QVD (Quality Virtual Desktop)](https://github.com/theqvd/theqvd)**  

  Mature open-source Linux-focused VDI solution for delivering remote Linux desktops and applications with high scalability, NX protocol optimizations, and multi-platform clients.



- **[Ravada VDI](https://github.com/ravada-vdi/ravada)**  

  Easy-to-deploy open-source VDI broker built on KVM/libvirt and SPICE. Simple web interface for creating and managing virtual desktops — popular in education and small-to-medium deployments.



- **[abcdesktop.io](https://github.com/abcdesktopio)**  

  Open-source Kubernetes-native virtual desktop platform with remote browser isolation (RBI), remote application isolation, and containerized desktops streamed via HTML5 — modern desktopless/DaaS approach.



- **[ThinStation](https://github.com/Thinstation/thinstation)**  

  Lightweight open-source thin-client Linux distribution supporting multiple protocols (RDP, SPICE, Citrix ICA, VMware, etc.) for building cost-effective VDI endpoints.



- **[PVE-VDIClient](https://github.com/joshpatten/PVE-VDIClient)**  

  Simple open-source VDI client for Proxmox VE that connects users via SPICE to permitted VMs — designed for mass deployment and multi-cluster support.



- **[KVM-VDI](https://github.com/Seitanas/kvm-vdi)**  

  Linux-KVM based open-source VDI solution with web management, SPICE HTML5, thin-client support, and pool management (legacy but still referenced).



- **[Webmesh VDI](https://github.com/webmeshproj/webmesh-vdi)**  

  Kubernetes-native open-source Virtual Desktop Infrastructure with encrypted sessions, persistent data, audio support, RBAC, and containerized desktops.



- **[OpenVDI / related orchestration](https://github.com/PAzter1101/openVDI)**  

  Open-source Python orchestrator that scales VDI instances and provides end-user access through Guacamole.



### Additional Strong Open-Source Options



- **Hypervisor + Broker stacks**: Proxmox VE + Guacamole or SPICE clients; oVirt/RHEV + Virtesk-style management; OpenStack with GPU-accelerated VDI components.

- **Clientless gateways**: RustGuac (lightweight Guacamole alternative), MeshCentral for device + remote desktop management.

- **Protocol & tools**: FreeRDP, TigerVNC, xrdp, SPICE, and ThinLinc community editions for protocol-level building blocks.

- **Education & lightweight**: Many KVM/SPICE-based projects and containerized desktop solutions on Kubernetes.

- Community scripts for Windows VDI optimization, NVIDIA vGPU setups, and auto-scaling on Proxmox/OpenStack.

- Related: Ulteo OVD (historical open virtual desktop) and various Guacamole frontend enhancements.



**Frameworks for building custom systems**: Combine **Apache Guacamole** (or RustGuac) as the access gateway, **IsardVDI / Ravada / QVD** or **Proxmox + KVM** for the desktop layer, **Kubernetes (abcdesktop)** for cloud-native scaling, and optional GPU passthrough (mediated devices). Add LDAP/OIDC for identity and monitoring tools for production operations.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- VDI solutions must comply with security, licensing (especially Windows), and data-protection requirements.

- Self-hosted open-source VDI requires proper hypervisor licensing, storage performance, network design, GPU configuration, and ongoing security patching for production use.



---



**Made for IT administrators, MSPs, education institutions, and organizations seeking open, cost-effective desktop virtualization.**  

Let's make virtual desktops more accessible, secure, and independent.
