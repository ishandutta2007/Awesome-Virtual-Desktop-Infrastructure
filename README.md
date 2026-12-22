# 🖥️ Awesome Virtual Desktop Infrastructure (VDI)

<div align="center">

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Virtual Desktop Infrastructure Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Virtual-Desktop-Infrastructure/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Virtual-Desktop-Infrastructure?style=flat-square&logo=github" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Virtual-Desktop-Infrastructure/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Virtual-Desktop-Infrastructure?style=flat-square&logo=github" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Virtual-Desktop-Infrastructure/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Virtual-Desktop-Infrastructure/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square" alt="License"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

<p align="center">
  <strong>A curated list of awesome Virtual Desktop Infrastructure (VDI), Desktop-as-a-Service (DaaS), Application Virtualization, Clientless Remote Access, and Secure Endpoint solutions.</strong>
</p>

<p align="center">
  <em>Updated regularly with production-grade SaaS platforms, self-hosted open-source stacks, and deployment guides.</em>
</p>

</div>

---

## 🔍 Overview & Ecosystem

**Virtual Desktop Infrastructure (VDI)** and **Desktop-as-a-Service (DaaS)** enable organizations to host desktop operating systems and applications inside virtual machines or containers running on centralized servers or cloud infrastructure. Remote users access these desktops over high-performance display protocols (**RDP**, **HDX/ICA**, **Blast Extreme**, **PCoIP**, **SPICE**, **WebRTC**, or **HTML5 Canvas**).

### 🎯 Key Use Cases & Capabilities
- 🏢 **Enterprise Remote Work & Telework**: Secure BYOD and contractor access with zero local data footprint.
- 🎓 **Higher Education & Computer Labs**: Provision standardized course lab environments on demand.
- 🎨 **GPU Workstations & 3D Rendering**: Stream high-performance CAD, 3D animation, and ML environments with NVIDIA vGPU.
- 🔒 **Zero Trust & Remote Browser Isolation (RBI)**: Secure browsing and application isolation from malware and data leakage.
- 💻 **MSP & Multi-Tenant Desktop Delivery**: Centralized management across heterogeneous hypervisors and clouds.

---

## 📑 Table of Contents

