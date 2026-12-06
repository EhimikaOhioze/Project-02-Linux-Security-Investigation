Project 2: Linux System Administration & Security Investigation

Project Overview
This project documents seven practical areas of Linux system administration and security investigation performed in a Kali Linux virtual machine running in VMware Workstation.
The exercises use Linux command-line tools to inspect account identity, file permissions, running processes, system services, network interface and socket information, system logs, and startup and scheduled-task locations.

Lab Environment
Operating system: Kali Linux
Virtualisation platform: VMware Workstation
Environment: Personal virtual laboratory
Command-line interface: Linux terminal

Project Modules:

Module 1 — User and Group Management
Commands
```bash
whoami
id
groups
```
Recorded observations
The active account shown was `root`.
The `id` output showed UID 0 and GID 0, with root group membership.
The `groups` output displayed `root`.
Screenshots: `Screenshots/Module 1 - User and Group Management/`

Module 2 — File Permissions and Access Control
Commands shown
```bash
ls -l
ls -l /etc/passwd
ls -l /etc/shadow
stat /etc/passwd
sudo -u nobody test -r /etc/shadow
sudo -u nobody test -r /etc/passwd
```
Recorded observations
`/etc/passwd` was shown with mode `0644` (`-rw-r--r--`), owned by `root:root`.
`/etc/shadow` was shown with more restrictive permissions and ownership `root:shadow`.
The read-access test reported `/etc/shadow` as not readable by `nobody`.
The read-access test reported `/etc/passwd` as readable by `nobody`.
Screenshots: `Screenshots/Module 2 - File Permissions and Access Control/`

Module 3 — Process Monitoring
Commands
```bash
top
ps
ps aux
```
The screenshots show a live process view, the current terminal process listing, and a broader process snapshot.
Screenshots: `Screenshots/Module 3 - Process Monitoring/`

Module 4 — Linux Service Investigation
Commands
```bash
systemctl list-unit-files --type=service --state=enabled
systemctl --type=service --state=running
systemctl status open-vm-tools
```
Recorded observations
The enabled-service listing reported 18 service unit files.
The running-service listing reported 20 loaded units.
`open-vm-tools.service` was shown as enabled and active (running).
Screenshots: `Screenshots/Module 4 - Linux Service Investigation/`

Module 5 — Network Interface and Socket Investigation
Module command set
```bash
ip a
ss -tuln
ss -tun
ss -tulnp
watch -n 2 ss -tun
```
The supplied screenshots directly show `ss -tun` and the repeated socket view using `watch -n 2 ss -tun`. The captured output displays a UDP entry using local port 68 and peer port 67, associated with DHCP client/server communication.
Evidence note: Separate output screenshots for `ip a`, `ss -tuln`, and `ss -tulnp` were not visible in the supplied 20-image set. The public copies redact private local and peer IP addresses.
Screenshots: `Screenshots/Module 5 - Network Interface and Socket Investigation/`

Module 6 — System Log Investigation
Commands
```bash
journalctl -p err -n 20
journalctl
ls /var/log
```
The screenshots show recent error-priority journal entries, general system journal output, and the contents of `/var/log`. The displayed messages are system observations and should not be treated as proof of a security incident without further context.
Screenshots: `Screenshots/Module 6 - System Log Investigation/`

Module 7 — Startup Services and Scheduled Tasks
Commands and locations shown
```bash
ls -lah /etc/systemd/system
systemctl list-unit-files --type=service --state=enabled
crontab -1
/etc/cron.d
/etc/cron.daily
/etc/cron.hourly
/etc/crontab
```
The screenshots show systemd configuration entries, enabled services and cron-related locations. The recorded `crontab -1` attempt returned an invalid-option/usage message; it did not successfully display a user's crontab.
Screenshots: `Screenshots/Module 7 - Startup Services and Scheduled Tasks/`

Repository Structure
```text
Project 2/
├── README.md
├── Documentation/
│   └── Project 2 Technical Report.docx
└── Screenshots/
    ├── Module 1 - User and Group Management/
    ├── Module 2 - File Permissions and Access Control/
    ├── Module 3 - Process Monitoring/
    ├── Module 4 - Linux Service Investigation/
    ├── Module 5 - Network Interface and Socket Investigation/
    ├── Module 6 - System Log Investigation/
    └── Module 7 - Startup Services and Scheduled Tasks/
```
Consolidated Findings
User and groups: The captured terminal session was running as `root` (UID 0, GID 0).
File permissions: `/etc/passwd` was shown with mode `0644`; `nobody` could read it but could not read `/etc/shadow` in the captured tests.
Processes: `top`, `ps` and `ps aux` were used to inspect process activity.
Services: The screenshots showed 18 enabled service unit files, 20 running service units, and `open-vm-tools` active and running.
Network sockets: The supplied network evidence showed a UDP entry using local port 68 and peer port 67, plus a repeated socket view using `watch`.
System logs: Recent error-priority journal entries, general journal output and `/var/log` contents were reviewed.
Startup and scheduled tasks: Systemd configuration and cron-related locations were inspected; the `crontab -1` attempt returned usage information.

Conclusion
This project provided practical exposure to seven areas of Linux host administration and investigation in a Kali Linux virtual machine. The captured evidence demonstrates account and permission checks, process and service inspection, socket observation, journal review, and examination of startup and scheduled-task locations.
The work demonstrates foundational skills in collecting and interpreting Linux host information and considering its security relevance. These skills support entry-level SOC work, where analysts may need to examine endpoint activity, review system configuration, and document evidence clearly.