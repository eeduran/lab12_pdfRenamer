# Renameatron 9001: PDF Splitter/Saver

This Python script scans a large PDF file containing multiple purchase orders and automatically splits it into smaller PDF files. Each smaller file is grouped based on a unique combination of **Purchase Order number** and **Vendor name**. The new PDFs are saved inside a folder named `output_pdfs`.

## What This Script Does

- Scans each page of a PDF file  
- Extracts the PO number and Vendor name using text patterns  
- Groups pages with the same PO number and Vendor  
- Saves each group as a separate PDF (e.g., `PO123456_VENDORNAME_signed.pdf`)  
- Works on Windows, macOS, and Linux  

## Folder Structure

When you run the script, your folder will look like this:

```
your-folder/
├── your-large-pdf.pdf
├── script.py
└── output_pdfs/
    ├── PO123456_VENDOR1_signed.pdf
    ├── PO789012_VENDOR2_signed.pdf
    └── ...
```

## How It Works

1. The `split_large_pdf()` function is the main driver of the script.  
2. It uses `pdfplumber` to read the text from each PDF page.  
3. Each page’s text is passed to `extract_po_vendor()`, which uses regular expressions to extract the PO number and Vendor name.  
4. Pages with the same PO number and Vendor name are grouped together.  
5. For each group, `save_grouped_pdf()` is called to write those pages into a new PDF file using `PyPDF2`.  

## Requirements

Install the required libraries using pip:

```bash
pip install pdfplumber PyPDF2
```

## How to Use

1. Place this script in a folder with your large `.pdf` file.  
2. Make sure only one `.pdf` file is present in the folder. The script will use the first one it finds.  
3. Run the script:

```bash
python script.py
```

4. Look inside the `output_pdfs` folder for your split PDFs.

## Why Two Libraries?

- `pdfplumber` is used to extract readable text from each PDF page.  
- `PyPDF2` is used to copy and save new PDFs from the original pages.  

Both are needed because one is great for reading (`pdfplumber`), and the other is great for writing (`PyPDF2`).  

## Example Use Case

You receive a bulk PDF file with hundreds of purchase orders packed into a single file. Instead of manually splitting the pages by hand, this script automatically extracts the PO number and Vendor name from each page and creates neatly organized PDFs per PO and Vendor.

## Notes

- PO numbers must match the format: `Purchase Order #: XXXXXXXX` (8 characters)  
- Vendor names are extracted from the text between `Vendor:` and `Ship to:`  
- Filenames are cleaned of special characters and limited to 50 characters to avoid filesystem issues.

##################### FOR V2 ############################
# Renamatron 9001

A Python-based automation tool designed to split large purchase
order PDFs into individual, organized PDF files based on their
purchase order numbers and vendor names.

## Overview

Renamatron 9001 automates the process of separating and renaming
purchase orders, reducing manual data entry and document
processing time.

The program extracts purchase order information from each page,
groups related pages together, and saves each purchase order
as an individual PDF.

## Versions

| Version | Source File | Purpose |
|---------|-------------|---------|
| V1 | renameatron9001.py | Original purchase order template |
| V2 | renamatron9001v2.py | Updated purchase order template |

V2 is the recommended version for current purchase orders.
V1 is retained for processing legacy documents.

## Features

- Automatic purchase order number extraction
- Automatic vendor name extraction
- Multi-page purchase order grouping
- Automatic PDF splitting and renaming
- Filename sanitization
- Automatic output folder creation
- Warning messages for unrecognized pages
- Processing results and output file count
- Standalone Windows executable

## What's New in V2

- Updated regular expression to support the new purchase
  order template.
- Purchase order numbers are identified by a capital P
  followed by exactly seven digits.
- Removed dependency on the position of the purchase
  order label during text extraction.
- Added warnings for pages that cannot be processed.
- Improved completion and error messages.
- Built and tested as a standalone Windows executable.