- [☁️ SaaS & Hosted DaaS Platforms](#️-saas--hosted-daas-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🛠️ Protocol & Gateway Architecture Options](#️-protocol--gateway-architecture-options)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [⚠️ Disclaimer](#️-disclaimer)

---

## ☁️ SaaS & Hosted DaaS Platforms

Enterprise and cloud-hosted Virtual Desktop and Application Virtualization platforms. Sorted by company size / market valuation (descending).

| Platform / Product | Company Size (Valuation / Revenue) | Starting Price | Free Tier / Free Trial Limits | Description |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon WorkSpaces](https://aws.amazon.com/workspaces/)** | **~$2.0T+ Market Cap**<br>*(Parent: Amazon.com, Inc. • ~$620B Annual Revenue)* | Starts at **$21.00 / user / month** (Windows Standard flat rate) or **$7.25 / month base + $0.22 / hour** (AutoStop metering; Linux from $19.00 / mo) | **AWS Free Tier: 3 months free** providing up to **2 Standard bundle virtual desktops** with **40 combined hours/month** (80 GB root + 50 GB user volume); no permanent free plan | Fully managed Desktop-as-a-Service (DaaS) on AWS offering persistent or non-persistent Windows/Linux desktops with pay-as-you-go billing and global reach. |
| **[HP Anyware](https://www.hp.com/us-en/solutions/anyware.html)** *(formerly Teradici)* | **~$35.0B Market Cap**<br>*(Parent: HP Inc. • ~$53.6B Annual Revenue)* | Starts at **$150.00 / concurrent user / year** (Anyware Standard) or **$299.00 / concurrent user / year** (Anyware Professional with GPU acceleration) | **30-day free trial** via Google Cloud / Cloud Marketplaces (BYO compute); PCoIP Management Console free forever up to **100 endpoints**; no permanent free full desktop plan | High-performance remote desktop protocol (PCoIP) and DaaS solution optimized for graphics-intensive workloads, hybrid deployments, and secure pixel streaming. |
| **[Ericom Connect](https://www.ericom.com/)** | **~$20.0B Market Cap**<br>*(Parent: Ericsson / Cradlepoint • ~$25.0B Annual Revenue)* | Starts at **$80.00 / named user / year** (~$6.67 / user / month) or **$150.00 / concurrent user / year** | **30-day free trial** (evaluation license with standard HTML5 gateway and client connectors); no permanent free plan | Secure remote access and VDI solution with HTML5 clients, application virtualization, and focus on zero-trust and isolation technologies. |
| **[Citrix Virtual Apps and Desktops / Citrix DaaS](https://www.citrix.com/)** | **$16.5B Buyout Valuation**<br>*(Parent: Cloud Software Group • ~$3.8B Annual Revenue)* | Starts at **$10.00 – $13.00 / user / month** (Citrix DaaS Standard; annual commitment, min. 25 users; cloud infrastructure billed separately) | **60-day free trial** for Citrix Cloud services (or **7-day free trial** for Citrix DaaS Standard for Azure POC); no permanent free plan | Enterprise leader in VDI and application virtualization with HDX protocol, hybrid cloud support, fine-grained policies, and broad peripheral/GPU compatibility. |
| **[Nutanix Frame (Dizzion Frame)](https://www.nutanix.com/products/frame)** | **$15.5B Market Cap**<br>*(Nutanix, Inc. • ~$2.15B Annual Revenue; acquired by Dizzion)* | Starts at **$21.00 / user / month** (plus BYO cloud compute on AWS, Azure, GCP, or on-premises Nutanix AHV) | **30-day free trial** capped at **$25 in cloud usage consumption** (whichever is reached first; BYO cloud account); no permanent free plan | Cloud-native, browser-first VDI/DaaS platform with HTML5 access, multi-cloud support, and simplified management for Windows and Linux desktops. |
| **[VMware Horizon (Omnissa Horizon)](https://www.omnissa.com/)** | **$4.0B Acquisition Valuation**<br>*(Parent: Omnissa / KKR • ~$1.5B Annual Revenue)* | Starts at **$4.67 / user / month** (Apps Standard subscription) or **$1,500.00 / year** (10-concurrent-user starter term bundle) | **30-day free trial** (available for Horizon Cloud on Azure / POC evaluation via Omnissa Tech Zone & Marketplace); no permanent free plan | Mature VDI platform with Blast Extreme protocol, strong vSphere integration, hybrid/multi-cloud delivery, and advanced desktop/application management. |
| **[Parallels RAS](https://www.parallels.com/products/ras/)** | **~$1.0B Valuation**<br>*(Parent: Alludo / KKR • ~$400M Annual Revenue)* | Starts at **$99.99 / concurrent user / year** (~$8.33 / user / month; 1-year prepaid subscription) | **30-day free trial** limited to **50 concurrent users** (full features included, no credit card required); no permanent free plan | All-in-one Remote Application Server for VDI, RDSH, published apps, and hybrid environments — known for ease of use and multi-hypervisor support. |
| **[Leostream](https://www.leostream.com/)** | **~$50M Valuation (Est.)**<br>*(Leostream Corp. • ~$15M–$20M Annual Revenue)* | Starts at **$95.00 / user / year** (~$7.92 / user / month) or **$190.00 / desktop / year** (annual commitment, min. 25 licenses) | **30-day free trial** (full broker functionality POC license via Leostream portal or AWS Marketplace); no permanent free plan | Flexible connection broker and VDI orchestration platform that works across hypervisors, clouds, and physical endpoints with strong policy and access controls. |
| **[Apporto](https://www.apporto.com/)** | **~$35M Valuation (Est.)**<br>*(Apporto Corp. • ~$10M–$15M Annual Revenue)* | Starts at **$27.00 / user / month** (annual subscription for education and enterprise environments) | **24-hour instant browser demo** or **30-day pilot program** for institutional evaluation; no permanent free plan | Browser-based virtual desktop and application delivery platform focused on education, training, and secure remote access without client software. |

---

## 🔓 Open-Source GitHub Projects

Self-hosted Virtual Desktop Infrastructure platforms, connection brokers, clientless gateways, and remote streaming engines. Sorted by GitHub stars (descending).

- **[RustDesk](https://github.com/rustdesk/rustdesk)** [![Stars](https://img.shields.io/github/stars/rustdesk/rustdesk?style=social&color=white)](https://github.com/rustdesk/rustdesk/stargazers)  
  ⚡ *The open-source remote desktop software and self-hosted alternative to TeamViewer & AnyDesk.* Features end-to-end encryption, self-hosted relay servers, file transfer, and multi-platform clients (Windows, macOS, Linux, Android, iOS, and Web).

- **[noVNC](https://github.com/novnc/noVNC)** [![Stars](https://img.shields.io/github/stars/novnc/noVNC?style=social&color=white)](https://github.com/novnc/noVNC/stargazers)  
  🌐 *HTML5 VNC client library and web application.* Connects to any standard VNC server via WebSockets and HTML5 Canvas, providing browser-based graphical remote desktop access without browser plugins or client software.

- **[FreeRDP](https://github.com/FreeRDP/FreeRDP)** [![Stars](https://img.shields.io/github/stars/FreeRDP/FreeRDP?style=social&color=white)](https://github.com/FreeRDP/FreeRDP/stargazers)  
  📡 *High-performance, portable open-source implementation of the Remote Desktop Protocol (RDP).* Serves as the core protocol engine for countless commercial and open-source VDI clients, gateways, and mobile apps.

- **[TigerVNC](https://github.com/TigerVNC/tigervnc)** [![Stars](https://img.shields.io/github/stars/TigerVNC/tigervnc?style=social&color=white)](https://github.com/TigerVNC/tigervnc/stargazers)  
  🐯 *High-speed, platform-neutral VNC implementation.* Engineered for high performance with 3D applications, video streaming, and remote graphical desktop control with TLS encryption.

- **[MeshCentral](https://github.com/Ylianst/MeshCentral)** [![Stars](https://img.shields.io/github/stars/Ylianst/MeshCentral?style=social&color=white)](https://github.com/Ylianst/MeshCentral/stargazers)  
  🛠️ *Complete web-based remote monitoring and management (RMM) and remote desktop platform.* Remotely manage, control, and stream desktops and devices from any web browser over local networks or behind NAT/firewalls.

- **[xrdp](https://github.com/neutrinolabs/xrdp)** [![Stars](https://img.shields.io/github/stars/neutrinolabs/xrdp?style=social&color=white)](https://github.com/neutrinolabs/xrdp/stargazers)  
  🐧 *Open-source Remote Desktop Protocol (RDP) server for Linux.* Allows native Windows Remote Desktop Connection clients to connect to X11/Wayland desktop environments with two-way clipboard, audio redirection, and drive redirection.

- **[KasmVNC](https://github.com/kasmtech/KasmVNC)** [![Stars](https://img.shields.io/github/stars/kasmtech/KasmVNC?style=social&color=white)](https://github.com/kasmtech/KasmVNC/stargazers)  
  🚀 *Modern web-native VNC rendering engine built for the browser.* Employs WebSockets, WebAssembly (Wasm), and WebRTC for fluid video streaming, dynamic resolution scaling, clipboard sharing, and granular authentication.

- **[Apache Guacamole](https://github.com/apache/guacamole-server)** [![Stars](https://img.shields.io/github/stars/apache/guacamole-server?style=social&color=white)](https://github.com/apache/guacamole-server/stargazers)  
  🥑 *Clientless remote desktop gateway supporting RDP, VNC, and SSH via HTML5.* Eliminates the need for client-side plugins or agents, making it the bedrock gateway layer for modern open-source VDI deployments.

- **[PVE-VDIClient](https://github.com/joshpatten/PVE-VDIClient)** [![Stars](https://img.shields.io/github/stars/joshpatten/PVE-VDIClient?style=social&color=white)](https://github.com/joshpatten/PVE-VDIClient/stargazers)  
  📦 *Multi-platform VDI client tailored for Proxmox Virtual Environment (PVE).* Delivers automated VM discovery, multi-cluster authentication, and direct SPICE session orchestration for end-user workstations.

- **[TurboVNC](https://github.com/TurboVNC/turbovnc)** [![Stars](https://img.shields.io/github/stars/TurboVNC/turbovnc?style=social&color=white)](https://github.com/TurboVNC/turbovnc/stargazers)  
  🏎️ *High-speed 3D- and video-optimized VNC distribution.* Features hardware-accelerated JPEG compression, multi-monitor support, and VirtualGL integration for CAD, medical imaging, and VFX streaming.

- **[Thinstation](https://github.com/Thinstation/thinstation)** [![Stars](https://img.shields.io/github/stars/Thinstation/thinstation?style=social&color=white)](https://github.com/Thinstation/thinstation/stargazers)  
  💾 *Lightweight, modular open-source thin-client Linux OS distribution.* Boots bare-metal hardware directly into locked-down virtual desktop environments (RDP, Citrix ICA, VMware Horizon, SPICE, and Guacamole).

- **[Ravada VDI](https://github.com/UPC/ravada)** [![Stars](https://img.shields.io/github/stars/UPC/ravada?style=social&color=white)](https://github.com/UPC/ravada/stargazers)  
  🏫 *Easy-to-deploy open-source VDI broker built on KVM/libvirt and SPICE.* Features an intuitive web interface for deploying, cloning, and managing virtual desktops — widely used in university labs and training centres.

- **[Webmesh VDI](https://github.com/webmeshproj/webmesh-vdi)** [![Stars](https://img.shields.io/github/stars/webmeshproj/webmesh-vdi?style=social&color=white)](https://github.com/webmeshproj/webmesh-vdi/stargazers)  
  🕸️ *Kubernetes-native open-source Virtual Desktop Infrastructure.* Features encrypted WireGuard sessions, persistent storage volumes, RBAC policies, and containerized desktop streaming.

- **[IsardVDI](https://github.com/isard-vdi/isard)** [![Stars](https://img.shields.io/github/stars/isard-vdi/isard?style=social&color=white)](https://github.com/isard-vdi/isard/stargazers)  
  🏗️ *Full open-source KVM-based VDI platform with Docker deployment.* Includes NVIDIA GRID vGPU support, template inheritance, SPICE/noVNC/RDP viewers, multi-hypervisor clustering, and granular administrative controls.

- **[KVM-VDI](https://github.com/Seitanas/kvm-vdi)** [![Stars](https://img.shields.io/github/stars/Seitanas/kvm-vdi?style=social&color=white)](https://github.com/Seitanas/kvm-vdi/stargazers)  
  🎛️ *Linux-KVM based open-source VDI broker.* Features web administration, SPICE HTML5 streaming, thin-client support, and automated desktop pool provisioning.

- **[QVD (Quality Virtual Desktop)](https://github.com/theqvd/theqvd)** [![Stars](https://img.shields.io/github/stars/theqvd/theqvd?style=social&color=white)](https://github.com/theqvd/theqvd/stargazers)  
  🐧 *Scalable open-source Linux VDI platform.* Delivers high-performance virtual Linux desktops and applications using NX protocol optimizations across low-bandwidth WAN connections.

- **[Selkies VDI](https://github.com/selkies-project/selkies-vdi)** [![Stars](https://img.shields.io/github/stars/selkies-project/selkies-vdi?style=social&color=white)](https://github.com/selkies-project/selkies-vdi/stargazers)  
  🎮 *Cloud-native WebRTC streaming platform for Linux desktops and GPU apps.* Delivers ultra-low-latency 60 FPS remote desktop streaming for gaming, rendering, and graphics workstations in standard browsers.

- **[abcdesktop.io](https://github.com/abcdesktopio/abcdesktopio)** [![Stars](https://img.shields.io/github/stars/abcdesktopio/abcdesktopio?style=social&color=white)](https://github.com/abcdesktopio/abcdesktopio/stargazers)  
  ☸️ *Open-source Kubernetes-native virtual desktop and remote containerized app streaming platform.* Provides Remote Browser Isolation (RBI), granular container isolation, and HTML5 desktop streaming without local fat clients.

- **[openVDI](https://github.com/PAzter1101/openVDI)** [![Stars](https://img.shields.io/github/stars/PAzter1101/openVDI?style=social&color=white)](https://github.com/PAzter1101/openVDI/stargazers)  
  🐍 *Python-based open-source VDI orchestrator.* Manages hypervisor VM lifecycles and provisions secure end-user desktop access through Apache Guacamole.

- **[Aglit](https://aglit.ai)** [![Stars](https://img.shields.io/github/stars/Aglit-AI/monorepo?style=social&color=white)](https://github.com/Aglit-AI/monorepo/stargazers)  
  🖥️ *Open-core remote desktop for Macs and Windows PCs.* Watch a coding agent work and take control from a phone or browser. The [Tailscale self-hosting preview](https://github.com/Aglit-AI/monorepo#self-host-on-your-tailnet) requires a server build from source.

---

## 🛠️ Protocol & Gateway Architecture Options

When designing a production-grade self-hosted or hybrid VDI architecture, consider these protocol and broker pairings:

```
┌─────────────────────────────────────────────────────────────┐
│                    End-User Access Layer                    │
│   (HTML5 Browser / Dedicated Client / Lightweight Thin OS)   │
└──────────────────────────────┬──────────────────────────────┘
                               │
               (HTTPS / WebSockets / WebRTC / RDP)
                               │
┌──────────────────────────────▼──────────────────────────────┐
│                  Gateway & Broker Layer                     │
│   • Apache Guacamole / MeshCentral / KasmVNC / RustDesk     │
│   • Ravada Broker / IsardVDI Controller / PVE-VDIClient     │
└──────────────────────────────┬──────────────────────────────┘
                               │
                 (libvirt / API / SSH / SPICE)
                               │
┌──────────────────────────────▼──────────────────────────────┐
│               Hypervisor & Container Compute                │
│   • Proxmox VE (PVE)  • KVM / QEMU  • Kubernetes Cluster   │
│   • OpenStack         • VMware ESXi • Docker / Podman       │
└─────────────────────────────────────────────────────────────┘
```

- **Clientless Web Access**: Pair **Apache Guacamole** or **KasmVNC** with **Proxmox VE / KVM** for zero-install browser access.
- **Enterprise High-Performance 3D/VFX**: Pair **TurboVNC** or **Selkies WebRTC** with NVIDIA vGPU-enabled KVM hosts.
- **Academic & Lab Environments**: Use **Ravada VDI** or **IsardVDI** for rapid golden-image provisioning and instant VM cloning.
- **Endpoint Transformation**: Flash old hardware with **Thinstation** to transform aging laptops/desktops into thin clients.

---

## 🤝 How to Contribute

Contributions are welcome! Please follow these simple steps:

1. 🍴 Fork the repository.
2. 📝 Add or update an entry in [`README.md`](README.md):
   - Include platform name, official URL, and concise description.
   - For SaaS products, include company valuation/revenue, starting price, and specific free trial/tier limits.
   - For Open-Source projects, include the GitHub repository link and star badge.
3. 🚀 Submit a Pull Request with a clear explanation of your additions.

⭐ **Star the repo** if you find it helpful!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Virtual-Desktop-Infrastructure&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Virtual-Desktop-Infrastructure&type=date&legend=top-left)

---

## ⚠️ Disclaimer

- This is a **community-curated** list for educational and informational purposes — inclusion does not imply commercial endorsement.
- Virtual desktop infrastructure must comply with applicable software licensing agreements (especially Microsoft Windows client & server OS licenses), regulatory mandates, and data protection requirements (GDPR, HIPAA, SOC 2).
- Self-hosted VDI environments require proper hypervisor configuration, low-latency network topology, storage IOPS sizing (prefer NVMe/SSD pools), and ongoing security patching.

---

<div align="center">

**Made with ❤️ for IT administrators, Cloud Architects, MSPs, and DevOps Engineers building next-generation virtual workplaces.**

</div>
