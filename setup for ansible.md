1. install the ansible setup:
==============================

1. first i need to create the 3 ec2 instance in aws
    one master mechine 
    two slave mechine - slave1, slave2

2. login to the master mechine 
1. install the update
    a) apt-get install update
    b) apt-get install ansible -y
    c) apt-get install python

3. Login the slave mechines or node mechine
    a) apt-get install update
    b) apt-get install python

4. login the master mechine 
    a) generate the ssh key
    b) cd .ssh/ 
    c) its shows authorized key and and pub key
    d) copy of the pub key

5. login the node or slave1 mechine
    a) cd .ssh --> it shows the authrozied key
    b) sudo vi authorized_key
    c) past in master pub key in slave mechine authorized_key

6. test the connection slave mechine login the master mechine 
ssh ec2-user@< ipaddress of slave>

7. after checking the slave mechine is sucessly login the master mechine 
vi/ ect/ansible/hosts
pasted the slave mechine of ipaddress

[web serever]
node ansible_ssh host=ipaddressof node

Commands:
==========

 ansible -i 107.20.16.227, all -m ping

ansible -m ping all

ansible -i 107.20.16.227, all -m dnf -a "name=nginx state=present" -b

ansible -i 107.20.16.227, all -m service -a "name=nginx state=started" -b
ansible -i 107.20.16.227, all -m service -a "name=nginx enabled=yes" -b

ansible -i 107.20.16.227, all -m command -a "systemctl status nginx" -b

Explanation
- -i – Inventory (remote server IP).
- 107.20.16.227, – Server IP (comma is important).
- all – Target all inventory hosts.
- -m dnf – Ansible DNF module.
- -a – Module arguments.
- state=present – Install Nginx.
- -b – Run with sudo privileges.
Note: The remote server must have SSH access configured using your SSH key.


To install Node.js on your remote EC2 server using Ansible, use the following commands.
1. Install Node.js using Ansible (DNF)
ansible -i 107.20.16.227, all -m dnf -a "name=nodejs state=present" -b


2. Verify Node.js version
ansible -i 107.20.16.227, all -m command -a "node --version"


3. Verify NPM version
ansible -i 107.20.16.227, all -m command -a "npm --version"


4. Check Node.js installation
ansible -i 107.20.16.227, all -m shell -a "node -v && npm -v"


Important Ansible modules:
==========================

Module	        Purpose
dnf	            Install Node.js
command	        Check Node.js version
shell	        Execute multiple commands

Note: The available Node.js version depends on your EC2 operating system and enabled repositories.
