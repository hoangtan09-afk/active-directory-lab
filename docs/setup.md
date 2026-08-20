# Active Directory Lab Setup

## 1. Environment

The lab was created in VMware using:

- Windows Server 2019
- Windows 10
- VMware NAT networking

Lab roles:

| System | Role |
|---|---|
| Windows Server 2019 | Domain Controller |
| Windows 10 | Domain Workstation |
| Lily | Domain User |



Example values to document:

```text
Domain: hoangtan.local
Domain Controller Hostname: WIN-9QHME4SDTA2
Domain Controller IP: 192.168.214.138
Workstation Hostname: Lily_Computer
Domain User: Lily
```

---

## 2. Install Windows Server 2019

Create a Windows Server 2019 virtual machine in VMware.

Recommended configuration:

- Network adapter: NAT
- RAM: at least 2 GB
- Virtual disk: enough space for Windows Server and Active Directory services

After installation, log in using the local Administrator account.

---

## 3. Install Active Directory Domain Services

Open:

```text
Server Manager
→ Manage
→ Add Roles and Features
```

Select:

```text
Active Directory Domain Services
```

Complete the installation.

---

## 4. Promote the Server to a Domain Controller

After AD DS is installed:

```text
Server Manager
→ Notifications
→ Promote this server to a domain controller
```

Choose:

```text
Add a new forest
```

Enter the domain name:

```text
<your-domain>.local
```

Set a Directory Services Restore Mode (DSRM) password and complete the configuration.

The server will reboot automatically.

After reboot, the Administrator account should use the domain context.

Example:

```text
DOMAIN\Administrator
```

---

## 5. Create the Lily Domain User

Open:

```text
Server Manager
→ Tools
→ Active Directory Users and Computers
```

Navigate to:

```text
<your-domain>.local
→ Users
```

Create a new user:

```text
First name: Lily
Username: lily
```

Set a password for the account.

For this lab, the account can be configured so the password does not expire.

---

## 6. Prepare the Windows 10 Workstation

Create a Windows 10 virtual machine and connect it to the same VMware NAT network as the Domain Controller.

Rename the workstation to a unique hostname.

Example:

```text
LILY-PC
```

Restart Windows if required.

---

## 7. Configure DNS

Active Directory depends heavily on DNS.

The Windows 10 workstation must use the Domain Controller as its preferred DNS server.

Open:

```text
Network Connections
→ Ethernet
→ Properties
→ Internet Protocol Version 4 (TCP/IPv4)
```

Set:

```text
Preferred DNS server: <DC-IP>
```

Validate the configuration:

```cmd
ipconfig /all
```

The DNS server entry should point to the Domain Controller.

---

## 8. Test Connectivity

From the Windows 10 workstation:

```cmd
ping <DC-IP>
```

Confirm that the Domain Controller responds.

You can also test domain name resolution:

```cmd
nslookup <your-domain>.local
```

---

## 9. Join the Windows 10 Workstation to the Domain

Open:

```text
Settings
→ Accounts
→ Access work or school
→ Connect
→ Join this device to a local Active Directory domain
```

Enter:

```text
<your-domain>.local
```

Provide Domain Administrator credentials when prompted.

Restart the workstation.

---

## 10. Sign In with the Domain Account

At the Windows login screen, sign in using the Lily domain account.

Example:

```text
DOMAIN\lily
```

After logging in, open Command Prompt and verify:

```cmd
whoami
```

Expected format:

```text
domain\lily
```

Check which Domain Controller handled the login:

```cmd
echo %logonserver%
```

Expected format:

```text
\\<DC-hostname>
```

---

## 11. Verify the Workstation in Active Directory

On the Domain Controller, open:

```text
Active Directory Users and Computers
→ <your-domain>.local
→ Computers
```

Verify that the Windows 10 workstation appears in the list.

Example:

```text
LILY-PC
```

---

## 12. Final Validation

The lab is complete when all of the following are confirmed:

- AD DS is installed
- Windows Server 2019 is running as a Domain Controller
- The Active Directory domain exists
- Lily exists as a domain user
- The workstation uses the Domain Controller for DNS
- The workstation can communicate with the Domain Controller
- The workstation successfully joins the domain
- Lily can log in using domain credentials
- The workstation is visible in Active Directory Users and Computers

After validation, create VMware snapshots so the lab can be restored to a known working state.
