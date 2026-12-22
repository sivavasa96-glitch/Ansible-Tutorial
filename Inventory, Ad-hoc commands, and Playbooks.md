In Ansible, Inventory, Ad-hoc commands, and Playbooks are three important concepts. They work together to automate infrastructure and manage multiple servers.

 Ad-hoc commands.

1. Inventory – WHERE to execute
================================
Inventory contains the list of servers that Ansible manages.

Example: inventory.ini
[webservers]
172.31.17.93
172.31.17.94

[dbservers]
172.31.17.95
172.31.17.96


Purpose:
- Maintain server IP addresses.
- Create server groups.
- Define SSH connection details.
- Organize managed nodes.

2. Ad-hoc commands – QUICK execution
=====================================

Ad-hoc commands execute individual tasks directly from the command line without creating a YAML file.

Examples:

Check server connectivity:
ansible all -i inventory.ini -m ping


Check uptime:
ansible all -i inventory.ini -m command -a "uptime"


Check disk space:
ansible all -i inventory.ini -m command -a "df -h"


Install Nginx:
ansible all -i inventory.ini -b -m dnf -a "name=nginx state=present"


Purpose:
- Execute one-time commands.
- Troubleshoot servers.
- Check server health.
- Perform quick administration tasks.

3. Playbook – AUTOMATION
==========================

A Playbook is a YAML file containing multiple tasks that Ansible executes in an organized sequence.

Example: install-nginx.yml
---
- name: Install and start Nginx
  hosts: webservers
  become: yes

  tasks:
    - name: Install Nginx
      ansible.builtin.dnf:
        name: nginx
        state: present

    - name: Start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: yes


Execute the playbook:
ansible-playbook -i inventory.ini install-nginx.yml


Purpose:
- Automate multiple tasks.
- Configure servers.
- Deploy applications.
- Reuse automation.
- Maintain consistent configurations.



5. How all three work together
1. Inventory

WHERE are the servers?

EC2 Server 1, 2, 3, 4

2. Ad-hoc

Quick individual commands

Ping, uptime, df -h


3. Playbook

Multiple automated tasks

Install, configure, deploy



Managed EC2 Servers
Tasks executed


6. Real-time DevOps interview answer
Interviewer: What is the difference between Inventory, Ad-hoc commands, and Playbooks in Ansible?

You can answer:

"In Ansible, Inventory is used to maintain the list of managed servers, including their IP addresses, hostnames and groups.

Ad-hoc commands are used to execute quick, one-time tasks directly from the command line, such as checking connectivity, disk space and installing packages.

Playbooks are YAML files used to automate multiple tasks in a structured and reusable way, such as application deployment, package installation and service configuration.

In simple terms, Inventory defines where to execute, Ad-hoc commands perform quick tasks, and Playbooks handle complete automation."

Easy way to remember:
- Inventory = WHERE (Servers)
- Ad-hoc = QUICK TASK (One-time execution)
- Playbook = AUTOMATION (Multiple tasks)