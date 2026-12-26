# Practical Digital Forensics: File and Photo Metadata

## Objective

To examine the metadata saved with files and photos, and to see what it can reveal during an investigation.

## Tools Used

- `pdfinfo` — shown in the screenshot for PDF metadata.
- `exiftool` — a command-line tool for EXIF data from images.

## What I Did

1. I noted that some metadata is saved by the operating system with a file. For a `TXT` file, examples are the file creation date and the last modification date.
2. I noted that a file can be opened with its official viewer or editor, or with a suitable forensic tool.
3. I noted that exporting a file to another format, such as `PDF`, would maintain most of the metadata of the original document. This depends on the PDF writer used.
4. I ran `pdfinfo` on `ransom-letter.pdf` to read its metadata.

![pdfinfo output for ransom-letter.pdf](../../assets/Pasted%20image%2020260809215900.png)

*Figure: pdfinfo output for ransom-letter.pdf, showing title, subject, author, creator, dates, page count, and file size.*

5. I studied photo EXIF data. EXIF stands for Exchangeable Image File Format. It is a standard for saving metadata to image files.
6. I ran `exiftool` on `letter-image.jpg` to read its metadata.

![exiftool output for letter-image.jpg](../../assets/Pasted%20image%2020260809220236.png)

*Figure: exiftool output for letter-image.jpg, showing file name, size, dates, permissions, and JPEG file type.*

![EXIF focal length and GPS position](../../assets/Pasted%20image%2020260809220346.png)

*Figure: Part of the EXIF output showing focal length, GPS position, hyperfocal distance, and light value.*

## Findings

- The PDF metadata shows the title "Pay NOW" and the subject "We Have Gato".
- The author is shown as Ann Gree Shepherd.
- The creator and producer are both Microsoft Word 2016.
- The creation date and modification date are both Wed Feb 23 09:10:36 2022 UTC.
- The PDF has 1 page, a file size of 71371 bytes, and PDF version 1.7. It is not encrypted.
- The image `letter-image.jpg` is a JPEG file of 127 kB. Its file modification date/time is 2022:02:23 08:53:33+00:00.
- When a photo is taken, the metadata can include the camera model or smartphone model, the date and time of image capture, and photo settings such as focal length, aperture, shutter speed, and ISO settings.
- The screenshot shows a focal length of 50.0 mm, a hyperfocal distance of 20.58 m, and a light value of 7.9.
- Smartphones are equipped with a GPS sensor. Finding GPS coordinates embedded in the image is highly probable. The GPS coordinates, that is latitude and longitude, would generally show the place where the photo was taken.
- The screenshot shows a GPS position of 51 deg 30' 51.90" N, 0 deg 5' 38.73" W.

## What I Learned

- Files carry metadata, such as creation and modification dates.
- Exporting a file to PDF can maintain most of the original metadata.
- `pdfinfo` shows useful PDF metadata, including author and creation date.
- `exiftool` shows EXIF data from images, including camera settings and GPS position.

## Conclusion

Metadata is a useful source of evidence. Document metadata can show the author and dates. Photo EXIF data can show camera settings and the GPS position where the photo was taken.
