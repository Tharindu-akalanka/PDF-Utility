# PDF Utility

A small Python desktop application for common PDF tasks. The Tkinter interface
lets you select files and choose where to save the processed output.

## Features

- Merge multiple PDF files into one
- Split a PDF by choosing a page range; save the selected range and remaining
  pages as separate files
- Remove selected page numbers from a PDF
- Convert each page in a PDF to a JPG image

The current application does not convert JPG files to PDF, add watermarks, or
compress PDFs.

## Tech stack

- Python 3
- Tkinter for the desktop interface
- PyPDF2 for merging, splitting, and page removal
- PyMuPDF (`fitz`) for rendering PDF pages as JPG images

## Run locally

1. Install Python 3 and ensure Tkinter is available. On Debian/Ubuntu, Tkinter
   may need the system package `python3-tk`.
2. From the project directory, install the Python packages:

   ```sh
   python -m pip install PyPDF2 PyMuPDF
   ```
3. Start the application:

   ```sh
   python pdf_utility.py
   ```

The app opens a desktop window; use its file dialogs to choose input PDFs and
output paths.
