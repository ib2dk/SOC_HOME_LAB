# SOC Home Lab

## I Broke and Rebuilt My SOC Home Lab

What started as a simple experiment turned into a full SOC pipeline that now handles monitoring, triage, detection, and response — all from my laptop.

**The goal** was simple: create a **centralized platform** that collects logs from Windows machines, monitors network traffic, detects suspicious behavior, and stores everything in one place for investigation.

## Architecture
```
Windows 11  ─┐
DC 2025     ├── Wazuh Agent ──▶ Wazuh Manager (Ubuntu)
ADCS 2022   ┘                         │
                                      ▼
                                   Splunk


              All VM traffic
                   ↓
              Security Onion
          (Suricata + Zeek + PCAP)
```

## What this setup does

This lab captures:
- Endpoint logs from Windows VMs  
- Active Directory events  
- Network traffic using Security Onion  

All logs and alerts are centralized into Splunk for triage and investigation.

### Data sources
- Windows 11
- Windows Server 2025 (Domain Controller)
- ADCS 2022 (Active Directory Certificate Services)

### Processing pipeline
- Wazuh agents installed on Windows VMs  
- Wazuh Manager running on Ubuntu  
- Alerts and logs forwarded to Splunk  
- Network traffic monitored by Security Onion (Suricata + Zeek + PCAP)


## Why this architecture

I wanted a lab that reflects real-world SOC environments:

- **Wazuh** for endpoint security, log collection, and alerting  
- **Splunk** for centralized SIEM, dashboards, and investigations  
- **Security Onion** for network monitoring and packet capture  

This combination provides full visibility and allows for real SOC workflows such as alert triage, incident investigation, and threat hunting.
