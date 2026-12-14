<div align="center">
  <img src="assets/banner.svg" alt="Daniel Gustafsson, Infrastructure Operator. Hardware at heart, developer by quirk" width="100%" />
</div>

<p align="center">
  <em>IT infrastructure specialist in training. I run a three-server Proxmox homelab and a production Hetzner stack,<br/>and I build the tooling that makes access, provisioning and operations verifiable.</em>
</p>

<div align="center">
  <img src="https://skillicons.dev/icons?i=linux,bash,powershell,docker,ansible,terraform,go,python,grafana,prometheus,cloudflare,githubactions,azure,git&perline=14" alt="Linux, Bash, PowerShell, Docker, Ansible, Terraform, Go, Python, Grafana, Prometheus, Cloudflare, GitHub Actions, Azure, Git" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/Open_to-LIA_%2F_Internship%2C_autumn_2027-2d6a4f?style=for-the-badge" alt="Open to LIA / Internship, autumn 2027" />
  <img src="https://img.shields.io/badge/Location-J%C3%B6nk%C3%B6ping_%26_Remote-0d1117?style=for-the-badge" alt="Jönköping & Remote" />
</div>

---

## 🔑 certlease: current main project

**[certlease](https://certlease.tech)** (formerly keyroster, [source on GitHub](https://github.com/Labontese/keyroster)) is a self-hosted SSH certificate authority and access roster, written in Go. It issues, renews and revokes short-lived OpenSSH certificates and keeps a tamper-evident audit log, so you can answer *who has access to what* and take that access away. Hosts pick up a revocation about a minute later, on their next poll.

- **Trust core:** an offline trust root, a separate signer process that holds the CA keys, and a Merkle audit log that can be verified across key changes.
- **Certificates for people, hosts and machines:** passkey login for people, certificates that hosts renew by themselves, and identities for automation such as CI runners.
- **Key rotation:** planned changes of the CA keys and the log key, and emergency replacement of a compromised CA key.
- **Hardware-backed keys:** PKCS#11, TPM and PIV (smart card) backends, tested in CI against simulated hardware. Validation on real devices remains to be done.
- **Supply chain:** CI, CodeQL, OpenSSF Scorecard and Dependabot; 140+ merged pull requests so far.
- **Planned:** finding the plain SSH keys that still grant access outside the CA, and two-person approval.
- **How it is built:** AI agents write much of the code. I decide what to build, make the architecture and security decisions, and set the requirements for tests and review.
- **Status:** pre-alpha, developed in public, Apache 2.0. No release and no independent security review yet, and much of it has not been run on real hosts.

Read the [architecture and threat model](https://certlease.tech/security) or the [design decisions](https://github.com/Labontese/keyroster/blob/main/docs/adr/README.md).

[![CI](https://github.com/Labontese/keyroster/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Labontese/keyroster/actions/workflows/ci.yml)
[![E2E](https://github.com/Labontese/keyroster/actions/workflows/e2e.yml/badge.svg?branch=main)](https://github.com/Labontese/keyroster/actions/workflows/e2e.yml)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/Labontese/keyroster/badge)](https://scorecard.dev/viewer/?uri=github.com/Labontese/keyroster)

---

## 🎓 IT Infrastructure Secure Cloud @ [Chas Academy](https://chasacademy.se)

2026-2028 · 425 YH credits · Linux, networking and security, cloud (Azure/AWS/GCP), containers, datacenter hardware and automation.

Coursework is built as code on my own Proxmox cluster:

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[ISCX26-boiler-room-proxmox](https://github.com/Labontese/ISCX26-boiler-room-proxmox)** | Active Directory, a Samba backup target and Windows Server Backup, provisioned end to end. | Terraform · Proxmox · Windows Server |
| **[ISCX26-fordjupning](https://github.com/Labontese/ISCX26-fordjupning)** | Traffic flow, Linux and Windows permissions, and handover documentation. | Linux · Windows · Docs |
| **[ISCX26-vm-provisioner](https://github.com/Labontese/ISCX26-vm-provisioner)** | One-command Proxmox VMs: cloud-init, static IP, SSH keys, Tailscale or Cloudflare Tunnel. | Bash · Proxmox |

---

## 🧰 Other infrastructure projects

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[ovs-lab](https://github.com/Labontese/ovs-lab)** | Open vSwitch sandbox: port mirroring, OpenFlow, sFlow and VLANs in an isolated bridge. | OVS · Proxmox |
| **[server-example](https://github.com/Labontese/server-example)** | Single-server Docker Compose stack behind Traefik v3 with auto-SSL and monitoring. | Docker · Traefik |
| **[redblue-homelab-agents](https://github.com/Labontese/redblue-homelab-agents)** | Red and blue team agents running a purple-team loop against my own homelab. | Security · Automation |

---

## 🧭 What I have worked with

| Area | Work with regularly | Have explored |
| :--- | :--- | :--- |
| **Virtualisation & automation** | Proxmox VE, Terraform, cloud-init | Ansible, Windows templates |
| **Containers** | Docker, Docker Compose, Traefik | K3s (Kubernetes) |
| **Networking** | pfSense, Juniper EX, VLANs, Tailscale, Cloudflare Tunnel | Open vSwitch, OpenFlow, OpenWrt, phpIPAM |
| **Systems** | Linux, Windows | Windows Server, Active Directory, Samba |
| **Identity & security** | SSH certificates, SSH access as code, Authelia 2FA | OpenLDAP, Wazuh |
| **Observability** | Grafana, Prometheus, Loki | VictoriaMetrics, sFlow |
| **Cloud** | Hetzner, Cloudflare | Azure |
| **Code & tools** | TypeScript, Bash, PowerShell, Git, GitHub Actions | Go, Python, Forgejo, n8n, local LLMs with Ollama |

---

## 🌐 Homelab

Three Dell PowerEdge servers on a segmented 10 GbE network. No inbound ports are open: everything that is published goes through Cloudflare Tunnel, and remote administration goes through Tailscale.

![Global Architecture](assets/network_render_3d.png)

```mermaid
graph TD
    WAN((☁️ Internet))
    FW[🔒 pfSense<br/>Dell R240]
    Core[⚡ Juniper EX4200]

    subgraph Compute ["🔥 Compute"]
        Prox[Proxmox VE<br/>Dell R730xd]
    end

    subgraph Storage ["💾 Storage"]
        NAS[TrueNAS<br/>Dell T430]
        PBS[Proxmox Backup Server]
    end

    WAN <==> FW
    FW <==> Core
    Core == 10 GbE ==> Prox
    Core == 10 GbE ==> NAS
    Prox -.-> PBS
```

| Area | What runs |
| :--- | :--- |
| **Network** | pfSense, Juniper EX4200, 11 VLANs (management, servers, clients, labs, guest and an isolated business zone), Proxmox SDN |
| **Compute** | Proxmox VE on 2× Xeon E5-2680 v4, ZFS, VMs and LXC containers provisioned with Terraform and cloud-init |
| **Storage & backup** | TrueNAS over NFS, Proxmox Backup Server |
| **Observability** | Grafana, VictoriaMetrics, Loki and node-exporter on the core hosts, with alert rules |
| **Directory & DNS** | OpenLDAP, Technitium DNS |
| **Access** | Cloudflare Tunnel, Tailscale, SSH keys managed as code |

---

## ☁️ Production: Holm Digital

I set up the production stack for Holm Digital on a Hetzner dedicated server, and I run and maintain it: Traefik with automatic TLS, Authelia 2FA, 21 containerised services on three isolated networks, Prometheus, Loki and Grafana, and age-encrypted offsite backups.

I also develop the open-source [HolmDigital A11y Suite](https://github.com/holmdigital/a11y-hd), which maps WCAG failures to national accessibility law:
[`@holmdigital/engine`](https://www.npmjs.com/package/@holmdigital/engine) ·
[`@holmdigital/components`](https://www.npmjs.com/package/@holmdigital/components) ·
[`@holmdigital/standards`](https://www.npmjs.com/package/@holmdigital/standards)
