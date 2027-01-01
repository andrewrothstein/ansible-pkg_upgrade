andrewrothstein.pkg_upgrade
=========
![Build Status](https://github.com/andrewrothstein/ansible-pkg_upgrade/actions/workflows/build.yml/badge.svg)

Pulls in all package upgrades available with the package manager. This role is *not* idempotent.

Installation
------------

From git, without contacting Ansible Galaxy. Add this to your `requirements.yml` and run `ansible-galaxy role install -r requirements.yml`:

```yml
- name: andrewrothstein.pkg_upgrade
  src: https://github.com/andrewrothstein/ansible-pkg_upgrade.git
  scm: git
  version: <commit sha>
```

Use the commit of the [release](https://github.com/andrewrothstein/ansible-pkg_upgrade/tags) you want. A tag name also works, but a tag can be moved and a commit cannot.

From Ansible Galaxy:

```sh
ansible-galaxy role install andrewrothstein.pkg_upgrade
```

Requirements
------------

See [meta/main.yml](meta/main.yml)

Role Variables
--------------

See [defaults/main.yml](defaults/main.yml)

Dependencies
------------

See [meta/main.yml](meta/main.yml)

Example Playbook
----------------

```yml
- hosts: servers
  roles:
    - andrewrothstein.pkg_upgrade
```

License
-------

MIT

Author Information
------------------

Andrew Rothstein <andrew.rothstein@gmail.com>
