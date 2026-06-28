# Essentials

Ansible role that configures essential system components, such as:

- creating custom files and directories (e.g. drop-in `foo.conf.d` files)
- systemd user-scoped services prep
- system controls (`sysctl`)

## Requirements

There are no requirements for this, it should work out of the box with Ansible. However, you do need `git lfs` in order to fetch the `library/filewright` module. That module is a self-extracting wrapper that embeds a static-musl `filewright` (rust) binary for each supported CPU architecture - `x86_64`, `aarch64`, and `armv7l` - and picks the right one for each host at runtime (via `uname -m`). It therefore needs `base64`, `gzip`, and `uname` on the managed host, which are present on essentially every Linux system.

## Role Variables

Please see `defaults/main.yml` for variables that can all be set on a per-host
basis.

### Files and Directories

The `files:` list is managed by **`filewright`**, a fast, parallel Ansible
binary module (shipped at `library/filewright`) that replaces the old
`ansible.builtin.file` -> `template` -> `shell` loop. It runs **once as root**
(`become: true` on the task) and reconciles every item, so per-item `become:`
is no longer used - set `owner`/`group` instead. See
[Migration notes](#migration-from-the-old-files-loop) below if you have
existing `files:` vars.

Here's an example of how to use the `files` and `systemd-services` tasks. These
are very simple and allow Ansible to control drop-in files and pretty much
anything else.

Define these variables in your host(s):

```yaml
files:
  - dest: /etc/systemd/system/sshd.service.d
    state: directory
    owner: root
    group: root
    mode: "0644"
    # no_log: true  # for sensitive directories, you can hide log output
    # Optionally run a command immediately after THIS item is applied (before
    # any item that depends on it). `executable` and `chdir` are supported;
    # per-command `become:` is dropped (the module already runs as root).
    # run_command_after:
    #   shell: |
    #     podman unshare chown -R nobody:nobody /path/to/directory

  - dest: /etc/systemd/system/sshd.service.d/override.conf
    # Items whose `dest` is under a `directory` item depend on it automatically,
    # so ordering is inferred from paths - no nesting needed. Removing a file is
    # just `state: absent`. Unlike the old role, each item (and its
    # run_command_after) is fully applied before any item that depends on it.
    state: absent

  - dest: /etc/systemd/system/sshd.service.d/override.conf
    owner: root
    group: root
    mode: "0644"
    # no_log: true  # for sensitive files, you can hide log output
    # `content` is rendered controller-side, so use Jinja/lookups here as
    # before; the module receives the final string and just diffs+writes it.
    content: |
      [Unit]
      Wants=network-online.target
      After=network-online.target

  # Tag items to push subsets with `--tags files,<tag>` (see "Pushing a
  # subset" below). A file under a tagged tree pulls its parent dir in
  # automatically.
  - dest: /etc/caddy/Caddyfile
    owner: root
    group: root
    mode: "0644"
    tags: [caddy]
    content: |
      :80 { respond "ok" }

  # Rootless-Podman volume ownership: owner/group/mode are IN-CONTAINER ids,
  # applied via `podman unshare` as podman_unshare_user (defaults to the
  # connection user, ansible_user). Numeric ids recommended.
  - dest: /home/deploy/volumes/app/data
    state: directory
    podman_unshare: true
    owner: "1000"
    group: "1000"
    mode: "0755"

systemd_services:
  - name: scheduled-backups.timer
    scope: user
    state: started
    enabled: true
    daemon_reload: true
```

You can also leave them undefined or as an empty array.

#### Supported `files:` item fields

| Field                 | Notes                                                            |
|-----------------------|-----------------------------------------------------------------|
| `dest`                | Required, absolute path.                                         |
| `state`               | `directory` / `file` / `present` / `absent` / `link`. Omit + `content` ⇒ `file`. |
| `content`             | Pre-rendered string (use Jinja/lookups controller-side).        |
| `src_link`            | Symlink target (required for `state: link`).                    |
| `owner` / `group`     | Name or numeric id; applied via `chown` (module runs as root).   |
| `mode`                | Octal string, e.g. `"0644"`.                                    |
| `force` / `recurse` / `follow` | As in `ansible.builtin.file`.                          |
| `backup`              | Back up the prior file before overwriting (file/present only).   |
| `no_log`             | Suppress this item's content from output/diff.                  |
| `run_command_after`   | `{ shell, executable, chdir }` - runs right after this item.     |
| `tags`                | Per-item tags for subset pushes (see below).                    |
| `id` / `requires`     | Explicit ordering when paths can't express it.                  |
| `podman_unshare`      | Treat owner/group/mode as in-container ids via `podman unshare`. |
| `podman_unshare_user` | User whose Podman namespace to enter (default `ansible_user`).   |

#### Pushing a subset with tags

Tag items, then add the subset tag alongside the `files` task tag:

```bash
ansible-playbook site.yml --tags files            # all file items
ansible-playbook site.yml --tags files,caddy      # only items tagged caddy (+ their parent dirs)
ansible-playbook site.yml --skip-tags files,dev   # all file items except those tagged dev
ansible-playbook site.yml --tags files --check --diff   # preview, write nothing
```

The role strips its own structural tags (`files`, `base`, ...) before handing
the rest to the module - see `filewright_structural_tags` in
`defaults/main.yml` if an item tag ever collides with a role/play tag.

#### Migration from the old files loop

The flat `files:` list works unchanged for the common cases (directories,
content files, symlinks, `run_command_after`). A few fields changed:

- **Per-item `become:` is dropped.** The module runs once as root (the task
  sets `become: true`). Use `owner`/`group` to get the ownership you used
  `become:` for. A leftover `become:` is accepted but warned about, not honored.
- **`run_command_after.become` is dropped** for the same reason.
- **Ordering is now correct.** Previously all directories ran, then all files,
  then all `run_command_after` commands. Now each item - and its
  `run_command_after` - fully completes before any item that depends on it
  (dependencies inferred from `dest` paths, or declared with `id`/`requires`).
- **SELinux (`seuser`/`serole`/`setype`/`selevel`) and `attributes`** are not
  yet implemented and currently cause a clear failure if set (rather than being
  silently ignored). Open an issue if you need them.

## Dependencies

None at the moment.

## Usage

First, create a `requirements.yml` in your Ansible setup if you haven't already,
here's an example:

```yaml
---
collections:
  - name: community.general
  - name: ansible.posix
  - name: community.crypto

roles:
  - name: charles-m-knox.essentials
    src: https://github.com/charles-m-knox/ansible-role-essentials.git
    scm: git
    version: main
```

Next, install it:

```bash
# include the -f flag to forceably re-install and get the latest (equivalent to
# upgrading)
ansible-galaxy role install -f -r requirements.yml
```

Now, in your `site.yml` (or whatever your playbook is named), use the role -
note that root access is required for some of the steps:

```yaml
- name: essentials
  hosts: all
  roles:
    - charles-m-knox.essentials
```

```bash
ansible-playbook site.yml --tags base,sysctl,files,systemd-services --step
```

## License

MIT

## Author Information

<https://charlesmknox.com>
