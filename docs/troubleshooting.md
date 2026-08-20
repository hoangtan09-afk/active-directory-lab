# Active Directory Lab Troubleshooting

This document records common issues that may occur while building the Active Directory lab.

---

## 1. Workstation Cannot Join the Domain

### Symptoms

Windows displays errors such as:

```text
The specified domain either does not exist or could not be contacted.
```

or the domain cannot be found.

### Likely Cause

The workstation is using the wrong DNS server.

Active Directory relies on DNS to locate the Domain Controller.

### Fix

On the Windows 10 workstation, verify:

```cmd
ipconfig /all
```

The DNS server should be the IP address of the Domain Controller.

If it is not, configure IPv4 manually:

```text
Preferred DNS server: <DC-IP>
```

Then run:

```cmd
ipconfig /flushdns
```

Test again:

```cmd
ping <DC-IP>
nslookup <your-domain>.local
```

---

## 2. Workstation Cannot Ping the Domain Controller

### Symptoms

```text
Request timed out.
```

### Checks

Confirm that:

- Both VMs are powered on
- Both VMs use the same VMware NAT network
- The Domain Controller IP address is correct
- Windows Firewall is not blocking the required traffic
- The network adapter is enabled

Run on both systems:

```cmd
ipconfig
```

Confirm that both machines are on the expected network.

---

## 3. Domain Name Does Not Resolve

### Symptoms

```cmd
nslookup <your-domain>.local
```

fails.

### Fix

Check that the Windows 10 workstation is using the Domain Controller as DNS.

Then run:

```cmd
ipconfig /flushdns
ipconfig /renew
```

Retry:

```cmd
nslookup <your-domain>.local
```

---

## 4. Domain Login Does Not Appear

### Symptoms

After joining the domain, Windows still shows only the local account.

### Fix

Restart the workstation.

At the login screen, select:

```text
Other user
```

Then enter:

```text
DOMAIN\lily
```

or:

```text
lily@<your-domain>.local
```

---

## 5. Cannot Log In as Lily

### Checks

On the Domain Controller:

```text
Server Manager
→ Tools
→ Active Directory Users and Computers
→ Users
```

Verify that:

- Lily exists
- The account is enabled
- The password is correct
- The workstation is connected to the Domain Controller
- DNS points to the Domain Controller

---

## 6. Workstation Does Not Appear in Active Directory

After joining the domain, open:

```text
Active Directory Users and Computers
→ <your-domain>.local
→ Computers
```

If the workstation is missing:

1. Confirm the domain join completed successfully.
2. Restart the workstation.
3. Sign in using the domain account.
4. Refresh Active Directory Users and Computers.

You can also verify the domain from the workstation:

```cmd
systeminfo | findstr /B /C:"Domain"
```

---

## 7. Verify Domain Authentication

On the workstation:

```cmd
whoami
```

Expected:

```text
domain\lily
```

Check the logon server:

```cmd
echo %logonserver%
```

Expected:

```text
\\<DC-hostname>
```

If `whoami` shows a local computer name instead of the domain, the current session is using a local account.

---

## 8. Useful Diagnostic Commands

```cmd
ipconfig /all
ping <DC-IP>
nslookup <your-domain>.local
whoami
echo %logonserver%
hostname
systeminfo | findstr /B /C:"Domain"
ipconfig /flushdns
```

These commands are useful for verifying:

- IP configuration
- DNS configuration
- Domain Controller connectivity
- Domain authentication
- Computer hostname
- Domain membership

---

## 9. Lab Recovery

After the environment is fully working, shut down the VMs and create VMware snapshots.

Snapshots provide a clean recovery point if later configuration changes break the lab.
