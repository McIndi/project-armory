# Hyper-V VM setup

How to build the single Fedora VM that `playbooks/site.yml` deploys onto, using
Hyper-V on a Windows workstation. Any hypervisor works if the VM meets the same
spec. The spec itself is in the [README](../README.md#virtual-machine-requirements).

## What the playbooks expect

- The inventory (`ansible/inventories/development/hosts.yml`) has one host:
  `localhost` with `ansible_connection: local`. The playbooks run **on the VM**,
  not from your workstation. There is nothing to point at a remote address.
- Fedora 44, x86_64. Roles use `dnf`, firewalld and SELinux (enforcing).
- 8 vCPU, 16 GB RAM (static), 60 GB disk minimum. 80 GB gives room for images
  and logs.
- A login user with passwordless `sudo`. `.env` sets `ANSIBLE_BECOME=True` with
  `ANSIBLE_BECOME_ASK_PASS=False`, so a sudo prompt makes tasks fail. The k3s
  kubeconfig is readable by that user's group (`k3s_kubeconfig_group`, default
  the primary group of the user running `ansible-playbook`), so run it as that
  user, not with `sudo`. The k3s install fails early if the group resolves to `root`.
- Outbound internet from the VM: Fedora mirrors, `get.k3s.io`,
  `raw.githubusercontent.com`, `github.com`, Helm chart repositories, and the
  `ghcr.io`, `docker.io`, `quay.io` and `registry.k8s.io` image registries.
- A routable IPv4 on the VM that your workstation can reach (for the web UIs).
- `ansible` and `git` installed before the first run. The playbook installs the
  other host packages itself.

## Create the VM

Run in PowerShell as administrator on the Hyper-V host. Adjust paths, the ISO name
and the network adapter name.

```powershell
# External switch bound to your physical adapter: the VM gets a LAN address
# that stays stable across host reboots. (Skip if you already have one.)
New-VMSwitch -Name External -NetAdapterName 'Ethernet' -AllowManagementOS $true

New-VM -Name armory -Generation 2 -MemoryStartupBytes 16GB `
  -NewVHDPath 'C:\Hyper-V\armory\armory.vhdx' -NewVHDSizeBytes 80GB `
  -SwitchName External
Set-VMProcessor armory -Count 8
Set-VMMemory armory -DynamicMemoryEnabled $false
Set-VMFirmware armory -EnableSecureBoot On -SecureBootTemplate MicrosoftUEFICertificateAuthority
Add-VMDvdDrive -VMName armory -Path 'C:\ISO\Fedora-Server-dvd-x86_64-44.iso'
Set-VMFirmware armory -FirstBootDevice (Get-VMDvdDrive -VMName armory)
Start-VM armory
```

Install Fedora Server from the console. Use the whole disk with the default
layout, create the user `armory` (administrator), and enable SSH. Hyper-V
integration services are built into the Fedora kernel.

A Default Switch (NAT) also works, but its address can change when the host
reboots. If you use it, set `ARMORY_EDGE_GATEWAY_IP` in `.env` after each change.

## Prepare the guest

On the VM console or over SSH:

```bash
echo 'armory ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers.d/armory
sudo dnf install -y ansible git
ip -4 addr show            # note the VM's IPv4 address
```

Take a checkpoint of the clean OS from the Hyper-V host. This is your rebuild
point:

```powershell
Stop-VM armory
Checkpoint-VM -Name armory -SnapshotName clean-base
Start-VM armory
```

## Connect from the workstation

Add to `~/.ssh/config` (replace the address):

```text
Host armory
  HostName 192.168.1.50
  User armory
```

Add hosts-file entries on the workstation (`C:\Windows\System32\drivers\etc\hosts`,
as administrator) so the web UIs resolve:

```text
192.168.1.50  armory.local headlamp.armory.local openbao.armory.local
```

## Deploy

```bash
ssh armory
git clone https://github.com/McIndi/project-armory.git ~/project-armory
cd ~/project-armory
ansible-galaxy collection install -r ansible/requirements.yml
cp .env.example .env
set -a; source .env; set +a
cd "${ARMORY_ANSIBLE_ROOT}"

ansible-playbook playbooks/site.yml        # first run, about 10-15 minutes
ansible-playbook playbooks/site.yml        # second run: should report no changes
ansible-playbook playbooks/readiness_check.yml
```

`.env.example` sets `ARMORY_PROJECT_ROOT=${HOME}/project-armory`. If you clone
elsewhere, change that value. If the VM has more than one network interface, set
`ARMORY_EDGE_GATEWAY_IP` (or `ARMORY_EDGE_GATEWAY_INTERFACE`) to the address your
workstation uses.

## Rebuild from scratch

Behavior changes are validated on a clean install. Some settings (the k3s
installer environment, see [decision 0008](decisions/0008-staged-kubernetes-core-migration.md))
only apply on a clean k3s install, so restore the checkpoint instead of
re-running over an old deployment:

```powershell
Restore-VMCheckpoint -VMName armory -Name clean-base -Confirm:$false
Start-VM armory
```

After a restore, resync the clock: `sudo chronyc makestep`.