## Technologies Used

- Python
- pdfplumber
- PyPDF2
- Regular expressions (re)
- Operating system library (os)
- PyInstaller

## How It Works

1. The program identifies the first PDF in the current folder.
2. pdfplumber extracts text from each page.
3. Regular expressions identify the purchase order number
   and vendor name.
4. Related pages are grouped using a Python dictionary.
5. PyPDF2 creates a separate PDF for each purchase order.
6. The resulting files are saved in the output_pdfs folder.

## Output Naming Convention

Each purchase order is saved using the following format:

    PO_NUMBER_VENDOR_NAME_signed.pdf

Example:

    P0012345_Example_Vendor_signed.pdf

Vendor names are limited to 50 characters, and selected
characters are replaced with underscores for filename
compatibility.

The program preserves the original PDF pages. It does not
apply or validate digital signatures.

## Running the Windows Executable

Python is not required when using the standalone executable.

1. Download renamatron9001v2.exe from the Releases section.
2. Place the executable in a folder.
3. Place one combined purchase order PDF in the same folder.
4. Double-click the executable.
5. Review the terminal output for warnings.
6. Open the generated output_pdfs folder.

Example folder structure:

    PurchaseOrders/
    ├── renamatron9001v2.exe
    ├── PurchaseOrders.pdf
    └── output_pdfs/
        ├── P0012345_Example_Vendor_signed.pdf
        └── P0012346_Another_Vendor_signed.pdf

## Running From Source

### Requirements

- Python 3.11 or 3.12
- pdfplumber 0.11.6
- PyPDF2 3.0.1

Install the required libraries:

```bash
python -m pip install pdfplumber==0.11.6 PyPDF2==3.0.1
```

Run V2:

```bash
python renamatron9001v2.py
```

Run the original version:

```bash
python renameatron9001.py
```

## Building the Windows Executable

On a Windows computer with Python installed:

```cmd
py -3.12 -m pip install pdfplumber==0.11.6 PyPDF2==3.0.1 pyinstaller
```

Build the executable:

```cmd
py -3.12 -m PyInstaller --onefile renamatron9001v2.py
```

The executable will be generated inside the dist folder.

## Limitations

- Only the first PDF in the current folder is processed.
- PDFs must contain extractable text.
- V2 expects purchase order numbers beginning with P
  followed by seven digits.
- Pages without recognizable purchase order information
  are skipped and reported through warning messages.
- Existing output files with matching filenames may be
  overwritten.
- Users should verify the output page count and review
  warnings before distributing processed documents.
  - Purchase order numbers must contain exactly eight
  alphanumeric characters.
- If any page cannot be identified, the program stops
  without generating new output PDFs.
- Existing output files from previous runs are not
  automatically removed.

## Testing

V2 has been tested on macOS using Python 3.11 and as a
standalone Windows executable built using Python 3.12.

Testing included:

- Single-page purchase orders
- Multi-page purchase orders
- Purchase order number accuracy
- Vendor name accuracy
- Page grouping and ordering
- Visible signature preservation
- Windows executable functionality

## Future Improvements

- Automatic detection of purchase order templates
- Improved filename sanitization
- Comprehensive processing reports
- Automated page count verification
- Graphical user interface
- Automated testing
- Consolidation of legacy and current versions

## Project Purpose

This project was developed to automate repetitive document
processing tasks and improve administrative workflow efficiency
through practical software development.

## Privacy

Actual purchase orders and generated purchasing documents
are excluded from this repository.
## What's New in V2

- Added support for the updated purchase order template.
- Restored label-based purchase order number extraction.
- Adjusted PDF text extraction tolerance to correctly
  associate purchase order numbers with their labels.
- Removed restrictions on purchase order number prefixes.
- Added warnings for unrecognized pages.
- Added page-count validation to prevent incomplete
  batches from being generated.
- Improved completion and error messages.
- Retained multi-page purchase order grouping.