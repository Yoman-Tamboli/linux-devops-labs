# Linux, Cloud & DevOps Troubleshooting Labs

A documented log of hands-on Linux system administration, networking, and AWS cloud troubleshooting scenarios.

---

## Completed Scenarios

### 1. Log & File Investigation ("The Command Line Murders")
- **Focus:** Text processing, filtering, and multi-file CLI investigation.
- **Tools Used:** `grep`, `awk`, `sed`, `head`, `tail`, pipes (`|`)
- **Key Takeaway:** Used `sed`, `awk 'NR==line'`, and `head | tail` pipelines to rapidly isolate specific records across large text datasets without opening files in an editor.

### 2. Firewall & Port Knocking Diagnostics ("Taipei")
- **Focus:** Process inspection, log auditing, and network port diagnostics without `root` access.
- **Tools Used:** `ps aux`, `grep`, `nc` (Netcat), `curl`
- **Key Takeaway:** Identified an active `knockd` daemon listening on the loopback interface (`lo`) via process and Ansible system logs, then used a Netcat SYN sweep (`nc -z 127.0.0.1 1-10000`) to trigger the firewall rule and open port 80.

---

## Upcoming Labs
- [ ] AWS EC2, EBS/LVM Volume Management & Nginx Deployment
- [ ] Linux Process, File Descriptor & Disk Space Troubleshooting
- [ ] Bash Automation Scripts for System Health Checks
