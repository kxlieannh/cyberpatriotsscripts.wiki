# Linux Branch Scripts

Updated: (11/22/24) [kxlieannh](https://github.com/kxlieannh)

Welcome to the Linux Scripts section of our GitHub Wiki! This page contains a collection of essential Bash scripts designed to enhance system security, streamline administrative tasks, and optimize performance for Linux environments.

These scripts are tailored for use in CyberPatriot competitions and general system hardening, helping ensure that your Linux systems remain secure, efficient, and compliant with best practices. Each script is documented with clear instructions, explaining its purpose, functionality, and real-world applications.

Whether you're automating firewall configuration, disabling unnecessary services, or conducting system audits, this section provides the tools and knowledge you need to manage Linux environments effectively. Explore the scripts, understand their usage, and contribute to improving our collective security standards!


## audit.sh 

### Purpose of Script:

This Bash script is designed to install and run a system audit using Lynis, a security auditing tool for Unix-based systems.

### Use Cases:

* CyberPatriot Competitions: Ensures Linux systems are properly hardened and secure.
* Routine Security Checks: Helps system administrators regularly monitor system health.
* Vulnerability Assessment: Identifies potential issues that could be exploited by attackers.

### Output:

Lynis generates a detailed report summarizing:

* Security issues detected
* System hardening recommendations
* Overall system security status

## clamAV.sh 

### Purpose of Script:

This Bash script sets up ClamAV, an open-source antivirus engine, on a Linux system. It automates the installation, configuration, and scheduling of daily antivirus scans.

### What ClamAV Does:

* Virus Detection: Scans files and directories for known malware, trojans, and viruses.
* Log Generation: Records detailed scan results, including detected threats and errors.
* Automated Updates: Keeps virus definitions current to detect the latest threats.

### Use Cases:

* CyberPatriot Competitions: Ensures systems are free from malware and compliant with security standards.
* System Maintenance: Provides continuous monitoring for malware threats on Linux servers or desktops.
* Automated Protection: Daily scans help identify and address potential risks early.

### Output:

Logs: Detailed logs are saved in /var/log/clamav/daily_scan.log.

Cron Status: The cron job ensures scans run automatically every day.

## disable2.sh

### Purpose of Script:

This Bash script is designed to disable and stop unnecessary services on a Linux system. Disabling unused services enhances system security and performance by reducing potential attack surfaces and resource consumption.

### What the Services Are:

* CUPS (Common Unix Printing System):
Manages printing services. Unnecessary on systems without printers.

* Avahi Daemon:
Facilitates local network service discovery (like Apple's Bonjour). Often unnecessary in secure environments.

* Bluetooth Service:
Manages Bluetooth devices. Disable if Bluetooth is not needed.

### Use Cases:

* CyberPatriot Competitions: Ensure only essential services are running, reducing potential vulnerabilities.
* Server Hardening: Disable services that are not required in server environments.
* Resource Optimization: Free up system resources by stopping unused services.

### Output:
* Success Messages: Confirms when each service is disabled and stopped.
* Error Messages: Informs if a specified service is not installed or found.

## firewall.sh

### Purpose of Script:

This Bash script sets up and configures UFW (Uncomplicated Firewall) on a Linux system. It ensures that only essential traffic is allowed, securing the system by controlling incoming and outgoing network connections.

### What UFW Does:

* Simplifies Firewall Management: Provides a straightforward way to manage iptables rules.
* Protects Against Unauthorized Access: Controls which services can be accessed from outside the system.
* Ensures System Security: By blocking all incoming connections except necessary ones, it minimizes the attack surface.

### Use Cases:

* CyberPatriot Competitions: Helps secure competition systems by ensuring only critical ports are open.
* Server Hardening: Protects servers by controlling access to services like SSH and web servers.
* Desktop Security: Provides basic protection against network-based attacks on personal or work systems.

### Output:

* Confirmation Messages: Displays progress updates as each step is executed.
* Firewall Status: After running the script, use sudo ufw status to verify the rules.




