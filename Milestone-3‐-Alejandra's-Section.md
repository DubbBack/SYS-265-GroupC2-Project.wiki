# Docker Host (docker01-mice) Documentation

## Table of Contents
- [Initial Configuration](#initial-configuration)
- [Networking](#networking)
- [Joining the Domain](#joining-the-domain)
- [Docker Installation](#docker-installation)
- [Wiki.js Deployment](#wikijs-deployment)
- [linux-admins Group & Sudo Access](#linux-admins-group--sudo-access)

---

## Initial Configuration

1. Create the user
```
sudo adduser mice
```
Add them to the sudo group
```
sudo usermod -aG sudo mice
```
Hostname
```
sudo hostnamectl set-hostname dhcp02-mice
```

---

## Networking

`sudo vi /etc/netplan/00-installer-config.yaml`
```
network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.1.5/24
      routes:
        - to: default
          via: 172.16.1.2
      nameservers:
        addresses: [172.16.1.12, 172.16.1.13]
```
<img width="371" height="185" alt="Image" src="https://github.com/user-attachments/assets/11ba192b-92c3-401f-9d1d-a2aad54d1a49" />

**Changing permissions on the file**:
```
sudo chmod 600 /etc/netplan/00-installer-config.yaml
```
**Apply!!!**
```
sudo netplan apply
```

### Fixing DNS

1. Disabled and stopped `systemd-resolved` entirely
```
sudo systemctl disable systemd-resolved
sudo systemctl stop systemd-resolved
```

2. Manually created a new `/etc/resolv.conf` pointing directly to DC1/DC2:
```
nameserver 172.16.1.12
nameserver 172.16.1.13
search mice.local
```

---

## Joining the Domain

1. Installing the proper packages:

Pre-requisite: `sudo apt update`
```
sudo apt install -y realmd sssd sssd-tools adcli packagekit
```

2. Checking visibility of the domain:
```
realm discover mice.local
```
<img width="386" height="239" alt="Image" src="https://github.com/user-attachments/assets/c10fa12e-0436-4ee9-9664-21d977db535e" />

3. Add dhcp01-mice to DNS on mgmt01-mice

<img width="615" height="292" alt="Image" src="https://github.com/user-attachments/assets/a3aebbfe-7eac-43d8-a132-e1015f9f7d1a" />

4. Joining Domain:
```
sudo realm join --user=mice-adm mice.local
```
<img width="305" height="268" alt="Image" src="https://github.com/user-attachments/assets/c131bcc3-7fd1-42f1-9d78-c3c8cf816261" />

---

## Docker Installation

### Step 1 — Install Prerequisites
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
```
`apt update` refreshes your system's list of available packages so you're working with the latest version information. Then you install three tools needed before Docker can be added: `ca-certificates` allows your system to trust secure HTTPS sources, `curl` is used to download files from the internet, and `gnupg` handles cryptographic keys which are used to verify that packages you download are legitimate.

---

### Step 2 — Add Docker's GPG Key
```bash
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg
```
This creates a dedicated folder to store trusted signing keys at `/etc/apt/keyrings`. It then downloads Docker's official GPG key from their website and saves it there in a format your system can use. The final command makes the key readable by all users. This key is how your system cryptographically verifies that any Docker packages it downloads actually came from Docker and have not been tampered with.

---

### Step 3 — Add Docker's Repository
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
This adds Docker's official package repository to your system's list of software sources. The `$(dpkg --print-architecture)` part automatically detects your system architecture (e.g. `amd64`) and the `$(. /etc/os-release && echo "$VERSION_CODENAME")` part automatically detects your Ubuntu version codename (e.g. `jammy`). Without this step, `apt` would have no idea where to find Docker's packages since they are not included in Ubuntu's default repositories.

---

### Step 4 — Install Docker Engine
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
```
`apt update` is run again so your system now sees the Docker repository you just added. Then you install four packages: `docker-ce` is the Docker engine itself that runs containers, `docker-ce-cli` is the command line interface you type Docker commands into, `containerd.io` is the low-level runtime that actually manages the lifecycle of containers, and `docker-compose-plugin` adds the `docker compose` command which lets you define and run multi-container applications from a single file.

---

### Step 5 — Verify Docker Installation
```bash
sudo docker run hello-world
```
This is a quick sanity check to confirm Docker installed correctly. Docker pulls a small test image and runs it as a container. If you see a `Hello from Docker!` message in the output, the engine is installed and working properly.

<img width="693" height="435" alt="Image" src="https://github.com/user-attachments/assets/44fbdaf7-79b1-428e-a00c-06f304cd550e" />

---

### Troubleshooting Notes
- If `sudo apt update` returns a `Malformed entry` error after adding the Docker repo, the sources file was written incorrectly. Fix with:
```bash
sudo rm /etc/apt/sources.list.d/docker.list

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```
This error occurs when the echo command is run incorrectly and inserts placeholder text like `arch=...` instead of the actual values. The fix deletes the bad file and rewrites it correctly, letting the shell substitute the real values automatically.

- The `version` field warning in docker compose output is harmless. It just means the `version:` line at the top of the compose file is no longer needed in newer versions of Docker Compose and can be safely removed or ignored.

---

## Wiki.js Deployment

### Step 1 — Create Wiki.js Project Directory
```bash
mkdir ~/wikijs && cd ~/wikijs
```
Creates a dedicated folder called `wikijs` in your home directory to keep all project files organized, then moves into that directory. Keeping compose projects in their own folders is best practice as Docker Compose uses the folder name to label containers and networks.

---

### Step 2 — Create Docker Compose File
```bash
vi docker-compose.yml
```

Contents of `docker-compose.yml`:
```yaml
services:

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: wiki
      POSTGRES_PASSWORD: GiantMICE
      POSTGRES_USER: mice
    restart: unless-stopped
    volumes:
      - db-data:/var/lib/postgresql/data

  wiki:
    image: ghcr.io/requarks/wiki:2
    depends_on:
      - db
    environment:
      DB_TYPE: postgres
      DB_HOST: db
      DB_PORT: 5432
      DB_USER: wikijs
      DB_PASS: GiantMICE!
      DB_NAME: mice
    restart: unless-stopped
    ports:
      - "80:3000"

volumes:
  db-data:
```

<img width="390" height="534" alt="Image" src="https://github.com/user-attachments/assets/9856f86d-4fb3-46d4-b987-b495ab72ac8b" />

This file is the blueprint that tells Docker what to deploy and how to configure it. It defines two services. The `db` service runs a PostgreSQL 15 database container that Wiki.js uses to store all of its pages and data — the environment variables set the database name, username, and password. The `wiki` service runs the Wiki.js application itself and connects to the database using those same credentials. The `ports` line maps port 80 on the host machine to port 3000 inside the Wiki.js container, meaning anyone on the network who visits `http://172.16.1.5` gets routed into Wiki.js. The `volumes` section gives the database persistent storage so your data survives container restarts. The `restart: unless-stopped` on both services means they will automatically come back up if the host reboots.

---

### Step 3 — Deploy Wiki.js
```bash
sudo docker compose up -d
```
This reads the `docker-compose.yml` file and starts both containers. Docker will automatically pull the postgres and Wiki.js images from the internet if they aren't already downloaded. The `-d` flag runs them in detached mode, meaning they run in the background and your terminal is returned to you immediately rather than being locked to the container output.

---

### Step 4 — Verify Containers are Running
```bash
sudo docker compose ps
```
Lists all containers associated with this compose project along with their current status. Both `wikijs-db-1` and `wikijs-wiki-1` should show a status of `Up`. If either shows as `Exited` there is a problem and you can run `sudo docker compose logs` to investigate.

<img width="1377" height="218" alt="Image" src="https://github.com/user-attachments/assets/8b84b6a7-790c-4d95-a310-1958c2564c14" />


---

### Step 5 — Verify Wiki.js is Reachable
From W1 or W2, open a browser and navigate to:
```
http://172.16.1.5
```
This confirms that Wiki.js is not only running on the Docker host but is actually reachable from other machines on the LAN. If the Wiki.js welcome page loads, the deployment is complete and the port mapping is working correctly.

<img width="949" height="600" alt="Image" src="https://github.com/user-attachments/assets/914fc996-f98b-4024-9d0a-8790b3be83d7" />

<img width="852" height="594" alt="Image" src="https://github.com/user-attachments/assets/108a06de-b033-4b57-a6ef-fd89f7f6acd5" />


---

## linux-admins Group & Sudo Access

### System Info
- **AD Group:** linux-admins
- **Domain:** mice.local
- **Linux Host:** util01-mice (RockyOS)
- **Test User:** mice-adm

---

### Part 1 — Create the AD Group (on MGMT01)

### Step 1 — Create the linux-admins Security Group

```powershell
New-ADGroup -Name "linux-admins" -GroupScope Global -GroupCategory Security -Path "CN=Users,DC=mice,DC=local"
```


Creates a new Global Security Group called `linux-admins` in the Users container of the `mice.local` domain. A Security Group is required here rather than a Distribution Group because Security Groups are the type that can be used to grant permissions and access rights.

---

### Step 2 — Add a Member to the Group
```powershell
Add-ADGroupMember -Identity "linux-admins" -Members "mice-adm"
```
Adds the domain user `mice-adm` to the `linux-admins` group. Any user added here will receive sudo access on Util once the Linux configuration is complete.

<img width="1051" height="97" alt="Image" src="https://github.com/user-attachments/assets/0ca0af64-c0b2-4e14-b6fa-9fe44775fa22" />


---

### Part 2 — Configure Sudo Access on Util (RockyOS)

### Step 3 — Verify Domain Enrollment
```bash
realm list
```
Confirms that Util is enrolled in `mice.local` and that SSSD is the configured client software. The output should show `configured: kerberos-member` and `client-software: sssd`. This must be in place before any AD-based sudo configuration will work.

<img width="325" height="283" alt="Image" src="https://github.com/user-attachments/assets/6383a73d-68be-4475-b950-e42c6bb01d78" />

---

### Step 4 — Check SSSD Configuration
```bash
sudo cat /etc/sssd/sssd.conf
```
Reviews the current SSSD configuration before making changes. SSSD is the service that handles communication between the Linux system and Active Directory for authentication and group membership lookups.

<img width="408" height="354" alt="Image" src="https://github.com/user-attachments/assets/3cbd2e7c-bd2b-440e-a6b5-ec9261bd33ce" />

---

### Step 5 — Edit SSSD Configuration
```bash
sudo vi /etc/sssd/sssd.conf
```
Two lines were changed:

**Before:**
```
use_fully_qualified_names = True
fallback_homedir = /home/%u@%d
```

**After:**
```
use_fully_qualified_names = False
fallback_homedir = /home/%u
```
`use_fully_qualified_names = False` allows users to log in as just `mice-adm` instead of `mice-adm@mice.local`. `fallback_homedir = /home/%u` sets the home directory to `/home/mice-adm` instead of `/home/mice-adm@mice.local`. These changes also affect how group names are represented internally — with this set to False, the group appears as `linux-admins` rather than `linux-admins@mice.local`, which is important for the sudoers rule to match correctly.

<img width="423" height="313" alt="Image" src="https://github.com/user-attachments/assets/126f6a95-cf85-4300-8fcb-0d8d868b3832" />


---

### Step 6 — Restart SSSD
```bash
sudo systemctl restart sssd
```
Restarts the SSSD service so the configuration changes take effect. Changes to `sssd.conf` are not applied until the service is restarted.

---

### Step 7 — Create the Sudoers File
```bash
sudo vi /etc/sudoers.d/linux-admins
```

Contents of the file:
```
%linux-admins ALL=(ALL) ALL
```
Rather than editing the main `/etc/sudoers` file directly, this creates a dedicated drop-in file in `/etc/sudoers.d/` which is safer and easier to manage. The `%` prefix indicates this is a group rule rather than a user rule. `linux-admins` matches the group name exactly as SSSD represents it after setting `use_fully_qualified_names = False`. `ALL=(ALL) ALL` grants members full sudo access from any terminal as any user.

---

### Step 8 — Set Correct File Permissions
```bash
sudo chmod 440 /etc/sudoers.d/linux-admins
```
Sets the file to read-only. Sudo will silently ignore any sudoers file that has write permissions, so this step is required or the rule will have no effect.

---

### Step 9 — Verify Group Membership (logged in as mice-adm)
```bash
id
```
Confirms that SSSD is correctly resolving the domain group membership for the logged-in user. The output should show `linux-admins` in the groups list, confirming that the sudo rule will match.

---

### Step 10 — Test Sudo Access (logged in as mice-adm)
```bash
sudo whoami
```
Expected output: `root`

This is the final proof that the configuration is working end to end — the domain user `mice-adm` is a member of `linux-admins` in AD, SSSD is correctly resolving that group membership on Util, and the sudoers rule is granting full sudo access to members of that group.

<img width="292" height="66" alt="Image" src="https://github.com/user-attachments/assets/578602f5-e0a0-47e7-9f87-1e32c5e75347" />

---

### Troubleshooting Notes
- If `sudo whoami` returns `is not in the sudoers file`, run `id` while logged in as the domain user and check exactly how the group name appears. If it shows as `linux-admins` without the domain suffix, the sudoers rule must use `%linux-admins` not `%linux-admins@mice.local`. This is controlled by the `use_fully_qualified_names` setting in `sssd.conf`.
- If you need to edit `/etc/sudoers.d/linux-admins` after setting permissions with `chmod 440`, you must temporarily make it writable first:
```bash
sudo chmod 640 /etc/sudoers.d/linux-admins
sudo vim /etc/sudoers.d/linux-admins
sudo chmod 440 /etc/sudoers.d/linux-admins
```
