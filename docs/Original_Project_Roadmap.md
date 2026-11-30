# Senior_Project_WSU_2026
Conducted tests and scans are only in my PERSONALLY AUTHORIZED lab environment.

A small business network built to monitor traffic, Detect common attacks, generate alerts, log incidents, perform selected automated responses, and provide documentation of the network.

Ill be breaking things up weekly as they are completed starting with week 2


Week 2 — Threat Modeling & Security Requirements
Main goal: Determine what could realistically go wrong.

Tasks

    Identify important assets.
    Identify potential attackers/threats.
    Identify vulnerabilities that could be exploited.
    Identify consequences of compromise.
    Create a threat model.
    Determine security requirements for the organization.
    Begin mapping risks to security controls.

Example threats

    Credential theft
    Ransomware
    Phishing
    Unauthorized network access
    Weak passwords
    Excessive privileges
    Unpatched systems
    Poor network segmentation

Deliverables

    Asset classification
    Threat model
    Threat/risk matrix
    Security requirements document

End-of-week question:


Week 3 — Network Architecture & Design
Main goal: Design the network you’re going to build.

Tasks

    Create network topology.
    Design IP addressing.
    Create VLAN structure.
    Determine firewall zones.
    Determine where servers will reside.
    Determine where employee devices will reside.
    Design management and monitoring networks.
    Define allowed communication between VLANs.

Deliverables

    Professional network diagram
    IP addressing plan
    VLAN plan
    Firewall-zone design
    Network requirements

End-of-week question:



Week 4 — Build the Initial Environment
Main goal: Build your simulated business network.

Tasks

    Install virtualization platform.
    Deploy firewall/router.
    Create VLANs.
    Deploy Windows systems.
    Deploy Linux system(s).
    Configure servers.
    Configure DNS/DHCP.
    Create users/groups.
    Establish initial network connectivity.
Deliverables

    Functional lab environment
    Initial network diagram
    System inventory
    Configuration notes
    Screenshots/evidence

End-of-week question:


Week 5 — Asset Discovery & Security Baseline
Main goal: Find out exactly what’s running.

Tasks:

    Scan the network.
    Identify hosts.
    Identify open ports.
    Identify services.
    Identify operating systems.
    Document software.
    Identify user accounts.
    Identify administrative accounts.
    Document current firewall rules.
    Establish a baseline of the network.
Deliverables:

    Complete asset inventory
    Network/service inventory
    Initial security baseline
    Network scan results
    
End-of-week question:


Week 6 — Vulnerability Assessment
Main goal: Identify actual security weaknesses.

Tasks

    Perform authorized vulnerability scans.
    Review open ports/services.
    Identify outdated software.
    Identify configuration problems.
    Check authentication controls.
    Examine firewall configuration.
    Examine system security settings.
    Validate important findings.
    Document evidence.

For every vulnerability, document the following:

Finding:


Affected System:


Evidence:


Severity:


Business Impact:


Recommended Fix:

Deliverables

    Vulnerability assessment report
    Vulnerability evidence
    Remediation recommendations
    Initial findings summary

End-of-week question:



Week 7 — Risk Assessment & Remediation Planning

Main goal: Turn technical vulnerabilities into business risks.
Centralized logging

Deliverables

    Risk register
    Risk matrix
    Remediation plan
    Prioritized security roadmap

End-of-week question:



Week 8 — Network & System Hardening


Main goal: Fix the highest-priority problems.

Network tasks

    Implement VLAN segmentation.
    Configure firewall rules.
    Restrict unnecessary traffic.
    Isolate guest/untrusted systems.
    Restrict administrative access.
    Remove unnecessary services.

System tasks

    Harden Windows systems.
    Harden Linux systems.
    Improve password policies.
    Disable unnecessary accounts.
    Reduce administrative privileges.
    Apply patches.
    Configure host firewalls.
    Improve file permissions.

Deliverables

    Hardened environment
    Firewall rule documentation
    System-hardening checklist
    Updated network diagram
    Before/after configuration evidence

End-of-week question:


Week 9 — Security Monitoring & SIEM


Main goal: Make the environment capable of detecting suspicious activity.
Implement monitoring platform.

Potentially use:

Wazuh + Windows + Linux + firewall logs

Tasks

    Deploy monitoring platform.
    Configure log collection.
    Connect Windows systems.
    Connect Linux systems.
    Connect firewall.
    Create dashboards.
    Configure alerts.
    Identify important security events.

Monitor things such as:

    Failed logins
    Successful logins
    Privilege changes
    New accounts
    Suspicious network activity
    Firewall blocks

Deliverables

    Working monitoring environment
    Security dashboard
    Log-collection architecture
    Detection rules
    Monitoring documentation

End-of-week question:


Week 10 — Controlled Security Testing & Incident Response
Main goal: Prove that your security controls actually work.

    Conducted tests and scans are only in my PERSONAL lab environment.

Test 1 — Authentication attack

Generate repeated failed authentication attempts.


Test 2 — Network scanning

Perform an authorized network/service scan.



Test 3 — Unauthorized network access

Attempt to access a restricted server from an unauthorized VLAN.



Test 4 — Privilege abuse

Simulate suspicious privileged activity.


Created incident-response process:


LESSONS LEARNED

Deliverables

    Security test plan
    Test results
    Screenshots/evidence
    Incident-response plan
    Sample incident report

End-of-week question:


Week 11 — Final Security Assessment & Validation

Main goal: Prove that the project made the network more secure.
Repeat Week 6 assessment.

Compare-

Before:

After:

Also test:

    VLAN isolation
    Firewall rules
    Account controls
    Monitoring
    Detection
    Incident response

Deliverables

    Final vulnerability assessment
    Before/after comparison
    Security validation report
    Updated risk register
