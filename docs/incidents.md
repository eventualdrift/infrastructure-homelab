# Incident & Troubleshooting Log

This document records troubleshooting exercises and unexpected issues encountered
while building the infrastructure homelab.

The goal is to document:

- symptoms
- investigation steps
- evidence collected
- root cause
- resolution
- lessons learned

---

# INC-001 - Remote SSH to srv01 timed out

## Summary

While working remotely, SSH connections from the administrator workstation to
`srv01` at `192.168.0.104` timed out.

At first, the issue appeared to involve SSH or firewall configuration because
ICMP ping to the same address appeared to succeed.

## Environment

Relevant systems:

| System | Address | Role |
|---|---|---|
| `pve01` | `192.168.0.20` | Proxmox hypervisor / jump host |
| `srv01` | `192.168.0.104` | Ubuntu Server VM |
| `pve01` Tailscale | `100.x.x.x` | Remote management path |

`srv01` was attached to Proxmox bridge `vmbr0`.

The administrator workstation was off-site and connected to a separate Wi-Fi
network while also connected to Tailscale.

## Symptom

From the administrator workstation:

```bash
ssh admin@192.168.0.104
```

resulted in:

```text
ssh: connect to host 192.168.0.104 port 22: Operation timed out
```

Ping to `192.168.0.104` appeared to succeed, initially suggesting that basic
network connectivity existed.

## Investigation

### 1. Verified the VM address

On `srv01`:

```bash
ip -br addr
```

confirmed that the VM interface was up with:

```text
192.168.0.104/24
```

### 2. Verified SSH was running

The SSH service was confirmed to be active.

Listening sockets were inspected with:

```bash
sudo ss -ltnp | grep ':22'
```

SSH was listening on:

```text
0.0.0.0:22
[::]:22
```

This confirmed that `sshd` was listening on all IPv4 and IPv6 interfaces rather
than only localhost or an incorrect address.

### 3. Checked the Ubuntu firewall

```bash
sudo ufw status verbose
```

returned:

```text
Status: inactive
```

This ruled out UFW as the cause.

### 4. Tested SSH from the Proxmox host

An SSH connection from `pve01` to `srv01` succeeded.

```text
pve01 -> srv01:22  OK
```

This demonstrated that:

- `srv01` networking was operational
- OpenSSH was working
- TCP port 22 was reachable from the local home network
- the Proxmox bridge was functioning

### 5. Captured SSH traffic on srv01

Packet capture was performed with `tcpdump`.

Initially:

```bash
sudo tcpdump -ni any tcp port 22
```

showed the existing working SSH traffic between `pve01` and `srv01`.

A more specific capture excluded traffic from `pve01`:

```bash
sudo tcpdump -ni ens18 'tcp port 22 and not host 192.168.0.20'
```

A new SSH attempt was then made from the remote workstation.

No matching packets appeared.

This indicated that the remote SSH connection attempt was not reaching
`srv01`.

### 6. Captured traffic on the Proxmox bridge

To determine whether traffic reached the hypervisor but was dropped before
reaching the VM, packet capture was performed on `pve01`:

```bash
sudo tcpdump -ni vmbr0 \
'tcp port 22 and host 192.168.0.104 and not host 192.168.0.20'
```

The result was:

```text
0 packets captured
```

This showed that the SSH traffic was not reaching the home Proxmox network at
all.

### 7. Inspected the workstation routing table

The routing decision for `192.168.0.104` was checked on macOS:

```bash
route -n get 192.168.0.104
```

Relevant output:

```text
destination: default
gateway: 192.168.113.1
interface: en0
```

This was the key finding.

The Mac was attempting to reach `192.168.0.104` through the gateway of the
off-site Wi-Fi network using `en0`.

The traffic was **not being routed through Tailscale to the home network**.

## Root Cause

Tailscale provided direct connectivity to `pve01` using its Tailscale address,
but the home subnet:

```text
192.168.0.0/24
```

had not been advertised through Tailscale as a subnet route.

Therefore, connecting to:

```text
192.168.0.104
```

from the remote workstation did not automatically send the traffic through
`pve01`.

The successful ping was misleading and did not prove that the home `srv01` VM
was being reached through Tailscale.

## Resolution

Because `pve01` was reachable through Tailscale and could reach `srv01` on the
home LAN, it was used as an SSH jump host.

The following command successfully connected to `srv01`:

```bash
ssh -J pve01 admin@192.168.0.104
```

The workstation SSH configuration was then configured using `ProxyJump`.

Example:

