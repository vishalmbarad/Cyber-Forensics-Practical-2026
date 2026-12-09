# SET-1 Q2 — Memory Analysis Using Volatility 3

Replace `memory.dmp` with the supplied dump's actual path.

## A. System information
```cmd
python vol.py -f memory.dmp windows.info
python vol.py -f memory.dmp windows.info > info.txt 2>&1
```
Record Kernel Base, DTB and Is64Bit from output.

## B. Processes and process tree
```cmd
python vol.py -f memory.dmp windows.pslist
python vol.py -f memory.dmp windows.pslist > pslist.txt 2>&1
python vol.py -f memory.dmp windows.pstree
python vol.py -f memory.dmp windows.pstree > pstree.txt 2>&1
```
Locate the `training_malware.py` (`python.exe`) process. Record actual PID, PPID and parent process.

## C. DLL list for that PID
Replace PID with the actual numeric process ID:
```cmd
python vol.py -f memory.dmp windows.dlllist --pid PID
python vol.py -f memory.dmp windows.dlllist --pid PID > dlllist.txt 2>&1
```
Review DLL paths/names in context. An unfamiliar name alone does not prove maliciousness.

## D. Show output files
```cmd
dir *.txt
```
Required: info.txt, pslist.txt, pstree.txt, dlllist.txt.