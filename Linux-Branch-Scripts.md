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

## mp3.sh


### Purpose of Script:

This Bash script is designed to find and delete all .mp3 files within a specified directory and its subdirectories. It automates the removal process, ensuring that unwanted audio files are efficiently cleaned from the system.

### Use Cases:

* Storage Cleanup: Remove unwanted or redundant .mp3 files to free up disk space.
* Compliance in Secure Environments: Ensure that no media files are present on sensitive systems.
* Automated Maintenance: Regularly clean specific directories as part of system maintenance tasks.

### Output:

Confirmation Message: Displays a message after the .mp3 files are deleted, indicating the process's completion.

### Important Considerations:

* Data Safety: Ensure you have backups before running the script, as it permanently deletes files.
* Correct Directory Path: Double-check the DIRECTORY variable to avoid unintended deletions.
* Permissions: Run the script with appropriate permissions (sudo) if files require elevated privileges for deletion.

## password.sh

### Purpose of Script:

This Bash script is designed to configure password policies on a Linux system. It sets stricter password rules, installs necessary security packages, and ensures that users adhere to best practices for password management. Additionally, it creates a new user with these policies enforced.

### What These Policies Achieve:

* Enhanced Security: Enforces strong, regularly updated passwords, reducing the risk of brute-force attacks.
* Compliance: Aligns with cybersecurity standards and best practices.
* User Accountability: Ensures users create and maintain secure passwords.

### Use Cases:

* CyberPatriot Competitions: Enforce strict password policies to meet competition guidelines.
* System Hardening: Implement on production servers to improve security posture.
* Corporate Environments: Ensure all users adhere to organizational password standards.

### Output:

* System Messages: Display progress and confirmation messages during each step.
* User Prompt: Asks for a username when creating a new user.

## root.sh

Purpose of Script:
This Bash script enhances SSH security by disabling root login over SSH. Preventing direct root access via SSH minimizes the risk of unauthorized access and brute-force attacks, improving the overall security of the system.


### Purpose of the Script
This Bash script enhances SSH security by disabling root login over SSH. Preventing direct root access via SSH minimizes the risk of unauthorized access and brute-force attacks, improving the overall security of the system.

### What Disabling Root SSH Login Achieves:
* Reduces Attack Surface: Prevents attackers from directly targeting the root account.
* Enhances Security: Forces users to log in with regular accounts and use sudo for administrative tasks.
* Encourages Best Practices: Promotes the principle of least privilege by limiting direct root access.

### Use Cases:

* CyberPatriot Competitions: Ensures compliance with security guidelines and reduces vulnerabilities.
* Server Hardening: Essential for production servers to protect against unauthorized access.
* Enterprise Environments: Implements security policies that align with organizational standards.

### Important Considerations:

* Test Access: Ensure you can still access the server using a non-root user before applying this change.
* Backup Configuration: Back up the /etc/ssh/sshd_config file before making changes.
* Non-root User Access: Verify that at least one non-root user has SSH access with sudo privileges.

### Verification:

After running the script, you can verify the SSH configuration by:

`sudo sshd -t  # Checks SSH configuration for syntax errors`

`sudo grep PermitRootLogin /etc/ssh/sshd_config  # Confirms the setting change`

## ssh.sh

### Purpose of Script:

This Bash script enhances SSH security by disabling root login, enforcing key-based authentication, and disabling password-based authentication. These measures significantly strengthen the system's defense against unauthorized SSH access.

### What This Script Achieves:
* Eliminates Password-based Attacks: Prevents brute-force attacks on password-protected accounts.
* Reduces Root Account Risks: Disabling root SSH access minimizes the risk of system compromise.
* Promotes Key-based Authentication: Enhances security by requiring SSH keys, which are harder to compromise than passwords.

### Use Cases:
* CyberPatriot Competitions: Ensures compliance with competition rules regarding secure SSH configurations.
* Production Servers: Protects critical systems by enforcing strict SSH access controls.
* Enterprise Environments: Implements best practices for remote server administration.

### Important Considerations:
* Key Deployment: Ensure all users have SSH keys set up before disabling password authentication.
* Access Test: Verify that you can access the system with an SSH key-based login before applying these changes.
* Backup Recovery: Use the backup file (/etc/ssh/sshd_config.bak) to restore the original configuration if issues arise.

### Verification:
After running the script, confirm the changes by checking the SSH configuration:
`sudo grep -E "PermitRootLogin|PasswordAuthentication|PubkeyAuthentication" /etc/ssh/sshd_config`

sysupdates.sh


### Purpose of Script:
This Bash script automates the process of updating and upgrading a Linux system. It ensures that all installed packages are up-to-date, performs a distribution upgrade, and cleans up unnecessary files, maintaining system efficiency and security

### What This Script Achieves:

* Ensures System Security: Regular updates protect against vulnerabilities by installing security patches.
* Optimizes Performance: Keeps software updated with the latest features and performance improvements.
* Maintains System Hygiene: Cleans up unnecessary files to prevent disk space issues.

### Use Cases:

* CyberPatriot Competitions: Ensures systems are fully patched and compliant with competition guidelines.
* Routine Maintenance: Automates system updates for servers and personal computers.
* System Hardening: Keeps packages up-to-date to mitigate potential security risks.

### Important Considerations:
* Backup Critical Data: While updates are usually safe, it's good practice to back up important data before performing major upgrades.
* Monitor for Errors: Review the output during the update process to catch any potential issues or conflicts.
* Network Connectivity: Ensure the system has a stable internet connection to download updates.

### Verification:

After running the script, you can verify that the system is updated by:

`sudo apt list --upgradable  # Check if any packages remain upgradable`

## userman.sh

### Purpose of Script:

This Bash script strengthens user account security by enforcing strong password policies, locking inactive accounts, and removing unnecessary user accounts. These measures help prevent unauthorized access and ensure compliance with security best practices.

### What This Script Achieves:

* Enforces Strong Passwords: Ensures all user accounts have passwords that meet strict complexity requirements.
* Reduces Attack Surface: Locks unused accounts to prevent unauthorized access through inactive or default users.
* Maintains User Integrity: Removes unnecessary accounts to limit the number of potential entry points for attackers.

### Use Cases:

* CyberPatriot Competitions: Helps meet competition guidelines for user account security and management.
* System Hardening: Strengthens security on servers and personal systems by enforcing robust password policies and managing accounts.
* Corporate Environments: Ensures compliance with organizational policies regarding password strength and user account management.

### Verification:

Check Password Policy: Verify that the password policy has been applied:

`grep -E 'minlen|dcredit|ucredit|ocredit|lcredit' /etc/security/pwquality.conf`

Check Locked Accounts:

`sudo passwd -S <username>`

Review Remaining Users:

`getent passwd {1000..60000}`
