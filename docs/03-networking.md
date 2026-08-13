# Lab Networking

## Overview

The homelab currently uses a simple bridged network design.

The Proxmox host and the first Ubuntu VM are connected directly to the existing
home LAN.

A later phase will introduce OPNsense and a dedicated virtual lab network so
that routing, NAT, DHCP, DNS, firewalling and network segmentation can be
managed inside the lab.

---

## Current Physical Network

The Proxmox host is connected by Ethernet to the home network.

Current relevant network:

```text
192.168.0.0/24
```

Default gateway:

```text
192.168.0.1
```

The Proxmox host currently uses:

```text
pve01
192.168.0.20/24
```

The first Ubuntu VM currently receives its address through DHCP:

```text
srv01
192.168.0.104/24
```

---

## Proxmox Bridge

The physical Ethernet interface on `pve01` is:

```text
nic0
```

It does not have an IP address assigned directly.

Instead, it is attached to the Linux bridge:

```text
vmbr0
```

The Proxmox management address is assigned to `vmbr0`.

Current `/etc/network/interfaces` design:

```text
nic0
  |
  | bridge port
  v
vmbr0
  |
  +-- Proxmox management IP
  |
  +-- virtual machines
```

This allows virtual machines connected to `vmbr0` to behave like devices
connected to the physical home LAN.

Current topology:

```text
                 Home Router
                192.168.0.1
                     |
                     |
                   nic0
                     |
                   vmbr0
                  /     \
                 /       \
             pve01       srv01
        192.168.0.20   192.168.0.104
```

---

## srv01 Virtual Networking

`srv01` uses a VirtIO virtual network adapter.

The guest interface appears inside Ubuntu as:

```text
ens18
```

The current path from the VM to the physical network is:

```text
srv01
 ens18
   |
VirtIO NIC
   |
 vmbr0
   |
 nic0
   |
Home LAN
```

No VLAN tag is currently configured.

The VM therefore belongs directly to the same Layer 2 network as the Proxmox
management interface.

---

## Remote Management

`pve01` runs Tailscale.

Its current Tailscale address is:

```text
100.x.x.x
```

This allows the Proxmox host to be reached remotely without exposing SSH or the
Proxmox Web UI directly to the public Internet.

Current remote management path:

```text
Administrator workstation
          |
          | Tailscale
          v
        pve01
```

`srv01` does not currently run Tailscale and the home `192.168.0.0/24` network
is not currently advertised as a Tailscale subnet route.

Therefore remote SSH access to `srv01` uses `pve01` as a jump host.

```text
Administrator workstation
          |
          | Tailscale
          v
        pve01
          |
          | 192.168.0.0/24
          v
        srv01
```

SSH `ProxyJump` allows this path to be used transparently from the client.

Example:

```bash
ssh srv01
```

The SSH client configuration handles the intermediate connection through
`pve01`.

---

## Current Security Boundaries

At present, the lab VMs and Proxmox management interface share the same
`192.168.0.0/24` network.

This is simple and useful during the initial build but provides limited network
segmentation.

Current design:

```text
Home LAN
   |
   +-- pve01
   |
   +-- srv01
```

The long-term goal is to separate workload systems from the Proxmox management
network.

---

## Planned OPNsense Architecture

A future phase will introduce a second Proxmox bridge:

```text
vmbr1
```

Unlike `vmbr0`, `vmbr1` will not initially be connected to a physical network
interface.

It will act as an internal virtual switch for the isolated lab network.

Planned topology:

```text
                     HOME LAN
                  192.168.0.0/24
                         |
                       vmbr0
                         |
                     OPNsense
                    /       \
                  WAN       LAN
                   |         |
                vmbr0      vmbr1
                             |
                       LAB NETWORK
                             |
                  +----------+----------+
                  |                     |
                srv01                client01
```

OPNsense will provide services such as:

- routing
- NAT
- DHCP
- DNS forwarding/resolution
- firewall policy
- network segmentation

`srv01` will eventually be moved from `vmbr0` to the protected network behind
OPNsense.

---

## Why Use Two Bridges?

The two bridges will represent different network zones.

### vmbr0

Connected to the physical home network.

Purpose:

- Proxmox management
- OPNsense WAN
- upstream connectivity

### vmbr1

Internal virtual network with no physical interface.

Purpose:

- lab servers
- test clients
- isolated infrastructure workloads

The resulting traffic path will be:

```text
srv01
   |
 vmbr1
   |
OPNsense
   |
 vmbr0
   |
Home network / Internet
```

This ensures that traffic entering or leaving the lab network must pass through
the virtual firewall/router.

---

## Planned Learning Objectives

The network design will be used to practise:

- Linux bridges
- virtual network adapters
- IPv4 subnetting
- routing
- DHCP
- DNS
- NAT
- firewall rules
- network segmentation
- troubleshooting with `ip`
- routing table inspection
- socket inspection with `ss`
- packet capture with `tcpdump`
- connectivity testing with `ping`, `curl` and `nc`

Future phases may also introduce:

- VLANs
- Tailscale subnet routing
- raw WireGuard
- additional isolated networks
