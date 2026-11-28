# Lab 21.1.6 – Hashing Things Out

**Track:** Cisco CyberOps Associate · **Environment:** CyberOps Workstation VM · **Tools:** OpenSSL, sha256sum, sha512sum, nano

---

## Summary

| | |
|---|---|
| **Verdict** | Integrity checks worked as expected. A one-character edit to a text file was detected through a changed SHA-256 hash, and the downloaded `sample.img` was verified as intact. |
| **Severity** | Informational. This is a training exercise and there was no malicious activity. |
| **Confidence** | High. Every hash was reproduced by two independent tools (OpenSSL and GNU coreutils), and the calculated hash of `sample.img` matched the published one exactly. |

I used hashing to answer two questions an analyst asks often: *has this data changed?* and *is this download exactly what the publisher released?* In both cases the hash gave a clear yes/no answer in seconds.

## Objectives

- Generate SHA-256 and SHA-512 hashes of a text file with OpenSSL.
- Show how a minimal change to the input changes the hash.
- Cross-check the OpenSSL results with `sha256sum` and `sha512sum`.
- Verify the integrity of a downloaded file by comparing its calculated hash with the published one.

## Environment and scope

- **Platform:** CyberOps Workstation VM (Linux), terminal session as the default lab user.
- **Working directory:** `/home/analyst/lab.support.files`
- **Files in scope:** `letter_to_grandma.txt` (a small text file I edited) and `sample.img` with its published hash file `sample.img_SHA256.sig`.
- **Out of scope:** digital signatures (gpg), password hashing, and any network capture.
- Nothing left the VM and no personal data is involved.

## Method and observations

| # | Action | Command | Observation | Evidence |
|---|---|---|---|---|
| 1 | Move to the working directory and read the original file | `cd /home/analyst/lab.support.files/`, `pwd`, `cat letter_to_grandma.txt` | File greets "Grandma" | 01 |
| 2 | Hash the original file (SHA-256) | `openssl sha256 letter_to_grandma.txt` | Baseline hash recorded | 02 |
| 3 | Change one word in the file | `nano letter_to_grandma.txt` | "Grandma" became "Grandpa" (`m` → `p`) | 03 |
| 4 | Re-hash the modified file (SHA-256) | `openssl sha256 letter_to_grandma.txt` | Hash is completely different | 04 |
| 5 | Hash the modified file (SHA-512) | `openssl sha512 letter_to_grandma.txt` | 128-character hash | 05 |
| 6 | Cross-check with coreutils (SHA-256) | `sha256sum letter_to_grandma.txt` | Same value as step 4 | 06 |
| 7 | Cross-check with coreutils (SHA-512) | `sha512sum letter_to_grandma.txt` | Same value as step 5 | 07 |
| 8 | Read the published hash | `cat sample.img_SHA256.sig` | Publisher's SHA-256 value | 08 |
| 9 | Calculate the hash of the download | `sha256sum sample.img` | Value matches the published hash | 09 |

### Part 1: hashing and detecting a change

I read the original file and hashed it to get a baseline.

![Terminal showing the working directory and the original letter addressed to Grandma](screenshots/01-original-letter-and-working-directory.png)
*Proves the starting state: correct directory and the unmodified file content.*

![OpenSSL SHA-256 hash of the original file](screenshots/02-original-sha256-hash-openssl.png)
*Proves the baseline SHA-256 of the original file, `deff9c9b…e118080b`.*

I then edited a single character and confirmed the change by reading the file again.

![Terminal showing the file now addressed to Grandpa](screenshots/03-modified-letter-grandpa.png)
*Proves the only change made to the file was Grandma to Grandpa.*

![OpenSSL SHA-256 hash of the modified file](screenshots/04-modified-sha256-hash-openssl.png)
*Proves the hash changed after the edit, now `43302c45…c73100bc`.*

### Part 1: longer hash and tool cross-check

![OpenSSL SHA-512 hash of the modified file](screenshots/05-modified-sha512-hash-openssl.png)
*Proves SHA-512 produces a longer (128 hex character) digest of the same file.*

![sha256sum output for the modified file](screenshots/06-sha256sum-cross-check.png)
*Proves `sha256sum` returns the same SHA-256 value that OpenSSL did.*

![sha512sum output for the modified file](screenshots/07-sha512sum-cross-check.png)
*Proves `sha512sum` returns the same SHA-512 value that OpenSSL did.*

### Part 2: verifying a download

