# Windows Branch Scripts

Welcome to the Windows Scripts Repository! This collection is designed to provide Windows administrators, cybersecurity enthusiasts, and CyberPatriot participants with powerful and easy-to-use scripts. Whether you’re a beginner exploring Windows Batch scripting or an experienced professional looking to streamline tasks, this repository offers tools to automate processes, audit systems, and troubleshoot effectively.

The primary goal of this repository is to simplify common tasks for system administration and security auditing. By using these scripts, you can quickly gather system information, identify potential vulnerabilities, and manage your environment more efficiently. The repository is especially valuable for cybersecurity teams, offering tools tailored to the needs of competitions like CyberPatriot, while also serving as a great educational resource for learning scripting basics.

This repository includes a wide range of scripts designed to tackle different challenges. For example, the System Audit Script gathers critical information, such as user accounts, installed software, running processes, open network ports, and firewall configurations. Additional scripts focus on user account management, network diagnostics, system cleanup, and startup or service management. Each script is well-documented, making it easy to understand its purpose and how to use it effectively.

We encourage community contributions to make this repository even more versatile. If you have ideas for new scripts or improvements to existing ones, feel free to fork the repository, make your changes, and submit a pull request. We value collaboration and aim to create a comprehensive resource for everyone in the Windows scripting community.

## winaudit.ps1

### Purpose of Script:

The script is designed to perform a basic audit of a Windows system by gathering and saving critical system information into a text file (audit_report.txt). This helps system administrators, security teams, or CyberPatriot participants quickly assess a machine's state for troubleshooting, security evaluations, or general documentation.

### Use Cases:

* System Auditing for Security: 

Quickly assess potential vulnerabilities like unknown user accounts, unnecessary software, or improperly configured startup programs.
Identify open network ports and firewall configurations that could expose the system.

* Incident Response

Collect key information about a system for analysis during or after a security breach.

* System Maintenance

Document system configurations before making significant changes, enabling rollback if issues arise.

* CyberPatriot Competitions

Generate reports to ensure compliance with competition rules or to check for unauthorized changes.

* Training and Education

Teach new team members how to audit and understand system configurations.

The script generates a file named audit_report.txt in the same directory as the script. The output is formatted into distinct sections, each providing specific details about the system:

### Output:

* System Information

Captures a detailed summary of the system, including OS version, system architecture, memory, and hardware information.

* User Accounts

Lists all user accounts on the system, aiding in the identification of unauthorized or redundant accounts.

* Installed Software

Lists all software installed, including names and versions, useful for identifying outdated or unnecessary programs.

* Running Processes

Displays all processes running on the system, which can be cross-checked for anomalies or malware.

* Startup Programs

Shows all programs configured to run at startup, useful for identifying potential performance bottlenecks or malicious entries.

* Open Network Ports

Lists all active network connections and open ports, helping identify potential vulnerabilities or unusual network activity.

* Firewall Configuration

Displays the current configuration of the Windows Firewall for all profiles (domain, private, and public).

## windef.ps1

Purpose of script:

The primary goal of this script is to automate Windows Defender maintenance tasks, making it easy for users to ensure their system's defenses are active and updated. By providing a streamlined process, the script reduces the likelihood of outdated definitions or missed scans, which could leave a system vulnerable to malware.

Use cases:

* Routine System Security Maintenance

Quickly verify that Windows Defender is active and functioning properly.
Ensure the latest virus definitions are downloaded to protect against emerging threats.

* Incident Response

Use the script as part of a quick remediation process to check for threats on a potentially compromised machine.

* CyberPatriot Competitions

Automate the verification and basic maintenance of Windows Defender as part of the competition checklist.

* IT Support and Training

Teach users and team members how to leverage PowerShell for system security management.

Output:

* Defender Status Check

Confirms whether Windows Defender is enabled. If not, the script exits with a message prompting the user to enable it.

* Definition Update

Ensures the latest virus definitions are installed. Successful updates are acknowledged, while errors are reported.

* Quick Scan Execution

Performs a quick scan of the system, providing feedback on the scan's completion or any encountered errors.

## winpass.ps1

### Purpose of script:

The primary purpose of this script is to automate the configuration of Windows password and account lockout policies. These settings play a vital role in maintaining secure authentication mechanisms, preventing brute force attacks, and ensuring compliance with organizational security policies.

Use cases:

* Security Hardening

Implement stringent password policies to comply with security standards such as CIS benchmarks, NIST guidelines, or organizational policies.

* Incident Prevention

Reduce the risk of unauthorized access by enforcing account lockouts after multiple failed login attempts.

* CyberPatriot Competitions

Quickly configure password policies to align with competition requirements.

* IT Administration

