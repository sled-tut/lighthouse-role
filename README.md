Role Name
=========

Role to deploy Lighthouse on a Linux host.

Requirements
------------

Ansible version >= 2.17
Python >= 3.9

Role Variables
--------------

| Name | Value  | 
| ----------- | ----------- | 
| lighthouse_vcs   | https://github.com/VKCOM/lighthouse.git    | 
| lighthouse_location_dir | /var/www/lighthouse |
| lighthouse_access_log_name | lighthouse |

Dependencies
------------

This role requires Git to be installed beforehand.

Example Playbook
----------------

Including an example of how to use your role (for instance, with variables passed in as parameters) is always nice for users too:
```
 - name: Install Lighthouse
      hosts: lighthouse
      pre_tasks:
        - name: Lighthouse | Install Dependencies
          become: true
          ansible.builtin.dnf:
          name: git
          state: present
      roles:
         - lighthouse-role
      tags: lighthouse
```
License
-------

BSD

Author Information
------------------

Vera Kolenikova
