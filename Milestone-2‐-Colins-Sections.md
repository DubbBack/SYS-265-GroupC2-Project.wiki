# Milestone 2
### This Page shows the complete configuration for MGMT02, including the Installation of Ansible and the configuration of the Ansible controller and nodes. 
# Milestone 2 Objectives

* [Configure MGMT02](#-Configuring-MGMT02)
* [Configure Ansible Controller and Nodes](#-Configure-Ansible-Controller-and-Nodes)

<h1> Configuring MGMT02</h1>

### Create sudo user mice
```
sudo adduser mice
```
pw GiantMouse#20
```
sudo usermod -aG sudo mice
```
### Configure IP and Hostname
```
sudo nano /etc/netplan/50-cloud-init.yaml
```
<img width="317" height="370" alt="image" src="https://github.com/user-attachments/assets/a8c7c6d8-61e4-4504-8fff-a0af1f4350bf" />

```
sudo netplan try
sudo netplan apply
ip a
```
Because this is a 50-cloud-init.yaml file, cloud-init may overwrite it on reboot. To prevent that, create:
```
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```
<img width="354" height="87" alt="image" src="https://github.com/user-attachments/assets/89fe1f45-b174-4bd5-a32f-6f56ad903363" />

```
sudo hostnamectl set-hostname mgmt02-mice
sudo nano /etc/hosts
```
<img width="587" height="232" alt="image" src="https://github.com/user-attachments/assets/65845143-422e-40c4-9133-95be275a24dc" />

``` 
sudo reboot 
```
## Installing Ansible
```
sudo apt update
sudo apt install -y ansible
```
### Verify:
```
ansible --version
```

<h1> Configure Ansible Controller and Nodes</h1>

## Install and configure OpenSSH
```
sudo apt install -y ansible openssh-client sshpass
```
### Create an SSH keypair on mgmt02-mice
```
ssh-keygen -t ed25519 -C "mgmt02-mice"
```
### Then copy the public key to each Linux target:
```
ssh-copy-id user@dhcp01-mice
ssh-copy-id user@dhcp02-mice
ssh-copy-id user@util01-mice
```
### Test plain SSH first before Ansible:
```
ssh user@dhcp01-mice
ssh user@dhcp02-mice
ssh user@util01-mice
```
### Make the Ansible working folder and inventory:
```
mkdir -p ~/ansible
nano ~/ansible/inventory.txt
```
### Make inventory
```
[linux]
dhcp01-mice
dhcp02-mice
util01-mice

[linux:vars]
ansible_user=mice
ansible_ssh_private_key_file=~/.ssh/id_ed25519
```
The above configurations are sufficient for milestone 2; however, the following inventory configuration is for the complete environment.  

<img width="312" height="339" alt="image" src="https://github.com/user-attachments/assets/a7b3bebf-49d6-4927-9c42-474b11ea810b" />
