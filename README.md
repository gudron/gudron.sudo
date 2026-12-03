gudron.sudo
===========

Ansible role for install sudo package and manage sudo privileges

Supported platforms
-------------------

The role is automatically tested with Molecule on the following platforms:

  * Ubuntu 26.04, 24.04, 22.04
  * Debian 13, 12, 11, 10
  * Alpine 3.23

Older releases may still work but are no longer covered by automated tests.

Role Variables
--------------

### General variables

  * `sudo_defaults: dict`
    Sudoers `Defaults` settings rendered into the main sudoers file.
    Boolean values render as flags (`true` -> `Defaults <key>`,
    `false` -> `Defaults !<key>`), any other value renders as
    `Defaults <key>="<value>"`.

    * `env_reset: true`
      Reset the environment to a minimal set when running commands
      via sudo.

    * `logfile: /var/log/sudo.log`
      Log sudo sessions to a dedicated file. A dedicated log file is
      used instead of `syslog` because it works without a running
      syslog daemon (e.g. in minimal containers).

    * `mail_badpass: true`
      Send mail on unsuccessful password attempts. The recipient
      defaults to root; set `mailto` to change it. Without a
      configured MTA no mail is sent.

    * `passwd_timeout: 5`
      Password prompt timeout in minutes.

    * `timestamp_timeout: 5`
      Sudo credential cache timeout in minutes.

    * `use_pty: true`
      Run sudo commands in a pseudo-terminal, isolating the session
      input/output from the invoking terminal.

    Overriding `sudo_defaults` replaces the whole dict, so include
    every desired setting when overriding. The `secure_path` setting
    is not part of this dict; it is managed via
    `sudoers_params.secure_path` and must not be set in
    `sudo_defaults`.

    Example — log to syslog instead of a dedicated file:

        sudo_defaults:
          env_reset: true
          mail_badpass: true
          syslog: authpriv
          use_pty: true

  * `sudoers_params: dict`
    Dict with main parameters of sudoers file. Like `path`, `secure_path` and etc.

    * `path: string`
      Path to the main sudoers file. Must be an absolute path inside
      `/etc` without `..` traversal components. Default: `/etc/sudoers`.

    * `secure_path: list`
      List of directories for the `secure_path` sudoers setting.
      The list is joined with `:` when rendered, so no element may be empty.
      Default: `['/usr/local/sbin', '/usr/local/bin', '/usr/sbin', '/usr/bin', '/sbin', '/bin']`.
    
  * `users_list_params: list` 
    List of user parameters. Default: `[]`.

    * `name: string`
      User name

    * `is_sudo: boolean`
      Flag marking the user as a sudo user. When the flag is omitted or
      set to `false`, the user gets no entry in the managed sudoers.d
      file and is not added to the sudo group.

    * `no_pwd_sudo: boolean`
      Flag of disabling prompt password on using sudo command

  * `groups_list_params: list` 
    List of sudo groups parameters. Default: `[]`.
    
    * `name: string`
      Group name

    * `no_pwd_sudo: boolean`
      Flag of disabling prompt password on using sudo command

  Full example: [defaults/main.yml](defaults/main.yml).

  With the default values the role grants no privileges: no users are
  added to the sudo group, and no user or group entries are created in
  the managed sudoers.d file. Privileges are granted only when
  `users_list_params` and/or `groups_list_params` are explicitly set.

  All managed sudo rules (user and group) are rendered into the
  `/etc/sudoers.d/ansible_managed` file; the role does not add any
  rules to the existing `/etc/sudoers` content. The file is created
  from a template when it is absent, and a previously inserted legacy
  managed block is removed from it by the migration (see below).

Migration notes
---------------

Older versions of the role appended group rules to the end of
`/etc/sudoers` inside a `# ANSIBLE MAGED BLOCK` marked block. The role
no longer writes into `/etc/sudoers`: group rules from
`groups_list_params` now live in the managed
`/etc/sudoers.d/ansible_managed` file together with user rules, and a
previously inserted block is removed from `/etc/sudoers` automatically
on the next role run. No manual cleanup is required.

Installation
-----------

Add **gudron.sudo** role to your *requirements* file.

```yaml
  - src: git@github.com:gudron/gudron.sudo.git
    scm: git
    version: master
```

Install roles via **ansible-galaxy** tool.

```bash
ansible-galaxy install -p roles -r requirements.yml
```

Example Playbook
----------------

    - hosts: example_project:&example_project_stage
      any_errors_fatal: "{{ any_errors_fatal | default(true) }}"
      gather_facts: True

      roles:
        - name: gudron.sudo
          vars: 
            users_list_params:
              - name: ansible_example
                is_sudo: true
                no_pwd_sudo: false
            groups_list_params:
              - name: wheel
                no_pwd_sudo: false

Additional Examples
-------------------

Grant full sudo to a user (password required for sudo commands):

    users_list_params:
      - name: example_user
        is_sudo: true
        no_pwd_sudo: false

Grant sudo to groups:

    groups_list_params:
      - name: sudo
        no_pwd_sudo: false
      - name: wheel
        no_pwd_sudo: false

Setting `no_pwd_sudo: true` disables the password prompt on sudo usage,
turning the affected users/groups into passwordless root. Use it only as
an explicit, documented risk decision and never as a default:

    users_list_params:
      - name: deploy
        is_sudo: true
        no_pwd_sudo: true
    groups_list_params:
      - name: wheel
        no_pwd_sudo: true

License
-------

Apache 2.0
