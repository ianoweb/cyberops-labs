# CyberOps Labs Portfolio

**Ian Otieno** · BSc Information Technology, University of Eldoret · Eldoret, Kenya

I am building hands-on experience for a **SOC Analyst** role. This repository documents the labs I complete in the **Cisco CyberOps Associate** course (in progress). Each lab is written up as a short case study: the environment, what I did, what I observed, the security finding, and what I would recommend.

All work was done in simulated or authorised lab environments. Cisco's lab instructions are not reproduced here; the analysis and write-ups are my own.

## Labs

| Lab | What it shows | Tools | Write-up |
| --- | --- | --- | --- |
| 21.2.12 Examining Telnet and SSH in Wireshark | Telnet credentials and session data read in plaintext from a capture, compared with an SSH session encrypted after key exchange | Wireshark, Telnet, SSH | [View](https://github.com/ianoweb/cyberops-labs/blob/main/labs/21.2.12-examining-telnet-and-ssh-in-wireshark) |
| 21.2.11 Encrypting and Decrypting Data Using a Hacker Tool | Brute-forcing ZIP passwords of increasing length with fcrackzip, showing recovery time growth from under a second to over an hour | zip, unzip, fcrackzip | [View](https://github.com/ianoweb/cyberops-labs/blob/main/labs/21.2.11-encrypting-and-decrypting-data-using-a-hacker-tool) |
| 21.2.10 Encrypting and Decrypting Data Using OpenSSL | AES-256-CBC encrypt and decrypt round trip, Base64 encoding, and an integrity check with diff and cmp | OpenSSL, Linux CLI (CyberOps Workstation VM) | [View](https://github.com/ianoweb/cyberops-labs/blob/main/labs/21.2.10-encrypting-and-decrypting-data-using-openssl) |
| 21.1.6 Hashing Things Out | A one-character file edit detected through a changed SHA-256 hash, and a download verified against its published hash | OpenSSL, sha256sum, sha512sum, nano | [View](https://github.com/ianoweb/cyberops-labs/blob/main/labs/21.1.6-hashing-things-out) |
| 17.2.6 Attacking a MySQL Database | Five-step SQL injection reconstructed from a packet capture, ending in credential disclosure and a cracked hash | Wireshark, CrackStation | [View](https://github.com/ianoweb/cyberops-labs/blob/main/labs/17.2.6-attacking-a-mysql-database) |
| 15.2.7 Logging Network Activity | Cleartext FTP credentials, ICMP debugging, Syslog review | Packet Tracer, FTP, Telnet, Syslog | [View](https://github.com/ianoweb/cyberops-labs/blob/main/labs/15.2.7-logging-network-activity) |

## How each write-up is structured

Summary · Objectives · Environment and scope · Method and observations · Findings (with evidence, severity and confidence) · Recommendations · MITRE ATT&CK mapping · Limitations and reflection

## Skills covered so far

Network traffic analysis · Packet inspection · Wireshark · Plaintext vs encrypted protocol analysis (Telnet and SSH) · SQL injection analysis · Log review · Syslog · Password hash analysis · Cryptographic hashing (SHA-256, SHA-512) · Symmetric encryption (AES-256-CBC) · Base64 encoding · Password cracking and recovery-time analysis · File integrity verification · Linux command line · Risk identification · Security recommendations · Technical documentation

## Contact

<a href="https://www.linkedin.com/in/ian-otieno-ke/"><img src="assets/linkedin.png" alt="LinkedIn" height="20"></a> [linkedin.com/in/ian-otieno-ke](https://www.linkedin.com/in/ian-otieno-ke/)

<a href="mailto:kagotian@gmail.com"><img src="assets/gmail.png" alt="Email" height="20"></a> [kagotian@gmail.com](mailto:kagotian@gmail.com)
