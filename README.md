# Merger Network Design

Security architecture project for integrating two corporate networks while modernizing legacy infrastructure, reducing attack exposure, supporting PCI DSS and GLBA requirements, and staying within a $50,000 first-year budget.

## Project Overview

The scenario involved two organizations with different infrastructure and security weaknesses:

- Company A had weak password practices, excessive local administrator privileges, exposed RDP, open firewall ports, and unsupported Windows systems.
- Company B lacked MFA, exposed multiple remote and administrative services to the internet, used consumer-grade edge equipment, and relied on legacy operating systems and servers.
- Both organizations required a secure post-merger architecture with centralized services, stronger identity controls, improved monitoring, and reduced lifecycle risk.

The proposed design moves shared services to Microsoft Azure, replaces high-risk network equipment, separates routing from security enforcement, introduces network segmentation, and applies Zero Trust principles to administrative and cloud access.

## Network Topology

The diagram below is the original topology created for the project.

![Merger network topology](architecture/network-topology.png)

## Main Security Risks Identified

| Risk | Potential impact | Proposed response |
|---|---|---|
| Public RDP and other exposed services | Unauthorized access, ransomware, complete server takeover | Remove direct public administrative access; use VPN and Azure Bastion |
| Weak passwords and no MFA | Brute-force attacks, credential theft, privilege escalation | MFA, stronger password controls, Conditional Access, separate admin accounts |
| Excessive local administrator privileges | Malware propagation and difficult incident containment | Least privilege, removal of standing admin rights, LAPS |
| Unsupported operating systems and hardware | Exploitation of known vulnerabilities and compliance risk | Replace highest-risk endpoints and retire end-of-life infrastructure |
| Public database and RCE services | Data theft, database compromise, ransomware, business interruption | Restrict access, patch services, remove public exposure |
| Flat or weakly segmented networks | Lateral movement and a larger ransomware blast radius | Firewall-enforced VLAN segmentation and host-level controls |

## Proposed Architecture

### Azure migration

The design moves Exchange, SharePoint, web applications, file services, and two AD/DNS servers to Azure.

Azure services include:

- Azure VPN Gateway for site-to-site connectivity
- Azure Bastion for secure administrative access
- Azure Application Gateway with WAF for public applications
- Network Security Groups for subnet restrictions
- Centralized logging, backup, and recovery capabilities

### Company A

- Cisco ISR C1111-4P for the ISP handoff and routing
- FortiGate 80F as the security enforcement point
- Aruba 5406R zl2 replacing the end-of-life Cisco 3750X stack
- Existing wireless infrastructure retained
- Highest-risk Windows 7 devices replaced
- Remaining eligible Windows 10 systems upgraded to Windows 11

### Company B

- Cisco ISR C1101-4P replacing the Verizon CR1000A edge router
- Sophos XGS 116 replacing the legacy Sophos XG firewall
- Aruba 2930F retained as the Layer 2 access switch
- VLAN gateways placed on the Sophos firewall so inter-VLAN traffic is inspected
- Corporate, printer, guest, and management traffic separated by policy
- Unsupported Windows endpoints replaced or upgraded

## Security Design Principles

### Network segmentation and least privilege

Company B uses firewall-routed VLANs. Traffic between corporate systems, printers, guest devices, and management networks is denied unless an explicit rule allows it.

Company A remains primarily Layer 2 during the first phase, with the FortiGate controlling internet egress and host firewalls, DHCP snooping, BPDU Guard, and port security reducing internal risk.

### Zero Trust

The design does not grant trust based only on network location.

Key controls include:

- MFA and separate privileged accounts
- No public RDP or SSH
- Azure Bastion or VPN for administrative access
- 802.1X for corporate Wi-Fi
- Application Gateway/WAF for public applications
- NSGs restricting Azure traffic to known sources
- Centralized inspection and logging at one enforcement point per site

## Compliance Alignment

### PCI DSS

Company B accepts credit-card payments. The design supports PCI DSS through:

- Network segmentation and deny-by-default firewall rules
- Supported and patched infrastructure
- IPsec and TLS encryption
- MFA and restricted administrative access
- Centralized logging and monitoring

### GLBA Safeguards Rule

Company A provides financial services. The design supports GLBA safeguards through:

- Least privilege and access controls
- MFA-protected administration
- Encrypted site and cloud connectivity
- Replacement of unsupported equipment
- Centralized monitoring and incident-response evidence

## Emerging Threats Considered

### Administrative identity takeover

The report evaluates risks involving phishing, MFA fatigue, stolen tokens, and malicious OAuth consent. Proposed controls include Conditional Access, phishing-resistant MFA, separate admin accounts, Just-in-Time privilege elevation, shorter token lifetimes, risky-sign-in alerts, and session revocation procedures.

### Ransomware from legacy endpoints

The report examines ransomware movement through SMB, RDP, printer services, and the site-to-site VPN. Proposed protections include endpoint replacement, disabling SMBv1, restricting RDP, removing local administrator access, applying LAPS, firewall segmentation, EDR, filtering, immutable backups, and tested restoration procedures.

## First-Year Budget

| Category | Cost |
|---|---:|
| Azure infrastructure and security | $32,000.00 |
| Network hardware | $11,483.00 |
| Endpoint refresh | $6,153.50 |
| **Total** | **$49,636.50** |

The design remains **$363.50 below** the $50,000 limit.

## Implementation Order

1. Build the Azure landing zone, VPN, NSGs, Bastion, and migrate shared servers.
2. Deploy the Cisco ISR routers, FortiGate 80F, and Sophos XGS 116.
3. Install the Aruba 5406R at Company A and retire the Cisco 3750X stack.
4. Replace the 16 highest-risk Windows 7 endpoints and upgrade eligible Windows 10 systems.
5. Enable TLS inspection, IPS, centralized logging, and backup restoration testing.

## Project Outcome

The final design:

- centralizes shared workloads in Azure;
- creates one security enforcement point per site;
- removes high-risk legacy infrastructure;
- strengthens identity and administrative access;
- improves segmentation, monitoring, and recovery;
- supports PCI DSS and GLBA security objectives;
- stays within the original $50,000 first-year constraint.

## Repository Contents

```text
merger-network-design/
├── README.md
├── architecture/
│   └── network-topology.png
└── docs/
    ├── merger-network-design-full-report.pdf
    ├── risk-analysis.md
    ├── design-and-security-controls.md
    ├── compliance-and-emerging-threats.md
    └── budget-and-implementation.md
```

## Full Report

The complete 24-page academic report is available here:

[Open the full project report](docs/merger-network-design-full-report.pdf)

The public copy removes the Student ID. The author's full name, project content, and original network topology are preserved.

## Academic Context

- **Institution:** WGU School of Technology
- **Course project:** Merger Network Design
- **Date:** September 28, 2025
- **Author:** Lana Piterskaia
