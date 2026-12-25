# Wazuh-SIEM-Network-Security-Monitoring-Home-Lab
This project demonstrates the deployment and configuration of a centralized Security Information and Event Management (SIEM) platform within a residential home lab environment.
Wazuh was deployed directly on an Ubuntu Server to provide endpoint security monitoring, vulnerability detection, file integrity monitoring, security configuration assessments, and centralized security event analysis.

Additionally, Pi-hole was configured to provide centralized DNS filtering and DHCP services, improving network visibility and client management.

Project Objectives

Deploy and administer a self-hosted SIEM platform.

Establish centralized endpoint security monitoring.

Identify software vulnerabilities and security misconfigurations.

Monitor authentication events and system activity.

Implement file integrity monitoring.

Centralize DNS and DHCP management.

Develop practical security operations and incident investigation skills.

Technologies Used

Technology

Purpose

Wazuh 5.0

SIEM and endpoint security monitoring

Ubuntu Server

Server operating system

Dell OptiPlex

Physical server infrastructure

Wazuh Indexer

Security event indexing and storage

Wazuh Dashboard

Security visualization and investigation

Pi-hole

DNS filtering and DHCP management

SonicWall

Perimeter network security

Synology NAS

Server data and configuration backups

Windows

Endpoint monitoring

macOS

Endpoint monitoring

Linux

Endpoint and server monitoring

Infrastructure Architecture

Internet
    |
SonicWall Firewall
    |
Local Area Network
    |
    +-- File Server
    |   +-- Wazuh Manager
    |   +-- Wazuh Indexer
    |   +-- Wazuh Dashboard
    |
    +-- Network Server
    |   +-- Pi-hole DNS
    |   +-- Pi-hole DHCP
    |   +-- Wazuh Agent
    |
    +-- Windows Endpoint
    |   +-- Wazuh Agent
    |
    +-- macOS Endpoint
    |   +-- Wazuh Agent
    |
    +-- Synology NAS
    |
    +-- Mobile and IoT Devices

Implementation

Server Preparation

Evaluated CPU, memory, and storage utilization.

Verified SSD health using SMART diagnostics.

Installed operating system updates.

Expanded available system storage using Logical Volume Management (LVM).

Backed up critical server data and configuration files to a Synology NAS using rsync.

Identified and resolved potential service port conflicts before deployment.

Wazuh SIEM Deployment

Installed Wazuh using an all-in-one deployment architecture.

Configured the Wazuh Manager, Indexer, and Dashboard.

Established HTTPS dashboard access.

Rotated default administrator credentials.

Verified service availability and resource utilization.

Enrolled Windows, macOS, and Linux endpoints.

Endpoint Security Monitoring

Implemented centralized monitoring capabilities, including:

Authentication and privilege escalation events.

File integrity monitoring.

Software vulnerability detection.

Security configuration assessments.

System activity monitoring.

MITRE ATT&CK technique mapping.

Threat intelligence and indicator-of-compromise monitoring.

Pi-hole DNS and DHCP Administration

Configured Pi-hole as a centralized DNS filtering and DHCP server.

Capabilities include:

DNS query logging and analysis.

Domain filtering and blocking.

DHCP address assignment.

Client hostname and IP address visibility.

MAC address and DHCP lease tracking.

Centralized network client management.

Custom Log Integration Development

Initiated development of a custom Pi-hole integration for Wazuh.

Configured the Linux Wazuh agent to collect Pi-hole logs.

Verified agent access to DNS and DHCP log files.

Investigated Wazuh event classification and indexing.

Created a custom YAML-based DNS decoder.

Explored the Wazuh Draft, Test, and Custom ruleset lifecycle.

Custom decoder validation and production deployment remain future development objectives. DNS and DHCP monitoring currently remain available through the Pi-hole dashboard.

Skills Demonstrated

Linux server administration

SIEM deployment and administration

Endpoint security monitoring

Vulnerability management

Security event analysis

DNS and DHCP administration

Network security

Log collection and normalization

YAML configuration

Storage and resource management

Backup and recovery

Technical troubleshooting

Infrastructure documentation

Project Status

Component

Status

Server preparation

Complete

Wazuh deployment

Complete

Endpoint enrollment

Complete

File integrity monitoring

Operational

Vulnerability detection

Operational

Security configuration assessment

Operational

Pi-hole DNS filtering

Operational

Pi-hole DHCP services

Operational

Custom DNS decoder

In development

Centralized DNS event indexing

Planned

Future Enhancements

Custom DNS and DHCP event normalization.

Automated security detection rules.

Security incident investigation exercises.

Authentication monitoring and alert triage.

Log retention and storage optimization.

Dedicated security monitoring dashboards.

Additional network security integrations.

Vulnerability remediation and verification.

Conclusion

This project provides a practical environment for developing systems administration, network security, and defensive cybersecurity skills.

The infrastructure serves as an ongoing home lab for exploring security operations, vulnerability management, centralized monitoring, and detection engineering.
