API
---
- Build jar by mvn package.
- Copy tessdata folder next to the jar / into working directory before running the jar.
- Add more language data packs from https://github.com/tesseract-ocr/tessdata.
- Contains dlls for Windows
- **For running on Linux, tesseract and ghostscript shared libs must be installed separately.**

Test to import to postman:
```
curl -X POST \
  'http://localhost:8080/toSearchablePdf?lang=eng' \
  -H 'Cache-Control: no-cache' \
  -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  -F 'file=@D:\test\crap.tif'
```

Frontend APP
---
- Runs on PHP 7.1.11
- Uses modified Bootstrap Signin template including jQuery and other relevant js and css files
- Uses open source library Dropzone.js for uploading files
- Uploaded files are stored in files folder as well as results converted by OCR