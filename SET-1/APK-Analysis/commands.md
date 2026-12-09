# SET-1 Q1 — APK Analysis and SQLite Artifact Recovery

## A. Create folders and hash original APK
```cmd
mkdir 01_Original
mkdir 02_Working_Copy
mkdir 03_Extracted
mkdir 04_Results
certutil -hashfile 01_Original\diva-beta.apk SHA256
certutil -hashfile 01_Original\diva-beta.apk SHA256 > 04_Results\hash.txt
```
Place the supplied `diva-beta.apk` in `01_Original` first.

## B. Copy and decode with Apktool
```cmd
copy 01_Original\diva-beta.apk 02_Working_Copy\diva-beta_working.apk
apktool d 02_Working_Copy\diva-beta_working.apk -o 03_Extracted\diva
```
Open `03_Extracted\diva\AndroidManifest.xml`. Record actual Package name, Version name, Version code and any three permissions/activities.

## C. Search decoded smali
```cmd
findstr /S /I /N "password login" 03_Extracted\diva\smali\*.* > 04_Results\login_password.txt
findstr /S /I /N "SQLiteDatabase CREATE TABLE" 03_Extracted\diva\smali\*.* > 04_Results\sqlite.txt
```
If the APK has additional `smali_classes2` directories, include them in the search. Results and manifest values must come from the actual APK.

## Switches
- `/S`: search subdirectories
- `/I`: ignore case
- `/N`: show line numbers
- `>`: save output to a file