```text
Host srv01
    HostName 192.168.0.104
    User admin
    IdentityFile ~/.ssh/id_ed25519_srv01
    IdentitiesOnly yes
    ProxyJump pve01
```

Remote administration can now be performed with:

```bash
ssh srv01
```

The resulting path is:

```text
Remote workstation
        |
        | Tailscale
        v
      pve01
        |
        | Home LAN
        v
      srv01
```

## Lessons Learned

### Ping does not prove application connectivity

Successful ICMP does not demonstrate that a particular TCP service is reachable,
nor does it necessarily prove that traffic is following the expected route.

### Check the packet path before changing services

Before modifying SSH configuration or firewall rules, the investigation verified:

1. IP configuration
2. service state
3. listening sockets
4. host firewall state
5. same-subnet connectivity
6. packet arrival at the guest
7. packet arrival at the hypervisor bridge
8. client routing

This prevented unnecessary configuration changes to a correctly functioning SSH
server.

### Routing tables are critical evidence

The macOS routing table showed exactly where the workstation intended to send
traffic for `192.168.0.104`.

This identified the actual problem much faster than continuing to modify the
server.

### Jump hosts provide controlled access to internal systems

`pve01` now acts as a jump host for systems on the private lab network.

This allows internal virtual machines to remain inaccessible directly from
external networks while still allowing administrative access through an
authorized management host.

## Possible Future Improvement

A future option is to configure Tailscale subnet routing so that selected home
or lab subnets can be reached directly over the Tailscale network.

For the current lab design, SSH `ProxyJump` provides a simple and controlled
administrative path.

---

# INC-002 - srv01 not running after an idle period

## Summary

After the lab had been idle for several weeks, Ansible could not reach `srv01`.
The VM was not running.

## Symptom

From the administrator workstation:

```text
srv01 | UNREACHABLE!
Connection timed out during banner exchange
Connection to UNKNOWN port 65535 timed out
```

`UNKNOWN port 65535` indicates that the `ProxyJump` leg through `pve01` failed,
so the problem was somewhere between the workstation and `srv01`, not in
Ansible itself.

## Investigation

The path was checked one layer at a time:

1. `tailscale status`: the workstation and `pve01` were both online.
2. `ssh pve01`: the jump host was reachable.
3. On `pve01`, the VM was checked and found not running. It was started with:

```bash
sudo qm start 100
```

## Root Cause

`srv01` was not running, and was not configured to start automatically with the
host.

## Resolution

The VM was started manually with `qm start 100`.

## Follow-up

- [ ] Set the VM to start with the host so a reboot does not take it offline:

```bash
sudo qm set 100 --onboot 1
```

## Lessons Learned

- Check each hop of a jump-host path separately: overlay network, jump host,
  then target.
- A VM that does not start on boot silently disappears after a host reboot.

---

# INC-003 - srv01 address changed while the VM was off

## Summary

After `srv01` was started (INC-002), `192.168.0.104` answered ping, but SSH to it
was refused. The address now belonged to a different device. `srv01` had been
given `192.168.0.120` by DHCP.

## Symptom

From the workstation:

```text
channel 0: open failed: connect failed: Connection refused
stdio forwarding failed
Connection closed by UNKNOWN port 65535
```

`pve01` reached `192.168.0.104`, but nothing there accepted connections on
TCP port 22.

## Investigation

1. From `pve01`, `ping -c 3 192.168.0.104` succeeded, so something was
   answering at that address.
2. The QEMU Guest Agent was asked for the VM's real addresses:

```bash
sudo qm guest cmd 100 network-get-interfaces | grep '"ip-address"'
```

which returned:

```text
192.168.0.120
```

The VM's own login banner confirmed `IPv4 address for ens18: 192.168.0.120`.

## Root Cause

`srv01` uses DHCP. While it was powered off, its lease expired and the router
handed `192.168.0.104` to another device. The workstation's SSH configuration
still pointed at the old address.

## Resolution

The `HostName` for `srv01` in the workstation's `~/.ssh/config` was updated to
`192.168.0.120`. `ssh srv01` and Ansible then connected normally.

## Lessons Learned

- A successful ping proves that something answers at an address, not that it is
  the intended host. This is the second time ping has been misleading in this
  lab (see INC-001).
- The guest agent gives the hypervisor's view of a VM's addresses, which is
  reliable even when the network path is in doubt.
- Servers need stable addresses.

## Follow-up

- [ ] Create a DHCP reservation for `srv01` on the router, or move it to a
      static address on the planned lab network.
