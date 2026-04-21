**Project:** Giant Mice — SYS265 Final Project
**Domain:** mice.local
**Status:** All requirements passed

---

## Milestone 1 — Infrastructure & Domain

| Req # | Description | System(s) | Test Procedure | Status | Proof |
|-------|-------------|-----------|----------------|--------|-------|
| 1 | Redundant AD infrastructure using DC1 + DC2. Either DC can be shut down and AD management and login still works via W1, W2, MGMT1. | dc1-mice, dc2-mice, w1-mice, w2-mice, mgmt01-mice | Shut down DC1. Log into W1 and W2 with a domain account. Open ADUC on MGMT1 and confirm AD is manageable. Repeat with DC2 down instead. | Pass | [Link](#) |
| 1.1 | Connectivity testing — W1, W2, and MGMT1 can reach internet resources via fw1 by both name and IP address. | w1-mice, w2-mice, mgmt01-mice, fw1-mice | From W1, W2, and MGMT1 run `ping 8.8.8.8` and `ping google.com` to confirm routing and DNS both work through fw1. | Pass | [[MGMT1](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/9)] [[W1/W2](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/12)] [[Domin username and password](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/13)]|
| 2 | DHCP1 and DHCP2 provide redundant DHCP services to the LAN. Either can be shut down and DHCP still works. | dhcp1-mice, dhcp2-mice, w1-mice | Shut down DHCP1. On W1 run `ipconfig /release` then `ipconfig /renew` and confirm a lease is obtained. Repeat with DHCP2 down. | Pass | [Link](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-2%E2%80%90-Alejandra-Sections#-testing-redundancy-) |
| 3 | MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. | MGMT02, DHCP01, DHCP02, Docker01, Util01, DC01, DC02,  MGMT01| From MGMT02, you can run Ansible commands against the Linux machines in our environment. Run a command like ``` ansible linux -i ansible/inventory.txt -m ping ``` and ``` ansible windows -i ansible/inventory.txt -m ansible.windows.win_ping ``` | Pass | [Ansible Simple Commands](https://github.com/DubbBack/SYS-265-Final-Project/wiki/Ansible-Simple-Commands) |
| 4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible.  It can also be used to assist in meeting other requirements.  Deploy an application that has not been covered in class to util, using an Ansible playbook. | MGMT02, Util01 | Pass | [Util and Ansible Deploy](url)
| 5 | All Windows systems and at least one Linux system are joined to the mice.local domain. | dc1-mice, dc2-mice, mgmt01-mice, w1-mice, w2-mice, dfs1-mice, dfs2-mice, util-mice | Run `Get-ADComputer -Filter *` on MGMT1 and confirm all systems appear. On util run `realm list` to confirm Linux domain enrollment. | Pass | Links [dc01](#), [dc02](#), [mgmt01](#), [w01](#), [w02](#), [dfs01](#), [dfs02](#), [util](#) |

---

## Milestone 2 — Ansible & Management

| Req # | Description | System(s) | Test Procedure | Status | Proof |
|-------|-------------|-----------|----------------|--------|-------|
| 3 | MGMT2 is an Ansible controller that can run interactive commands against all non-Windows, non-firewall systems in the domain. | mgmt02-mice, dhcp1-mice, dhcp2-mice, util-mice, docker-mice | From MGMT2 run `ansible all -m ping` against the full inventory and confirm all non-Windows hosts respond. | Pass | [[Util](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/22)]  |
| 4 | Deploy an application to Util via an Ansible playbook that has not been covered in class. | mgmt02-mice, util-mice | From MGMT2 run the Ansible playbook targeting Util. Confirm the application is installed and running on Util. | Pass | [[Util](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/22)]  |
| 11 | Use Ansible to install an apt package on an Ubuntu host. | mgmt02-mice, docker-mice | Run the Ansible playbook and confirm the apt package is installed on the target host. | Pass | [Link](#) |
| 12 | Use Ansible to install a yum package on a RockyOS host. | mgmt02-mice, util-mice | Run the Ansible playbook and confirm the yum package is installed on the target host. | Pass | [[Util](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/22)]  |
| 13 | Use Ansible to add a new Linux local user on a Linux host. | mgmt02-mice, util-mice | Run the Ansible playbook and confirm the new local user exists on the target Linux host via `id username`. | Pass | [[Util](https://github.com/DubbBack/SYS-265-GroupC2-Project/issues/22)] |
| 14 | Use Ansible to add a new Windows domain user. | mgmt02-mice, dc1-mice | Run the Ansible playbook and confirm the new domain user appears in AD via `Get-ADUser` on MGMT1. | Pass | [Link](#) |

---

## Milestone 3 — Final Deliverables

| Req # | Description | System(s) | Test Procedure | Status | Proof |
|-------|-------------|-----------|----------------|--------|-------|
| 6 | AD security group linux-admins is created. Members of the group can sudo to root on Util. | mgmt01-mice, util-mice | Log into Util as a domain user who is a member of linux-admins. Run `sudo whoami`. Expected output: root. | Pass | [Link](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Alejandra's-Section#linux-admins-group--sudo-access) |
| 7 | Docker is installed and a wiki application (Wiki.js) is deployed and reachable on the Docker host. Not WordPress. | docker-mice | Run `sudo docker compose ps` on the Docker host and confirm both containers show Up. From W1 navigate to `http://172.16.1.5` and confirm Wiki.js loads. | Pass | Links [1](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Alejandra's-Section#step-5--verify-docker-installation) [2](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Alejandra's-Section#wikijs-deployment) |
| 8 | GPO allows W1 and W2 to remote desktop between one another. | mgmt01-mice, w1-mice, w2-mice | From W1 open Remote Desktop Connection and connect to W2 using a domain account. Repeat from W2 to W1. Both directions must succeed. | Pass | [[DFS1 and DFS2](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Wu-sectiones#-part-1--25-dfs1-and-dfs2-setup)] [[RDP](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Wu-sectiones#part-2-w1-w2-remote-desktop-gpo)]|
| 9 | GPO applies corporate wallpaper to W1, W2, and MGMT1. | mgmt01-mice, w1-mice, w2-mice | Log into W1, W2, and MGMT1 with a domain account and confirm the corporate wallpaper is applied on all three machines. | Pass | [[DFS1 and DFS2](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Wu-sectiones#-part-1--25-dfs1-and-dfs2-setup)] [[Wallpaper](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Wu-sectiones#part-3-corporate-wallpaper-gpo)] |
| 10 | GPO moves W1 and W2 user profiles and home directories to a DFS share. | mgmt01-mice, dfs1-mice, dfs2-mice, w1-mice, w2-mice | Log into W1 and W2 with a domain account. Confirm the user profile and home directory are stored on the DFS share rather than locally. | Pass | [[DFS1 and DFS2](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Wu-sectiones#-part-1--25-dfs1-and-dfs2-setup)] [[profiles and home directories](https://github.com/DubbBack/SYS-265-GroupC2-Project/wiki/Milestone-3%E2%80%90-Wu-sectiones#-part-4--28-dfs-based-home-folders-and-profiles)] |