Data Types in Ansible
======================

In Ansible, data types are used to define and store different kinds of values in YAML files, especially in Playbooks, Inventory variables, and Roles.

1. String
A string represents text or characters.

Example:
---
name: "Sivakumar"
city: "Hyderabad"
course: "DevOps"

2. Integer
An integer represents whole numbers without decimal values.
---
age: 30
port: 8080
server_count: 5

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

---
- name: Install Nginx
  hosts: webservers
  become: true

  tasks:
    - name: Install nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

5. List
A list is used to store multiple values under one variable.

Example:
---
packages:
  - git
  - nginx
  - mysql
  - docker


Install multiple packages using the list:
---
- name: Install multiple packages
  hosts: webservers
  become: true

  tasks:
    - name: Install packages
      ansible.builtin.dnf:
        name: "{{ packages }}"
        state: present


Here, packages is a list.

6. Dictionary
A dictionary stores data in key-value pairs.

Example:
---
student:
  name: "Sivakumar"
  age: 30
  city: "Hyderabad"

  Real-time DevOps example:
  ==========================

  ---
- name: Ansible data types example
  hosts: webservers
  become: true

  vars:
    app_name: "nginx"
    app_port: 8080
    cpu_usage: 75.5
    install_package: true

    packages:
      - nginx
      - git
      - docker

    server:
      environment: "production"
      owner: "devops"
      backup: true

  tasks:
    - name: Display application details
      ansible.builtin.debug:
        msg: "Application is {{ app_name }}"

    - name: Display package list
      ansible.builtin.debug:
        var: packages

    - name: Display server environment
      ansible.builtin.debug:
        var: server.environment


Interviewer: What are the data types in Ansible?:
===================================================

"Ansible uses YAML data types to define variables. The main data types are String, Integer, Float, Boolean, List and Dictionary. For example, I use strings for application names, integers for port numbers, Boolean values for enabling or disabling services, lists for installing multiple packages, and dictionaries for maintaining structured server configurations."

