# Ansible PostgreSQL Installer

This Ansible project installs and configures PostgreSQL (version configurable) on Ubuntu servers using the official PostgreSQL APT repository.

## Features
- Adds PostgreSQL APT repository
- Installs the specified PostgreSQL version
- Creates cluster (if missing)
- Applies custom configuration (`postgresql.conf`)
- Creates PostgreSQL user and database
- Fully idempotent tasks
- Uses `community.postgresql` modules

## Requirements
- Ansible >= 2.19.4
- Python 3
- `psycopg2-binary` package
- `community.postgresql` collection

Install dependencies:

```bash
pip install -r requirements.txt
ansible-galaxy collection install community.postgresql
```

## Inventory Example

```ini
[large]
server ansible_host=1.2.3.4 ansible_user=vagrant

[large:vars]
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```

## How to Run

```bash
ansible-playbook -i postgresql/inventory/hosts.ini playbook.yml
```

## Configuration Variables

See `vars/main.yml` for:
- `postgres_version` (e.g., 18)
- `postgres_user`
- `postgres_password`
- `postgres_db`
- `postgres_key_path`
- `postgres_repo_file`

## Templates

`postgresql/templates/postgresql.conf.j2` is applied to:

```
/etc/postgresql/<version>/main/postgresql.conf
```

## Notes
- Do **not** commit your private inventory or secrets.
- Use `hosts.ini.example` instead of your real inventory when sharing.
- Playbook is fully idempotent; safe to run multiple times.

