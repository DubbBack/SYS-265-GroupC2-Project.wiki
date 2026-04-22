# Milestone 3

# Milestone 3 Objectives

* [Using Ansible to Install Packages](#-using-ansible-to-install-packages)
* [Using Ansible to Create Users](#-Using-Ansible-to-create-users-)

<h1> Using Ansible to Install Packages</h1>  
<h3> Using Ansible to install a package on util01-mice using apt</h3>  

Create the yaml file  
```
nano install.yml
```
### Configure it like this:
```
- name: Install package on util01-mice
  hosts: util01-mice
  become: yes
  tasks:
    - name: Install CowSay
      ansible.builtin.apt:
        name: cowsay
        state: present
        update_cache: yes
```
### Run the install
```
ansible-playbook -i ansible/inventory.txt install.yml --ask-become-pass
```
## Test it:
```
ssh mice@util01-mice "cowsay "Ansible Works""
```

<h1> Using Ansible to Install yum Packages </h1>

### Using Ansible to install a yum package on util01-mice
Create yum package install playbook
## Issue encountered:
We have no rocky/linux VMs in our environment so we have to choose a different installation method  
I will be sticking with the apt method since it has worked previously.  
```
nano steam.yml
```
### Create this file:
```
- name: Install Steam Locomotive on Linux server
  hosts: util01-mice
  become: yes
  tasks:
    - name: Install Steam Locomotive package
      ansible.builtin.apt:
        name: sl
        state: present
```
### Run Steam
```
ansible-playbook -i ansible/inventory.txt steam.yml --ask-become-pass
```
## Test it
```
ssh mice@util01-mice
sl
```