# Packet Tracer Lab 15.2.7: Logging Network Activity
**Detecting cleartext FTP credentials and tracing ICMP events with Syslog**

| | |
|---|---|
| **Type** | Guided lab, Cisco Networking Academy CyberOps Associate (simulated environment) |
| **Completed** | 26 November 2026 |
| **Tools** | Cisco Packet Tracer, packet sniffer, FTP, Telnet, ICMP, Syslog |
| **Relevance** | SOC Tier 1 / network security monitoring |

## Summary
I captured FTP traffic with a sniffer and confirmed that FTP login credentials (username and password) are readable in cleartext. I then enabled ICMP debugging on a router over Telnet and used a Syslog server to record the resulting events from pings sent by two hosts. The lab shows why unencrypted protocols are a risk and how centralised logging supports network monitoring.

## Objectives
- Generate and capture FTP traffic between a client and an FTP server
- Identify the security weakness in the captured packets
- Enable ICMP debugging on a router and centralise the messages on a Syslog server
- Review the logged events and relate them to the hosts that generated the traffic

## Environment and scope
Simulated network in Packet Tracer. No real systems were tested.

![Network topology](screenshots/01-topology.png)

| Device | Private IP | Public IP | Role in this lab |
|---|---|---|---|
| FTP_Server | 192.168.30.252 | 209.165.200.227 | FTP target |
| SYSLOG_SERVER | 192.168.30.254 | 209.165.200.229 | Receives router log messages |
| Router2 | n/a | 209.165.200.226 | Telnet target, ICMP debugging |
| Sniffer1 | n/a | n/a | Captures FTP and Syslog packets from Router2's side |

Other hosts: PC-A (192.168.10.0/24), PC-B (192.168.11.0/24), PC-C (192.168.40.0/24), DNS_Server (not used in this lab).

## Method and observations

### 1. Activating the sniffer
I powered on Sniffer1 and enabled the sniffer service in its GUI tab. The event filter was set to capture FTP and Syslog traffic.

![Sniffer Physical tab](screenshots/02-sniffer-physical-tab.png)

### 2. FTP session from PC-B
From PC-B I connected to the FTP server by its public address, authenticated, and uploaded `clientinfo.txt`.

```
C:\>ftp 209.165.200.227
Connected to 209.165.200.227
Username:cisco
331- Username ok, need password
Password:*****
230- Logged in
ftp>put clientinfo.txt
[Transfer complete - 662 bytes]
ftp>quit
```

The client masks the password on screen, which gives a false sense of protection. What matters is what travels on the wire (see Finding 1).

![FTP session on PC-B](screenshots/03-ftp-session.png)

### 3. Inspecting the capture
The sniffer recorded seven FTP packets, followed by eight Syslog packets from the later steps. In the FTP packets I inspected, the TCP header shows a connection from source port 1025 to destination port 21. The first packet's FTP application layer shows the command `USER` with the argument `cisco`, and a later packet shows the command `PASS` with the argument `cisco`, both in plain text.

![USER command captured in plain text](screenshots/04-sniffer-ftp-packets.png)
![PASS command captured in plain text](screenshots/04b-ftp-password-packet.png)

### 4. Router monitoring over Telnet
From PC-B I opened a Telnet session to Router2, authenticated, enabled `debug ip icmp` (ICMP packet debugging confirmed on), and logged out.

![Telnet session and debug](screenshots/05-telnet-debug-icmp.png)

### 5. Generating ICMP traffic
I pinged Router2 (209.165.200.226) from PC-A and from PC-B. Both pings completed with 4 of 4 replies and 0% loss.

![Ping from PC-A](screenshots/06-ping-pc-a-to-router2.png)
![Ping from PC-B](screenshots/07-ping-pc-b-to-router2.png)

### 6. Reviewing the Syslog server
The Syslog service recorded eight messages, in two groups of four.

![Syslog server log](screenshots/08-syslog-server-log.png)

## Findings

### Finding 1: FTP sends login information in cleartext
- **Evidence:** the captured packets show the `USER` command with `cisco` (screenshot 04) and the `PASS` command with `cisco` (screenshot 04b), both readable in the FTP application layer. The client had masked the password on screen (screenshot 03).
- **Why it matters:** anyone who can capture the traffic between client and server can read the username and password, and the files being transferred. The masked password in the client window does not change what is on the wire.
- **Severity:** High. Credentials can be reused to access the server.
- **Confidence:** High. Both the username and the password were directly observed in the capture.

### Finding 2: Syslog gave a clear record of the ICMP activity
- **Evidence:** the sniffer recorded eight Syslog packets, and the Syslog server shows eight entries, in two bursts of four, which matches two sets of four ICMP echo replies (one ping from each host). Entries 1 to 4 fall within about 4 seconds, and entries 5 to 8 about 2 minutes later.
- **Observation:** every entry lists the same HostName, 192.168.30.1. This identifies the device that sent the log message, not the PC that sent the ping, so attributing an event to a specific PC depends on the message contents and the timing, not on the HostName column.
- **Value for monitoring:** centralised logs let an analyst see when ICMP activity occurred and how often, without logging in to each device.

## Recommendations
1. Replace FTP with SFTP or FTPS, and Telnet with SSH, so credentials and data are encrypted in transit.
2. Restrict access to file-transfer and management services to the hosts that need them.
3. Monitor for cleartext protocols on the network and review logs regularly.
4. Use strong, unique credentials. This helps, but it does not protect against sniffing on its own.
5. Turn debugging off when finished (`undebug all`) to avoid unnecessary load on the device.

## MITRE ATT&CK
**T1040, Network Sniffing:** the technique an attacker could use to capture the traffic seen in this lab.

## Skills demonstrated
Network traffic analysis · Packet inspection · FTP file transfer · Router remote access over Telnet · ICMP debugging · Syslog log review · Risk identification and reporting

## Limitations and reflection
- This was a guided lab on a simulated network, so there was no unrelated traffic to filter and no real attacker.
- The Syslog message text was truncated in the log view, so I could not read the destination addresses inside each message. In a real environment I would read the full message text and cross-check against the router's own log.
- The Syslog timestamps (2020) come from Packet Tracer's simulated clock, not real time.
- The sniffer filter was set to FTP and Syslog only, so I did not capture the Telnet session. Next time I would include it and confirm whether Telnet credentials are exposed in the same way.

## Reference
Cisco Networking Academy, CyberOps Associate, Packet Tracer 15.2.7 (Logging Network Activity). Lab instructions are Cisco's; the analysis and write-up are my own.
