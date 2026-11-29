# Infrastructure Operations Home Lab

A hands-on infrastructure homelab built around Proxmox VE, Linux administration,
virtual networking, security, monitoring and troubleshooting.

The goal of this project is not simply to run self-hosted applications. It is
being built as a practical environment for developing and documenting skills
relevant to infrastructure support, NOC, data centre, Linux and junior systems
administration roles.

## Current Architecture

The lab currently runs on a single HP EliteDesk mini PC.

```text
Remote Administrator
        |
        | Tailscale
        v
      pve01
   Proxmox VE Host
        |
        | vmbr0
        v
   Home Network
        |
        +---- srv01
              Ubuntu Server
              |
              +-- OpenSSH
              +-- QEMU Guest Agent
              +-- Nginx
```

Remote access to internal VMs is currently performed using `pve01` as an SSH
jump host.

## Hardware

### pve01

- HP EliteDesk 800 G3 DM 35W
- Intel Core i5-7500T
- 4 cores / 4 threads
- 16 GB DDR4
- 500 GB SSD
- Proxmox VE 9

## Current Virtual Machines

| VM | Role | Resources | Status |
|---|---|---|---|
| `srv01` | General-purpose Ubuntu Server | 2 vCPU / 3 GB RAM / 40 GB disk | Running |

## What Has Been Implemented

### Proxmox

- Proxmox VE installed on bare metal
- LVM-thin VM storage
- Linux bridge networking
- named administrator account
- SSH public-key authentication
- password-based SSH disabled
- direct root SSH disabled
- remote management over Tailscale

### srv01

- Ubuntu Server 26.04 LTS
- VirtIO network and storage devices
- QEMU Guest Agent
- LVM storage
- SSH public-key authentication
- SSH hardening
- `pve01` configured as an SSH jump host
- Nginx web server
- SSH local port forwarding for remote service access

### Automation

- Ansible baseline playbook for `srv01`: updates, packages, automatic security
  updates, SSH hardening and service state
- SSH config validated with `sshd -t` before every reload
- Idempotent: a repeat run reports no changes
- See [`docs/04-automation.md`](docs/04-automation.md)

## Troubleshooting

The project also documents incidents and troubleshooting rather than only the
final working configuration.

One example involved an apparent SSH connectivity problem to `srv01` while
working remotely.

The investigation used:

- `ip`
- `ss`
- `ufw`
- `tcpdump`
- routing-table inspection
- same-subnet connectivity testing

The issue was eventually traced to the remote workstation routing traffic for
the private server address through its local Wi-Fi gateway instead of the
Tailscale network.

The solution was to use `pve01` as an SSH jump host.

See:

[`docs/incidents.md`](docs/incidents.md)

## Documentation

Detailed build documentation is available here:

- [Proxmox Host](docs/01-proxmox-host.md)
- [Ubuntu Server - srv01](docs/02-srv01-ubuntu.md)
- [Networking](docs/03-networking.md)
- [Automation - Ansible Baseline](docs/04-automation.md)
- [Incident & Troubleshooting Log](docs/incidents.md)

## Planned Architecture

The next major phase introduces OPNsense and a dedicated internal lab network.

```text
                  Home Network
                       |
                     vmbr0
                       |
                   OPNsense
                  /        \
                WAN        LAN
                 |          |
               vmbr0      vmbr1
                            |
                      Lab Network
                            |
                 +----------+----------+
                 |                     |
               srv01                client01
```

This will provide a controlled environment for practising:

- routing
- NAT
- DHCP
- DNS
- firewall policies
- network segmentation
- Linux server administration
- monitoring
- logging
- backup and recovery
- incident response

## Roadmap

- [x] Install and configure Proxmox VE
- [x] Configure secure remote administration
- [x] Deploy first Ubuntu Server VM
- [x] Configure SSH jump-host access
- [x] Deploy initial Nginx service
- [x] Begin infrastructure documentation
- [ ] Deploy OPNsense
- [ ] Create isolated virtual lab network
- [ ] Deploy Linux client/test VM
- [ ] Configure DHCP and DNS
- [ ] Implement firewall policies
- [ ] Deploy Prometheus and Grafana
- [ ] Introduce Docker workloads
- [ ] Implement backup and restore testing
- [ ] Create deliberate failure scenarios
- [x] Introduce configuration automation (Ansible baseline for `srv01`)

## Documentation & Privacy

This repository contains public-facing documentation of the homelab rather
than verbatim copies of the live environment.

For security and privacy:

- administrative usernames are generalized
- overlay/VPN addresses are redacted
- credentials, authentication keys and tokens are never included
- private RFC1918 addresses may be retained where they are useful for
  explaining network architecture

Configuration examples are therefore representative of the environment but
may intentionally omit or generalize identifying values.

## Project Principles

This lab is intentionally built around infrastructure fundamentals rather than
deploying a large number of applications.

The focus is on understanding:

1. how systems are connected
2. how services operate
3. how they are secured
4. how they are monitored
5. how failures are diagnosed
6. how systems can be recovered and automated

The environment is a homelab and is not intended to represent a complete
production architecture.
