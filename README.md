# Daniel Kosatka

Final-year BSc (Hons) Cybersecurity student at the University of Lancashire (NCSC-certified degree), predicted a First. I'm interested in cloud security and detection engineering, and I'm looking for a graduate or entry-level role starting in 2027.

[LinkedIn](https://www.linkedin.com/in/kosatkadaniel) | Manchester / Preston, UK

## Projects

### [CloudTrail Sentinel](https://github.com/danielkosatka/cloudtrail-sentinel)

[![tests](https://github.com/danielkosatka/cloudtrail-sentinel/actions/workflows/tests.yml/badge.svg)](https://github.com/danielkosatka/cloudtrail-sentinel/actions/workflows/tests.yml)

A Python pipeline that reads AWS CloudTrail logs, converts them to one event format and checks them against YAML detection rules mapped to MITRE ATT&CK. It runs on bundled sample logs, so you can try it without an AWS account.

- Six rules so far, covering root account use, logging or GuardDuty being switched off, console logins without MFA, admin policies being attached and activity in unapproved regions
- 75 pytest tests, run on every push with GitHub Actions
- Next: brute-force and public S3 bucket rules, storage in DuckDB and a dashboard

`Python` `AWS CloudTrail` `YAML` `MITRE ATT&CK` `pytest` `GitHub Actions`

### [Kubernetes security lab](https://github.com/danielkosatka/k8s-security-lab)

A 3-node k3s cluster on an isolated network, built with Ansible from a separate management host.

- SSH by key only, with password and root login disabled on every node
- `labcheck.py` checks ping, SSH and the Kubernetes API on all nodes
- Next: CIS benchmark hardening, admission policies and runtime detection with Falco

`Kubernetes` `Ansible` `Linux` `Python` `VMware`

### Dissertation: finding AWS misconfigurations with rules and with an LLM

Comparing Python rules based on Prowler's checks with a Llama model running locally, using IAM, S3 and security group misconfigurations mapped to the CIS AWS Foundations Benchmark. In progress, due spring 2027.

### Coursework

| Project | What it is |
|---|---|
| [School network lab](https://github.com/danielkosatka/enterprise-network-deployment) | Windows Server Active Directory with two domain controllers, an LDAP-authenticated web proxy and Nagios XI monitoring |
| [Smart campus manager](https://github.com/danielkosatka/iot-device-management-cpp) | C++ command-line app for managing devices by room, using the Factory Method pattern |

## Skills

| | |
|---|---|
| Security | Detection rules, MITRE ATT&CK, log analysis, malware analysis (Ghidra, FLARE VM), penetration testing labs (Nmap, Hydra), EnCase, ISO 27001 and NIST CSF risk assessment |
| Cloud and infrastructure | AWS CloudTrail and IAM, Azure VMs, Docker, Kubernetes (k3s), Ansible, Linux, Windows Server, Active Directory |
| Code | Python, C++, SQL, PHP, JavaScript, Git |
| Learning now | Terraform, Prowler, CompTIA Security+ |
