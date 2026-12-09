# Cyber Forensic — Practical Examination Details

- **University:** LOK JAGRUTI KENDRA UNIVERSITY
- **Programme:** Integrated MSc
- **Division:** B
- **Semester:** 9
- **Examination:** Final University Practical Examination, Winter 2026
- **Subject Code:** 150029906
- **Subject:** Cyber Forensic
- **Date printed:** 07/12/26
- **Total marks:** 50

## SET-1
1. Live Memory Acquisition Using Magnet DumpIt and Process Identification — 20 marks
   - Create `C:\Memory_Forensic`, run `training_malware.py` (harmless PID-printing script), and record PID.
   - Acquire memory using Magnet DumpIt as Administrator; record dump filename and size.
   - Run Volatility 3 `windows.pslist` and `windows.cmdline`; locate the script process PID.
   - Save outputs as text files and compare the PID with the script's PID.
2. Disk Image Analysis Using Autopsy — 20 marks
   - Create a new case with case name and number.
   - Review Deleted Files, Web/Email artefacts and File System views.
   - Record three deleted file names and three artefacts found.
   - Review Timeline and note dates/periods associated with deleted files.
   - Generate an HTML report using Autopsy.
3. Viva — 10 marks.

## SET-2
1. Memory Analysis Using Volatility 3 — 20 marks
   - Run `windows.psscan` and `windows.pslist`.
   - Run `windows.netscan` and `windows.cmdline`; record two network connections with local/remote IP, port and PID.
   - Run `windows.svcscan` and `windows.malfind`; note any suspicious service or memory region.
   - Save each plugin output in its own .txt file using output redirection.
2. Creating a RAW Forensic Image and Verifying Integrity Using FTK Imager — 20 marks
   - Select the examiner-provided logical/USB drive and create a RAW (dd) image.
   - Enter case details and save under `D:\Forensic_Image\`.
   - Record image name, size and hash values reported after verification.
   - Mount as drive L:, recover three files of different formats to `D:\Forensic_Image\Recovered\`.
   - Calculate SHA-256 using `certutil` and unmount the image.