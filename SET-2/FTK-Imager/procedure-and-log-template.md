# SET-2 Q2 — RAW Forensic Image Using FTK Imager

## A. Create RAW image
1. Open FTK Imager.
2. Select File → Create Disk Image.
3. Choose Logical Drive and select the authorised lab drive.
4. Add destination and choose Raw (dd).
5. Enter case details.
6. Save under `D:\Forensic_Image\` and start imaging.

## B. Record FTK results
- Image filename: [actual filename]
- Image format: RAW (dd)
- Image size: [actual size]
- Hash algorithm(s): [as reported by FTK]
- Hash value(s): [actual value(s)]
- Verification result: [actual result]

## C. Mount and recover
1. Mount the image using drive letter L:.
2. Recover three files of different formats (e.g. TXT, PDF, image).
3. Save them under `D:\Forensic_Image\Recovered\`.
4. Record actual recovered filenames and types:
   - [file 1]
   - [file 2]
   - [file 3]

## D. SHA-256 and unmount
```cmd
certutil -hashfile "D:\Forensic_Image\actual-image-filename.dd" SHA256
```
Replace the filename with the real image name. Record the hash and unmount the image.

Do not invent image size, hash values or recovered file names. Use only the actual lab output.