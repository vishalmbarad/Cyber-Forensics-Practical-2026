# SET-2 Q1 — Memory Analysis Using Volatility 3

**Marks:** 20

Use the memory dump provided by the examiner. Replace `memory.dmp` with its exact filename/path. Run commands from the working folder containing `vol.py`, or provide its full path.

## A. Run psscan and pslist

```cmd
python vol.py -f memory.dmp windows.psscan > psscan.txt 2>&1
python vol.py -f memory.dmp windows.pslist > pslist.txt 2>&1
```

Compare process listings. Note processes that appear in one output but not the other for further examination; an inconsistency alone is not proof of malware.

## B. Run netscan and cmdline

```cmd
python vol.py -f memory.dmp windows.netscan > netscan.txt 2>&1
python vol.py -f memory.dmp windows.cmdline > cmdline.txt 2>&1
```

From `netscan.txt`, record two actual network entries where available:

| Entry | Local IP | Local port | Remote IP | Remote port | PID |
|---|---|---:|---|---:|---:|
| 1 | [actual] | [actual] | [actual] | [actual] | [actual] |
| 2 | [actual] | [actual] | [actual] | [actual] | [actual] |

If fewer than two connections are present, report the actual number. Correlate PID/process details with `cmdline.txt`.

## C. Run svcscan and malfind

```cmd
python vol.py -f memory.dmp windows.svcscan > svcscan.txt 2>&1
python vol.py -f memory.dmp windows.malfind > malfind.txt 2>&1
```

Review service names, states, binary paths and any flagged memory regions. Treat plugin findings as leads for investigation, not automatic proof of malicious activity. Record the actual service/region and the reason it merits review.

## D. Required output files

Save each plugin output separately in the working folder:
- `psscan.txt`
- `pslist.txt`
- `netscan.txt`
- `cmdline.txt`
- `svcscan.txt`
- `malfind.txt`

## Findings template

- Memory dump: [actual filename]
- Volatility version: [actual version]

### Process comparison
- psscan observation: [actual result]
- pslist observation: [actual result]
- Differences requiring review: [actual result]

### Network connections
- Connection 1: [actual local/remote IP, ports, PID]
- Connection 2: [actual local/remote IP, ports, PID]

### Services and memory regions
- Service requiring review: [actual service / none found]
- malfind region requiring review: [actual PID/address/details / none found]
- Supporting evidence: [actual output]

### Conclusion
[Summarise only the evidence in the six output files.]