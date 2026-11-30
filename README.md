gudron.sudo
===========

Ansible role for install sudo package and manage sudo privelegies

Supported platforms
-------------------

The role is automatically tested with Molecule on the following platforms:

  * Ubuntu 26.04, 24.04
  * Debian 13, 12
  * Alpine 3.23

Older releases may still work but are no longer covered by automated tests.

Role Variables
--------------

### General variables

  * `sudoers_params: dict`
    Dict with main parameters of sudoers file. Like `path`, `secure_path` and etc.

    * `secure_path: list`
      List of directories for the `secure_path` sudoers setting.
      The list is joined with `:` when rendered, so no element may be empty.
      Default: `['/usr/local/sbin', '/usr/local/bin', '/usr/sbin', '/usr/bin', '/sbin', '/bin']`.
    
  * `users_list_params: list` 
    List of sudo users parameters

    * `name: string`
      User name

    * `is_sudo: boolean`
      Flag marking the user as a sudo user. When the flag is omitted or
      set to `false`, the user gets no entry in the managed sudoers.d
      file and is not added to the sudo group.

    * `no_pwd_sudo: boolean`
      Flag of disabling promt password on using sudo command

  * `groups_list_params: list` 
    List of sudo groups parameters 
    
    * `name: string`
      User name

    * `no_pwd_sudo: boolean`
      Flag of disabling promt password on using sudo command

  Full example: [defaults/main.yml](defaults/main.yml).

Instalation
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
                no_pwd_sudo: False
            groups_list_params:
              - name: wheel
                no_pwd_sudo: True

License
-------

Apache 2.0
