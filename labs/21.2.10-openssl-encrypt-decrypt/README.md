# Lab 21.2.10: Encrypting and Decrypting Data Using OpenSSL

## Summary

- **Verdict:** I encrypted a text file with AES-256-CBC using OpenSSL, stored the result as Base64 text, decrypted it, and confirmed the decrypted file is identical to the original (`diff` and `cmp` both returned no differences).
- **Severity:** Informational. This is a training exercise, not an incident. The one security observation is that OpenSSL warned about a deprecated key derivation method.
- **Confidence:** High. Every result below is shown in my own screenshots.

## Objectives

- Part 1: Encrypt a message with OpenSSL.
- Part 2: Decrypt a message with OpenSSL.
- Understand why the encrypted file is easier to handle once it is Base64-encoded.

## Environment and scope

- CyberOps Workstation virtual machine (prompt `analyst@secOps`), working in `~/lab.support.files`.
- Tool: `openssl` with the `aes-256-cbc` cipher, plus `cat`, `diff` and `cmp`.
- Scope: one plain-text file, `letter_to_grandma.txt`. No real or sensitive data was used. The lab itself states this method is for instruction only and should not protect truly sensitive data.

## Method and observations

### 1. Open the lab files

I changed into the directory that holds the lab's text file.

![Terminal after cd into lab.support.files](screenshots/01-navigate-to-lab-files.png)
*`cd ./lab.support.files/` puts me in the working directory.*

### 2. Read the original letter

![cat of letter_to_grandma.txt showing the plaintext letter](screenshots/02-original-letter.png)
*The original file is readable plaintext: a thank-you letter for chocolate chip cookies.*

### 3. Encrypt with AES-256-CBC

![openssl aes-256-cbc command with two password prompts and a deprecation warning](screenshots/03-aes256-encryption-command.png)
*`openssl aes-256-cbc -in letter_to_grandma.txt -out message.enc`, with a password prompt and a verification prompt.*

The password was typed at hidden prompts and does not appear in any screenshot, so it is not documented here. OpenSSL printed a warning that a deprecated key derivation was used and that `-iter` or `-pbkdf2` would be better.

### 4. Look at the encrypted file

![cat message.enc showing garbled binary characters](screenshots/04-binary-ciphertext-output.png)
*`cat message.enc` prints unreadable binary and the terminal display becomes garbled.*

**Did message.enc display correctly?** No. The raw ciphertext is binary data, so the terminal shows random symbols and replacement characters instead of text. It even corrupted the next prompt line.

### 5. Encrypt again with Base64 output (`-a`)

![Base64 encryption command re-run with the -a option](screenshots/05-aes256-base64-encryption.png)
*The same command with `-a` added (highlighted). The garbled output from the previous step is still on screen.*

### 6. Look at the Base64 output

![cat message.enc showing six lines of Base64 text](screenshots/06-base64-encoded-message.png)
*The new `message.enc` is six lines of printable Base64 text ending in `=`.*

**Is message.enc displayed correctly now?** Yes. It is plain ASCII text I can read, copy and paste, even though what it encodes is still encrypted data.

**Benefit of Base64?** Because the output is printable text, it can be pasted into an email, chat message or ticket, or shown in a terminal, without the binary corruption seen in step 4.

### 7. Decrypt

![openssl decryption command with -a and -d and a decryption password prompt](screenshots/07-decryption-command.png)
*`openssl aes-256-cbc -a -d -in message.enc -out decrypted_letter.txt`, with the decryption password prompt and the same deprecation warning.*

### 8. Read the decrypted letter

![cat decrypted_letter.txt showing the original letter text](screenshots/08-decrypted-letter.png)
*The decrypted file shows the same letter as the original.*

**Was the letter decrypted correctly?** Yes.

### 9. Verify it matches the original

![diff and cmp both returning no output](screenshots/09-diff-cmp-verification.png)
*`diff` and `cmp` of `letter_to_grandma.txt` and `decrypted_letter.txt` print nothing, meaning the files are identical.*

**Why does the decrypt command also contain `-a`?** The message was Base64-encoded when I encrypted it with `-a`. On decryption, `-a` tells OpenSSL to Base64-decode the file first and then decrypt it, while `-d` selects decryption.

## Findings

| # | Finding | Evidence | Severity | Confidence |
|---|---------|----------|----------|------------|
| 1 | AES-256-CBC encryption and decryption round trip worked, and the decrypted file is byte-for-byte identical to the original. | Screenshots 08 and 09 | Informational | High |
| 2 | Raw ciphertext is binary and unreadable in a terminal. Base64 (`-a`) makes it printable and easy to copy. | Screenshots 04 and 06 | Informational | High |
| 3 | OpenSSL warned that a deprecated key derivation was used and suggested `-iter` or `-pbkdf2`. The lab also notes the method does not guarantee file integrity, so the password is the only protection. | Warning text in screenshots 03, 05 and 07; lab background note | Low in this lab; would rise if used on real sensitive data | High |

## Recommendations

- Add `-pbkdf2` (and a suitable `-iter` count) to the command, as the warning suggests.
- Use a long, unique passphrase, since the password is the only protection with this method.
- For real data, use a tool that provides authenticated encryption (for example GnuPG or age), or add a separate integrity check such as an HMAC, because this method does not guarantee integrity.
- Share the password through a different channel from the encrypted message.
- Keep Base64 for transport only: it is an encoding, not encryption, and anyone can reverse it.

## MITRE ATT&CK mapping

No adversary activity occurred in this lab. The entries below are for context only.

- **M1041 Encrypt Sensitive Information** (mitigation): the defensive practice this lab demonstrates.
- **T1132.001 Data Encoding: Standard Encoding**: Base64 is a standard encoding that adversaries also use to disguise data in transit.
- **T1573.001 Encrypted Channel: Symmetric Cryptography**: symmetric ciphers such as AES are also used by adversaries to hide command-and-control traffic, which is why analysts need to recognise encrypted data.

## Limitations and reflection

- I encrypted one small text file in one session. I did not test a wrong password or a modified `message.enc`, so I have no screenshot evidence of how OpenSSL fails.
- I did not run the `-pbkdf2` variant, so the recommendation above is based on the warning text rather than my own test.
- I did not run decryption without `-a`, so my explanation of that option comes from the lab text and the command that worked.

**What I learned:** _(add your own line here)_
