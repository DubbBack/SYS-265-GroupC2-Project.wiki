# SYS-265 Final Project — Milestone 3 Tech Journal
 
> **Course:** SYS-265 — Milestone 3
> **Role:** DFS1/2 and GPO
> **Domain:** `mice.local`
> **Key Systems:** MGMT1-MICE · W1-MICE · W2-MICE · DFS1-MICE · DFS2-MICE
> **Key Paths:** `\\mice.local\files\Homes` · `\\mice.local\files\Profiles` · `\\mice.local\files\Wallpapers`
 
This journal covers everything I worked on for **Milestone 3 for DFS1 and DFS2 along with all three GPO**. I wrote this as both a record of what I actually did and a step-by-step guide another student or teammate could follow. This milestone section focused on four Windows, Group Policy, and DFS tasks:
 
- **#25** Set up **DFS1** and **DFS2** for the file services side of the project
- **#26** Create a **Domain Group Policy** that allows **W1** and **W2** to remote desktop between one another
- **#27** Create a **Domain Group Policy** that applies the corporate wallpaper to **W1**, **W2**, and **MGMT1**
- **#28** Create a **Domain Group Policy** that moves **W1** and **W2** home directories and profile data to a DFS share
---
 
## 📋 Table of Contents
 
- [Environment and Systems Used](#-environment-and-systems-used)
- [Part 1 — #25 DFS1 and DFS2 Setup](#-part-1--25-dfs1-and-dfs2-setup)
- [Part 2 - #26 W1-W2 Remote Desktop GPO](#part-2-w1-w2-remote-desktop-gpo)
- [Part 3 - #27 Corporate Wallpaper GPO](#part-3-corporate-wallpaper-gpo)
- [Part 4 — #28 DFS-Based Home Folders and Profiles](#-part-4--28-dfs-based-home-folders-and-profiles)
- [Full Command List by System](#-full-command-list-by-system)
- [Final Outcome](#-final-outcome)
- [Reflection](#-reflection)
---
 
## 🖥️ Environment and Systems Used
 
### Systems I used the most in this part
 
| System | Role | IP |
|---|---|---|
| MGMT1-MICE | Windows management server — GPO, ADUC, DNS, DFS Management | `172.16.1.14` |
| W1-MICE | Windows 10 domain workstation | `172.16.1.123` |
| W2-MICE | Windows 10 domain workstation | `172.16.1.150` |
| DFS1-MICE | Server 2019 Core — DFS server | `172.16.1.100` |
| DFS2-MICE | Server 2019 Core — DFS server | `172.16.1.126` |
 
**Domain:** `mice.local` · **Gateway / Firewall LAN:** `172.16.1.2`
 
### DFS1 and DFS2 network configuration
 
| Setting | DFS1-MICE | DFS2-MICE |
|---|---|---|
| IP Address | `172.16.1.100` | `172.16.1.126` |
| Subnet Mask | `255.255.255.0` | `255.255.255.0` |
| Default Gateway | `172.16.1.2` | `172.16.1.2` |
| Preferred DNS | `172.16.1.12` | `172.16.1.12` |
| Alternate DNS | `172.16.1.13` | `172.16.1.13` |
 
### Important accounts used
 
- **MICE\mice-adm** — my domain admin account used for most admin work
- **MICE\giant** — my normal domain user used for home folder / profile testing
- Local test accounts created during RDP troubleshooting: `rdpuser`, `rdptest`, built-in `Administrator`
### Important shared / namespace paths used in this milestone
 
- `\\mice.local\files\Homes`
- `\\mice.local\files\Profiles`
- `\\mice.local\files\Wallpapers`
These paths mattered because I wanted to use domain-based paths instead of hardcoding a single server name wherever possible.
 
---
 
## 📁 Part 1 — #25 DFS1 and DFS2 Setup
 
### Goal
 
Prepare the DFS side of the project so I could later use it for the wallpaper share, the home folders, and the roaming profile / user data side. The end state I wanted was DFS1 and DFS2 both part of the domain infrastructure, shared storage for **Homes** and **Profiles**, and a DFS namespace I could access by domain path instead of needing to remember one server name only.
 
---
 
### 🔹 Step 1 — Fix the Duplicate SID Problem on DFS1 and DFS2
 
**Machine:** `DFS1-MICE` and `DFS2-MICE`console
 
**Why I had to do this:** DFS1 and DFS2 came from a cloned Windows image, so it had a duplicate SID and duplicate machine identity problem. If cloned Windows systems are not generalized correctly, they keep the same identity as the original machine, which causes weird behavior later — especially in a domain environment where each machine needs its own unique SID.
 
```text
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /shutdown
```
 
**Why I ran this:**
 
- `/oobe` prepares Windows for the initial setup experience again
- `/generalize` removes the duplicate SID and machine-specific identity data — this is the important part
- `/shutdown` turns the server off cleanly when it finishes
**What I did next:** After the server shut down, I powered it back on and then continued with renaming the server to `DFS2-MICE`, setting the static IP (`172.16.1.126`), joining it to the `mice.local` domain, and continuing with the rest of the DFS setup.
 
**Result:** Removing the duplicate SID meant DFS2 could act as its own separate Windows server instead of being a confusing copy of another machine. Without this step, domain join and DFS behavior could be unpredictable.

> 📸 **Screenshot** 

<img width="966" height="287" alt="image" src="https://github.com/user-attachments/assets/d88a92d5-ee38-403b-b36f-238c0ea23f42" />

---
### 🔹 Step 2 — Install DFS Roles on DFS1 and DFS2

**Machine:** `DFS1-MICE` and `DFS2-MICE`

**Why I did this:** Before creating any shares or namespace folders, DFS1 and DFS2 needed the actual DFS server roles installed. Without these roles, the servers cannot participate in a DFS namespace or handle DFS replication.

```powershell
Install-WindowsFeature FS-DFS-Namespace, FS-DFS-Replication -IncludeManagementTools
```

**Why I ran this:**

- `FS-DFS-Namespace` installs the DFS Namespace role so the server can host or contribute to a namespace
- `FS-DFS-Replication` installs the DFS Replication role so folders can be replicated between DFS servers
- `-IncludeManagementTools` pulls in the management tools alongside the roles

**Verification:**

```powershell
Get-WindowsFeature FS-DFS-Namespace,FS-DFS-Replication
```

**Result:** Both features showed `Install State: Installed`, confirming the roles were active on the server.

> 📸 **Screenshot**

<img width="786" height="142" alt="image" src="https://github.com/user-attachments/assets/79b993c1-2f97-4574-88ff-9cb78146dc14" />

### 🔹 Step 3 — Create the Local Storage Folders on DFS1 and DFS2
 
**Machine:** `DFS1-MICE` and `DFS2-MICE`
 
**Why I did this:** DFS Namespace points users to underlying real folders. That means I needed real storage folders on the DFS servers first.
 
On **both DFS1 and DFS2**, I worked with folders under:
 
```
C:\DFSRoots\Homes
C:\DFSRoots\Profiles
```
 
I also needed a location for the corporate wallpaper path later, which I treated under the namespace as **Wallpapers**.
 
**Result:** This gave me actual local folder targets that the DFS namespace could point to later.
 
> 📸 **Screenshot**

<img width="495" height="203" alt="image" src="https://github.com/user-attachments/assets/ba719cac-3676-40e8-8671-40be928b2548" />
 
---
 
### 🔹 Step 4 — Create the SMB Shares for Homes and Profiles
 
**Machine:** `DFS1-MICE` and `DFS2-MICE`
 
**Why I did this:** A DFS namespace does not directly expose raw folders. I needed SMB shares so the namespace could point to real share targets.
 
**Issue I hit first:** At one point I tried creating the share while signed in the wrong way and kept getting `New-SmbShare : Access is denied`. The problem was not the command syntax itself — it was that I was trying to create shares from the wrong context instead of using my domain admin account on the DFS server correctly.
 
**Command that worked for the Homes share:**
 
```powershell
New-SmbShare -Name Homes$ -Path C:\DFSRoots\Homes -FullAccess "MICE\Domain Admins","SYSTEM" -ChangeAccess "MICE\Domain Users"
```
 
**Why I ran this:**
 
- `New-SmbShare` creates a new SMB share
- `-Name Homes$` makes the share hidden because it ends with `$`
- `-Path C:\DFSRoots\Homes` points the share to the real folder
- `-FullAccess "MICE\Domain Admins","SYSTEM"` lets domain admins and the system fully manage the share
- `-ChangeAccess "MICE\Domain Users"` lets domain users create and modify content there as needed for home folders
**Why I used a hidden share:** Using a hidden share is common in admin work because it reduces casual browsing. Users do not need to manually type `Homes$`; they use the namespace path instead.
 
I also worked with a `Profiles$` share for roaming profile data. Later on, I had to fix `Profiles$` permissions because `giant` could reach the home folder side before the profile side was fully correct.
 
**Result:** `Homes$` share created successfully once I used the correct domain admin context.
 
> 📸 **Screenshot**

<img width="469" height="194" alt="image" src="https://github.com/user-attachments/assets/e3cbd613-e923-4ee0-b49d-a5b49634c4a7" />
 
---
 
### 🔹 Step 5 — Set Base Folder Permissions and Fix giant's Profile Access

**Machine:** `DFS1-MICE` and `DFS2-MICE`

**Why I did this:** Two separate permission problems needed fixing here. First, the DFS root folders needed correct base NTFS permissions for Domain Admins and SYSTEM before any user-level access could work reliably. Second, while testing #28, I found that `giant` could access Homes but could not properly use Profiles, so the profile-side permissions needed an extra fix on top of the base permissions.

#### Part A — Set base NTFS permissions on all DFS root folders

```powershell
icacls "C:\DFSRoots\Profiles" /inheritance:r
icacls "C:\DFSRoots\Profiles" /grant "Domain Admins:(OI)(CI)F"
icacls "C:\DFSRoots\Profiles" /grant "*S-1-5-18:(OI)(CI)F"

icacls "C:\DFSRoots\Homes" /inheritance:r
icacls "C:\DFSRoots\Homes" /grant "Domain Admins:(OI)(CI)F"
icacls "C:\DFSRoots\Homes" /grant "*S-1-5-18:(OI)(CI)F"

icacls "C:\DFSRoots\Wallpapers" /grant "Domain Users:(OI)(CI)RX"
```

**Why I ran this:**

- `/inheritance:r` removes inherited permissions so the folder starts with only the explicitly defined ones, which makes the permission model clean and predictable
- `/grant "Domain Admins:(OI)(CI)F"` gives Domain Admins Full Control with object and container inheritance on Profiles and Homes
- `/grant "*S-1-5-18:(OI)(CI)F"` gives the SYSTEM account Full Control using its SID directly — `*S-1-5-18` is the well-known SID for SYSTEM, which ensures the local system can always access these folders regardless of name resolution
- `/grant "Domain Users:(OI)(CI)RX"` gives Domain Users Read and Execute on the Wallpapers folder with inheritance, so all domain users can read the wallpaper image for the GPO

#### Part B — Fix giant's specific access to Profiles

```powershell
Grant-SmbShareAccess -Name Profiles$ -AccountName "MICE\giant" -AccessRight Change -Force
icacls C:\DFSRoots\Profiles /grant "MICE\giant:(OI)(CI)M"
New-Item -ItemType Directory -Path C:\DFSRoots\Profiles\giant.V6 -Force
icacls C:\DFSRoots\Profiles\giant.V6 /grant "MICE\giant:(OI)(CI)M"
```

**Why I ran this:**

- `Grant-SmbShareAccess` gives `giant` share-level Change permission on `Profiles$`
- `icacls ... (OI)(CI)M` adds NTFS Modify with object and container inheritance so `giant` can write profile data into the folder
- `New-Item ... giant.V6` creates the roaming profile folder for `giant` since Windows expected it to already exist at `\\mice.local\files\Profiles\giant.V6`
- The second `icacls` sets the correct NTFS Modify access on that specific profile folder

**Why I created `giant.V6`:** The Group Policy Results report showed the roaming profile path as `\\mice.local\files\Profiles\giant.V6`. If that folder did not exist, Windows had nowhere to write the roaming profile data.

**Result:** The DFS root folders had clean base permissions for Domain Admins and SYSTEM, Wallpapers was readable by all domain users, and `giant` had the specific share and NTFS access needed to use the Profiles side.

> 📸 **Screenshot Part-A**

<img width="359" height="277" alt="image" src="https://github.com/user-attachments/assets/77aba9c1-f850-4807-8877-f15940041ad9" />

> 📸 **Screenshot Part-B**

<img width="784" height="500" alt="image" src="https://github.com/user-attachments/assets/6c3effbc-949f-4b8f-acf0-b2914b2c8b73" />

 
### 🔹 Step 6 — Build the DFS Namespace Structure

**Machine:** `MGMT1-MICE` (DFS Management)

**Why I did this:** Instead of pointing everything directly at one share like `\\DFS1-MICE\Homes$`, I built a domain-based DFS namespace so I could use clean paths like `\\mice.local\files\Homes`, `\\mice.local\files\Profiles`, and `\\mice.local\files\Wallpapers` inside AD and GPO settings later.

---

#### Part A — Install DFS Management Tools on MGMT1

**Why I did this:** MGMT1 is the admin box. I needed the DFS Management console there so I could create the namespace, add namespace servers, create DFS folders, and add folder targets.

```powershell
Install-WindowsFeature RSAT-DFS-Mgmt-Con
```

**Why I ran this:**

- `Install-WindowsFeature` installs a Windows feature
- `RSAT-DFS-Mgmt-Con` is the DFS Management console feature

After it finished, I opened **Server Manager → Tools → DFS Management** and confirmed the console was available.

> 📸 **Screenshot**

<img width="520" height="146" alt="image" src="https://github.com/user-attachments/assets/b278665c-76ad-4ce6-9d78-cd2c1d7e1c24" />

---

#### Part B — Confirm DNS Records for DFS1 and DFS2

**Why I did this:** If the DFS servers are not in DNS, namespace creation and folder target resolution can get messy later.

```powershell
nslookup dfs1-mice
nslookup dfs2-mice
ping dfs1-mice
ping dfs2-mice
```

**What I confirmed:**

| Hostname | IP |
|---|---|
| `dfs1-mice` | `172.16.1.100` |
| `dfs2-mice` | `172.16.1.126` |

> 📸 **Screenshot**

<img width="748" height="520" alt="image" src="https://github.com/user-attachments/assets/5f40c811-916c-4fc2-963d-9ef20758d2c5" />

---

#### Part C — Create the DFS Namespace on MGMT1

**Why I did this:** This creates the root namespace path `\\mice.local\files` that all the later folder targets, GPO settings, and AD profile paths depend on.

**Click-by-click steps:**

1. Log into MGMT1 with my admin account
2. Open **Server Manager → Tools → DFS Management**
3. In the left pane, right click **Namespaces**
4. Click **New Namespace**
5. In the Server box, enter: `DFS1-MICE` → click **Next**
6. For the Namespace Name, type: `files` → click **Next**
7. Choose **Domain-based namespace**
8. Finish the wizard

**What I saw:** The wizard completed with a **warning**, not a full failure. The warning did not stop the namespace from being created — I was still able to continue and use it.

**Result:** The namespace `\\mice.local\files` was created and visible in DFS Management.

---

#### Part D — Add DFS2 as a Second Namespace Server

**Why I did this:** I did not want the namespace tied to only one DFS server when I already had two in the project.

**Click-by-click steps:**

1. In DFS Management, expand **Namespaces**
2. Click `\\mice.local\files`
3. In the right-side Actions pane, click **Add Namespace Server...**
4. Enter: `DFS2-MICE`
5. Finish the wizard

**Result:** Both `DFS1-MICE` and `DFS2-MICE` were now namespace servers for `\\mice.local\files`.

---

#### Part E — Create the Namespace Folders

**Why I did this:** DFS namespace folders point to real SMB share targets. Without these folders, the clean domain paths like `\\mice.local\files\Homes` do not exist.

**General click-by-click steps for each folder:**

1. In DFS Management, expand `\\mice.local\files`
2. Right click the namespace → **New Folder**
3. Type the folder name
4. Click **Add** to add folder targets
5. Click **OK**

---

**Homes folder**

- Folder name: `Homes`
- Folder targets:
  - `\\DFS1-MICE\Homes$`
  - `\\DFS2-MICE\Homes$`

**Result:** Users and later AD settings could use `\\mice.local\files\Homes` instead of pointing directly at one server.

---

**Profiles folder**

- Folder name: `Profiles`
- Folder targets:
  - `\\DFS1-MICE\Profiles$`
  - `\\DFS2-MICE\Profiles$`

**Result:** The roaming profile path in AD and gpresult later pointed into `\\mice.local\files\Profiles`.

---

**Wallpapers folder**

- Folder name: `Wallpapers`
- Folder target: the real share path where the wallpaper file lives

**Result:** The wallpaper GPO later used the path `\\mice.local\files\Wallpapers\corp-wallpaper.jpg`.

---

#### Part F — Verify the Namespace from MGMT1

**Why I did this:** I wanted to confirm the DFS paths were browsable before depending on them in GPO and AD settings.

**What I checked:** I opened File Explorer on MGMT1 and browsed to `\\mice.local\files` and confirmed I could see:

- `Homes`
- `Profiles`
- `Wallpapers`

> 📸 **Screenshot**

<img width="988" height="472" alt="image" src="https://github.com/user-attachments/assets/3fb287c0-d062-4622-bc51-e0d6ffa8041d" />
 
---
 
<a id="part-2-w1-w2-remote-desktop-gpo"></a>
## 🖥️ Part 2 - #26 W1-W2 Remote Desktop GPO
 
### Goal
 
Create a domain Group Policy that allowed W1 and W2 to RDP into one another. At the start, RDP was **not working**. I had to troubleshoot reachability, ping, firewall, Remote Desktop service, local RDP registry setting, user rights, GPO application, and finally the security layer and NLA settings. The final fix ended up being a **GPO change**, not DNS or networking.
 
---
 
### 🔹 Step 1 — Create the RDP GPO
 
**Machine:** `MGMT1-MICE` (Group Policy Management)
 
**Why I did this:** The project requirement specifically wanted a **Domain Group Policy** for W1 and W2, so I wanted the RDP configuration to come from GPO instead of one-off local settings.
 
**GPO name:**
 
```
W1-W2 Remote Desktop
```
 
Inside the GPO, I enabled the setting that allows users to connect remotely by using Remote Desktop Services.
 
**Result:** GPO created at the domain level.
 
> 📸 **Screenshot**

<img width="1321" height="753" alt="image" src="https://github.com/user-attachments/assets/ffcd763c-a268-4438-9b26-279e20a19870" />

---
 
### 🔹 Step 2 — Test Whether W1 and W2 Could Even Talk to Each Other
 
**Machine:** `W1-MICE` and `W2-MICE`
 
**Why I did this:** Before worrying about credentials, I needed to know whether the machines could reach each other at all.
 
```powershell
ping W1-MICE
ping 172.16.1.123
ping W2-MICE
ping 172.16.1.150
```
 
**Why I ran this:** These send ICMP echo requests. They do not prove RDP works, but they do help prove the machines can reach each other.
 
**What I found:** At first W2 could not ping W1, and later W1 could not ping W2. That showed there was still a firewall or host-level reachability problem.
 
**Fix used:**
 
```powershell
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
```
 
- The first enables the built-in inbound ICMPv4 echo rule
- The second creates a custom inbound rule to allow ping requests
**Result:** W2 could ping W1 and W1 could ping W2, confirming basic host-to-host reachability.
 
> 📸 **Screenshot**

<img width="525" height="494" alt="image" src="https://github.com/user-attachments/assets/a9b7e06f-e885-4208-9765-3361a8fea8d3" />

<img width="527" height="495" alt="image" src="https://github.com/user-attachments/assets/eb4edbfe-169b-4574-948b-a98f917faf20" />
 
---
 
### 🔹 Step 3 — Check the Built-In Windows Firewall Rules for Remote Desktop
 
**Machine:** `W1-MICE` and `W2-MICE`
 
**Why I did this:** Even if ping works, Windows Firewall can still block TCP 3389.
 
```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select-Object DisplayName, Enabled
```
 
**Why I ran this:**
 
- `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` enables the group of built-in RDP firewall rules
- `Get-NetFirewallRule ...` shows the firewall rules and whether they are enabled
**Mistake I made:** At one point I typed `Enable-NetFirewallRule -DisplayGroup "Remoye Desktop"` which failed because the group name was spelled wrong. After fixing it to **Remote Desktop**, it worked.
 
**Result:** The firewall rules for Remote Desktop were enabled.
 
> 📸 **Screenshot**

<img width="1016" height="158" alt="image" src="https://github.com/user-attachments/assets/894e22fb-d252-45d7-a4c2-8e9eae0f049f" />
 
---
 
### 🔹 Step 4 — Verify RDP Service State and Local Registry Enable Flag
 
**Machine:** `W1-MICE` and `W2-MICE`
 
**Why I did this:** A machine can have the firewall open and still block RDP if the local RDP setting is disabled.
 
```powershell
Get-Service TermService
Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
```
 
**Why I ran this:**
 
- `Get-Service TermService` checks the Remote Desktop Services service state
- `Get-ItemProperty ... fDenyTSConnections` checks whether Windows is configured to deny or allow RDP connections
**What the values mean:**
- `fDenyTSConnections : 0` = RDP allowed
- `fDenyTSConnections : 1` = RDP denied / disabled
**What I found:** On **W2**, I found `fDenyTSConnections : 1` at one point.
 
**Fix used on W2:**
 
```powershell
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
```
 
**Verification:**
 
```powershell
Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
```
 
Confirmed it now showed `fDenyTSConnections : 0`.
 
**Result:** RDP was no longer blocked locally on W2.
 
> 📸 **Screenshot**

<img width="1104" height="476" alt="image" src="https://github.com/user-attachments/assets/6ccefac1-3f73-4805-9cda-9046bf69fb84" />
 
---
 
### 🔹 Step 5 — Verify That Port 3389 Was Actually Listening
 
**Machine:** `W1-MICE` and `W2-MICE`
 
**Why I did this:** I wanted to make sure the target machine was not just configured for RDP on paper, but was actually listening on the RDP port.
 
```powershell
netstat -an | findstr :3389
Test-NetConnection 127.0.0.1 -Port 3389
```
 
**Why I ran this:**
 
- `netstat -an | findstr :3389` shows whether TCP port 3389 is in LISTENING state
- `Test-NetConnection 127.0.0.1 -Port 3389` checks whether the local machine can reach its own port 3389
**Important note:** The `127.0.0.1` test only proves the machine is listening on itself. It does **not** prove the other VM can reach it.
 
**Result:** The service was listening locally.
 
> 📸 **Screenshot**

<img width="627" height="469" alt="image" src="https://github.com/user-attachments/assets/5ade6574-bffe-47d7-861a-c2f49f74a7f7" />
 
---
 
### 🔹 Step 6 — Run the Correct Cross-VM Port Tests
 
**Machine:** `W2-MICE` → testing `W1-MICE`
 
**Why I did this:** A friend correctly pointed out that a `127.0.0.1` test only checks the same machine. So I made sure to run cross-VM tests that really checked W2 to W1.
 
```powershell
Test-NetConnection 172.16.1.123 -Port 3389
Test-NetConnection W1-MICE -Port 3389
Test-NetConnection W1-MICE.mice.local -Port 3389
```
 
**Why I ran this:** These test whether **W2** can reach **W1** on TCP 3389 by IP, hostname, and FQDN.
 
**Important result:** The successful output showed:
 
```
ComputerName     : W1-MICE
RemoteAddress    : 172.16.1.123
SourceAddress    : 172.16.1.150
TcpTestSucceeded : True
```
 
That proved the test was not a loopback self-test — it was W2 reaching W1. Since the network path was fine, the issue was now clearly in the **authentication / RDP policy** side.
 
> 📸 **Screenshot**

<img width="677" height="632" alt="image" src="https://github.com/user-attachments/assets/5574f2bf-7796-4245-bee5-599e05ea357d" />
 
---
 
### 🔹 Step 7 — Try Logging In by RDP and Document the Failure
 
**Machine:** `W2-MICE` → `W1-MICE`
 
**Why I did this:** After I confirmed the port path worked, I needed to prove the remaining issue was the login itself.
 
**Accounts I tried:** `MICE\mice-adm`, `W1-MICE\rdpuser`, `W1-MICE\Administrator`, `.\Administrator`, and another local test user.
 
**Targets I tried:** `172.16.1.123`, `W1-MICE`, `W1-MICE.mice.local`
 
**What happened:** RDP still failed with the Windows Security prompt saying the credentials did not work.
 
**Important finding:** The same `MICE\mice-adm` account and password worked when I logged in **locally** on W1. That meant the password was not bad, the account existed, and the problem was specific to **RDP authentication / policy behavior**.
 
> 📸 **Screenshot*

<img width="839" height="504" alt="image" src="https://github.com/user-attachments/assets/cf7a0e5c-afe2-401b-a169-e9b4f904a4d7" />
 
---
 
### 🔹 Step 8 — Create Fresh Local Test Users to Rule Out Account-Specific Issues
 
**Machine:** `W1-MICE`
 
**Why I did this:** I wanted to make sure the issue was not just one bad account.
 
```powershell
net user rdpuser Testing123 /add
net localgroup "Remote Desktop Users" rdpuser /add
 
net user rdptest Testing123! /add
net localgroup "Remote Desktop Users" rdptest /add
net localgroup administrators rdptest /add
net user rdptest
```
 
**Why I ran this:**
 
- `net user ... /add` creates a local user
- `net localgroup "Remote Desktop Users" ... /add` grants membership in the local RDP user group
- `net localgroup administrators ... /add` gives that user local admin rights for testing
**Result:** Even the fresh local accounts still failed when I tried to use them for RDP. The issue was broader than one bad password or one bad account.
 
---
 
### 🔹 Step 9 — Test the Built-In Administrator Account
 
**Machine:** `W1-MICE`
 
**Why I did this:** If even the built-in Administrator fails, that points even more strongly to policy / security behavior instead of a single user problem.
 
```powershell
net user Administrator Test123! /active:yes
net localgroup "Remote Desktop Users" Administrator /add
net localgroup administrators Administrator /add
```
 
**Result:** RDP still failed with that account too. The problem was not fixed by simply switching users.
 
---
 
### 🔹 Step 10 — Check Local Group Membership and RDP Logon Rights
 
**Machine:** `W1-MICE`
 
**Why I did this:** A user can have the right password and still be denied if the system does not grant the logon right for Remote Desktop.
 
```powershell
net localgroup administrators
net localgroup "Remote Desktop Users"
 
secedit /export /cfg C:\Temp\w1-policy.txt
notepad C:\Temp\w1-policy.txt
```
 
**Why I ran this:**
 
- `net localgroup` commands show group memberships for verification
- `secedit /export` exports the effective security policy to a text file for inspection
Inside the exported file I searched for `SeRemoteInteractiveLogonRight` (who is allowed to log on by RDP) and `SeDenyRemoteInteractiveLogonRight` (who is explicitly denied).
 
**Result:** The allow side included the expected principals, and the deny side did not show an obvious blocking entry.
 
> 📸 **Screenshot**

<img width="846" height="488" alt="image" src="https://github.com/user-attachments/assets/c01db338-d3e3-4d81-b417-5c18f3d62698" />
 
---
 
### 🔹 Step 11 — Confirm the GPO Was Actually Applying
 
**Machine:** `W1-MICE`
 
**Why I did this:** A perfect GPO does nothing if the workstation is not receiving it.
 
```powershell
gpresult /h C:\Temp\w1-gpresult.html
start C:\Temp\w1-gpresult.html
```
 
**Why I ran this:**
 
- `gpresult /h ...` creates an HTML Group Policy Results report
- `start ...` opens that report
**Result:** The **W1-W2 Remote Desktop** GPO was confirmed as applied to the workstation. The problem was not that the GPO was missing or unlinked.
 
> 📸 **Screenshot**

<img width="1269" height="747" alt="image" src="https://github.com/user-attachments/assets/b5ad3e35-5ff4-44bc-a309-5c26fbafbd25" />
 
---
 
### 🔹 Step 12 — Review Event Logs and Terminal Services Behavior
 
**Machine:** `W1-MICE`
 
**Why I did this:** At this point I knew the path worked, the firewall worked, the service was listening, and the account worked locally. So I wanted to see what Windows thought about the failure.
 
```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 | Format-List TimeCreated,Message
```
 
**Why I ran this:** It pulls recent failed logon events from the Security log.
 
**What I found:** One failure showed the failed account as `rdpuser`, account domain as `W1-MICE`, source as `W2-MICE`, logon type `3`, and status `0xC000006D`. The request was reaching the workstation, but Windows was still rejecting the authentication. This was more proof that the issue was not just network reachability.
 
---
 
### 🔹 Step 13 — Change the Two GPO Security Settings That Solved the Problem
 
**Machine:** `MGMT1-MICE` (Group Policy Management Editor)
 
**Why I did this:** After narrowing the problem down, I focused on the **RDP security / authentication behavior** inside the GPO.
 
**GPO path used:**
 
```
Computer Configuration
→ Policies
→ Administrative Templates
→ Windows Components
→ Remote Desktop Services
→ Remote Desktop Session Host
→ Security
```
 
**Setting 1 — Require use of specific security layer for remote (RDP) connections**
 
- Set to: **Enabled**
- Security Layer: **RDP**
**Why:** I wanted the security behavior to be predictable and not leave the method up to Windows negotiation defaults during troubleshooting.
 
**Setting 2 — Require user authentication for remote connections by using Network Level Authentication**
 
- Set to: **Disabled**
**Why — this was the real fix:** Disabling NLA made the RDP process less strict. Instead of forcing Windows to do the earlier pre-session authentication step at the connection prompt, the session could continue to the Windows logon screen. After I disabled NLA, RDP stopped failing at the earlier credential prompt and let me directly reach the remote machine to log in on the machine itself.
 
> 📸 **Screenshot**

<img width="771" height="512" alt="image" src="https://github.com/user-attachments/assets/8d38f484-03ac-4593-9548-3b84011be75e" />
 
> 📸 **Screenshot**

<img width="751" height="465" alt="image" src="https://github.com/user-attachments/assets/c6c877f7-f940-4807-bb49-1febfbe98a5d" />
 
---
 
### 🔹 Step 14 — Refresh Policy and Retest
 
**Machine:** `W1-MICE` and `W2-MICE`
 
```powershell
gpupdate /force
```
 
**Why I ran this:** A corrected GPO does not help if the workstation is still using old policy settings. This forces Group Policy to refresh immediately instead of waiting for the normal background interval. I also rebooted or reapplied settings where needed so the systems fully picked up the changes.
 
**Result:** After the updated policy took effect, RDP worked.
 
---
 
### 🔹 Step 15 — Final Successful Proof in Both Directions
 
**Machine:** `W2-MICE` → `W1-MICE` and `W1-MICE` → `W2-MICE`
 
**From W2 to W1:**
 
```powershell
mstsc /v:W1-MICE
```
 
**From W1 to W2:**
 
```powershell
mstsc /v:W2-MICE
```
 
**Inside the remote session:**
 
```powershell
hostname
whoami
```
 
**Why I ran this:**
 
- `mstsc /v:...` starts an RDP session to the target host
- `hostname` proves which machine I landed on
- `whoami` proves which account I am logged in as inside the remote session
**Result:** After the GPO changes, RDP worked successfully both ways.
 
> 📸 **Screenshot**

<img width="1278" height="1153" alt="image" src="https://github.com/user-attachments/assets/b6ee3d57-725b-42f5-a374-a403641b2689" />
 
> 📸 **Screenshot**

<img width="1274" height="1151" alt="image" src="https://github.com/user-attachments/assets/a32e9d97-ade1-43b2-b884-57e62c990681" />
 
---
 
<a id="part-3-corporate-wallpaper-gpo"></a>
## 🖼️ Part 3 - #27 Corporate Wallpaper GPO
 
### Goal
 
Create a domain Group Policy that applied a **corporate wallpaper** to W1, W2, and MGMT1. This part ended up connecting to the DFS / share work too, because the wallpaper file needed to live in a path that the client systems could read.
 
---
 
### 🔹 Step 1 — Prepare a Wallpaper Location That the Domain Systems Could Read
 
**Machine:** `MGMT1-MICE` / DFS share
 
**Why I did this:** A wallpaper GPO needs a file path that target systems can reach. I did not want to store the wallpaper only on one workstation — I wanted a domain path.
 
**Path used:**
 
```
\\mice.local\files\Wallpapers\corp-wallpaper.jpg
```
 
**Result:** This gave me one shared wallpaper path I could use inside the GPO.
 
> 📸 **Screenshot**

<img width="787" height="449" alt="image" src="https://github.com/user-attachments/assets/cd2b1c19-0725-4303-b307-608684f8ccfc" />
 
---
 
### 🔹 Step 2 — Verify the Wallpaper File Could Be Read from a Workstation
 
**Machine:** `W1-MICE` and `MGMT1-MICE`
 
**Why I did this:** If the workstation cannot read the image, the wallpaper GPO cannot apply it correctly.
 
**What I found:**
 
- I **could open the image on W1**
- I had trouble opening the same wallpaper file directly on **MGMT1**
At one point, MGMT1 showed errors opening the image in Edge and Paint. This was not a sign that the W1/W2 wallpaper idea was wrong — it meant MGMT1 was the picky machine in this part of the project and needed extra attention.
 
> 📸 **Screenshot**

<img width="1271" height="822" alt="image" src="https://github.com/user-attachments/assets/fa67ff68-3dd0-497d-b392-39d855aa199b" />
 
---
 
### 🔹 Step 3 — Create the Wallpaper GPO
 
**Machine:** `MGMT1-MICE` (Group Policy Management Editor)
 
**Why I did this:** The project requirement specifically wanted a **Domain Group Policy** for wallpaper, not a one-off local desktop background change.
 
**GPO name:**
 
```
Corp Wallpaper
```
 
**GPO path:**
 
```
User Configuration
→ Policies
→ Administrative Templates
→ Desktop
→ Desktop
→ Desktop Wallpaper
```
 
**Settings I configured:**
 
- Status: **Enabled**
- Wallpaper path: `\\mice.local\files\Wallpapers\corp-wallpaper.jpg`
- Style: Fill / Stretch depending on the image
**Why I ran this:** This forces the specified image path to be used as the desktop wallpaper for users in scope of the GPO.
 
> 📸 **Screenshot**

<img width="958" height="670" alt="image" src="https://github.com/user-attachments/assets/e7d4492d-bf39-486e-b472-03b60aae2b18" />
 
---
 
### 🔹 Step 4 — Link and Apply the Wallpaper GPO to the Right Systems
 
**Machine:** `MGMT1-MICE` → `W1-MICE`, `W2-MICE`, `MGMT1-MICE`
 
**Why I did this:** A wallpaper GPO does nothing if it is not linked where the target systems and users can receive it.
 
I linked the wallpaper GPO so it would reach W1, W2, and MGMT1, then tested with:
 
```powershell
gpupdate /force
```
 
**Why sign out matters:** Wallpaper changes are often user-side settings, so a sign-out/sign-in cycle is commonly needed before the new desktop is fully shown.
 
> 📸 **Screenshot**

<img width="668" height="652" alt="image" src="https://github.com/user-attachments/assets/3108014e-5779-4dff-8b19-f7a8833b419a" />
 
---
 
 
### 🔹 Step 5 — Final Wallpaper Proof
 
> 📸 **Screenshot W1*

<img width="1270" height="808" alt="image" src="https://github.com/user-attachments/assets/355b0206-e6ab-4cb9-8ba8-6cbcb3e83774" />
 
---
 
## 🏠 Part 4 — #28 DFS-Based Home Folders and Profiles
 
### Goal
 
Move W1 and W2 user data to DFS-backed storage. The final requirement was not just to make a share exist — I needed to prove that a domain user gets a home drive (H:), that home drive works on both W1 and W2, and that the user's profile / user data follows the user between systems.
 
---
 
### 🔹 Step 1 — Configure the AD User Account for Home Folder and Profile Path
 
**Machine:** `MGMT1-MICE` (Active Directory Users and Computers)
 
**Why I did this:** Windows needs to know where to place the user's network home folder and roaming profile.
 
**User I used for testing:** `MICE\giant`
 
**Paths I configured in the Profile tab for giant:**
 
| Setting | Value |
|---|---|
| User profile path | `\\mice.local\files\Profiles\giant` |
| Home folder — Connect | **H:** |
| Home folder — To | `\\mice.local\files\Homes\giant` |
 
**Why I used the namespace path:** Using `\\mice.local\files\...` is cleaner and better for a domain environment than directly hardcoding one DFS server name.
 
> 📸 **Screenshot**

<img width="1177" height="815" alt="image" src="https://github.com/user-attachments/assets/8dc31d5c-8bca-4240-b953-aef2c8fc146e" />
 
---
 
### 🔹 Step 2 — Create the DFS User Data GPO
 
**Machine:** `MGMT1-MICE` (Group Policy Management Editor)
 
**Why I did this:** The AD user profile path handles the roaming profile side, but I also wanted to control user data such as the Desktop through Group Policy.
 
**GPO name:**
 
```
DFS User Data
```
 
**GPO path:**
 
```
User Configuration
→ Policies
→ Windows Settings
→ Folder Redirection
→ Desktop
```
 
**Desktop properties used:**
 
- Setting: **Basic — Redirect everyone's folder to the same location**
- Target folder location: **Create a folder for each user under the root path**
- Root path: `\\mice.local\files\Homes`
**Why I used Homes as the root path:** It kept the user's redirected desktop data under the same DFS-backed home storage model I was already building. For a user like `giant`, Windows would create a user-specific subfolder under `Homes` automatically.
 
> 📸 **Screenshot**

<img width="670" height="392" alt="image" src="https://github.com/user-attachments/assets/3878c9fa-56da-4ac6-b1cd-10ed9c9b4e5f" />
 
---
 
### 🔹 Step 3 — Test H: Drive Mapping on W1
 
**Machine:** `W1-MICE` (logged in as `giant`)
 
**Why I did this:** I wanted to prove the home drive worked from the first workstation before testing both machines.
 
**Result:** On W1, the H: drive appeared automatically and I could browse into it.
 
> 📸 **Screenshot**

<img width="698" height="577" alt="image" src="https://github.com/user-attachments/assets/8c7c32ab-616a-492a-b17d-a1dd1dfc1d4d" />
 
---
 
### 🔹 Step 4 — H: Drive Did Not Automatically Appear on W2 at First
 
**Machine:** `W2-MICE` (logged in as `giant`)
 
**Why this mattered:** The user could manually access the folder path on W2, but H: did not automatically appear the first time. That told me the DFS path itself probably worked, but the automatic mapping had not fully refreshed.
 
**Manual mapping test used on W2:**
 
```powershell
net use H: \\mice.local\files\Homes\giant
net use
```
 
**Why I ran this:**
 
- `net use H: ...` manually maps drive H: to the home folder path
- `net use` shows active drive mappings
**Result:** The manual mapping succeeded. That proved the path existed, the user had access, and DFS itself was working.
 
**Follow-up:**
 
```powershell
gpupdate /force
```
 
I signed out and signed back in as `giant`. After that, H: was present properly.
 
> 📸 **Screenshot**

<img width="727" height="458" alt="image" src="https://github.com/user-attachments/assets/fc98ae9a-e10e-42e0-ba33-0d7b6480a6ec" />
 
---
 
### 🔹 Step 5 — Create a Home Folder Test File and Prove It Appears on Both Systems
 
**Machine:** `W1-MICE` then `W2-MICE` (as `giant`)
 
**Why I did this:** A mapped drive by itself is not enough. I needed to prove that W1 and W2 were both using the same DFS-backed home folder.
 
On W1 as `giant`, I created a test file in H::
 
```
w1-home-test.txt
```
 
Then I signed into W2 as `giant` and checked the H: drive.
 
**Result:** The same file showed up in H: on W2. Both systems were using the same DFS-backed home storage, not different local folders.
 
> 📸 **Screenshot**

<img width="1800" height="665" alt="image" src="https://github.com/user-attachments/assets/ddc457ff-63ce-42dc-b3b6-840d8f533ebd" />
 
---
 
### 🔹 Step 6 — Check Whether the Desktop Path Was Local or Redirected
 
**Machine:** `W1-MICE` or `W2-MICE` (as `giant`)
 
**Why I did this:** At first, the home drive worked but the Desktop file did not immediately appear on the other workstation. I needed to figure out whether the Desktop was still local or whether the roaming profile / redirection was in play.
 
```powershell
[Environment]::GetFolderPath("Desktop")
```
 
**Why I ran this:** It returns the Desktop path for the currently logged-in user.
 
**What I found:** For `giant`, it still showed a local path like `C:\Users\giant\Desktop`. At first that made it look like the redirection was not working. But later I confirmed this was not the full story, because a roaming profile can still use a local cached profile path while syncing the data back to the network path at logoff.
 
> 📸 **Screenshot**

<img width="590" height="91" alt="image" src="https://github.com/user-attachments/assets/67182ac3-8616-4370-94f2-791803144fb1" />
 
---
 
### 🔹 Step 7 — Confirm the DFS User Data GPO and Roaming Profile Path Were Applied
 
**Machine:** `W1-MICE` or `W2-MICE` (as `giant`)
 
```powershell
gpresult /r /scope:user
```
 
**Why I ran this:** Shows the Resultant Set of Policy for the logged-in user.
 
**What I confirmed for giant:**
 
- Applied Group Policy Objects included `Corp Wallpaper` and `DFS User Data`
- Roaming profile path showed: `\\mice.local\files\Profiles\giant.V6`
**Why this mattered:** This was a big turning point. It proved the right GPO was applying, Windows knew the user had a network roaming profile path, and the profile-side configuration existed even though the Desktop path still looked local while logged in.
 
> 📸 **Screenshot**

<img width="669" height="615" alt="image" src="https://github.com/user-attachments/assets/a3a9e6ba-0534-4554-8269-401a220f3ffc" />
 
---
 
### 🔹 Step 8 — Fix the Profiles Side When giant Still Could Not Fully Use It
 
**Machine:** `DFS1-MICE` and `DFS2-MICE`
 
**Problem:** `giant` could go into Homes but Profiles was not behaving correctly yet. Browsing directly to profile paths sometimes failed because the profile folder did not exist yet or the permissions were not ready.
 
```powershell
Grant-SmbShareAccess -Name Profiles$ -AccountName "MICE\giant" -AccessRight Change -Force
icacls C:\DFSRoots\Profiles /grant "MICE\giant:(OI)(CI)M"
New-Item -ItemType Directory -Path C:\DFSRoots\Profiles\giant.V6 -Force
icacls C:\DFSRoots\Profiles\giant.V6 /grant "MICE\giant:(OI)(CI)M"
```
 
**Why I had to do this:** Homes and Profiles are not exactly the same access pattern. The profile side needed the user to be able to write to the roaming profile path, and the `giant.V6` folder needed to exist before Windows could write profile data to it.
 
**Result:** After fixing the share and NTFS permissions and ensuring `giant.V6` existed, the profile-side behavior improved.
 
> 📸 **Screenshot**

<img width="784" height="500" alt="image" src="https://github.com/user-attachments/assets/b7895f7a-eba3-4dfa-a086-3037f2c8418c" />
 
---
 
### 🔹 Step 9 — Prove Profile / User Data Follows From W1 to W2
 
**Machine:** `W1-MICE` then `W2-MICE` (as `giant`)
 
**Why I did this:** This was the real final test for #28. It was not enough to prove H: worked — I also needed to prove that user data followed the user between workstations.
 
On W1 as `giant`, I created a Desktop file:
 
```
w1-profile-test.txt
```
 
Then I signed out of W1 and signed into W2 as `giant`.
 
**Result:** The Desktop file from W1 appeared on W2. This proved that the profile / user-data side was working too.
 
**Very important note:** This worked because the DFS User Data GPO was in place, the roaming profile path was confirmed in gpresult, the Profiles share permissions were fixed, and the `giant.V6` folder existed.
 
> 📸 **Screenshot**

<img width="797" height="883" alt="image" src="https://github.com/user-attachments/assets/9b6d5c4d-950d-40bb-9ebc-c3fd898b4838" />
 
---
 
## 📋 Full Command List by System
 
### W1 / W2 — RDP Troubleshooting
 
```powershell
ping W1-MICE
ping 172.16.1.123
ping W2-MICE
ping 172.16.1.150
 
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In
New-NetFirewallRule -DisplayName "Allow ICMPv4 Echo" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
 
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Select-Object DisplayName, Enabled
 
Get-Service TermService
Start-Service TermService
Set-Service TermService -StartupType Automatic
 
Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
Set-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections -Value 0
 
netstat -an | findstr :3389
Test-NetConnection 127.0.0.1 -Port 3389
Test-NetConnection 172.16.1.123 -Port 3389
Test-NetConnection W1-MICE -Port 3389
Test-NetConnection W1-MICE.mice.local -Port 3389
 
net localgroup administrators
net localgroup "Remote Desktop Users"
net localgroup "Remote Desktop Users" "MICE\Domain Admins" /add
net localgroup "Remote Desktop Users" "MICE\mice-adm" /add
 
net user rdpuser Testing123 /add
net localgroup "Remote Desktop Users" rdpuser /add
 
net user rdptest Testing123! /add
net localgroup "Remote Desktop Users" rdptest /add
net localgroup administrators rdptest /add
net user rdptest
 
net user Administrator Test123! /active:yes
net localgroup "Remote Desktop Users" Administrator /add
net localgroup administrators Administrator /add
 
cmdkey /list
cmdkey /delete:TERMSRV/W1-MICE
cmdkey /delete:TERMSRV/172.16.1.123
 
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 | Format-List TimeCreated,Message
 
secedit /export /cfg C:\Temp\w1-policy.txt
notepad C:\Temp\w1-policy.txt
 
gpresult /h C:\Temp\w1-gpresult.html
start C:\Temp\w1-gpresult.html
 
gpupdate /force
 
mstsc /v:W1-MICE
mstsc /v:W2-MICE
hostname
whoami
```
 
### DFS1 / DFS2 — File Services
 
```powershell
New-SmbShare -Name Homes$ -Path C:\DFSRoots\Homes -FullAccess "MICE\Domain Admins","SYSTEM" -ChangeAccess "MICE\Domain Users"
 
Grant-SmbShareAccess -Name Profiles$ -AccountName "MICE\giant" -AccessRight Change -Force
icacls C:\DFSRoots\Profiles /grant "MICE\giant:(OI)(CI)M"
New-Item -ItemType Directory -Path C:\DFSRoots\Profiles\giant.V6 -Force
icacls C:\DFSRoots\Profiles\giant.V6 /grant "MICE\giant:(OI)(CI)M"
```
 
### W1 / W2 — Home Folders and Profiles
 
```powershell
net use H: \\mice.local\files\Homes\giant
net use
 
[Environment]::GetFolderPath("Desktop")
gpresult /r /scope:user
gpupdate /force
```
 
---
 
## ✅ Final Outcome
 
### #25 — DFS1 and DFS2 Setup
**Complete.** I fixed the cloned Windows SID problem on DFS2, then created the local storage folders and shares needed for Homes and Profiles, and built the DFS namespace used later by Homes, Profiles, and Wallpapers. I also fixed the share and permissions problems that showed up while testing the profile side.
 
### #26 — W1–W2 Remote Desktop GPO
**Complete.** At first, RDP failed even though the hosts could reach each other. After step-by-step troubleshooting, the final fix was setting the GPO security layer to **RDP** and **disabling NLA**. After `gpupdate /force` and policy reapplication, **RDP worked both ways**.
 
### #27 — Corporate Wallpaper GPO
**Complete.** I used a shared domain path for the wallpaper file and built a wallpaper GPO for the domain environment. W1 and W2 could clearly read the wallpaper source, and MGMT1 was the system that needed extra attention when opening the shared JPG directly.
 
### #28 — DFS-Based Home Folders and Profiles
**Complete.** Final proof showed `giant` received H: on both W1 and W2, the same H: file appeared on both systems, the Desktop/profile test file created on W1 later appeared on W2, and `gpresult` confirmed the roaming profile path `\\mice.local\files\Profiles\giant.V6`.
 
---
 
## 💡 Reflection
 
- Windows file services and Group Policy often fail in layers instead of one obvious place. A setting can look correct in one area, but the overall feature still will not work until the share permissions, NTFS permissions, GPO scope, and client refresh all line up at the same time.
- The RDP task was the best example of that. At first it looked like a network or password problem, but after I tested port 3389 correctly between W2 and W1, it became clear the real issue was the Remote Desktop security policy. Disabling NLA and forcing the RDP security layer solved it.
- The DFS work taught me the same lesson in a different way. The namespace and path looked fine, but the profile side still failed until the right share access, NTFS permissions, and roaming profile folder were in place.
- Running cross-VM `Test-NetConnection` tests instead of loopback self-tests is critical for diagnosing RDP issues accurately. A loopback success proves nothing about cross-machine reachability.
- A local Desktop path shown by `[Environment]::GetFolderPath("Desktop")` does not automatically mean roaming profile is broken. Windows can cache locally while still syncing to the network path at logoff.
- The sysprep step on DFS2 was easy to overlook, but skipping it on a cloned machine can cause subtle domain and identity problems later that are hard to trace back to the original cause.
---