# Cyber Forensics — Viva Questions

## APK / SQLite
1. APK? Android Package Kit; Android app installation package.
2. DIVA? Damn Insecure and Vulnerable App; intentionally vulnerable Android app for security learning.
3. Apktool? Tool to decode and rebuild APK resources/code representation.
4. SHA-256? Cryptographic hash function used for integrity checking.
5. AndroidManifest.xml? Contains app metadata, components and permissions.
6. SQLite? Lightweight embedded relational database.
7. Smali? Human-readable assembly representation of Android DEX bytecode.

## Memory / Volatility
8. Memory forensics? Examining RAM data for digital evidence.
9. Volatility 3? Open-source memory analysis framework.
10. Memory dump? Captured copy of memory contents.
11. PID? Process Identifier.
12. PPID? Parent Process Identifier.
13. DLL? Dynamic Link Library.
14. windows.info? Reports OS/kernel-related memory information.
15. windows.pslist? Lists processes.
16. windows.pstree? Shows parent-child process relationships.
17. windows.dlllist? Lists DLLs loaded by a process.

## Email
18. Email spoofing? Forging sender information to make an email appear to come from another source.
19. Email header? Metadata including sender, recipient, date, subject and routing.
20. SPF? Sender Policy Framework; checks authorised sending hosts for a domain.
21. DKIM? DomainKeys Identified Mail; verifies a cryptographic email signature.
22. DMARC? Domain-based Message Authentication, Reporting and Conformance; applies domain policy and SPF/DKIM alignment.
23. Message-ID? Identifier assigned to an email.
24. Received entries? Header lines added by mail servers to record handling/routing.
25. AbuseIPDB? Service for checking IP address abuse reports.

## FTK Imager
26. FTK Imager? Forensic utility to acquire and preview digital evidence.
27. Forensic imaging? Creating a forensic copy of digital storage media.
28. RAW (dd)? Raw bitstream image format.
29. Hash verification? Comparing cryptographic hashes to check data integrity.
30. Mounting? Making a forensic image accessible as a logical drive.
31. Why unmount? To disconnect the mounted image cleanly after examination.

## Quick commands
- mkdir — create directories
- copy — copy a file
- certutil -hashfile file SHA256 — calculate SHA-256
- apktool d — decode APK
- findstr — search text
- windows.info — system information
- windows.pslist — process list
- windows.pstree — process tree
- windows.dlllist --pid PID — DLLs for a process
- > file.txt 2>&1 — redirect output and errors to a text file