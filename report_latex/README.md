# Báo cáo LaTeX

Biên dịch từ thư mục này bằng Tectonic portable:

```powershell
..\tools\tectonic\tectonic.exe main.tex --outdir output --keep-logs --keep-intermediates
```

File PDF đầu ra: `output/main.pdf`.

Bản hiện tại biên dịch thành 59 trang A4. Để kiểm tra trực quan từng trang bằng
Poppler portable đã tải trong workspace:

```powershell
..\tools\poppler\poppler-26.09.0\Library\bin\pdftoppm.exe -png -r 110 output\main.pdf output\rendered\page
```

Trước khi nộp, chỉnh các macro `\School`, `\Faculty`, `\StudentName`, `\StudentID` và `\Instructor` ở đầu `main.tex`.
