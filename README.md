Network Intrusion Detection System Using Suricata

Project Overview

This project demonstrates the implementation and testing of a Network Intrusion Detection System (NIDS) using Suricata. The system monitors network traffic and generates alerts when activity matches configured detection rules.

Internship Information

- Internship: CodeAlpha Virtual Cyber Security Internship
- Task: Task 4 – Network Intrusion Detection System
- Name: EZEKIEL SHARON BRIGHT
- Student ID: CA/DF1/499393
- Programme: Cybersecurity

Tools Used

- Suricata 8.0.8
- Wireshark
- Npcap 1.90
- Windows Command Prompt

Implementation

1. Installed Suricata on Windows.
2. Installed Npcap for packet capture support.
3. Created a local detection rule for ICMP traffic.
4. Ran Suricata to monitor network activity.
5. Generated ping traffic and observed the resulting alerts.

Testing and Results

Suricata successfully detected ICMP ping traffic and generated alerts labelled ICMP Ping Detected.

This confirmed that the configured detection rule matched the observed network traffic. An ICMP alert does not automatically mean an attack occurred, as ping traffic is also used for legitimate network troubleshooting.

Project Files

- "CodeAlpha_NetworkIDS_Report.pdf" – Project documentation.
- "suricata-version.png" – Screenshot showing the installed Suricata version.
- "icmp-detection.png" – Screenshot showing the ICMP detection alerts.

Conclusion

This project provided practical experience in Suricata installation, detection rule configuration, network monitoring and basic alert analysis.

Completed as part of the CodeAlpha Virtual Cyber Security Internship.
