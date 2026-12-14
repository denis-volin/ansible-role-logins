# Ansible Role: logins

[![CI](https://github.com/denis-volin/ansible-role-logins/actions/workflows/ci.yml/badge.svg)](https://github.com/denis-volin/ansible-role-logins/actions/workflows/ci.yml)

Manage Linux groups, users, SSH `authorized_keys`, `root` access, user/group removal, and `sudoers` rules.

## Features

- **Central catalog, per-host selection**: define all your groups and users once in `logins_available`, then pick which ones exist on each host or group with `logins_create_groups` and `logins_create_users`.
- **Template-managed `authorized_keys`**: always exclusive, supports per-key SSH options (`command="..."`, `restrict`, `from="..."`) as plain lines, and gives clean `--diff` output.
- **Root user management**: optionally configure `root`'s password, lock state, shell, and `/root/.ssh/authorized_keys`.
- **Safe password handling**: hashes plaintext passwords with SHA-512 using a deterministic per-host/per-user salt for idempotency, enables `no_log` automatically, and strips passwords before downstream SSH tasks.
- **Input validation**: fails early if you reference a typo'd user/group or try to both create and remove the same user or group.
- **User and group cleanup**: remove retired users (optionally deleting their home directories) and groups in the right order.
- **Declarative `sudoers`**: installs `sudo` only when needed, writes `/etc/sudoers.d/ansible` with `visudo -cf` validation, and removes the file when `logins_sudo` is empty.

## Requirements

- **Ansible**: `>= 2.15.0`
- **Target OS**: Debian 12 (`bookworm`), Debian 13 (`trixie`), Ubuntu 22.04 (`jammy`), Ubuntu 24.04 (`noble`), EL 9 & 10 (RHEL, AlmaLinux, Rocky Linux)
- **Privilege escalation**: `become: true` (`gather_facts` is not required)
- **Control node**: `passlib` Python package is required if you set plaintext `password` values on Python 3.13+ (where stdlib `crypt` was removed)
- **External collections**: none (uses `ansible.builtin` only)

## Installation

Install directly from Ansible Galaxy:

```bash
ansible-galaxy role install denis-volin.logins
```

Or add it to your `requirements.yml`:

```yaml
roles:
  # From Ansible Galaxy
  - name: denis-volin.logins

  # Or directly from Git (e.g. pinned to a tag or branch)
  # - name: denis-volin.logins
  #   src: https://github.com/denis-volin/ansible-role-logins.git
  #   scm: git
  #   version: v1.0.0
```

Then install with:

```bash
ansible-galaxy role install -r requirements.yml
```

## How It Works & Nuances

- **Catalog vs. selection**: Putting a group or user in `logins_available` does **not** create it by itself. You explicitly enable groups with `logins_create_groups` and users with `logins_create_users`. This lets you keep one shared catalog in `group_vars/all.yml` and tailor access per host group.
- **Primary groups are auto-created**: If a user is listed in `logins_create_users`, their primary group from `logins_available` is automatically included in the groups to create — you don't need to repeat it in `logins_create_groups`.
- **`authorized_keys` is always exclusive**: For every managed user with `ssh_keys` defined, the role renders `<home>/.ssh/authorized_keys` from a template (`0600`, inside `<home>/.ssh` `0700`). Any manually added keys on the host will be overwritten on the next run.
  - **Omitted `ssh_keys`**: the role does not touch `<home>/.ssh` or `authorized_keys` (safe for system/service accounts).
  - **Empty `ssh_keys: []`**: the role still writes `authorized_keys` with no keys, revoking any existing keys for that user.
- **Plaintext passwords & idempotency**: Pass plaintext passwords (ideally encrypted with Ansible Vault) in `password`. The role hashes them with SHA-512 using a deterministic salt derived from `inventory_hostname` and the username, so repeated runs stay idempotent. Tasks that set a password automatically enable `no_log: true`.
- **Validation guards**: Before making changes, the role asserts that every name in `logins_create_groups` and `logins_create_users` exists in `logins_available`, and that no user or group appears in both create and remove lists (including auto-included primary groups).
- **Removal order**: `logins_remove_users` runs before `logins_remove_groups`, so removing a user along with their primary group succeeds cleanly. Home directories are kept by default unless `logins_remove_home: true`.
- **`sudoers` lifecycle**: When `logins_sudo` is non-empty, the role installs `sudo` using the system package manager and templates `/etc/sudoers.d/ansible` (`0440`, validated with `visudo -cf`). When `logins_sudo` is empty (`[]`), the role skips installing `sudo` and removes `/etc/sudoers.d/ansible` if present.
- **Check mode (`--check`)**: On a fresh host where users don't exist yet, `ignore_errors: "{{ ansible_check_mode }}"` prevents user/SSH tasks from aborting `--check` runs.

## Role Variables

All variables are optional and default to empty/disabled in [defaults/main.yml](defaults/main.yml).

| Variable | Type | Default | Description |
| --- | --- | --- | --- |
| `logins_root` | dict | `{}` | Settings for the `root` user and `/root/.ssh/authorized_keys`. |
| `logins_available` | list | `[]` | Catalog of groups and their users. |
| `logins_create_groups` | list | `[]` | Group names from `logins_available` to create. |
| `logins_create_users` | list | `[]` | Usernames from `logins_available` to create. |
| `logins_remove_users` | list | `[]` | Usernames to remove from the system. |
| `logins_remove_groups` | list | `[]` | Group names to remove from the system. |
| `logins_remove_home` | bool | `false` | Delete home directories and mail spools when removing users. |
| `logins_sudo` | list | `[]` | Sudoers rules written to `/etc/sudoers.d/ansible`. |

### `logins_root`

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `password` | string | — | Plaintext password (hashed with SHA-512). |
| `update_password` | string | `always` | `always` or `on_create` (passed to `ansible.builtin.user`). |
| `password_lock` | bool | — | Lock (`true`) or unlock (`false`) the `root` password. |
| `shell` | string | — | Login shell for `root`. |
| `ssh_keys` | list | — | Authorized SSH keys for `/root/.ssh/authorized_keys` (`[]` revokes all keys; omit to leave untouched). |

### `logins_available`

A list of group entries. Each entry defines a primary group and an optional list of users belonging to it:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | string | *required* | Group name. |
| `gid` | int | — | Optional numeric GID. |
| `users` | list | — | Optional list of user dicts whose primary group is `group`. |

Each item in `users` supports:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | *required* | Username. |
| `comment` | string | — | User description / GECOS field. |
| `uid` | int | — | Optional numeric UID. |
| `home` | string | `/home/<name>` | Home directory path. |
| `create_home` | bool | `true` | Whether to create the home directory. |
| `groups` | list/string | — | Supplementary groups. |
| `append` | bool | `false` | If `true`, add to `groups` without removing existing supplementary groups. |
| `shell` | string | `/bin/bash` | Login shell. |
| `system` | bool | `false` | Create as a system account. |
| `password` | string | — | Plaintext password (hashed with SHA-512). |
| `update_password` | string | `always` | `always` or `on_create`. |
| `password_lock` | bool | — | Lock (`true`) or unlock (`false`) the user's password. |
| `ssh_keys` | list | — | Lines for `<home>/.ssh/authorized_keys` (supports SSH options inline; `[]` revokes all keys; omit to leave untouched). |

### `logins_sudo`

A list of sudo rule dicts. Each entry may specify `group`, `user`, or both:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `group` | string | — | Group granted sudo access (rendered as `%<group>`). |
| `user` | string | — | User granted sudo access. |
| `nopasswd` | bool | `true` | Whether to include `NOPASSWD:`. Set to `false` to require a password. |
| `commands` | list | `["ALL"]` | List of allowed command specs; omit to grant `ALL`. |

## Tags

| Tag | Tasks |
| --- | --- |
| `logins_validate` | Validate `logins_create_*` / `logins_remove_*` variables and compute effective groups. |
| `logins_root` | Configure `root` user and `/root/.ssh/authorized_keys`. |
| `logins_users` | Validate config, create groups and users, and template user `authorized_keys`. |
| `logins_remove` | Validate config, then remove users and groups. |
| `logins_sudo` | Install `sudo` and manage `/etc/sudoers.d/ansible`. |

> `logins_validate` is also attached to `logins_users` and `logins_remove`, so running `--tags logins_users` or `--tags logins_remove` still validates your variables first.

## Example

A common setup is to define your organization's full user catalog in `group_vars/all.yml`, and choose who gets access in each host group or playbook.

### `group_vars/all.yml`

```yaml
logins_available:
  - group: admins
    gid: 2000
    users:
      - name: alice
        comment: Alice Admin
        uid: 2001
        shell: /bin/bash
        groups:
          - adm
        append: true
        password: "{{ vault_alice_password }}"
        update_password: always
        ssh_keys:
          - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleAliceKey01 alice@laptop"
          - 'from="10.0.0.0/8" ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleAliceKey02 alice@bastion'

      - name: bob
        comment: Bob (SSH access revoked)
        uid: 2002
        password_lock: true
        ssh_keys: []

  - group: deploy
    users:
      - name: ci-deployer
        comment: CI deployment user
        home: /var/lib/ci-deployer
        shell: /bin/sh
        ssh_keys:
          - 'command="/usr/local/bin/deploy.sh",restrict ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleDeployKey ci@github'

  - group: services
    users:
      - name: app-svc
        system: true
        home: /nonexistent
        create_home: false
        shell: /usr/sbin/nologin
        # ssh_keys omitted: ~/.ssh is not created or modified

  - group: auditors
```

### `playbook.yml`

```yaml
- name: Configure host logins
  hosts: app_servers
  gather_facts: false
  become: true

  roles:
    - role: denis-volin.logins
      vars:
        logins_root:
          password_lock: true
          ssh_keys:
            - "ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExampleRootBreakGlass root@recovery"

        # Primary groups of created users (admins, deploy, services) are created automatically.
        # Add extra groups without users here:
        logins_create_groups:
          - auditors

        logins_create_users:
          - alice
          - bob
          - ci-deployer
          - app-svc

        logins_remove_users:
          - old-intern
        logins_remove_groups:
          - old-team
        logins_remove_home: true

        logins_sudo:
          - group: admins
            nopasswd: false
          - user: ci-deployer
            nopasswd: true
            commands:
              - /usr/bin/systemctl restart app.service
              - /usr/bin/systemctl status app.service
```

## Testing

Lint the role with `ansible-lint`:

```bash
ansible-lint --profile production
```

Run the Molecule Docker test suite (defaults to `debian:trixie`; override with `MOLECULE_IMAGE`):

```bash
molecule test
MOLECULE_IMAGE=ubuntu:24.04 molecule test
MOLECULE_IMAGE=almalinux:9 molecule test
```

## License

MIT

## Author Information

Denis Volin (<denis@volin.me>) & Gemini 4 Neon <3
