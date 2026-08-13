# Proxmox Host - pve01

## Purpose

`pve01` is the primary hypervisor for this infrastructure homelab.

The host is intended to remain focused on virtualization and infrastructure
management. Application workloads and experimental services are deployed
inside virtual machines rather than directly on the Proxmox host.

## Hardware

| Component | Specification |
|---|---|
| System | HP EliteDesk 800 G3 DM 35W |
| CPU | Intel Core i5-7500T @ 2.70 GHz |
| CPU topology | 4 cores / 4 threads |
| Memory | 16 GB DDR4-2400 |
| Memory configuration | 2 x 8 GB |
| Storage | Fanxiang S101 500 GB SSD |
| Network | Integrated Ethernet |

Intel VT-x hardware virtualization is available and enabled.

## Hypervisor

- Platform: Proxmox VE
- Proxmox version: 9.2.2
- Hostname: `pve01`
- Base system: Debian Trixie
- Filesystem for Proxmox root: ext4

## Storage Layout

The physical SSD is approximately 466 GiB after unit conversion.

Proxmox created an LVM-based storage layout:

- `pve-root`: approximately 96 GiB
- `pve-swap`: 8 GiB
- `local-lvm`: approximately 338 GiB LVM-thin pool

Proxmox storage currently consists of:

### local

Directory-based storage located on the Proxmox root filesystem.

Used primarily for:

- ISO images
- VM/container templates
- backups where appropriate

Approximate capacity: 94 GiB.

### local-lvm

LVM-thin storage used for VM and container disks.

Approximate usable capacity: 338 GiB.

Thin provisioning allows virtual disks to be allocated a maximum size
without immediately consuming their full allocated capacity.

## Networking

The physical Ethernet interface is `nic0`.

The Proxmox management interface is attached to Linux bridge `vmbr0`.

Current topology:

```text
Home LAN
   |
 nic0
   |
 vmbr0
   |
 pve01
