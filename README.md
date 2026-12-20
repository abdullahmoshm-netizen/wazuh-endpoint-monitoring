# Windows Endpoint Monitoring & Wazuh SOC Lab

**Author:** ABDULLAH AL-METHAN  
**Project Type:** Hands-on Cybersecurity & Windows Endpoint Monitoring Lab

## 1. Project Overview

This project demonstrates the implementation of a Windows endpoint monitoring environment using Wazuh SIEM, Sysmon, Active Directory, DNS, and Group Policy.

The lab focuses on centralized security monitoring, endpoint event collection, file integrity monitoring, and security event detection.

## 2. Project Objectives

- Build a Windows Server domain environment.
- Configure Active Directory and DNS.
- Deploy Wazuh agents to Windows endpoints.
- Collect endpoint telemetry using Sysmon.
- Monitor file and system activity.
- Detect suspicious activities through Wazuh.
- Centralize security events and alerts.

## 3. Technologies & Tools

| Technology | Purpose |
|---|---|
| Windows Server | Domain infrastructure |
| Active Directory | Centralized identity management |
| DNS | Domain name resolution |
| Group Policy (GPO) | Centralized endpoint configuration |
| Wazuh SIEM | Security monitoring and threat detection |
| Wazuh Agent | Endpoint event collection |
| Sysmon | Detailed Windows system telemetry |
| MSI / MST | Agent installation customization |
| VirtualBox | Virtual lab environment |

## 4. Project Architecture

The lab consists of:

- Windows Server Domain Controller
- Windows client endpoints
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Sysmon-enabled Windows endpoints

**Management and monitoring flow:**

Windows Endpoints → Wazuh Agents → Wazuh Manager → Wazuh Indexer → Wazuh Dashboard

## 5. Implementation

### 5.1 Windows Domain Infrastructure
- Installed and configured Windows Server.
- Created the Active Directory domain.
- Configured DNS services.
- Organized domain users and computers.

### 5.2 Wazuh Deployment
- Installed Wazuh Manager, Indexer, and Dashboard.
- Configured Windows agent communication.
- Prepared MSI and MST installation packages.
- Configured Group Policy Software Installation for agent deployment.

### 5.3 Endpoint Monitoring
- Integrated Sysmon with Windows endpoints.
- Configured Wazuh agent event collection.
- Enabled File Integrity Monitoring (FIM).
- Monitored Windows security events.

### 5.4 Security Monitoring
- Reviewed endpoint events through the Wazuh Dashboard.
- Examined security alerts.
- Investigated monitoring and connectivity issues.

## 6. Security Monitoring Capabilities

- Windows Security Event Monitoring
- Sysmon Event Collection
- File Integrity Monitoring (FIM)
- Endpoint Visibility
- Security Alert Analysis
- Centralized Log Management

## 7. Repository Structure

```text
wazuh-endpoint-monitoring/
│
├── README.md
├── Install-Sysmon.cmd
├── ossec.conf.example
└── sysmonconfig.xml
```

Additional documentation and project screenshots will be organized in dedicated folders.

## 8. Project Documentation

The project documentation includes implementation screenshots, configuration examples, deployment procedures, and lab results.

## 9. Learning Outcomes

Through this project, I gained practical experience in:

- Windows Server administration
- Active Directory and DNS
- Group Policy management
- Wazuh SIEM deployment
- Windows endpoint monitoring
- Sysmon integration
- Security event investigation
- Troubleshooting and log analysis

## 10. Disclaimer

This project was developed in a controlled virtual lab environment for educational and professional development purposes.

All configurations and examples are intended for lab use and should be reviewed before production deployment.
