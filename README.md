# Active Directory: Domain Environment Setup

I built an Active Directory environment in Azure using a Windows Server domain controller and a Windows 10 client machine. This covered domain setup, user and group management, organizational units, and joining a client machine to the domain.

---

## Environment

- Microsoft Azure (two VMs on the same virtual network)
- Windows Server 2022 (DC-1, domain controller)
- Windows 10 (Client-1)
- Active Directory Domain Services
- PowerShell

---

## What I Built

### Infrastructure Setup

Deployed two VMs in Azure on the same virtual network and subnet. Set the domain controller's private IP to static so DNS would stay consistent, then pointed Client-1's DNS settings to the DC's private IP. Disabled the Windows firewall on the DC temporarily to verify connectivity, then confirmed Client-1 could ping the domain controller before moving forward.

### Active Directory Installation

Installed Active Directory Domain Services on DC-1 and promoted it to a domain controller, setting up a new forest under mydomain.com. After the restart, logged back in under the domain account.

### Organizational Structure

Set up the domain the way a real environment would be organized:

- Created OUs for employees, admins, and clients to keep objects separated and manageable
- Created a domain admin account (jane_admin), added it to the Domain Admins security group, and used that account for all administrative work going forward
- Moved Client-1 into the clients OU after joining it to the domain

### Joining Client-1 to the Domain

Logged into Client-1 as the local admin and joined it to mydomain.com. Verified it showed up in Active Directory Users and Computers on the domain controller after the restart.

### Remote Desktop Access for Domain Users

Configured Client-1 to allow Remote Desktop connections for non-administrative domain users, which is how standard users would access machines in a real environment without needing local admin rights.

---

## Key Takeaways

Creating a domain from scratch makes the relationship between DNS and Active Directory click in a way that's hard to get from reading alone. Client-1 couldn't find or join the domain until its DNS was pointed at the domain controller. That dependency is easy to overlook until you've had to set it up yourself.

The OU and permissions structure also reinforced why organization matters early. Putting the right accounts in the right places from the start is a lot easier than trying to clean it up after the fact.
