# extract — PDF → plain text batch converter

A Bash script that extracts text from every PDF in ./input and writes corresponding .txt files to ./output using `pdftotext`.

## Requirements
- `pdftotext` (from `poppler-utils` or xpdf)

## Usage
1. Make executable:
   chmod +x extract
2. Run:
   ./extract

To change input/output paths edit the variables at the top of the script:
INPUT_DIR="./input"
OUTPUT_DIR="./output"
