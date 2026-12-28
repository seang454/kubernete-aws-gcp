# A8S data tools with Ansible

Installs the tools of `a8s-data` with Docker Compose on any Ubuntu or Debian server. One role per tool, one switch per tool.

| Tool (name of the role) | Switch | Port | Memory limit |
|---|---|---|---|
| `postgres` (micro and iam) | `postgres_enabled` | 16851, 16852 | 512M + 384M |
| `mongodb` | `mongodb_enabled` | 27017 | 512M |
| `mongo_express` | `mongo_express_enabled` | 8085 | 192M |
| `redis` | `redis_enabled` | 6379 | 384M |
| `kafka` (3 brokers) | `kafka_enabled` | 29092, 29094, 29096 | 3 x 512M |
| `schema_registry` | `schema_registry_enabled` | 8081 | 384M |
| `debezium` | `debezium_enabled` | 8083 | 768M |
| `kafka_ui` | `kafka_ui_enabled` | 18000 | 512M |
| `mailpit` | `mailpit_enabled` | 1025, 8025 | 128M |
| `vault` | `vault_enabled` | 8200 | 256M |
| `oracle` | `oracle_enabled` (off) | 1521 | 2500M |

The role `common` prepares every server first: it checks your settings, installs Docker when there is none, and creates the
shared network. Timezone, swap, ports and user names are in `group_vars/all/general.yml`.

## Install

```bash
ansible-galaxy collection install -r requirements.yml
cp inventory.ini.example inventory.ini                              # your servers, and which tool goes where
cp group_vars/all/secrets.yml.example group_vars/all/secrets.yml    # your passwords
nano group_vars/all/tools.yml                                       # true or false for each tool

ansible-playbook site.yml                 # everything that is true
ansible-playbook site.yml --tags redis    # one tool only
```

Add `--ask-become-pass` when sudo asks for a password on the server.
Git ignores `inventory.ini` and `secrets.yml`. Never commit them: this repository is public.

## Put a tool on another server

Write the server under `[servers]`, and its name under the tool in `inventory.ini`. Give a server that others connect to its
private IP as `tool_address`. Tools find each other by themselves: on the same server by container name, otherwise by that address.

A tool that you move starts **empty** on the new server. Its data stays on the old one.

## Who can connect

Without `tool_address`, ports only answer on the server itself. With it, they also answer on that address. Kafka, Schema Registry,
Debezium and Mailpit have **no login**, so only use a private address, and never `0.0.0.0` on a public server: Docker goes around `ufw`.

## Remove

`false` skips a tool, it does not remove one that already runs.

```bash
ansible-playbook uninstall.yml -e tool=redis                        # keeps the data
ansible-playbook uninstall.yml -e tool=redis -e delete_data=true    # deletes the data too, for good
```

## Good to know

- **Passwords:** Postgres, MongoDB and Oracle only read theirs on the very first start.
- **Vault** runs in dev mode, as before: it loses all secrets when it restarts. For real use set `vault_dev_mode: false`, then run
  `docker exec -it vault-itp vault operator init` once and keep the keys. After each restart run `vault operator unseal` three times.
- **Oracle** needs an account on container-registry.oracle.com where you accepted the licence of `database/enterprise`.
- **Same machine as the old compose files:** stop those first (`docker compose down`), the container names are the same.
  The new containers do not take over their data.
