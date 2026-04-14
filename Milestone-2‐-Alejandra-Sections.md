## Overview

This page covers the full configuration of `dhcp01-mice` as the primary ISC DHCP server joined to the `mice.local` Active Directory domain, along with failover configuration paired with `dhcp02-mice`. It also documents a DNS resolution issue encountered and resolved during setup.
* **Contributor:** Alejandra Jimenez
* **Class:** SYS-265
* **Domain:** mice.local
* **DNS:** 172.16.1.12 (DC1), 172.16.1.13 (DC2)
* **Gateway:** 172.16.1.2
---
## Table of Contents
* [DHCP01-mice Configuration](#-dhcp01-mice-configuration)
* [DHCP02-mice Configuration](#-dhcp02-mice-configuration-)
* [Redundancy Test](#-testing-redundancy-)


<h1> DHCP01-mice Configuration</h1>
Create the user

```
sudo adduser mice
```

Add them to the sudo group
```
sudo usermod -aG sudo mice
```

Hostname
```
sudo hostnamectl set-hostname dhcp01-mice
```

<h2>Networking:</h2>

`sudo vi /etc/netplan/00-installer-config.yaml`

```
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.1.10/24
      routes:
        - to: default
          via: 172.16.1.2
      nameservers:
        addresses: [172.16.1.12, 172.16.1.13]
```

<img width="383" height="187" alt="Image" src="https://github.com/user-attachments/assets/37161eae-e8e7-4cc1-bcb1-11c5740ba66d" />

`sudo netplan apply`

<h2>Joining the Domain</h2>

1.  Installing the proper packages: 

```
sudo apt install -y realmd sssd sssd-tools adcli packagekit
```

2. Checking visibility of the domain:

```
realm discover mice.local
```

<img width="369" height="223" alt="Image" src="https://github.com/user-attachments/assets/9da421c7-c41e-4ba2-af65-0a94b9f9c870" />

3. Add dhcp01-mice to DNS on mgmt01-mice

<img width="640" height="299" alt="Image" src="https://github.com/user-attachments/assets/a33164a7-4ef0-4563-987b-9a1cb02fe25e" />

4. Joining Domain:

```
sudo realm join --user=mice-adm mice.local
```

<img width="326" height="258" alt="Image" src="https://github.com/user-attachments/assets/db95efe6-bcc0-4e81-8b12-374187d12810" />

<h2>DNS Problem</h2>
After editing /etc/netplan/00-installer-config.yaml to point DNS at DC1/DC2 (172.16.1.12, 172.16.1.13), nslookup and realm discover were failing because systemd-resolved was running a local DNS stub on 127.0.0.53 and intercepting all DNS queries before they could reach DC1/DC2.

<h3>Fix</h3>

1. Disabled and stopped `systemd-resolved` entirely
```
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```

2. Deleted the old `/etc/resolv.conf` (which was managed by systemd-resolved):
```
sudo rm /etc/resolv.conf
```

3. Manually created a new `/etc/resolv.conf` pointing directly to DC1/DC2:
```
nameserver 172.16.1.12
nameserver 172.16.1.13
search mice.local
```

This forced DNS queries to go directly to the domain controllers, which allowed realm discover and realm join to work successfully.

<h2>DHCP</h2>

1. Install isc-dhcp-server:

```
sudo apt install isc-dhcp-server -y
```

2. Configure /etc/dhcp/dhcpd.conf:
`sudo vi /etc/dhcp/dhcpd.conf`
```
# Global settings
authoritative;
default-lease-time 600;
max-lease-time 7200;

# Failover peer definition (Primary)
failover peer "dhcp-failover" {
  primary;
  address 172.16.1.10;        # dhcp01
  port 647;
  peer address 172.16.1.11;   # dhcp02
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  mclt 1800;
  split 128;
  load balance max seconds 3;
}

subnet 172.16.1.0 netmask 255.255.255.0 {
  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }
  option routers 172.16.1.2;
  option domain-name-servers 172.16.1.12, 172.16.1.13;
  option domain-name "mice.local";
}
```

<img width="504" height="476" alt="Image" src="https://github.com/user-attachments/assets/44bb8ca9-e130-4769-8e7c-c622ea1ed218" />

3. Create  `/etc/default/isc-dhcp-server`
```
sudo vi /etc/default/isc-dhcp-server
```
Add:
```
INTERFACESv4="ens18"
```

<img width="486" height="39" alt="Image" src="https://github.com/user-attachments/assets/aa0156a2-b764-4574-86e8-71eaa04b5b09" />

4. Open Firewall Ports
```
sudo ufw allow 647/tcp
sudo ufw allow 67/udp
```

5. Enable and Start the Service
```
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```



<h1> DHCP02-mice Configuration </h1>
User creation and hostname change was the same as DHCP01

<h2>Networking:</h2>

`sudo vi /etc/netplan/00-installer-config.yaml`

```
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.1.11/24
      routes:
        - to: default
          via: 172.16.1.2
      nameservers:
        addresses: [172.16.1.12, 172.16.1.13]
```

<img width="389" height="188" alt="Image" src="https://github.com/user-attachments/assets/6df6d687-2219-42f8-8cfc-c049c7edaf4a" />

Changed the netplan to be different than DHCP01 and it now has 172.16.1.11 instead of .10

**Changing permissions on the file**:
```
sudo chmod 600 /etc/netplan/00-installer-config.yaml
```

**Apply!!!**
```
sudo netplan apply
```

<h3>Fixing DNS</h3>
1. Disabled and stopped `systemd-resolved` entirely

```
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```

2. Deleted the old `/etc/resolv.conf` (which was managed by systemd-resolved):
```
sudo rm /etc/resolv.conf
```

3. Manually created a new `/etc/resolv.conf` pointing directly to DC1/DC2:
```
nameserver 172.16.1.12
nameserver 172.16.1.13
search mice.local
```

### Joining the domain was just about the same for DHCP02 but we had to do `sudo apt update` before installing the proper packages to join the domain

<h2>DHCP</h2>

1. Install isc-dhcp-server:

```
sudo apt install isc-dhcp-server -y
```

2. Configure /etc/dhcp/dhcpd.conf:

```
# Global settings
authoritative;
default-lease-time 600;
max-lease-time 7200;

# Failover peer definition (Secondary)
failover peer "dhcp-failover" {
  secondary;
  address 172.16.1.11;        # dhcp02
  port 647;
  peer address 172.16.1.10;   # dhcp01
  peer port 647;
  max-response-delay 30;
  max-unacked-updates 10;
  load balance max seconds 3;
}

subnet 172.16.1.0 netmask 255.255.255.0 {
  pool {
    failover peer "dhcp-failover";
    range 172.16.1.100 172.16.1.150;
  }
  option routers 172.16.1.2;
  option domain-name-servers 172.16.1.12, 172.16.1.13;
  option domain-name "mice.local";
}
```

<img width="470" height="440" alt="Image" src="https://github.com/user-attachments/assets/f62dba7e-d5cc-46af-86f8-bbbc12489b99" />
I changed the dhcpd.conf file in DHCP02 by making it the secondary.

3. Create  `/etc/default/isc-dhcp-server`
```
sudo vi /etc/default/isc-dhcp-server
```
Add:
```
INTERFACESv4="ens18"
```

<img width="493" height="52" alt="Image" src="https://github.com/user-attachments/assets/fdf1c178-644c-4305-9aa7-f5fb8d1ef071" />

4. Open Firewall Ports
```
sudo ufw allow 647/tcp
sudo ufw allow 67/udp
```

<img width="370" height="104" alt="Image" src="https://github.com/user-attachments/assets/09ac434e-9244-4976-bd87-6555962c8705" />

5. Enable and Start the Service
```
sudo systemctl enable isc-dhcp-server
sudo systemctl start isc-dhcp-server
sudo systemctl status isc-dhcp-server
```

<img width="1016" height="261" alt="Image" src="https://github.com/user-attachments/assets/2ed7d6d0-dfa1-423d-9e78-4ea5faddf421" />

<h1> Testing Redundancy </h1>

**Testing Redundancy of DHCP02 First**
1. Turn off DHCP01-mice

2. Verify Current Lease on W01-mice
```
ipconfig /all
```

<img width="667" height="448" alt="Image" src="https://github.com/user-attachments/assets/4dcaeda1-4180-49c7-a275-241751f22527" />

2. Make W01-mice obtain IP and DNS server address automatically

3. `ipconfig /all` again
<img width="659" height="492" alt="Image" src="https://github.com/user-attachments/assets/389e4399-1f65-4901-bfa1-3b79b408152b" />

This shows redundancy is working because:
- The ip given was within the scope of .100-.150
- DHCP Server: proves the lease was given by dhcp02-mice
- DHCP Enabled
- DNS Servers automatically correctly given

###Now we will test redundancy of DHCP01

1. Turn off DHCP02-mice
2. Verify current lease on W01-mice

<img width="649" height="486" alt="Image" src="https://github.com/user-attachments/assets/099857f2-463c-4a21-8def-f51f9cdb7f9f" />

The current lease states that the DHCP Server is 172.16.1.11 which is DHCP02-mice

3. Release and Renew

```
ipconfig /release
ipconfig /renew
```

4. `ipconfig /all` again

<img width="654" height="490" alt="Image" src="https://github.com/user-attachments/assets/6572ebbc-f791-45e4-961f-73175a3995c4" />

This shows redundancy is working because:

- Ip given is still within the same scope
- DHCP Server is 172.16.1.10 which is DHCP01-mice

### Result: DHCP services remained available with either server offline, confirming the failover peer configuration is working correctly.