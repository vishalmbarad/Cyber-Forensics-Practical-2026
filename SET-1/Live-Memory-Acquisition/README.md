# SET-1 Q1 — Live Memory Acquisition Using Magnet DumpIt and Process Identification

**Subject code:** 150029906  
**Subject:** Cyber Forensic  
**Date on paper:** 07/12/26  
**Marks:** 20

> Run only on a computer you own or are authorised to examine. Memory images may contain passwords, tokens, private messages and other sensitive data. Store them securely; do not commit a real memory dump to a public repository.

## A. Create working folder and harmless process

Open Command Prompt:

```cmd
mkdir C:\Memory_Forensic
cd /d C:\Memory_Forensic
```

Create `training_malware.py` with this harmless training script:

```python
import os
import time

print("Harmless forensic training process")
print("PID:", os.getpid(), flush=True)

while True:
    time.sleep(5)
```

Save it as `C:\Memory_Forensic\training_malware.py` and run:

```cmd
python training_malware.py
```

Record the PID printed by the script. Keep the process running during acquisition. Stop it with Ctrl+C after the required practical steps.

## B. Acquire memory with Magnet DumpIt

1. Run Magnet DumpIt as Administrator, following the lab's installed version/interface.
2. Select the approved output destination: `C:\Memory_Forensic\`.
3. Start the memory acquisition and wait for completion.
4. Record the exact dump filename and size shown by the tool / Windows file properties.

To list the dump file and size from CMD:

```cmd
dir C:\Memory_Forensic
```

Do not guess the dump filename or size; record the values from your actual acquisition.

## C. Examine the dump with Volatility 3

Use the actual dump filename in place of `memory.dmp`:

```cmd
cd /d C:\Memory_Forensic
python vol.py -f memory.dmp windows.pslist > pslist.txt 2>&1
python vol.py -f memory.dmp windows.cmdline > cmdline.txt 2>&1
```

Open `pslist.txt` and `cmdline.txt`. Locate the `python.exe` process whose command line refers to `training_malware.py`. Record its PID.

## D. Compare PID

Compare:
- PID printed by `training_malware.py` in step A.
- PID found in Volatility output in step C.

Record **MATCH** or **DOES NOT MATCH** based on the actual results. A process may have exited before acquisition or may not be recoverable in the captured memory; report that accurately.

## E. Evidence checklist

- [ ] Working folder created
- [ ] `training_malware.py` executed
- [ ] PID recorded from script
- [ ] Magnet DumpIt acquisition completed
- [ ] Dump filename and size recorded
- [ ] `pslist.txt` saved
- [ ] `cmdline.txt` saved
- [ ] PID comparison recorded

## Results table

| Item | Actual result |
|---|---|
| Script PID | [enter actual PID] |
| Memory dump filename | [enter actual filename] |
| Dump size | [enter actual size] |
| Volatility PID | [enter actual PID or not found] |
| PID comparison | [MATCH / DOES NOT MATCH / NOT FOUND] |

## Conclusion

[Write a short conclusion based only on the actual acquisition and Volatility outputs.]