# ansible-role-terragrunt

[![molecule](https://github.com/diodonfrost/ansible-role-terragrunt/workflows/molecule/badge.svg)](https://github.com/diodonfrost/ansible-role-terragrunt/actions)
[![Ansible Galaxy](https://img.shields.io/badge/galaxy-diodonfrost.terragrunt-660198.svg)](https://galaxy.ansible.com/diodonfrost/terragrunt)

This role provide a compliance for install terragrunt on your target host.

## Requirements

This role requires ansible-core 2.19 or later, and the `ansible.windows` collection for Windows hosts.
Use `ansible-galaxy install diodonfrost.terragrunt` to install the role on your system.

## Role Variables

This role has multiple variables. The defaults for all these variables are the following:

```yaml
---
# defaults file for ansible-role-terragrunt

# Define terragrunt version to install
# Possible values: https://api.github.com/repos/gruntwork-io/terragrunt/releases
# Default: latest
terragrunt_version: latest

# Define where to install Terragrunt binary
# Default: use local system path defined in Ansible vars/*.yml
terragrunt_path: "{{ _terragrunt_default_path }}"

# Enable SHA256 checksum verification of the downloaded binary
# Default: true
terragrunt_checksum_verify: true

# Define the URL of the SHA256SUMS file used to verify the downloaded binary
# Default: use the URL defined in Ansible vars/main.yml
terragrunt_checksum_url: "{{ _terragrunt_checksum_url }}"
```

## Dependencies

None

## Example Playbook

This is a sample playbook file for deploying the Ansible Galaxy terragrunt role in a localhost and installing latest terragrunt version.

```yaml
---
- hosts: localhost
  become: true
  roles:
    - role: diodonfrost.terragrunt
```

This role can also install a specific version of terragrunt.

```yaml
---
- hosts: localhost
  become: true
  roles:
    - role: diodonfrost.terragrunt
      vars:
        terragrunt_version: v1.2.4
```

The checksum verification needs terragrunt v0.18.1 or later: set `terragrunt_checksum_verify: false` to install an older version.

## Local Testing

This project uses [Molecule](http://molecule.readthedocs.io/) to aid in the
development and testing.

To develop or test you'll need to have installed the following:

* Linux (e.g. [Ubuntu](http://www.ubuntu.com/))
* [Docker](https://www.docker.com/)
* [Python](https://www.python.org/) (including python-pip)
* [Ansible](https://www.ansible.com/)
* [Molecule](http://molecule.readthedocs.io/)
* [Libvirt](https://libvirt.org/) (windows tests only)
* [Vagrant](https://www.vagrantup.com/downloads.html) (windows tests only)

### Testing with Docker

```shell
# Install requirements
pip install -r requirements-dev.txt

# Test ansible role with ubuntu 24.04
molecule test

# Test ansible role with ubuntu 26.04
image=ansible-ubuntu:26.04 molecule test

# Create rockylinux 9 instance
image=ansible-rockylinux:9 molecule create

# Apply role on rockylinux 9 instance
image=ansible-rockylinux:9 molecule converge

# Launch tests on rockylinux 9 instance
image=ansible-rockylinux:9 molecule verify
```

### Testing with Vagrant and Libvirt

```shell
# Test ansible role with Windows
molecule test -s windows
```

## License

Apache 2

## Author Information

This role was created in 2019 by diodonfrost.
