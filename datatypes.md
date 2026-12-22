Data Types in Ansible
======================

In Ansible, data types are used to define and store different kinds of values in YAML files, especially in Playbooks, Inventory variables, and Roles.

Ansible mainly uses YAML data types.

There are 6 important data types to understand.

1. String
A string represents text or characters.

Example:
---
name: "Sivakumar"
city: "Hyderabad"
course: "DevOps"


Here:
- name is a string.
- city is a string.
- course is a string.

2. Integer
An integer represents whole numbers without decimal values.
---
age: 30
port: 8080
server_count: 5


Examples: 10, 20, 8080, 100.

3. Float
A float represents decimal numbers.
---
cpu_usage: 75.5
memory_usage: 60.8
price: 150.50


Examples: 10.5, 20.75, 99.99.

4. Boolean
Boolean represents either True or False.
---
install_nginx: true
enable_service: false
backup_enabled: yes


Common YAML Boolean values include true and false. Prefer lowercase true and false for clarity.

Example in a Playbook:
---
- name: Install Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.dnf:
        name: nginx
        state: present


Here, become: true is a Boolean value.


5. List
A list is used to store multiple values under one variable.

---
packages:
  - git
  - nginx
  - mysql
  - docker