# SET-1 Q2 — Disk Image Analysis Using Autopsy

**Marks:** 20

> Use only the disk image/evidence supplied by your examiner or a disk you are authorised to examine. Do not upload evidence images or recovered personal data to a public repository.

## A. Create a new case

1. Open Autopsy.
2. Select **New Case**.
3. Enter the case name and case number supplied by your examiner.
4. Choose a case directory in your lab working folder.
5. Complete the case creation wizard.
6. Add the supplied disk image / data source using the option appropriate to the evidence provided.

Record the exact case name, case number and evidence source.

## B. Review artefacts

In the Data Sources / Results tree, review the views requested in the exam:
- **Deleted Files:** record three deleted file names if present.
- **Web / Email artefacts:** record three artefacts found (for example, browser history, web search, cookies, email-related artefacts), using the exact labels and values shown by Autopsy.
- **File System:** inspect folders and files; record relevant file names and paths.

Do not invent deleted files or artefacts. If fewer than three are present, state what was actually found.

## C. Timeline

1. Open the **Timeline** view.
2. Filter/navigate to the relevant time range.
3. Identify timestamps associated with the deleted-file entries you recorded.
4. Record the date/period shown by Autopsy, including timezone if displayed.

| Deleted file | Date / period shown in Timeline |
|---|---|
| [actual file 1] | [actual date/time] |
| [actual file 2] | [actual date/time] |
| [actual file 3] | [actual date/time] |

## D. Generate HTML report

1. Use Autopsy's **Generate Report** function.
2. Select the HTML report option available in your installed version.
3. Choose a destination folder in your case working directory.
4. Select the relevant report contents/modules and generate the report.
5. Record the report folder/path and confirm it opens in a browser.

## Findings template

**Case name:** [actual case name]  
**Case number:** [actual case number]  
**Evidence source:** [actual source]

### Three deleted files
1. [actual filename]
2. [actual filename]
3. [actual filename]

### Three Web/Email/File System artefacts
1. [actual artefact and source/view]
2. [actual artefact and source/view]
3. [actual artefact and source/view]

### Timeline
- [actual date/period and associated deleted file]
- [actual date/period and associated deleted file]
- [actual date/period and associated deleted file]

**HTML report path:** [actual generated path]

## Conclusion

[Summarise the artefacts and timeline observations actually found in Autopsy.]