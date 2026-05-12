# PDF Merger App (Python GUI)

## Description

This project is a PDF Merger application built using Python and Tkinter. It allows users to select multiple PDF files and combine them into a single document through a simple graphical interface.

Users can choose the files they want to merge and specify a name and location for the final merged PDF.

## Features

* Select multiple PDF files from your computer
* Merge PDFs into a single file
* Save the merged file with a custom name
* User-friendly GUI with file dialogs
* Displays success and error messages

## Technologies Used

* **Python**
* **tkinter** (for GUI, file dialogs, and alerts)
* **PyPDF2** (for merging PDF files)

## Requirements

* Python installed on your system
* tkinter (comes pre-installed with most Python distributions)
* PyPDF2

## Installation

Install the required library using pip:

```id="pdfmerge1"
pip install PyPDF2
```

## How to Run the Program

1. Save the code in a Python file (e.g., `pdf_merger.py`).
2. Open your terminal or IDE.
3. Run the program:

   ```
   python pdf_merger.py
   ```
4. Click the **"Merge PDFs"** button.
5. Select the PDF files you want to merge.
6. Choose a name and location to save the merged file.
7. The merged PDF will be created and saved.

## Example Usage

* Select files:

  * `file1.pdf`
  * `file2.pdf`
* Output:

  * `merged.pdf`

## Notes

* The program uses a file dialog to allow multiple file selection.
* The merged file is saved in the location specified by the user.
* Error handling is included to manage issues during merging.
* This project is useful for learning GUI development and file handling in Python.
