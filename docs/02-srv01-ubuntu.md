# Ubuntu Server - srv01

## Purpose

`srv01` is the first general-purpose Linux workload server in the homelab.

It is used for:

- Linux system administration practice
- web services
- container experiments
- monitoring agents
- automation
- backup and recovery testing
- troubleshooting exercises

Application workloads are deployed here rather than directly on the Proxmox
hypervisor.

## Virtual Machine Configuration

| Setting | Value |
|---|---|
| Proxmox VM ID | 100 |
| Hostname | `srv01` |
| Operating system | Ubuntu Server 26.04 LTS |
| vCPU | 2 |
| CPU type | `host` |
| Memory | 3072 MiB |
| Virtual disk | 40 GiB |
| Storage | `local-lvm` |
| Disk bus | SCSI |
| SCSI controller | VirtIO SCSI single |
| I/O thread | Enabled |
| Discard/TRIM | Enabled |
| Network adapter | VirtIO |
| Bridge | `vmbr0` |
| QEMU Guest Agent | Enabled |

The VM uses paravirtualized VirtIO devices rather than emulated legacy
hardware where appropriate.

## Current Networking

The VM is currently connected directly to the home LAN through the Proxmox
bridge `vmbr0`.

```text
Home LAN
   |
 vmbr0
   |
 srv01
```

Current address:

```text
192.168.0.120/24
```

The address is currently assigned by DHCP. It changed from `192.168.0.104`
while the VM was powered off (see INC-003), so a DHCP reservation is planned.

This configuration is temporary. A future phase of the lab will place
`srv01` behind an OPNsense firewall on a dedicated virtual lab network.

## Storage Layout

The VM has a 40 GiB virtual disk presented as `/dev/sda`.

Ubuntu created the following layout:

```text
/dev/sda
├── /dev/sda1        boot-related partition
├── /dev/sda2        ~2 GiB, mounted at /boot
└── /dev/sda3        ~38 GiB LVM physical volume
      |
      └── ubuntu-vg
            |
            └── ubuntu-lv
                  |
                  └── /
```

The Ubuntu installer initially created a root logical volume of approximately
19 GiB while leaving approximately 19 GiB free inside `ubuntu-vg`.

The free space was verified using:

```bash
sudo vgs
sudo lvs
```

The root logical volume and filesystem were then expanded to consume the
remaining free space:

```bash
sudo lvextend -l +100%FREE -r /dev/ubuntu-vg/ubuntu-lv
```

This provided practical experience with the distinction between:

- a virtual disk
- partitions
- an LVM physical volume
- a volume group
- a logical volume
- a filesystem

## QEMU Guest Agent

The QEMU Guest Agent was enabled in the Proxmox VM configuration and the
corresponding package was installed inside Ubuntu:

```bash
sudo apt install qemu-guest-agent
```

The service was verified with:

```bash
systemctl status qemu-guest-agent
```

The agent provides communication between the Proxmox hypervisor and the
guest operating system.

## Administrator Account

Routine administration is performed using the Linux user:

```text
admin
```

The account has `sudo` access.

Administrative commands requiring elevated privileges use `sudo` rather
than routine direct use of the root account.

## SSH Authentication

A dedicated Ed25519 SSH key pair was created for `srv01`.

The private key remains on the administrator workstation.

The corresponding public key is stored on `srv01` in:

```text
/home/admin/.ssh/authorized_keys
```

File permissions were configured as:

```text
~/.ssh                  700
~/.ssh/authorized_keys  600
```

Key-based authentication was tested successfully before password-based SSH
authentication was disabled.

## SSH Hardening

The SSH service was configured with:

```text
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
```

The configuration was validated before reload using:

```bash
sudo sshd -t
```

The effective configuration was also checked with:

```bash
sudo sshd -T | grep -E \
'pubkeyauthentication|passwordauthentication|kbdinteractiveauthentication|permitrootlogin'
```

The resulting access model is:

```text
Remote SSH
    |
    +-- Ed25519 key required
    |
    +-- login as admin
            |
            +-- sudo + Linux password
                    |
                    +-- privileged administration
```

Direct SSH login as root is disabled.

## Remote Access Through pve01

`srv01` is not currently directly reachable over the Tailscale overlay
network.

Instead, `pve01` acts as an SSH jump host.

The connection path is:

```text
Administrator Mac
       |
       | Tailscale
       v
     pve01
       |
       | Home LAN
       v
     srv01
```

Direct SSH through the jump host can be performed with:

```bash
ssh -J pve01 admin@192.168.0.120
```

The local SSH client configuration was configured with `ProxyJump`, allowing
the server to be reached using:

```bash
ssh srv01
```

This provides a simple introduction to bastion/jump-host administration of
systems that are not directly reachable from the administrator workstation.

## Nginx

Nginx was installed as the first application service on `srv01`.

The service was installed using APT and verified through systemd.

Useful checks include:

```bash
systemctl status nginx
```

and:

```bash
sudo ss -ltnp | grep ':80'
```

Nginx listens on TCP port 80.

Local HTTP functionality can be verified with:

```bash
curl http://127.0.0.1
```

## Remote Web Access Using SSH Port Forwarding

Because the administrator workstation is currently off-site and does not
have a direct route to the home LAN, Nginx can be accessed using an SSH
local port forward.

From the administrator workstation:

```bash
ssh -N -L 8080:localhost:80 srv01
```

This creates the following path:

```text
Browser
   |
localhost:8080
   |
SSH tunnel
   |
pve01
   |
srv01:80
   |
Nginx
```

The remote Nginx service can then be viewed locally at:

```text
http://localhost:8080
```

This demonstrates SSH local port forwarding without exposing the web service
to the public Internet.

## Current Services

| Service | Purpose | Status |
|---|---|---|
| OpenSSH | Remote administration | Running |
| QEMU Guest Agent | Proxmox guest integration | Running |
| Nginx | Initial web workload | Running |

## Planned Development

Future work for `srv01` includes:

- custom Nginx configuration
- basic internal web service
- Docker
- monitoring
- log analysis
- firewall configuration
- backup and restore testing
- automation
- migration to an isolated lab network behind OPNsense
