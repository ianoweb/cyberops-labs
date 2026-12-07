# Lab 21.2.12: Examining Telnet and SSH in Wireshark

## Summary

- **Verdict:** Telnet sends the username, password and the whole session in plaintext, and I read all of it back from a Wireshark capture. SSH encrypts the session after the key exchange, so the same kind of capture shows only unreadable data.
- **Severity:** High for Telnet if used on a real network (credentials exposed to anyone who can capture the traffic). Low for the SSH protocol banner and algorithm lists that remain visible.
- **Confidence:** High. Both conclusions come directly from the packet captures and the Follow TCP Stream views.

## Objectives

- Capture and examine a Telnet session with Wireshark.
- Capture and examine an SSH session with Wireshark.
- Compare what an observer can read in each session and explain why encryption matters for remote access.

## Environment and scope

- CyberOps Workstation virtual machine (Ubuntu 22.04.1 LTS), logged in as `analyst`.
- Wireshark 3.6.7 capturing on the **Loopback: lo** interface.
- Telnet and SSH sessions were both made to `localhost` on the same VM.
- All work was done in the lab environment.

## Method and observations

### Part 1: Telnet session

I started Wireshark and confirmed the available capture interfaces, including **Loopback: lo**, before starting the capture.

![Wireshark start screen showing the available capture interfaces, including Loopback: lo](screenshots/01-wireshark-loopback-capture.png)
*Wireshark 3.6.7 start screen with the interface list, before the loopback capture.*

With the capture running on the loopback interface, I opened a terminal and ran `telnet localhost`. The connection went to 127.0.0.1, I entered the username `analyst` and the password when prompted, and the Ubuntu 22.04.1 LTS welcome banner appeared.

![Terminal showing the telnet localhost session and successful login](screenshots/02-telnet-session.png)
*Telnet session to localhost: connection to 127.0.0.1, login prompt, and successful login as analyst.*

I stopped the capture after logging in and applied the display filter `telnet`. The capture held 70 packets, of which 40 were displayed as Telnet. The selected frame (frame 4) is a TCP segment from source port 45058 to destination port 23.

![Wireshark packet list filtered on telnet, showing TELNET Data packets between 127.0.0.1 and 127.0.0.1](screenshots/03-telnet-packet-filter.png)
*Display filter `telnet` applied: 40 of 70 packets displayed, all on TCP port 23.*

I then used **Follow > TCP Stream** on a Telnet packet. The whole conversation (1,408 bytes, 21 client packets and 19 server packets) is readable. The username appears with duplicated characters (`aannaallyysstt`) because of Telnet echo, and the password appears as plain text next to the `Password:` prompt, followed by the welcome banner and system information.

![Follow TCP Stream window for the Telnet session showing the username and password in plaintext](screenshots/04-telnet-plaintext-analysis.png)
*Follow TCP Stream (tcp.stream eq 0) for Telnet: username, password and session content are all readable.*

### Part 2: SSH session

I started a second capture on **Loopback: lo** and ran `ssh localhost`. SSH reported that the authenticity of the host could not be established and showed the ED25519 key fingerprint. I answered `yes`, the host was added to the list of known hosts, and I logged in with the password.

![Terminal showing the ssh localhost session, host key prompt and successful login](screenshots/05-ssh-session.png)
*SSH session to localhost: host key fingerprint prompt, host added to known hosts, successful login.*

After stopping the capture I applied the display filter `ssh`. The capture held 37 packets, of which 22 were displayed. The packet list shows the SSHv2 protocol exchange: client and server version banners (`SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.1`), Key Exchange Init, Elliptic Curve Diffie-Hellman Key Exchange Init and Reply, New Keys, and then Encrypted packets. The selected frame (frame 4) goes to destination port 22.

![Wireshark packet list filtered on ssh, showing SSHv2 key exchange and encrypted packets](screenshots/06-ssh-packet-filter.png)
*Display filter `ssh` applied: 22 of 37 packets displayed, with the key exchange followed by encrypted packets.*

**Follow > TCP Stream** on the SSH session shows 7,334 bytes (10 client packets and 12 server packets). Only the version banners and the lists of supported algorithms are readable. After the key exchange the rest of the stream is unreadable data, and neither the username nor the password can be seen.

![Follow TCP Stream window for the SSH session showing readable banners and algorithm lists followed by unreadable encrypted data](screenshots/07-ssh-encrypted-analysis.png)
*Follow TCP Stream (tcp.stream eq 0) for SSH: readable banners and algorithm lists, then encrypted data.*

## Findings

| Area | Telnet | SSH |
| --- | --- | --- |
| Encryption | No | Yes |
| Credentials | Plaintext | Encrypted |
| Packet inspection | Readable session data | Encrypted session data |
| Security | Less secure | More secure |
| Default port | 23 | 22 |

1. **Telnet exposes credentials and session data.** The username and password were visible in the Follow TCP Stream view of the Telnet capture, together with everything displayed during the session. Anyone able to capture this traffic could read and reuse the credentials. Severity: High. Confidence: High.
2. **SSH protects the session.** After the key exchange the SSH stream is encrypted and the credentials cannot be read. Confidence: High.
3. **Additional observations.** The SSH version banner (`OpenSSH_8.9p1 Ubuntu-3ubuntu0.1`) and the lists of supported algorithms are sent before encryption starts, so an observer can learn the server software and version. Severity: Low.

## Recommendations

- Disable the Telnet service and use SSH for all remote administration.
- Treat any credentials that were sent over Telnet as exposed and change them.
- Prefer SSH key-based authentication over passwords, and restrict SSH access to the users and hosts that need it.
- Check the host key fingerprint on first connection instead of accepting it blindly.
- Monitor for traffic on TCP port 23 in the network monitoring tools so any remaining Telnet use is detected.

## MITRE ATT&CK mapping

| Technique | Tactic | Relevance |
| --- | --- | --- |
| T1040 Network Sniffing | Credential Access, Discovery | Capturing Telnet traffic with Wireshark exposed the username and password. |
| T1078 Valid Accounts | Defense Evasion, Persistence, Privilege Escalation, Initial Access | Credentials captured in plaintext could be reused to log in as a valid user. |
| T1021.004 Remote Services: SSH | Lateral Movement | SSH is the encrypted remote access channel that replaces Telnet. |

## Limitations and reflection

- Both captures were taken on the loopback interface of a single VM, so the traffic stayed on the VM and never crossed a physical network.
- Decrypting the SSH session was outside the scope of this lab.

**Reflection question: Why is SSH preferred over Telnet for remote connections?**

SSH is preferred over Telnet because it encrypts the communication between the client and the remote device. This protects sensitive information, including usernames, passwords and transmitted data, from being easily intercepted and read by unauthorized individuals. Telnet transmits information in plaintext, making it less secure. SSH therefore provides better confidentiality and protection for remote administration.

**Reference:** Cisco Networking Academy, Lab 21.2.12 - Examining Telnet and SSH in Wireshark.
