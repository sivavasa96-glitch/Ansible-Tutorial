Push-based vs Pull-based in Ansible
========================================

In Ansible, Push-based and Pull-based are two approaches used to manage and automate remote servers.

1. Push-based approach
In the Push-based approach, the Ansible Control Node sends configuration and automation tasks to managed nodes.

    - Ansible is installed on the Control Node.
    - Control Node connects to remote servers using SSH.
    - It pushes tasks to managed nodes.
    - Managed nodes execute the tasks.

    ![push](image-1.png)

    ex: 
[webservers]
107.20.16.227
107.20.16.228
107.20.16.229

[webservers:vars]
ansible_user=ec2-user
ansible_ssh_private_key_file=devops-practice.pem

ansible -i inventory.ini all -m ping

Step 3: Install Nginx on all servers
ansible -i inventory.ini webservers -m dnf -a "name=nginx state=present" -b


Step 4: Start Nginx on all servers
ansible -i inventory.ini webservers -m service -a "name=nginx state=started enabled=yes" -b

2. Pull-based approach
In the Pull-based approach, managed nodes periodically connect to a central repository or server and pull their configuration.
    - Managed nodes initiate the connection.
    - Each node checks for configuration updates.
    - Nodes pull and apply the required configuration.
    - Ansible provides this functionality through ansible-pull.

    ![pull](image-2.png)


Step 1: Create a GitHub repository

Example:
ansible-project/
    nginx.yaml


Step 2: Create the playbook

File name: nginx.yaml
---
- name: Install and start Nginx
  hosts: localhost
  connection: local
  become: yes

  tasks:
    - name: Install Nginx
      dnf:
        name: nginx
        state: present

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes


Step 3: Execute ansible-pull on each managed server

Run this command on the managed EC2 server:
ansible-pull -U https://github.com/yourusername/ansible-project.git nginx.yaml


Step 4: Verify Nginx
systemctl status nginx
