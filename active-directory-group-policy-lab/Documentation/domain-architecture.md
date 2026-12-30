# Domain Architecture (`robytech.local`)

I built this lab in VirtualBox to simulate a small company network where I can practice Active Directory administration, test common attacks, and monitor the logs in a SIEM.

## Virtual Machines

| VM | OS | Role |
|---|---|---|
| Domain Controller | Windows Server | Runs AD DS, DNS, and Group Policy for `robytech.local` |
| `win-guest` | Windows 11 | Domain-joined workstation used to test user logins and GPOs |
| Wazuh | Wazuh OVA (v4.14.8) | SIEM collecting logs from Windows Server and Ubuntu |
| `Ubuntu-target` | Ubuntu | Linux target with the Wazuh agent installed |
| Kali | Kali Linux | Attacker VM used to test the domain and generate alerts |

## Network Setup
Each VM uses two network adapters in VirtualBox:
- **Adapter 1 (NAT):** Gives the VMs internet access for updates and tools.
- **Adapter 2 (Host-Only, `vboxnet0` / `192.168.56.0/24`):** Keeps all lab traffic isolated from my home network.

## Issues I Ran Into & Fixed
- **Internal Network didn't work:** I originally tried putting the VMs on a VirtualBox Internal Network (`labnet`), but the machines couldn't talk properly. Switching Adapter 2 back to Host-Only (`vboxnet0`) fixed it and gave me clean two-way ping between Kali and the Domain Controller.
- **Kerberos clock sync:** I enabled NTP on Kali (`timedatectl set-ntp true`) so the clock stays in sync with the Domain Controller. Kerberos fails if the clocks drift more than 5 minutes apart.

  ## Why This Design
Separating NAT and Host-Only traffic keeps lab authentication, simulated attacks, and SIEM monitoring completely isolated from the home network while still allowing updates. Pairing a Domain Controller and Windows 11 workstation with Wazuh and Kali mirrors a real small-business environment where defenses can be tested and verified end to end
