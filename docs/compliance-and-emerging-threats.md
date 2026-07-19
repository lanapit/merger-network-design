# Compliance and Emerging Threats

## PCI DSS

Company B handles payment-card data. The design supports PCI DSS through:

- Firewall-enforced segmentation
- Deny-by-default traffic rules
- Supported and patched systems
- IPsec and TLS encryption
- MFA-protected administrative access
- Centralized logging

## GLBA Safeguards Rule

Company A provides financial services. The design supports GLBA through:

- Least privilege
- Secure administrative access
- Encryption
- Lifecycle management
- Centralized monitoring and incident-response support

## Administrative Identity Takeover

Threats considered include:

- Credential phishing
- MFA fatigue
- Token theft
- OAuth consent abuse

Controls include phishing-resistant MFA, Conditional Access, separate admin accounts, Just-in-Time elevation, short token lifetimes, risky-sign-in alerts, and rapid session revocation.

## Ransomware

The report examines ransomware spread through legacy Windows systems, SMB, RDP, printer services, and site-to-site access.

Controls include endpoint replacement, SMBv1 removal, RDP restrictions, LAPS, EDR, inter-VLAN controls, email and web filtering, immutable backups, and tested restoration.
