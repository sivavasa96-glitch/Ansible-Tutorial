1. What is an Inventory File?

==============================

An Ansible Inventory File is a file that contains information about the remote servers (Managed Nodes) that Ansible needs to manage.

Using an inventory file, we can:
- Maintain multiple server IP addresses.
- Group servers based on their purpose.
- Configure SSH usernames and private keys.
- Execute commands on specific servers.
- Manage hundreds of servers from one Control Node.

2. Types of Inventory Files
There are two main types:
Type	Description
Static Inventory	Server details are manually added to a file.
Dynamic Inventory	Server details are automatically retrieved from sources such as AWS EC2.

In Ansible, Inventory commands are used to check managed servers, list host IPs, display groups, verify connectivity, and execute commands on multiple servers.

Below are the important inventory commands with examples for your DevOps practice.
1. Inventory file example
Create an inventory file:
vi inventory.ini


Add the following details:
[webservers]
172.31.17.93
172.31.17.94

[dbservers]
172.31.17.95

[all:vars]
ansible_user=ec2-user


2. All important Ansible inventory commands
Command	Description
ansible-inventory --list -i inventory.ini -->	Display complete inventory
ansible-inventory --graph -i inventory.ini-->	Display inventory in tree format
ansible-inventory --host 172.31.17.93 -i inventory.ini -->	Display host variables
ansible all --list-hosts -i inventory.ini	--> List all servers
ansible webservers --list-hosts -i inventory.ini -->	List webservers
ansible dbservers --list-hosts -i inventory.ini  -->	List database servers
ansible-inventory --list	--> Display default inventory
ansible-inventory --graph --> 	Display default inventory graph

3. Inventory commands with practical examples

1. Check all servers
ansible all --list-hosts -i inventory.ini


2. Check only webservers
ansible webservers --list-hosts -i inventory.ini


3. Check only database servers
ansible dbservers --list-hosts -i inventory.ini


4. Display inventory in JSON format
ansible-inventory -i inventory.ini --list


5. Display inventory in tree format
ansible-inventory -i inventory.ini --graph


6. Check individual server details
ansible-inventory -i inventory.ini --host 172.31.17.93


7. Check server connectivity
ansible all -i inventory.ini -m ping


8. Run a command on all servers
ansible all -i inventory.ini -m command -a "uptime"


9. Check disk space on all servers
ansible all -i inventory.ini -m command -a "df -h"


10. Check memory on all servers
ansible all -i inventory.ini -m command -a "free -m"


4. Different ways to define inventory
A. Single server
ansible all -i 172.31.17.93, --list-hosts


B. Multiple servers
ansible all -i '172.31.17.93,172.31.17.94,' --list-hosts


C. Using an inventory file
ansible all -i inventory.ini --list-hosts


D. Using a custom group
ansible webservers -i inventory.ini -m ping


5. Useful inventory options
Option	Purpose
-i	Specify inventory file
--list	List inventory
--graph	Show group hierarchy
--host	Show individual host variables
--list-hosts	List matching hosts
--limit	Restrict execution to selected hosts
-m	Specify Ansible module
-a	Pass module arguments
-u	Specify SSH username
-k	Ask for SSH password
-b	Enable privilege escalation