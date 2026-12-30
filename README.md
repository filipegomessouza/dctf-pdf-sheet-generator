# DCTF PDF Sheet Generator

A command-line tool that reads **DCTF** PDFs (*Declaração de Débitos e Créditos Tributários Federais*, the Brazilian federal tax debts and credits return) and compiles their key data into a single Excel spreadsheet (`.xlsx`).

Instead of opening each declaration and copying values by hand, drop all the PDFs into a folder, run one command, and get a consolidated, chronologically sorted sheet.

## Extracted data

For every declaration found in the PDFs, the following fields are extracted and written as spreadsheet columns:

| Column | Description |
|---|---|
| `CÓDIGO RECEITA` | Federal revenue (tax) code |
| `PERÍODO DE APURAÇÃO` | Assessment period: month/year or quarter/year |
| `DÉBITO APURADO` | Assessed debt amount |
| `ARQUIVO DE ORIGEM` | Name of the source PDF file |

Rows are sorted by assessment period, from oldest to newest.

> **Note:** column headers are kept in Portuguese to match the terminology of the original DCTF documents.

## Requirements

- Python 3.11 or later
- The dependencies listed in [`requirements.txt`](requirements.txt) (mainly [PyMuPDF](https://pymupdf.readthedocs.io/), [pandas](https://pandas.pydata.org/) and [openpyxl](https://openpyxl.readthedocs.io/))

## Getting started

### 1. Install the dependencies

Using a virtual environment is recommended:

```bash
python -m venv .venv
source .venv/bin/activate   # on Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Add your PDFs

By default, the tool reads every `.pdf` file in the `pdfs/` folder. You can point it to a different folder with the `--folder` option.

### 3. Run it

```bash
python main.py
```

This creates a `declarations.xlsx` file in the current directory.

### Command-line options

| Option | Default | Description |
|---|---|---|
| `-f`, `--folder` | `pdfs` | Path to the folder containing the PDFs |
| `-o`, `--output` | `declarations.xlsx` | Path to the output spreadsheet |

**Example with custom options:**

```bash
python main.py -f /path/to/pdfs -o result.xlsx
```

## Handling unexpected files

If a PDF does not follow the expected layout (for example, when the number of codes, periods and amounts found does not match), that file is skipped and the data identified in it is printed to the terminal, so you can review it manually. All other files are still processed normally.

## Project structure

```
dctf-pdf-sheet-generator/
├── main.py                          # Application entry point
├── requirements.txt                 # Python dependencies
├── pdfs/                            # Default input folder for PDFs
└── src/
    ├── argparsers/
    │   ├── argparser.py             # Base interface for argument parsers
    │   └── declaration_argparser.py # Command-line argument parser
    ├── builders/
    │   └── declaration_builder.py   # Reads the PDFs and builds the spreadsheet
    ├── fields/
    │   ├── field.py                 # Base interface for extracted fields
    │   ├── code_field.py            # Field: revenue code
    │   ├── debit_field.py           # Field: assessed debt
    │   ├── filename_field.py        # Field: source file name
    │   └── period_field.py          # Field: assessment period
    └── pdf_readers/
        ├── pdf_reader.py            # Base interface for PDF readers
        └── py_mu_pdf_reader.py      # PyMuPDF implementation
```

## Extending

Each column is defined by a class in `src/fields/` that implements the `Field` interface: a regular expression to find the value in the PDF text, a function to clean up each match, and the column name. To extract a new piece of data, create a new `Field` subclass and add it to the list returned by `DeclarationBuilder.__fields()`.

Likewise, a different PDF library can be used by implementing the `PdfReader` interface in `src/pdf_readers/`.
