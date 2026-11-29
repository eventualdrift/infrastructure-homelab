# Automation - Ansible Baseline

## Purpose

`srv01` was first configured by hand to learn each step. The same configuration
is now described in an Ansible playbook, kept in Git, so the server can be
checked or rebuilt the same way every time.

The playbook lives in [`ansible/`](../ansible/).

## How Ansible Reaches srv01

Ansible connects over SSH using the workstation's existing SSH configuration,
including the `ProxyJump` through `pve01`:

```text
Workstation (Ansible)
       |
       | SSH over Tailscale
       v
     pve01
       |
       | Home LAN
       v
     srv01
```

The inventory only names the host. The address, login user, key and jump host
all come from `~/.ssh/config`, so there is one source of truth for how to reach
the server.

## What the Baseline Does

| Task | Module | Result |
|---|---|---|
| Refresh the APT cache and apply pending upgrades | `apt` | System up to date |
| Install `qemu-guest-agent`, `nginx`, `unattended-upgrades` | `apt` | Packages present |
| Enable automatic security updates | `copy` | `/etc/apt/apt.conf.d/20auto-upgrades` |
| Install the SSH hardening drop-in | `copy` | `/etc/ssh/sshd_config.d/10-hardening.conf` |
| Enable and start core services | `systemd_service` | Services running and enabled at boot |

When the SSH file changes, a handler first validates the configuration with
`sshd -t` and only then reloads SSH. A broken configuration stops the run
instead of locking out remote access.

The drop-in is named `10-hardening.conf` so it is read before Ubuntu's
`50-cloud-init.conf`. For most `sshd` settings the first value read wins.

## First Run (29 Nov 2026)

| Run | Command | Result |
|---|---|---|
| Dry run | `--check --diff -K` | `changed=1` (SSH drop-in only), `failed=0` |
| Apply | `-K` | `changed=2` (upgrades, SSH drop-in), handler validated and reloaded SSH |
| Re-run | `-K` | `changed=0` |

A second SSH session was kept open during the apply as a safety net, and a new
login was tested afterwards before closing it.

The final run reporting `changed=0` confirms the playbook is idempotent: running
it again leaves the server unchanged.

## Lessons Learned

### Check mode has limits

The dry run reported the upgrade task as `ok`, but the real run reported it as
`changed`. In check mode the APT cache is not actually refreshed, so the dry run
compared against old package lists. A dry run shows what Ansible *can* predict,
not every change.

### Let SSH configuration own connection details

The first version of the inventory forced a login user. That user did not match
the real account in the workstation's SSH configuration, and the connection was
refused with `Permission denied (publickey)`. Removing the override and relying
on `~/.ssh/config` fixed it.

### Connectivity first

Before the playbook could run, two unrelated faults had to be found: the VM was
not running (INC-002) and its address had changed (INC-003).

## Next Steps

- Run the baseline against new VMs as they are added
- Add firewall policy once the OPNsense lab network exists
- Manage monitoring agents (Prometheus node exporter) with the same playbook
