# Risk Analysis

## Company A

The project identified the following major risks:

- Weak eight-character password practices and predictable complexity patterns
- No regular password-change process
- Local administrator rights granted broadly to users
- Multiple open firewall ports, including RDP on port 3389
- Unsupported Windows 7 systems
- Aging or end-of-life network equipment

The report rated exposed administrative services and weak authentication as high-impact, high-risk, and high-likelihood issues because they could lead to credential theft, ransomware, data loss, privilege escalation, and full server compromise.

## Company B

The project identified:

- No MFA
- Internet-exposed RDP, IMAP, SMTP, Java RMI, Distributed Ruby, database, VNC, and FTP services
- Weak PostgreSQL credentials and internet-accessible administration
- Consumer-grade Verizon FIOS CR1000A used as the border router
- Unsupported Windows XP and Windows 7 workstations
- Legacy Exchange infrastructure

Public RCE and database-administration exposure were treated as critical risks because successful exploitation could lead to arbitrary code execution, sensitive-data theft, database destruction, ransomware, and long-term outages.