Simplify the application of consistent password policies across multiple systems.

* Compliance Enforcement

Ensure systems meet regulatory or organizational security requirements for password policies.

## Output:

The script applies the following policies:

### Password Policies

Minimum Password Length: Ensures passwords are at least 12 characters (configurable).
Maximum Password Age: Requires users to change passwords every 90 days.
Minimum Password Age: Prevents users from changing passwords too frequently (set to 1 day).
Password History Size: Remembers the last 24 passwords, preventing reuse.
Password Complexity: Enforces rules requiring the use of uppercase, lowercase, numbers, and special characters.

### Account Lockout Policies

Lockout Threshold: Locks accounts after 5 invalid login attempts.
Lockout Duration: Keeps accounts locked for 30 minutes.
Reset Lockout Counter: Resets the invalid login attempt counter after 30 minutes.

### winfire.ps1

This PowerShell script is designed to configure and enhance the security of Windows Firewall settings. By automating the setup of critical firewall rules and logging, the script ensures a robust defense against unauthorized access and potential threats. It is ideal for system administrators, cybersecurity professionals, and anyone seeking to harden their system's network security posture.

### Use Cases

* Baseline Firewall Configuration

Quickly apply consistent security settings for all network profiles (Domain, Private, and Public).

* System Hardening

Disable file and printer sharing to minimize unnecessary exposure.
Block ports or services known to be vulnerable, such as Telnet (port 23) and FTP (port 21).

* Security Monitoring and Auditing

Enable detailed logging for dropped packets, aiding in detecting and troubleshooting suspicious activity.

* Custom Security Needs

Create specific rules for unique organizational requirements, such as blocking Windows Management Instrumentation (WMI) on Public networks.

* CyberPatriot Competitions

Apply secure firewall settings to meet competition guidelines efficiently.

### Output:

* Confirmation messages for each configuration step, such as enabling the firewall, setting default connection rules, and applying custom rules.

* Firewall logs stored at C:\Windows\System32\LogFiles\Firewall\pfirewall.log, containing details of blocked packets.

* Firewall profile settings displayed at the end of the script, showing the applied configurations.

## winlsp.ps1

### Purpose of Script:

This PowerShell script is a comprehensive toolkit for implementing critical security measures on a Windows system. It provides a collection of functions to address key vulnerabilities and enforce system hardening best practices. Designed for system administrators and security professionals, the script automates tedious configuration tasks, ensuring a consistent and secure environment.

### Use Cases:

* Hardening Standalone Systems

Strengthen security settings on personal or enterprise systems to reduce attack surfaces.

* Policy Enforcement in Managed Environments

Deploy uniform security configurations across multiple endpoints in a corporate or educational setting.

* Incident Response and Forensics

Quickly lock down systems during incident response scenarios to minimize potential exposure.

* Preparation for Cybersecurity Competitions

Apply stringent policies to meet competition guidelines, such as those in CyberPatriot.

### Output:

* Disabled Administrator and Guest accounts.

* Blocked Microsoft accounts.

* Renamed Administrator and Guest accounts.

* Restricted blank passwords to console logon.

* Limited media formatting and printer driver installation to admins.

* Disabled SMBv1.

* Restricted CD-ROM access to local users.

* Adjusted logon policies (e.g., CTRL+ALT+DEL required, no last user display).

* Set password expiration warning to 5 days.

* Restricted anonymous network access.

## winrdp.ps1

### Purpose of Script

The script is used to enable or disable Remote Desktop Protocol (RDP) on a Windows machine by modifying a registry key.

### Use cases

* Enable RDP: When remote administration or troubleshooting is required, and you need to allow access to the system using Remote Desktop.

* Disable RDP: To enhance security by preventing remote access when it is not required.

### Output:

Enable RDP:
Displays a confirmation message that the registry key has been successfully added.
Example: `The operation completed successfully.`

Disable RDP:
Displays a confirmation message that the registry key has been successfully added.
Example: `The operation completed successfully.`

## autotaskscan.ps1

### Purpose of Script

This PowerShell script is designed to create and register a scheduled task that runs a custom script (ProcessScan.ps1) every hour. Below are details about its purpose, use cases, and output:

Use Cases

* Monitoring System Processes:

Regularly checks for abnormal or unauthorized processes that might indicate malware or unauthorized activity.

* Incident Response:

Automates a first layer of detection, complementing other security tools in identifying anomalies.

* Forensic Data Collection:

Captures process details for analysis during specific time intervals to track trends or suspicious patterns.

* Routine Maintenance:

Ensures compliance with organizational policies by flagging non-compliant processes.

* CyberPatriot or Similar Competitions:

Enforces best practices by ensuring continuous monitoring of a competition environment.

