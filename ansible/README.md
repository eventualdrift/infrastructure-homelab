# Ansible

Configuration for the lab servers, kept in Git so a server can be rebuilt the same way every time.

## Run it

From the administrator workstation, inside this folder:

```bash
ansible srv01 -m ping                                      # can Ansible reach the host?
ansible-playbook playbooks/baseline.yml --check --diff -K  # dry run: show what would change
ansible-playbook playbooks/baseline.yml -K                 # apply
ansible-playbook playbooks/baseline.yml -K                 # second run should show changed=0
```

`-K` asks for the sudo password of the login user on the server.

## What the baseline does

- Applies pending package upgrades
- Installs `qemu-guest-agent`, `nginx` and `unattended-upgrades`
- Turns on automatic security updates
- Manages the SSH hardening settings as a drop-in file, and tests the SSH config with `sshd -t` before reloading
- Makes sure the core services are enabled and running
