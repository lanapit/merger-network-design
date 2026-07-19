# Design and Security Controls

## Cloud Architecture

Shared services are moved to Azure:

- Exchange
- SharePoint
- Web and application services
- File services
- Two AD/DNS servers

The project uses:

- Azure VPN Gateway
- Azure Bastion
- Application Gateway with WAF
- Network Security Groups
- Centralized Azure logging and backup

## Company A Controls

- Cisco ISR C1111-4P for routing
- FortiGate 80F for NAT, IPS, TLS inspection, URL filtering, and logging
- Aruba 5406R zl2 replacing the Cisco 3750X stack
- Layer 2 protections such as DHCP snooping, BPDU Guard, and port security
- Host firewalls and removal of unnecessary administrative rights
- Guest Wi-Fi isolation

## Company B Controls

- Cisco ISR C1101-4P for the WAN edge
- Sophos XGS 116 as the central enforcement point
- Aruba 2930F retained as the Layer 2 switch
- Corporate, printer, guest, and management VLANs
- Deny-by-default inter-VLAN policy
- Guest internet-only access
- 802.1X for corporate Wi-Fi

## Zero Trust Controls

- MFA
- Separate administrator accounts
- No direct internet RDP/SSH
- Azure Bastion or VPN for administration
- NSG restrictions
- Centralized firewall and Azure logging
- Identity checks regardless of network location
