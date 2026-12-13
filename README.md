# cis_ubuntu_26_04

Ansible role that applies the CIS Benchmark to Ubuntu 26.04. Work in progress.

## Usage

```sh
ansible-galaxy collection install -r requirements.yml
```

```yaml
- hosts: ubuntu
  become: true
  roles:
    - guerzon.cis_ubuntu_26_04
```

Variables are documented in [meta/argument_specs.yml](meta/argument_specs.yml).

## Development

Requires Python 3, make, and incus with VM support.

```sh
make lint      # yamllint + ansible-lint
make test      # full molecule run on an Ubuntu 26.04 incus VM
make converge  # apply the role to the VM and keep it
make destroy   # delete the VM
```

## License

MIT
