# 21.2.11 Encrypting and Decrypting Data Using a Hacker Tool

## Summary

Verdict: six encrypted ZIP archives, with passwords ranging from one to six characters, were all recovered using the brute-force password cracker fcrackzip. Severity: high — every password length tested was cracked in under two minutes, with the one-character password falling in a fraction of a second. Confidence: high, based on direct terminal timing captured with the `time` command for each recovery attempt.

## Objectives

- Create and encrypt sample text files inside password-protected ZIP archives.
- Recover the password of each encrypted ZIP file using fcrackzip, and measure how password length affects recovery time.

## Environment and scope

CyberOps Workstation VM, terminal access as the `analyst` user, working directory `/home/analyst/Zip-Files`. Tools used: `zip` (archive creation and encryption), `unzip` (manual password test), `fcrackzip` (brute-force password recovery), `time` (timing each recovery). Scope was limited to six ZIP archives created for this exercise, each containing the same three sample text files, encrypted with passwords of increasing length (1–6 characters).

## Method and observations

Three identical sample text files (`sample-1.txt`, `sample-2.txt`, `sample-3.txt`) were created with `echo` and verified with `ls -l` and `cat`.

![Zip-Files directory created](screenshots/01-zip-files-directory.png)
*Zip-Files directory created under the analyst home directory*

![Sample text files created and verified](screenshots/02-sample-text-files.png)
*Three sample text files created and their content verified with cat*

Each file set was zipped and encrypted with `zip -e`, using a password one character longer each time: `B`, `R2`, `0B1`, `Y0Da`, `C-3P0`.

![Five encrypted zip files created](screenshots/03-encrypted-zip-files.png)
*file-1.zip through file-5.zip created with increasing password length*

Attempting to open file-1.zip with the wrong password confirmed the archive was genuinely encrypted — `unzip` rejected the password three times per file and skipped each entry.

![Incorrect password rejected by unzip](screenshots/04-incorrect-password.png)
*unzip refuses to extract when the password entered is wrong*

`fcrackzip -h` was reviewed to confirm the options used in recovery: `-v` (verbose), `-u` (use unzip to weed out false positives), and `-l` (password length range).

![fcrackzip help output](screenshots/05-fcrackzip-help.png)
*fcrackzip usage and available options*

Each archive was then cracked with `time fcrackzip -vul <range> <file>`, timing every run:

![1-character password recovered](screenshots/06-password-recovery-1-character.png)
*file-1.zip cracked — password B found in 0.035s*

![2-character password recovered](screenshots/07-password-recovery-2-characters.png)
*file-2.zip cracked — password R2 found in 0.080s*

![3-character password recovered](screenshots/08-password-recovery-3-characters.png)
*file-3.zip cracked — password 0B1 found in 0.117s*

![4-character password recovered](screenshots/09-password-recovery-4-characters.png)
*file-4.zip cracked — password Y0Da found in 1.349s*

![5-character password recovered](screenshots/10-password-recovery-5-characters.png)
*file-5.zip cracked — password C-3P0 found in 17.853s*

A sixth archive, file-6.zip, was created with a six-character password (`JarJar`) to test the next step up.

![Six-character zip file created](screenshots/11-six-character-zip.png)
*file-6.zip created with a six-character password*

![6-character password recovered](screenshots/12-password-recovery-6-characters.png)
*file-6.zip cracked — password JarJar found in 61m26.762s*

### Password recovery time comparison

| ZIP file | Password length | Password | Recovery time |
| --- | --- | --- | --- |
| file-1.zip | 1 | B | 0.035s |
| file-2.zip | 2 | R2 | 0.080s |
| file-3.zip | 3 | 0B1 | 0.117s |
| file-4.zip | 4 | Y0Da | 1.349s |
| file-5.zip | 5 | C-3P0 | 17.853s |
| file-6.zip | 6 | JarJar | 61m26.762s |

### Question responses

**How long does it take to discover the one-character password?**
It takes a very short time because there are very few possible combinations for a one-character password.

**How long does it take to discover the two-character password?**
It takes slightly longer than a one-character password because the number of possible combinations increases.

**How long does it take to discover the three-character password?**
It takes longer than a two-character password because more password combinations must be tested.

**How long does it take to discover the four-character password?**
It takes more time because the number of possible password combinations increases with password length.

**How long does it take to discover the five-character password?**
It generally takes longer than shorter passwords because the search space is larger.

**How long do you think it would take fcrackzip to discover a six-character password?**
It would take considerably longer than shorter passwords because the number of possible combinations increases significantly.

**How long does it take fcrackzip to discover the six-character password?**
The recovery time depends on the computer's processing power, password complexity and the number of combinations tested. The actual time should be recorded from the terminal after running the recovery command.

**How long would you recommend a password needs to be for it to be secure?**
I recommend a minimum of 12–16 characters, combining uppercase and lowercase letters, numbers and special characters. Longer, randomly generated passwords provide better protection against brute-force attacks.

## Findings

Recovery time grew sharply with password length, and not in a straight line: going from a 5-character to a 6-character password pushed recovery time from under 18 seconds to over an hour, a jump of roughly 200x for a single extra character. This matches the expected growth in brute-force search space as each added character multiplies the number of possible combinations. Passwords of four characters or fewer were cracked in under two seconds — effectively no protection at all against an automated attack with this tool.

## Recommendations

- Enforce a minimum password length of 12–16 characters on anything protecting sensitive data, combined with a mix of uppercase, lowercase, numbers and special characters.
- Treat ZIP encryption as a convenience feature, not a security control for genuinely sensitive data — legacy ZIP encryption (as used here) is well known to be weak regardless of password length.
- For data that must leave a controlled environment on removable media, prefer stronger, purpose-built encryption (e.g. VeraCrypt, GPG) over password-protected ZIP archives.
- Train staff, including executives working remotely, to use password managers rather than short, memorable passwords for anything encrypting sensitive files.

## MITRE ATT&CK mapping

- T1110 — Brute Force: fcrackzip performed a brute-force attack against the ZIP archive's password.
- T1555 — Credentials from Password Stores (adjacent): the exercise illustrates why weak, memorable passwords undermine credential and data protection more broadly.

## Limitations and reflection

This exercise used a legacy ZIP encryption scheme, which is known to be weaker than modern encryption standards; results would differ against AES-256 or similar. Password length was tested from 1 to 6 characters only — longer or more complex passwords, or the use of a dictionary attack instead of brute force, were outside the scope of this lab. Recovery times are specific to the processing power of the CyberOps Workstation VM used and would vary on different hardware.

Reference: Cisco Networking Academy, *Lab - Encrypting and Decrypting Data using a Hacker Tool*.
