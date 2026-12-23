# Homelab: Active Directory, DNS and DHCP

A small corporate-style network that I built at home with virtual machines, to learn how Windows domains work. This repo shows what I built, what went wrong and what I learned.

Everything runs on my own PC in VMware Workstation Pro 25H2. I only test inside this lab.

## What's in the lab

| Machine | Role | Operating system | IP address |
|---|---|---|---|
| DC01 | Domain controller, DNS and DHCP | Windows Server 2025 (evaluation) | 192.168.45.10 (static) |
| CLIENT01 | Workstation | Windows 11 (evaluation) | from DHCP, mine got 192.168.45.101 |

The domain is called homelab.internal.

## Network

| Item | Value |
|---|---|
| Virtual network | VMnet8 (NAT) |
| Subnet | 192.168.45.0/24 |
| Gateway | 192.168.45.2 |
| DHCP range | 192.168.45.100 to .200 |
| Kept free for static addresses | .1 to .99 |
| DNS for clients | 192.168.45.10 (DC01) |

I turned off VMware's own DHCP service on VMnet8. With two DHCP servers on one network, clients can get addresses from either one and you end up with strange problems.

## What I did

**1. Domain controller.** I created a Windows Server VM with a static IP address. Then I installed the Active Directory Domain Services role and promoted the server to a domain controller for a new domain, homelab.internal. DC01 uses itself as its DNS server and forwards internet lookups to 192.168.45.2.

![Active Directory Users and Computers](Screenshots%20Homelab/01_ad_overzicht.png)

**2. DHCP.** I installed the DHCP Server role and authorized it in Active Directory. Then I created a scope from .100 to .200 with three options: the gateway (003), the DNS server (006, which is DC01) and the domain name (015).

![DHCP console with the active scope](Screenshots%20Homelab/02_dhcp_scope.png)

**3. Windows 11 client.** I created a second VM, CLIENT01, on the same network. With `ipconfig /all` I checked that it got its settings from DC01. Address, gateway, DHCP server and DNS all came from the right place.

![ipconfig /all on CLIENT01](Screenshots%20Homelab/06_ipconfig_client.png)

**4. Joining the domain.** First I ran `nslookup homelab.internal` to check that the client can find the domain. Then I created a test user (`test.gebruiker`), joined the computer to the domain and restarted it. I could log in as `HOMELAB\test.gebruiker`.

![whoami and logonserver on CLIENT01](Screenshots%20Homelab/07_logonserver_whoami.png)
![CLIENT01 now shows up in Computers on DC01](Screenshots%20Homelab/08_client_in_ad.png)

## Checks

| What I tested | Command | Result |
|---|---|---|
| Lease from DHCP | `ipconfig /all` | DHCP server is 192.168.45.10 |
| Connection to DC01 | `ping 192.168.45.10` | 4 of 4 replies |
| Finding the domain | `nslookup homelab.internal` | address of DC01 |
| Who am I | `whoami` | homelab\test.gebruiker |
| Which server logged me in | `echo %logonserver%` | \\DC01 |

## What went wrong

**"DNS services are required to proceed".** I got this message while promoting the server to a domain controller. The network adapter had no DNS server set, so the installer couldn't look anything up. I set the preferred DNS server to 192.168.45.10 and the alternate to 192.168.45.2, and then it worked. After the promotion I changed the preferred DNS server to 127.0.0.1.

**`nslookup` showing "Server: UnKnown".** The output included an IPv6 address. I turned IPv6 off and then lost my network connection for a while. `ipconfig` showed a correct IP address but no DNS server. Filling in the DNS servers by hand brought the internet back. What I took from this: when the network breaks, look at what `ipconfig /all` actually says before guessing.

## What I learned

- DHCP works in four steps: the client asks, the server offers, the client chooses and the server confirms.
- Active Directory depends on DNS. If a client doesn't use the right DNS server, it can't find the domain.
- A local account and a domain account are not the same thing.
- When something breaks, start with `ipconfig`, `ping` and `nslookup`.

## Next

- Create users and organizational units (OUs) with PowerShell
- Set up Group Policy
- Break things on purpose, fix them and write them up as tickets

## Security

Passwords are kept in a password manager and never in this repo. The Windows versions are evaluation copies.
