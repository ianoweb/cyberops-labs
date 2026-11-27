# Lab 17.2.6: Attacking a MySQL Database (SQL Injection PCAP Analysis)

**Course:** Cisco CyberOps Associate · **Type:** Network forensics / SOC analyst exercise · **Tools:** Wireshark, CrackStation · **Status:** Completed

## Summary

I analysed a packet capture of a SQL injection attack against a deliberately vulnerable web application (DVWA) in an authorised Cisco Networking Academy lab. Using Wireshark, I reconstructed the attacker's five injection steps: confirming the injection point, identifying the database and its account, fingerprinting the version, listing tables, and extracting usernames and password hashes. One hash was then cracked with a public lookup site in seconds.

**Verdict:** Confirmed UNION-based SQL injection leading to credential disclosure.
**Severity:** High. **Confidence:** High, because both the attacker's requests and the server's responses are visible in the capture.

## Objectives

- Load a PCAP in Wireshark and identify the hosts involved.
- Follow HTTP streams to read each injected query together with the server's response.
- Work out what the attacker learned at each step.
- Recover a plaintext password from a leaked hash.
- Recommend how to detect and prevent this attack.

## Environment and scope

| | |
|---|---|
| Environment | CyberOps Workstation VM (isolated lab), pre-recorded capture `SQL_Lab.pcap` |
| Attacker (source) | `10.0.2.4` |
| Target | `10.0.2.15`, Apache 2.4.18 on Ubuntu, DVWA v1.10, security level `low` |
| Capture | 30 packets, about 441 seconds, dated 6 Feb 2017 in the server's HTTP `Date` header |

All work was done on a provided capture. No real systems, networks or user data were involved. The credentials shown are DVWA's publicly documented default accounts. Cisco's lab instructions and capture file are not reproduced in this repository.

## Method and observations

I opened the capture, identified the two hosts, then followed the HTTP stream for each request to `/dvwa/vulnerabilities/sqli/`. URL-encoded payloads were decoded (`%27` is `'`, `%3D` is `=`, `%23` is `#`) so the injected SQL could be read directly.

![Capture overview](screenshots/01-pcap-overview.png)
*The capture opens with a login `POST` and a `302` redirect, then page loads. Traffic is between `10.0.2.4` and `10.0.2.15` only.*

![Injection request in frame 13](screenshots/02-injection-request-frame13.png)
*Frame 13 is the first request to the injectable page. The payload sits in the `id` parameter of a `GET` request.*

![HTTP stream and target fingerprint](screenshots/03-http-stream-target-fingerprint.png)
*Following the stream shows the request, the session cookie with `security=low`, and response headers that reveal the web server version and the DVWA page title.*

### Attack timeline

Times are seconds from the start of the capture.

| Step | Frame | Time (s) | Injected input (decoded) | Purpose | What the response showed |
|---|---|---|---|---|---|
| 1 | 13 | 174.25 | `1=1` | Test whether input reaches the SQL query | A database record (admin) instead of an error |
| 2 | 19 | 277.73 | `1' or 1=1 union select database(), user()#` | Close the string, append a `UNION` query for database name and account | Database `dvwa`, account `root@localhost` |
| 3 | 22 | 313.71 | `1' or 1=1 union select null, version()#` | Fingerprint the MySQL version | `5.7.12-0ubuntu1.1` |
| 4 | 25 | 383.28 | `1' or 1=1 union select null, table_name from information_schema.tables#` | List every table on the server | Large table list including `users` and `guestbook` |
| 5 | 28 | 441.80 | `1' or 1=1 union select user, password from users#` | Dump usernames and password hashes | Five accounts with MD5 hashes |

![Initial injection test](screenshots/04-initial-injection-test.png)
*Step 1: `1=1` returns a record, proving user input is being executed as SQL.*

![Database name and user](screenshots/05-database-and-user.png)
*Step 2: the response reveals database `dvwa` and account `root@localhost`, alongside every user record.*

![Version disclosure](screenshots/06-version-disclosure.png)
*Step 3: the MySQL version appears at the end of the output.*

![Table enumeration](screenshots/07-table-enumeration.png)
*Step 4: the `users` table is highlighted in a very large list of tables. The attacker now knows where credentials live.*

![Credential extraction](screenshots/08-credential-extraction.png)
*Step 5: usernames (`admin`, `gordonb`, `1337`, `pablo`, `smithy`) paired with their password hashes.*

![Hash cracked](screenshots/09-hash-cracked.png)
*The hash for user `1337` (`8d3533d7…216b`) is MD5 and cracked to `charley`.*

### Additional observations

- **Response size grows as the attacker learns more.** The follow-stream sizes were 5,894 bytes for the first test, 6,532 and 6,548 bytes for steps 2 and 3, about 45 kB for the table listing, and 7,186 bytes for the credential dump. A sudden jump to 45 kB from a simple form page is a useful detection signal.
- **The pacing looks manual.** There are gaps of roughly 36 to 103 seconds between injections, and a Firefox user agent throughout. Automated tools such as sqlmap normally send many requests per second, so this is more consistent with a person typing queries in a browser. I cannot prove that from this capture alone.
- **Two accounts share one hash.** The `admin` and `smithy` hashes are identical, which means the same password and no per-user salt.

## Findings

| ID | Finding | Evidence | Severity |
|---|---|---|---|
| F1 | SQL injection in the User ID parameter. Input is placed directly into the query. | Steps 1 to 5 | High |
| F2 | Application connects to the database as `root`. | Step 2 response | High |
| F3 | Database internals exposed: version and full schema. | Steps 3 and 4 | Medium |
| F4 | Passwords stored as unsalted MD5, cracked in seconds. | Step 5 and the CrackStation result | High |

**Impact:** an attacker with only browser access could read the whole database, including credentials. Because the account is `root`, other databases on the server were also exposed. Reused passwords would extend the damage to other systems.

## Recommendations

1. **Use parameterised queries** (prepared statements) so input is always treated as data, never as SQL.
2. **Apply least privilege.** Give the application a dedicated database account with only the permissions it needs.
3. **Validate input** with allow-lists where the expected format is known.
4. **Hash passwords properly** with bcrypt, scrypt or Argon2 and a per-user salt.
5. **Detect it.** Useful Wireshark display filters for this pattern:

```
http.request.uri matches "(?i)union.+select"
http.request.uri contains "information_schema"
```

   Other signals: bursts of requests to one endpoint with changing payloads, `database()` or `information_schema` in URIs, and unusually large responses from a form page.

## MITRE ATT&CK mapping

| Technique | ID |
|---|---|
| Exploit Public-Facing Application | T1190 |
| Password Cracking (offline) | T1110.002 |

OWASP Top 10 category: Injection.

## Limitations and reflection

- The capture shows one session from one side. I cannot tell how the attacker found the target or what happened afterwards.
- The login step at the start means the attacker was already authenticated to DVWA. The capture does not show how.
- I did not test any detection rule against live traffic. A next step is to replay the PCAP through Security Onion and compare its alerts with my manual findings.
- What I learned: [add 2 or 3 sentences in your own words, for example how reading the request and response together shows what the attacker was trying to learn at each step].
