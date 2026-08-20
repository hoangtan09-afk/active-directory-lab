# Active Directory Lab

## Overview

This project documents a small Windows Active Directory lab built in VMware to practice core enterprise identity and domain administration concepts.

The lab uses:

- 1 × Windows Server 2019 virtual machine as the Domain Controller
- 1 × Windows 10 workstation named Lily
- VMware NAT networking

The original training topology included two Windows 10 workstations, but this implementation uses one workstation because it is sufficient to demonstrate the core Active Directory workflow: domain setup, user creation, DNS configuration, domain joining, and domain authentication.

## Objectives

The main goals of this lab were to:

- Install Active Directory Domain Services (AD DS)
- Promote Windows Server 2019 to a Domain Controller
- Create a new Active Directory forest and domain
- Create a domain user account for Lily
- Configure the Windows 10 workstation to use the Domain Controller as its DNS server
- Join the workstation to the Active Directory domain
- Sign in using a domain account
- Verify that the workstation is registered in Active Directory

## Lab Architecture

The environment contains one Domain Controller and one Windows 10 client connected through the same VMware NAT network.

![Active Directory Lab Network Topology](diagrams/network-topology.png)

> The original training topology included two Windows 10 workstations. This implementation uses one workstation to demonstrate the same core Active Directory workflow.

## Repository Structure

```text
active-directory-lab/
├── README.md
├── Screenshots/
│   ├── 01-lab-environment.png
│   ├── 02-active-directory-domain.png
│   ├── 03-domain-user-lily.png
│   ├── 04-client-dns-connectivity.png
│   ├── 05-workstation-domain-joined.png
│   ├── 06-domain-login-validation.png
│   └── 07-workstation-visible-in-ad.png
├── docs/
│   ├── setup.md
│   └── troubleshooting.md
└── diagrams/
    └── network-topology.png
```

## Evidence

The `Screenshots/` folder contains evidence of the completed lab, including:

1. VMware lab environment
2. Active Directory domain configuration
3. Lily domain user account
4. Client DNS and connectivity validation
5. Windows 10 workstation joined to the domain
6. Successful domain user login
7. Workstation visible in Active Directory Users and Computers

## Key Concepts Practiced

- Active Directory Domain Services
- Domain Controllers
- Active Directory Users and Computers
- Windows domain authentication
- DNS dependency in Active Directory
- Domain joining
- User and computer objects
- Basic Windows enterprise administration
- VMware virtual networking

## Validation

The lab was considered successful after confirming that:

- The Windows 10 workstation could communicate with the Domain Controller
- The workstation used the Domain Controller as its DNS server
- The workstation successfully joined the domain
- Lily could sign in using a domain account
- `whoami` returned the expected `DOMAIN\lily` format
- The workstation appeared under the `Computers` container in Active Directory Users and Computers

## Documentation

Detailed setup notes are available in:

- [`docs/setup.md`](docs/setup.md)
- [`docs/troubleshooting.md`](docs/troubleshooting.md)

## Security Notes

No passwords, credentials, VM disk files, ISO images, or sensitive configuration data are included in this repository.

This repository is intended only as documentation of a local lab environment.
