# Silent Breach — DFIR Investigation

## Overview
This repository documents my investigation of the **CyberDefenders Silent Breach** challenge. The case involved Windows endpoint forensics, browser and Windows Mail artifact analysis, malicious executable investigation, and recovery of encrypted files.

The goal of this write-up is to document the investigative process and explain how the evidence supported each conclusion rather than simply list challenge answers.

## Investigation Scope
The investigation focused on reconstructing user activity and identifying how a malicious executable reached the endpoint, what infrastructure was referenced in Windows Mail artifacts, how the malware handled encrypted files, and how the affected documents could be recovered.

## Tools Used
- FTK Imager — filesystem and Windows artifact examination
- Python — SQLite querying, binary artifact searching, and file decryption
- SQLite — Microsoft Edge History analysis
- PyCryptodome — reproduction of the malware's symmetric decryption routine
- Windows command line — artifact extraction and validation

## 1. Browser Download Investigation
Microsoft Edge artifacts were examined to determine how the suspicious executable reached the system.

The Edge `History` SQLite database was extracted and the `downloads` table was queried together with `downloads_url_chains`. This linked the local download path to its original source URL.

```sql
SELECT d.target_path, u.url
FROM downloads d
JOIN downloads_url_chains u ON d.id = u.id
WHERE d.target_path LIKE '%IMF-Info.pdf.exe%';
```

The evidence showed that a file named `IMF-Info.pdf.exe` was downloaded to the user's Downloads directory from an HTTP service hosted on `192.168.16.128:8000`.

This filename is notable because the `.pdf.exe` double extension can make an executable appear to be a document at a glance.

## 2. Windows Mail Artifact Analysis
Windows Mail artifacts were then examined to understand the context surrounding the suspicious activity.

Relevant data was recovered from the Windows communications application artifacts, including `HxStore.hxd`. Searching the binary content for IPv4 patterns identified three addresses repeatedly appearing together:

```text
145.67.29.88
212.33.10.112
192.168.16.128
```

Rather than treating the regex results alone as evidence, the surrounding bytes were decoded and reviewed. They contained recoverable email content describing a cyber incident and listing the three systems as infrastructure that was at risk or compromised.

The recovered message associated the addresses with server status information, confirming that the values originated from an email artifact rather than unrelated binary data.

## 3. Malicious Executable
The suspicious download was identified as:

```text
IMF-Info.pdf.exe
```

The artifact was treated as a malicious executable rather than a PDF. Analysis indicated that its behavior involved an obfuscated PowerShell-based routine and encrypted files on the victim desktop.

Two affected files were recovered:

```text
IMF-Mission.enc
IMF-Secret.enc
```

## 4. Encryption Analysis
The malicious routine used symmetric encryption. Investigation of the script revealed the parameters required to reproduce the cryptographic operation, including a predefined password/key derivation process and AES-based encryption.

Understanding these parameters was important because symmetric encryption is reversible when the correct algorithm, derived key, initialization vector, and ciphertext are available.

Instead of modifying the original evidence, exported copies of the encrypted files were used for recovery.

## 5. File Recovery
A Python recovery script was used to reproduce the malware's cryptographic process in reverse. The workflow consisted of deriving the required AES key material from the script's predefined secret, initializing the cipher with the same parameters, decrypting each `.enc` file, removing the padding, and writing the recovered data to new files.

The process successfully produced:

```text
IMF-Mission.pdf
IMF-Secret.pdf
```

Both recovered documents opened correctly as valid PDFs, providing practical confirmation that the decryption parameters were correct.

![Successful decryption](images/decryption-success.png)

![Recovered PDF files](images/recovered-files.png)

## 6. Recovered Evidence
`IMF-Secret.pdf` contained an Operation Shadow Veil mission overview, while the recovered `IMF-Mission.pdf` contained additional intelligence and the challenge's final secret string.

The flag itself is intentionally omitted from this public write-up. The important forensic result is that it was recovered directly from a successfully decrypted document rather than obtained through guessing or external answer lookup.

![Recovered mission overview](images/recovered-secret-document.png)

![Recovered mission evidence — flag omitted](images/recovered-mission-redacted.png)

## Attack Reconstruction
The evidence supports the following sequence:

1. The user interacted with Microsoft Edge and downloaded a suspicious double-extension executable.
2. Edge History linked `IMF-Info.pdf.exe` to an HTTP server at `192.168.16.128:8000`.
3. Windows Mail artifacts contained incident-related correspondence referencing three relevant server IP addresses.
4. The executable contained or invoked an obfuscated PowerShell encryption routine.
5. Files on the endpoint were transformed into `.enc` files.
6. The encryption parameters were reconstructed from the malicious logic.
7. The encrypted artifacts were exported and decrypted in a controlled manner.
8. Valid PDF documents were recovered, one of which contained the final secret string.

## Key Findings
| Finding | Evidence |
|---|---|
| Suspicious executable | `IMF-Info.pdf.exe` |
| Download source | `192.168.16.128:8000` |
| Browser artifact | Microsoft Edge `History` SQLite database |
| Mail artifact | Windows communications artifacts / `HxStore.hxd` |
| Referenced infrastructure | `145.67.29.88`, `212.33.10.112`, `192.168.16.128` |
| Encrypted artifacts | `IMF-Mission.enc`, `IMF-Secret.enc` |
| Recovered artifacts | `IMF-Mission.pdf`, `IMF-Secret.pdf` |
| Recovery method | Reproduction and reversal of the malware's symmetric encryption routine |

## Forensic Takeaways
This investigation demonstrated why browser databases and application artifacts should be correlated rather than examined independently. Edge History established the download source, Windows Mail provided contextual evidence, filesystem analysis identified the encrypted artifacts, and malware/script analysis provided the information needed to recover the affected documents.

It also reinforced an important forensic principle: **finding an IOC is only the beginning**. Reviewing the surrounding artifact and establishing why the value exists provides the context necessary to turn an indicator into defensible evidence.

## Disclaimer
This repository documents a controlled CyberDefenders training lab performed for educational and defensive cybersecurity purposes. No real-world systems were targeted.
