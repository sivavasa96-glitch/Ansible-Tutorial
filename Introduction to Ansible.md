Introduction to Ansible:
=========================

1. What is Ansible?
Ansible is an open-source automation tool used to automate configuration management, application deployment, server provisioning, and IT infrastructure management.

In DevOps, we use Ansible to manage multiple servers from a single control node without manually logging into each server.

![arcti](image.png)

2. Why do we use Ansible?

Main benefits:
    1. Automate repetitive tasks.
    2. Manage multiple servers simultaneously.
    3. Reduce manual effort.
    4. Configure servers consistently.
    5. Automate application deployments.
    6. Install and update packages.
    7. Manage services.
    8. Integrate with CI/CD pipelines.


    what is different between the invrntory and playbooks in ansible:
    =================================================================

    In Ansible, Inventory and Playbooks are two important concepts. Both work together to automate tasks across multiple servers, but their purposes are different.

    1. What is Inventory in Ansible?
Inventory is a file that contains the list of servers (managed nodes) where you want to execute Ansible tasks.

It tells Ansible WHERE to execute the tasks.

Example: inventory.ini
[webservers]
172.31.17.93
172.31.17.94

[dbservers]
172.31.17.95
172.31.17.96


Here:
- [webservers] – Group of web servers.
- [dbservers] – Group of database servers.
- IP addresses – Target servers.
2. What is a Playbook in Ansible?
A Playbook is a YAML file that contains instructions or tasks that Ansible needs to execute on the target servers.

It tells Ansible WHAT tasks to execute.

Example: install-nginx.yml
---
- name: Install Nginx
  hosts: webservers
  become: yes

  tasks:
    - name: Install nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

    - name: Start nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes


Here:
- hosts: webservers – Executes on webservers group.
- become: yes – Uses sudo privileges.
- tasks – Defines the activities.
- dnf – Installs Nginx.
- service – Starts Nginx and enables it at boot.

Interviewer: What is the difference between Inventory and Playbook in Ansible?

You can answer:

"Inventory is used to maintain the list of managed servers, including their IP addresses, hostnames, and groups. Playbooks are YAML files where we define automation tasks, such as installing packages, configuring services, and deploying applications. In simple terms, Inventory defines where we need to execute the tasks, and Playbook defines what tasks we need to execute."