![Published SHA-256 value from sample.img_SHA256.sig](screenshots/08-published-hash-sample-img-sig.png)
*Proves what the publisher says the hash of `sample.img` should be.*

![Calculated SHA-256 of sample.img](screenshots/09-calculated-hash-sample-img.png)
*Proves the hash I calculated locally is identical to the published one.*

## Findings

| ID | Finding | Evidence |
|---|---|---|
| F1 | Changing one character (`m` to `p`) produced a completely different SHA-256 hash. The original and modified hashes differ in 60 of 64 hex characters. | 02, 04 |
| F2 | OpenSSL and the coreutils tools agree for both SHA-256 and SHA-512, because they run the same algorithms over the same bytes. | 04–07 |
| F3 | `sample.img` is intact. The calculated SHA-256 equals the published value, so the file I hold matches what was hashed by the publisher. | 08, 09 |
| F4 | SHA-512 gives a 128-character digest versus 64 for SHA-256, which is the 512-bit versus 256-bit output length. | 04, 05 |

**Hash values observed (SHA-256):**

| File state | SHA-256 |
|---|---|
| Original (Grandma) | `deff9c9bbece44866796ff6cf21f2612fbb77aa1b2515a900bafb29be118080b` |
| Modified (Grandpa) | `43302c4500b7c4b8e574ba27a59d83267812493c029fd054c9242f3ac73100bc` |
| `sample.img` (published and calculated) | `c56c4724c26eb0157963c0d62b76422116be31804a39c82fd44ddf0ca5013e6a` |

### Observations beyond the lab text

- **How different is "completely different"?** I compared the two SHA-256 values programmatically. 60 of 64 hex characters differ, and 122 of 256 bits differ (about 47.7%). A good hash should flip roughly half the bits for any input change, so this matches the avalanche effect I expected.
- **Output formats differ.** OpenSSL prints `SHA256(file)= <hash>`, while `sha256sum` prints `<hash>  <file>`. Scripts that parse the output must handle each format separately.
- **My values matched the lab's reference values exactly.** That also tells me my edit was precisely one character, with no stray spaces or line breaks added by the editor. A hash mismatch is a useful way to catch an accidental extra byte.
- **The lab text mentions MD5 once, but every command I ran uses SHA-256.** I followed the commands and reported SHA-256 throughout.
- **Comparing by eye does not scale.** I compared 64-character strings visually. That is fine for a lab, but a mistake is easy to make. Automated comparison is safer (see Recommendations).

## Recommendations

1. **Always verify downloads.** Compare a calculated hash against the publisher's value before using installers, images or tools.
2. **Get the hash from a separate trusted channel.** If an attacker can replace the file, they may be able to replace a hash sitting next to it. Prefer a signature (for example gpg) or a hash published on a different, trusted page.
3. **Use SHA-256 or stronger for integrity.** Avoid MD5 and SHA-1 where an adversary could be involved, because practical collision attacks exist for both.
4. **Automate the comparison.** Use `sha256sum -c` with a checksum file instead of comparing strings by eye.
5. **Baseline critical files.** In a SOC setting, store known-good hashes for important files and alert on change, for example through file integrity monitoring.
6. **Record both algorithm and tool in evidence notes,** so a second analyst can reproduce the result.

## MITRE ATT&CK mapping

No adversary activity took place in this lab. The mapping shows which techniques the hashing control helps detect.

| Technique | ID | Relevance |
|---|---|---|
| Data Manipulation: Stored Data Manipulation | T1565.001 | A changed file produces a changed hash, as shown by the Grandma to Grandpa edit. |
| Data Manipulation: Transmitted Data Manipulation | T1565.002 | A hash calculated before and after transfer exposes changes made in transit. |
| Supply Chain Compromise: Compromise Software Supply Chain | T1195.002 | Verifying a download against a trusted hash helps detect a tampered installer or image. |

## Limitations and reflection

- **Small test data.** One short text file and one image file. It demonstrates the principle but not behaviour at scale.
- **No SHA-512 baseline of the original.** I only captured the SHA-512 after the edit, so I could not show the avalanche effect for SHA-512 in this run.
- **Origin of `sample.img` not verified.** The hash proves the file matches the published hash. It does not prove the publisher is trustworthy or that the hash was not tampered with.
- **No signature check.** I did not use gpg, which gives stronger assurance than a bare hash.
- **Lab VM only.** Results come from a controlled training environment.

**What I learned:** *(to be written by me)*
