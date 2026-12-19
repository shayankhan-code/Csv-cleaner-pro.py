CSV Cleaner Pro
CSV Cleaner Pro is a small desktop application for cleaning CSV files. It uses Python's built-in csv module and a Tkinter graphical interface.
Features
Read CSV files using common encodings (utf-8-sig, cp1252, and latin-1).
Detect common delimiters: comma, semicolon, tab, and pipe.
Find the first non-empty row and use it as the header.
Remove completely empty rows.
Trim leading and trailing spaces.
Remove duplicate records.
Count missing values without deleting those records.
Reject rows with an incorrect number of columns (when enabled).
Validate basic email syntax (when enabled).
Save rejected rows and invalid-email rows to separate CSV files.
Save a cleaning report.
Preserve the selected source file by creating an original copy in the output folder.
Avoid overwriting earlier output files by adding a numeric suffix.
Requirements
Python 3.8 or newer is recommended.
Tkinter must be available in the Python installation.
No third-party Python packages are required.
The application uses tkinter, csv, os, re, and shutil, which are part of the Python standard library. Some Android Python environments may not support Tkinter; check that Tkinter works in your environment before relying on the GUI.
Run
Save csv_cleaner_pro.py on your device or computer.
Run it with Python:
python csv_cleaner_pro.py
Select a CSV file using Browse.
Choose the cleaning operations.
If email validation is enabled, select the email column.
Select CLEAN CSV.
Review the preview and the files created in the output folder.
The application creates input, output, and tests folders beside the Python script if they do not already exist. You can select a CSV from another folder too.
Output files
For an input file named customers.csv, the application can create:
customers_original.csv — a copy of the selected input file.
customers_cleaned.csv — the cleaned data.
customers_cleaning_report.txt — a summary of selected operations and results.
customers_rejected_rows.csv — rows rejected by column-count validation, if enabled.
customers_invalid_emails.csv — rows rejected by email validation, if enabled.
If those names already exist, the application uses suffixes such as _2, _3, and so on.
Important behavior and limitations
The original source file is not edited. The application copies it to the output folder.
The cleaned CSV is written using UTF-8 with a byte-order mark (utf-8-sig).
The cleaned CSV uses the delimiter detected when reading the source file.
Missing values are reported, not removed.
Blank email cells are retained. Non-blank email values that fail the basic syntax check are rejected when email validation is enabled.
Email validation checks syntax only. It does not confirm that an email address exists or can receive messages.
Duplicate detection compares the complete row after optional trimming. It does not identify duplicates based on one chosen column.
The first non-empty row is treated as the header. Files without a header need to be prepared before use.
Delimiter and encoding detection are heuristic. Review the preview and output when working with unusual CSV files.
The app loads the file into memory. Very large files may require a different, streaming-based design.
This is an early portfolio project, not a guarantee of compatibility with every CSV format.
Test data
sample_data.csv contains invented demonstration records, including extra spaces, a duplicate, a blank row, missing values, and an invalid email. It is safe to use for practice.
See tests/TESTING.md for a manual test checklist.
Privacy and responsible use
Use only files you own or have explicit permission to process. Do not commit customer data, personal information, passwords, API keys, or confidential business records to a public repository. Use fake or anonymized data in demonstrations.
Project structure
CSV-Cleaner-Pro/
├── csv_cleaner_pro.py
├── README.md
├── requirements.txt
├── .gitignore
├── sample_data.csv
├── input/
├── output/
└── tests/
    └── TESTING.md
Current status
This project is suitable for continued testing and portfolio development. Before offering it as a paid service, test it on messy CSV files from sources other than the developer, confirm the outputs manually, and document any format limitations.
