
# CYBR 4790 — Final Sprint Progress Report

## Project Information

- Project: Small Business Network Security and Automated Incident Response Lab
- Sprint: 4 — Final Implementation and Project Handoff
- Cumulative Project Hours: 134

## Sprint Objective

The objective of the final sprint was to complete the security monitoring environment, validate automated incident response, consolidate project evidence, and prepare the completed senior project for final presentation and submission.

## Completed Milestones

### Milestone 1 — Threat Modeling and Security Requirements

- Identified critical business assets.
- Identified common cybersecurity threats.
- Developed security requirements.
- Evaluated risks and appropriate security controls.

### Milestone 2 — Network Architecture

- Designed the virtual business network.
- Implemented multiple network segments.
- Configured OPNsense routing and firewall policies.
- Documented IP addressing and network topology.
- Validated network connectivity.

### Milestone 3 — Identity and Access Management

- Deployed Active Directory Domain Services.
- Configured centralized DNS.
- Created domain users and security groups.
- Implemented role-based file permissions.
- Configured SMB file sharing.
- Joined CLIENT01 to the domain.
- Validated Group Policy drive mapping.
- Successfully completed eight file-access tests.

### Milestone 4 — Centralized Security Monitoring

- Deployed WAZUH01 on Ubuntu Server.
- Installed Wazuh agents on DC1, FILE01, and CLIENT01.
- Verified active agent connectivity.
- Configured Windows Security Event Log collection.
- Implemented File Integrity Monitoring.
- Integrated OPNsense syslog forwarding.
- Developed a custom firewall log decoder.

### Milestone 5 — Threat Detection

- Generated controlled failed authentication events.
- Verified Windows Event ID 4625 collection.
- Validated Wazuh authentication failure alerts.
- Implemented custom correlation rule 100200.
- Successfully detected repeated failed SMB authentication attempts.

### Milestone 6 — Automated Incident Response

- Developed a Python active-response script.
- Integrated Wazuh with the OPNsense API.
- Implemented source IP validation.
- Restricted automated response to the authorized test source.
- Implemented temporary firewall blocking.
- Verified automatic block removal.
- Confirmed network connectivity restoration.

### Milestone 7 — Security Validation

- Validated authorized file access.
- Validated unauthorized file access prevention.
- Verified centralized logging.
- Verified authentication event detection.
- Verified file integrity alerts.
- Demonstrated automated firewall blocking and recovery.

### Milestone 8 — Documentation and Final Handoff

- Prepared final senior project report.
- Prepared security testing report.
- Created final network architecture documentation.
- Documented firewall rules and IP addressing.
- Organized screenshot evidence.
- Prepared final presentation.
- Prepared live demonstration guide.
- Updated the master GitHub README.
- Organized the local project repository.

Public repository publication and final URL verification remain pending.

## Security Testing Results

| Test | Result |
|---|---|
| Network connectivity | PASS |
| DHCP and DNS | PASS |
| Active Directory authentication | PASS |
| Domain membership | PASS |
| Group Policy drive mapping | PASS |
| SMB access control | PASS — 8/8 |
| Unauthorized file access prevention | PASS |
| Wazuh agent connectivity | PASS |
| Failed authentication detection | PASS |
| File Integrity Monitoring | PASS |
| OPNsense log collection | PASS |
| Custom log decoding | PASS |
| Authentication correlation | PASS |
| Automated firewall blocking | PASS |
| Automatic block removal | PASS |
| Connectivity restoration | PASS |

## Challenges Encountered

Throughout the project, several technical challenges required investigation and troubleshooting.

These included:

- VMware virtual network configuration.
- VLAN tagging and DHCP communication.
- Firewall rule configuration.
- Active Directory connectivity.
- Windows file permissions.
- Wazuh event collection.
- Custom decoder development.
- Authentication event correlation.
- API integration.
- Automated response validation.

These challenges improved my ability to troubleshoot across multiple operating systems, networking technologies, and security platforms.

## Project Limitations

The completed environment is an educational proof of concept.

Remaining limitations include:

- Some temporary permissive firewall rules remain.
- Automated response is limited to the authorized test source.
- Additional intrusion detection capabilities remain future work.
- Comprehensive disaster recovery testing has not been confirmed.
- Full production security hardening requires additional work.
- The operational lab is not publicly accessible.
- Raw security configurations and automation source files are not included in the current public handoff.

## Future Improvements

- Refine firewall policies using least privilege.
- Integrate Suricata or Zeek.
- Expand detection and correlation rules.
- Improve automated response safeguards.
- Implement additional security dashboards.
- Expand vulnerability management.
- Validate backup restoration and disaster recovery.
- Develop additional incident response playbooks.

## Project Hours

Estimated cumulative project hours: 134

Minimum course requirement: 120 hours

The estimated total exceeds the minimum requirement by 14 hours. The final total should be verified against the project hours log.

## Final Assessment

The project successfully demonstrated the integration of network infrastructure, centralized identity management, endpoint security monitoring, firewall logging, threat detection, and automated incident response.

The most significant accomplishment was demonstrating an end-to-end security response workflow in which repeated failed authentication attempts generated a correlated Wazuh alert, triggered an automated OPNsense firewall block, and restored connectivity after the temporary block expired.

The project provided practical experience in cybersecurity engineering, systems administration, network management, security automation, technical troubleshooting, and professional documentation.

## Final Deliverables

- Final senior project report
- Final security testing report
- Network architecture documentation
- Network topology diagram
- Firewall rule matrix
- IP addressing documentation
- Screenshot evidence
- Final presentation
- Demonstration guide
- GitHub repository
- Published project case study (pending)

## Authorization Statement

All security testing was conducted exclusively within a personally owned and authorized virtual lab environment.
