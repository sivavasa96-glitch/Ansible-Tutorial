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

