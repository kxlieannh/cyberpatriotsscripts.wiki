Updated: (11/22/24) [kxlieannh](https://github.com/kxlieannh)

Welcome to the Linux Scripts section of our GitHub Wiki! This page contains a collection of essential Bash scripts designed to enhance system security, streamline administrative tasks, and optimize performance for Linux environments.

These scripts are tailored for use in CyberPatriot competitions and general system hardening, helping ensure that your Linux systems remain secure, efficient, and compliant with best practices. Each script is documented with clear instructions, explaining its purpose, functionality, and real-world applications.

Whether you're automating firewall configuration, disabling unnecessary services, or conducting system audits, this section provides the tools and knowledge you need to manage Linux environments effectively. Explore the scripts, understand their usage, and contribute to improving our collective security standard.

## apparm.sh

This Bash script is designed to install, enable, and start AppArmor on a Linux system, ensuring that it provides an additional layer of security by enforcing mandatory access controls for applications.

### Purpose of AppArmor:
* Application Security: AppArmor enforces security policies for individual programs, limiting their access to files, system resources, and capabilities.
* Mandatory Access Control (MAC): Defines rules that restrict what applications can do, reducing the impact of potential exploits.

### When to Use:
* Securing Servers or Desktops: Protect critical services (e.g., web servers, databases) by defining strict access policies.
* Compliance: Helps meet security requirements for environments needing additional access control.
* Defense Against Exploits: Limits the damage that vulnerable applications can cause if compromised.

### Output:
* Installation Steps: The script installs the apparmor and apparmor-utils packages if not already installed.
* Service Enablement: The systemd command creates a symlink, ensuring AppArmor starts automatically at boot.
* Success Message: The final echo confirms that AppArmor has been enabled.

## disableusb.sh

### Script Purpose:

This script disables USB storage devices on a Linux system by blacklisting the usb-storage kernel module. This prevents unauthorized data transfers and USB-based attacks.

### Use Cases:

* Prevent Unauthorized Access: Blocks data exfiltration and malware introduction via USB drives.
* Meet Security Requirements: Helps comply with hardening tasks related to removable media.
* Protect Critical Systems: Demonstrates real-world skills by controlling device access in high-security environments.

### Output: 

`Disabling USB storage...`

`blacklist usb-storage`

`update-initramfs: Generating /boot/initrd.img-<kernel_version>`

`USB storage disabled successfully!`

## fail2ban.sh

### Script Purpose:

This script installs and enables Fail2Ban, a tool that protects Linux systems from brute-force attacks by monitoring logs and blocking suspicious IP addresses.

### Use Cases:

* Prevent Brute-Force Attacks: Automatically blocks IPs attempting repeated failed logins (e.g., SSH, web services).
* Meet Security Requirements: Helps fulfill tasks related to intrusion detection and response.
* Demonstrate Advanced Security Controls: Shows knowledge of real-world tools for threat mitigation and system hardening.

### Output:

* Installing and configuring Fail2Ban...
* Shows package installation progress and service setup details.
* Fail2Ban installed and configured successfully

## logbadconnect.sh

### Script Purpose:

Configures iptables to log and drop unauthorized or invalid network connections, enhancing network security.

### Use Cases:

* Monitor Network Activity: Logs suspicious connection attempts for review.
* Meet Logging Requirements: Ensures compliance with logging and auditing tasks.
* Enhance Firewall Security: Demonstrates advanced firewall configuration to protect against unauthorized access.

### Output:

* Setting up logging for unauthorized connections...
* Shows creation and activation of iptables logging rules.
* Logging for unauthorized connections set up successfully!

## scanbadprocesses.sh

### Script Purpose:

Scans for unusual processes by checking resource usage (top memory-consuming processes) and identifies unusual network activity, specifically on common ports (HTTP, HTTPS, SSH). This helps detect potential malicious or unauthorized processes and network connections.

### Use Cases:

* Monitor System Integrity: Identifies potentially suspicious processes or unusual network connections.
* Meet Security Guidelines: Helps fulfill competition tasks related to system monitoring and security audits.
* Detect Malicious Activity: Detects abnormal behavior or unauthorized services that may indicate a compromise.

### Output:

* Scanning for unusual processes and network activity...
* Displays a list of top memory-consuming processes.
* Displays network activity on ports 80, 443, and 22 (commonly used for HTTP, HTTPS, and SSH).
* Scan completed!

## secboot.sh

### Script Purpose:

Installs and configures Secure Boot on a Linux system, ensuring that only trusted bootloaders and kernel modules are allowed to load during the system boot process. This prevents the execution of unauthorized or malicious code at startup.

### Use Cases:

* Prevent Rootkits and Malware: Ensures only trusted, signed bootloaders and kernel modules can be executed.
* Meet Hardening Guidelines: Complies with Secure Boot configurations outlined in competition tasks.
* Increase System Integrity: Protects against attacks that attempt to exploit vulnerabilities at boot or before the operating system fully loads.

### Output:

* Configuring secure boot settings...
* Installs grub-efi and shim-signed packages, required for enabling Secure Boot.
* Runs commands to install and configure the bootloader, then updates the grub configuration.
* Secure boot settings configured successfully!

## securesm.sh

### Script Purpose:

Secures the shared memory (/run/shm) by mounting it with the noexec and nosuid options, preventing the execution of binaries and avoiding the use of setuid programs in shared memory, which can be exploited by attackers.

### Use Cases:

* Prevent Exploits in Shared Memory: Blocks malicious executables in shared memory, reducing attack vectors.
* Meet Security Hardening Guidelines: Complies with system hardening tasks related to memory security.
* Enhance System Integrity: Secures critical memory areas to prevent privilege escalation or execution of harmful code.

### Output:

* Securing shared memory...
* Adds a new entry to /etc/fstab to configure tmpfs with security options (noexec, nosuid).
* Remounts the shared memory with these settings to apply the configuration.
* Shared memory secured successfully!


## userpass.sh

### Script Purpose:

Ensures that all existing users have passwords set and enforces password protection for all new users by modifying system configurations. It helps prevent unauthorized access to user accounts by requiring passwords for all accounts.

### Use Cases:

* Secure User Accounts: Ensures that all user accounts have passwords, reducing the risk of unauthorized access.
* Meet Security Policies: Helps comply with security requirements for user account management and password policies.
* Enforce Strong Authentication: Ensures new user accounts are required to have encrypted passwords, improving overall system security.

### Output:

* Ensuring all existing users have passwords...
* Checks each user to ensure they have a password set; prompts for a password if not.
* Enforcing password protection for all new users...
* Modifies `/etc/login.defs` to ensure new users must set a password using SHA512 encryption.
* All users are now password protected, and new users will be required to set a password.

## autoupdate.sh

### Script Purpose:

Installs and configures unattended-upgrades to automatically apply security updates to the system, ensuring that the system stays up to date with the latest security patches without manual intervention.

### Use Cases:

* Ensure Timely Security Updates: Automatically applies critical security patches, reducing the window of exposure to vulnerabilities.
* Meet Competition Requirements: Helps fulfill tasks related to keeping the system updated and secured.
* Maintain System Integrity: Ensures the system remains secure with minimal effort by automating the update process.

### Output:

* Configuring automatic updates...
* Installs the unattended-upgrades package.
* Configures it to automatically apply security updates.
* Automatic updates configured successfully!

## configlog.sh

### Script Purpose:

Installs and configures logrotate to manage and rotate system logs, ensuring that log files do not grow too large and that old logs are archived or deleted. This helps with system performance and maintaining log integrity for security auditing.

### Use Cases:

* Manage Log Files: Prevents log files from becoming too large, ensuring that logs are kept manageable for security auditing and troubleshooting.
* Meet Security and Compliance Standards: Helps fulfill tasks related to system monitoring and auditing requirements.
* Improve System Performance: Keeps disk usage under control by rotating and compressing old logs, ensuring system resources are optimized.

### Output:

Configuring log rotation...
Installs the logrotate package.
Configures log rotation by running the logrotate command on the default configuration file (/etc/logrotate.conf).
Log rotation configured successfully!

