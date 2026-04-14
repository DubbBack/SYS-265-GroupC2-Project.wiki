![SYS-265](https://img.shields.io/badge/SYS--265-Milestone%202-blue?style=for-the-badge) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=for-the-badge) ![Domain](https://img.shields.io/badge/Domain-mice.local-purple?style=for-the-badge)

> **Course:** SYS-265 — Milestone 2
> **Topic:** Util Configuration and Domain Join
> **System:** Util — `172.16.1.15/24`
> **Domain:** `mice.local`
> **DNS:** `172.16.1.12`, `172.16.1.13`
> **Gateway:** `172.16.1.2`

The goal of this milestone section was to configure Util with correct static network settings, verify connectivity to the domain controllers, install the required AD integration packages, and successfully join Util to the `mice.local` domain. This satisfies the Milestone 2 requirement that Util is domain-joined and documented.

---

## 📋 Table of Contents

- [Troubleshooting](#-troubleshooting)
- [Step 1 — Configure Static IP](#-step-1--configure-static-ip)
- [Step 2 — Verify Network Configuration](#-step-2--verify-network-configuration)
- [Step 3 — Test Connectivity to the Domain Controller](#-step-3--test-connectivity-to-the-domain-controller)
- [Step 4 — Check for Domain Join Tools](#-step-4--check-for-domain-join-tools)
- [Step 5 — Install Missing Packages](#-step-5--install-missing-packages)
- [Step 6 — Discover the Domain](#-step-6--discover-the-domain)
- [Step 7 — Join Util to the Domain](#-step-7--join-util-to-the-domain)
- [Step 8 — Verify the Domain Join](#-step-8--verify-the-domain-join)
- [Reflection](#-reflection)
- [Checklist](#-checklist)

---

## 🛠️ Troubleshooting

### Problem 1 — Util had network access but was not domain-joined

Util could ping the domain controller and resolve `mice.local`, but `realm list` was empty and the domain user could not be resolved.

**Fix:** Confirmed network and DNS were working first, then installed the missing packages and ran `realm discover` followed by `realm join`.

---

### Problem 2 — Missing Kerberos and user lookup tools

`which kinit` returned nothing, indicating the Kerberos client was not installed.

**Fix:** Installed the following:

```bash
sudo apt install -y krb5-user libnss-sss libpam-sss sssd-tools
```

---

### Problem 3 — Package install typo

Typed `libness-sss` instead of `libnss-sss`, which caused `apt` to fail.

**Fix:** Corrected the package name to `libnss-sss` and reran the install.

---

### Problem 4 — First `realm join` attempt failed

The first join attempt failed even after domain discovery succeeded.

**Fix:** Ran the command a second time:

```bash
sudo realm join mice.local -U mice-adm
```

The second attempt completed successfully.

---

## 🌐 Step 1 — Configure Static IP

**Machine:** `util`

```bash
sudo tee /etc/netplan/50-cloud-init.yaml > /dev/null <<'EOF'
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses:
        - 172.16.1.15/24
      routes:
        - to: default
          via: 172.16.1.2
      nameservers:
        addresses:
          - 172.16.1.12
          - 172.16.1.13
        search:
          - mice.local
EOF

sudo netplan try
sudo netplan apply
```

**Why I ran this:** Util needed a stable static IP before any domain communication could be reliable. Using DHCP risked address changes that would break DNS and AD lookups. This config also pointed DNS directly at the two domain controllers and set `mice.local` as the search domain, which is required for the domain join to resolve AD hostnames correctly.

**Result:** Netplan applied without errors. Util was assigned `172.16.1.15/24` with the correct gateway and DNS settings.

---

## ✅ Step 2 — Verify Network Configuration

**Machine:** `util`

```bash
ip a
ip route
```

**Why I ran this:** To confirm the netplan changes actually took effect and that Util was on the correct network before moving forward.

**Result:** `ens18` showed `172.16.1.15/24`, and the default route pointed to `172.16.1.2`. Settings matched the intended configuration.

---

## 📡 Step 3 — Test Connectivity to the Domain Controller

**Machine:** `util`

```bash
ping 172.16.1.12
nslookup mice.local
nslookup dc01-mice
```

**Why I ran this:** A successful domain join requires both IP reachability and working DNS resolution for the domain. Testing these separately before attempting the join made it easier to isolate where a failure would come from.

**Result:** Ping to `172.16.1.12` succeeded. Both `nslookup` queries returned valid responses, confirming Util's DNS was pointing correctly at the domain controllers.

---

## 🔍 Step 4 — Check for Domain Join Tools

**Machine:** `util`

```bash
which realm
which adcli
which sssd
which kinit
```

**Why I ran this:** Rather than assuming the required tools were present, I checked first so I would know exactly what needed to be installed before attempting the join.

**Result:** `realm`, `adcli`, and `sssd` were present. `kinit` was missing, indicating the Kerberos client package was not installed.

---

## 📦 Step 5 — Install Missing Packages

**Machine:** `util`

```bash
sudo apt update
sudo apt install -y krb5-user libnss-sss libpam-sss sssd-tools
```

**Why I ran this:** The missing `kinit` binary meant Kerberos authentication wasn't available. Without it, the domain join would fail during the authentication stage. The `libnss-sss` and `libpam-sss` packages are also needed for NSS and PAM to resolve and authenticate domain users after the join.

**Result:** All packages installed successfully. `which kinit` returned a valid path after the install.

---

## 🔎 Step 6 — Discover the Domain

**Machine:** `util`

```bash
realm discover mice.local
```

**Why I ran this:** `realm discover` checks whether the system can see and identify the AD domain before actually attempting to join it. It's a safer intermediate step than going straight to `realm join`.

**Result:** Output confirmed `mice.local` was visible, showed the Kerberos realm as `MICE.LOCAL`, and listed the required client packages. Domain discovery succeeded.

---

## 🔗 Step 7 — Join Util to the Domain

**Machine:** `util`

```bash
sudo realm join mice.local -U mice-adm
```

**Why I ran this:** This is the core Milestone 2 requirement — getting Util enrolled as a member of the `mice.local` Active Directory domain.

**Result:** The first attempt failed. The second attempt succeeded. Util was enrolled in the domain and configured as a domain member.

---

## 🧪 Step 8 — Verify the Domain Join

**Machine:** `util`

```bash
realm list
id 'mice-adm@mice.local'
```

**Why I ran this:** Completing the `realm join` command doesn't always guarantee a clean join. These two commands give concrete evidence that the system sees itself as a domain member and can resolve AD users.

**Result:** `realm list` returned `mice.local` with Util listed as a configured realm member. The `id` command returned the UID, GID, and group membership for `mice-adm@mice.local`. Before the join, both commands returned empty or error output. After the join, both worked correctly.

---

## 💡 Reflection

- A Linux domain join has a clear dependency chain — network must be stable before DNS can work, DNS must resolve AD before discovery succeeds, and discovery must pass before a join will work.
- A machine can have full ping connectivity and still not be domain-joined; `realm` and the supporting packages have to be in place separately.
- Running `realm discover` before `realm join` is a useful intermediate check — it confirms the domain is visible without making any changes to the system.
- Typos in package names during `apt install` cause silent failures that are easy to miss; always verify with `which` after installing tools.
- The first `realm join` failing and the second succeeding suggests transient AD or network timing issues are possible — retrying is a valid troubleshooting step.

---