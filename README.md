
# Small Business Network Security and Automated Incident Response Lab

## CYBR 4790 — Senior Capstone Project

**Author:** Dillon Lee  
**Institution:** Weber State University  
**Semester:** Fall 2026  
**Field:** Cybersecurity and Network Management  
**Project Hours:** Approximately 134 hours  

---
## Live Project Website

[View the Senior Project Website](https://leedillon1.github.io/Senior_Project_WSU_2026/)

The published website provides an interactive project overview, network architecture, security implementation details, testing results, and access to project deliverables.

The operational security lab remains isolated within a private VMware environment and is demonstrated separately.

## Project Overview

This senior capstone project demonstrates the design, implementation, monitoring, and security validation of a simulated small business network using virtualization and freely available security technologies.

The primary objective was to develop a functional enterprise-style environment capable of monitoring network and endpoint activity, detecting suspicious behavior, generating security alerts, and performing selected automated incident response actions without requiring additional paid security software.

All security testing was conducted exclusively within a personally owned and authorized virtual lab environment.

## Project Objectives

- Design and implement a segmented business network.
- Deploy centralized identity and access management.
- Implement secure file sharing and role-based access controls.
- Establish centralized security monitoring and logging.
- Detect suspicious authentication activity.
- Monitor unauthorized file modifications.
- Integrate firewall logs with a centralized SIEM.
- Implement automated firewall-based incident response.
- Validate security controls through controlled testing.
- Document architecture, configurations, risks, and results.

## Technology Stack

| Technology | Purpose |
|---|---|
| VMware Workstation | Virtualization and virtual networking |
| OPNsense | Firewall, routing, segmentation, and automated blocking |
| Windows Server | Active Directory, DNS, and file services |
| Windows 11 Pro | Domain-joined employee workstation |
| Ubuntu Server | Security monitoring infrastructure |
| Ubuntu Desktop | Linux employee workstation |
| Kali Linux | Authorized security testing |
| Wazuh | SIEM, endpoint monitoring, and active response |
| Python | Automated incident response scripting |
| PowerShell | Windows administration and validation |
| Bash | Linux administration and troubleshooting |
| Wireshark and tcpdump | Network traffic analysis |
| Git and GitHub | Version control and documentation |
| Visual Studio Code | Script and documentation development |

## Network Architecture

The environment uses multiple virtual network segments connected through an OPNsense firewall. The implementation combines tagged VLANs with dedicated virtual network interfaces.

### Implemented Network Segments

| Network | Subnet | Gateway |
|---|---|---|
| LAN | 10.10.10.0/24 | 10.10.10.1 |
| VLAN 20 | 10.10.20.0/24 | 10.10.20.1 |
| Windows Client Network | 10.10.25.0/24 | 10.10.25.1 |
| Server Network | 10.10.30.0/24 | 10.10.30.1 |
| VLAN 40 | 10.10.40.0/24 | 10.10.40.1 |
| Security Management | 10.10.60.0/24 | 10.10.60.1 |

The architecture evolved throughout implementation to accommodate virtualization requirements, connectivity troubleshooting, and security monitoring.

## System Inventory

| System | Role |
|---|---|
| OPNsense | Firewall and network gateway |
| DC1 | Active Directory Domain Services and DNS |
| FILE01 | Centralized SMB file server |
| CLIENT01 | Domain-joined Windows workstation |
| WAZUH01 | Centralized security monitoring |
| Ubuntu Desktop | Linux workstation |
| Kali Linux | Controlled security testing workstation |

## Active Directory and Access Management

The Windows environment uses the cyberlab.local Active Directory domain to provide centralized identity management.

Implemented capabilities include:

- Active Directory Domain Services
- Centralized DNS
- Domain users and security groups
- Role-based access control
- NTFS and SMB permissions
- Group Policy
- DFS namespace
- Automatic network drive mapping
- Authorized and unauthorized access validation

Eight documented file-access tests were completed successfully.

## Security Monitoring

Wazuh was deployed as the centralized security monitoring platform.

Windows agents were successfully deployed to:

- DC1
- FILE01
- CLIENT01

Monitoring capabilities include:

- Windows Security Event Logs
- Successful authentication events
- Failed authentication events
- File Integrity Monitoring
- OPNsense firewall log collection
- Custom log decoding
- Authentication event correlation
- Automated active response

OPNsense forwards firewall logs to Wazuh using syslog.

A custom decoder was developed to extract relevant firewall event information, including source addresses, destination addresses, protocols, and destination ports.

## Automated Incident Response

One of the primary accomplishments of this project was integrating Wazuh with OPNsense to automatically respond to suspicious authentication activity.

The automated response workflow consists of:

1. Repeated failed authentication attempts occur.
2. Windows records failed authentication events.
3. The Wazuh agent forwards the events.
4. Wazuh correlates repeated authentication failures.
5. A custom detection rule generates a security alert.
6. A Python active-response script communicates with the OPNsense API.
7. The authorized test source is added to a firewall blocklist.
8. OPNsense blocks subsequent network communication.
9. The temporary block expires.
10. Normal network connectivity is restored.

The response script incorporates IP address validation, restricted test-source scope, certificate verification, and externally stored API credentials.

## Security Testing and Validation

| Security Control | Result |
|---|---|
| VLAN tagging and connectivity | PASS |
| DHCP address assignment | PASS |
| DNS resolution | PASS |
| Active Directory deployment | PASS |
| Windows domain membership | PASS |
| Group Policy drive mapping | PASS |
| SMB access control tests | PASS — 8/8 |
| Unauthorized file access prevention | PASS |
| Wazuh Windows agent connectivity | PASS |
| Windows failed authentication detection | PASS |
| File Integrity Monitoring | PASS |
| OPNsense syslog integration | PASS |
| Custom firewall log decoding | PASS |
| Authentication event correlation | PASS |
| Automated firewall blocking | PASS |
| Automatic block removal | PASS |
| Network connectivity restoration | PASS |

### Automated Response Test Results

During controlled authentication testing, repeated failed SMB authentication attempts generated a correlated Wazuh security alert.

The automated response successfully blocked the authorized test workstation through OPNsense. Subsequent connection attempts timed out while the block was active.

The block was automatically removed after approximately 60 seconds, and network connectivity was restored.

This demonstrated an end-to-end detection, response, and recovery workflow.

## Repository Structure

| Directory | Purpose |
|---|---|
| docs/ | Project documentation and sprint reports |
| architecture/ | Network diagrams and architecture documentation |
| configs/ | Sanitized security configuration examples |
| scripts/ | Automated incident response scripts |
| evidence/ | Sanitized testing evidence |
| reports/ | Final project and security validation reports |
| presentation/ | Final presentation materials |

### Original Project Documentation

- [Original Project Roadmap](docs/Original_Project_Roadmap.md)
- [Week 4 Implementation](docs/Week_04_Implementation.md)

Additional deliverables will be organized within the corresponding repository directories.

## Installation and Reproduction

The project is designed to operate within a private virtual lab.

### General Deployment Requirements

- A computer capable of running multiple virtual machines
- VMware Workstation or a compatible virtualization platform
- OPNsense installation media
- Windows Server installation media
- Windows 11 installation media
- Ubuntu Server and Desktop installation media
- Wazuh installation packages
- Python 3
- Git

### Deployment Sequence

1. Configure the virtual networking environment.
2. Deploy OPNsense and configure network interfaces.
3. Configure routing, firewall policies, and network segmentation.
4. Deploy Windows Server and configure Active Directory and DNS.
5. Deploy the file server and configure access permissions.
6. Deploy employee workstations.
7. Join the Windows workstation to the domain.
8. Configure Group Policy and network drive mapping.
9. Deploy the Wazuh monitoring infrastructure.
10. Install and configure endpoint agents.
11. Integrate OPNsense syslog forwarding.
12. Configure custom detection rules and decoders.
13. Configure restricted automated incident response.
14. Conduct authorized security validation.

Environment-specific credentials, certificates, and API secrets must be generated independently and are not included in this repository.

## Security Principles

The project incorporates the following cybersecurity principles:

- Defense in depth
- Least privilege
- Role-based access control
- Network segmentation
- Centralized logging
- Continuous monitoring
- Incident detection and response
- Security automation
- Risk-based decision-making
- Controlled security validation

## Framework Alignment

The project demonstrates practical concepts associated with:

- NIST Cybersecurity Framework
- NIST SP 800-53
- CIS Critical Security Controls
- ISO/IEC 27001
- MITRE ATT&CK

These frameworks informed security design concepts. The environment has not undergone formal compliance certification.

## Project Limitations

This project is an educational proof of concept rather than a production-certified business network.

Known limitations include:

- Limited physical computing resources.
- Some temporary permissive firewall rules remain.
- Full least-privilege network enforcement requires additional refinement.
- Automated response is restricted to an authorized test source.
- Additional intrusion detection capabilities require future implementation.
- Comprehensive disaster recovery testing remains future work.
- The virtual lab is not publicly accessible.

These limitations are documented to accurately represent the implemented environment and identify opportunities for improvement.

## Future Improvements

- Implement stricter inter-network firewall policies.
- Integrate Suricata or Zeek.
- Expand detection rules and security dashboards.
- Implement additional automated response safeguards.
- Improve vulnerability management.
- Expand Linux endpoint monitoring.
- Implement and validate backup and disaster recovery procedures.
- Develop additional incident response playbooks.
- Expand security testing and performance monitoring.

## Project Outcomes

This project demonstrates practical experience in:

- Network engineering
- Systems administration
- Windows Server administration
- Active Directory management
- Linux administration
- Firewall administration
- Security monitoring
- SIEM deployment
- Detection engineering
- Security automation
- Incident response
- Technical troubleshooting
- Cybersecurity documentation

The completed environment demonstrates how freely available security technologies can be integrated to provide meaningful security monitoring and automated response capabilities for a simulated small business.

## Final Project Deliverables

| Deliverable | Document |
|---|---|
| Final Senior Project Report | [View Report](reports/CYBR4790_Final_Senior_Project_Report.docx) |
| Security Testing Report | [View Testing Report](reports/CYBR4790_Final_Security_Testing_Report.docx) |
| Network Architecture | [View Architecture](architecture/Final_Network_Architecture.docx) |
| Network Topology | [View Diagram](architecture/Network_Topology.png) |
| Firewall Rule Matrix | [View Firewall Rules](architecture/Firewall_Rule_Matrix.csv) |
| IP Addressing | [View IP Addressing](architecture/IP_Addressing.csv) |
| Final Presentation | [View Presentation](presentation/CYBR4790_Final_Presentation.pptx) |
| Demonstration Guide | [View Guide](presentation/CYBR4790_Demonstration_Guide.docx) |
| Testing Evidence | [View Evidence](evidence/) |
| Master Evidence Index | [View Index](evidence/MASTER_EVIDENCE_INDEX.csv) |
| Final Sprint Report | [View Sprint Report](docs/sprints/progress-report-sprint-4.md) |
| Previous Sprint Reports | [View Sprint Archive](docs/sprints/) |

## Project Completion Status

- Network infrastructure: Complete
- Active Directory and access management: Complete
- Centralized security monitoring: Complete
- Threat detection: Validated
- Automated incident response: Validated
- Security testing: Complete for documented test scenarios
- Final documentation: Complete
- Production hardening: Future development
- Public source code export: Excluded from current handoff

## Published Project Website

GitHub Pages project case study: Pending publication.

The published website will document the project without exposing the operational lab or its management interfaces to the public Internet.

## Disclaimer

This project was developed for educational and professional development purposes.

All security testing was performed exclusively within an authorized, personally controlled virtual environment.

No unauthorized systems or third-party networks were targeted.
