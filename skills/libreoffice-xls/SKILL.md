---
name: libreoffice-xls
description: Open, read and convert Excel spreadsheets (.xls, .xlsx) with LibreOffice from the command line - turn a sheet into CSV to read it, pick one sheet or export all of them, or convert to .xlsx, .ods or PDF - without Excel and without Python spreadsheet libraries. Use when asked to open, read, inspect or convert an .xls or .xlsx file, especially an old binary .xls that other tools cannot read.
license: Apache-2.0 (LICENSE in the plugin)
compatibility: Needs LibreOffice installed (the soffice command). Tested with LibreOffice 24.2 on Linux.
metadata:
  version: "0.1.0"
---

# Open .xls files with LibreOffice

An old `.xls` (Excel 97-2003, binary) cannot be read as text, and many libraries no longer open it. LibreOffice
can: run it headless to convert the file into something you can read, usually CSV.

## 1. Check LibreOffice is there

```bash
soffice --version
```

If the command is missing, ask the user to install LibreOffice (on Debian or Ubuntu the package is
`libreoffice-calc`). On macOS the command is usually
`/Applications/LibreOffice.app/Contents/MacOS/soffice`, on Windows `"C:\Program Files\LibreOffice\program\soffice.exe"`.

## 2. Convert, then read the result

Work on a copy or write to a separate folder with `--outdir`; the original is never changed.

| goal | command |
|---|---|
| first sheet to CSV | `soffice --headless --convert-to csv file.xls --outdir out` |
| every sheet to its own CSV (`out/file-<Sheet>.csv`) | `soffice --headless --convert-to 'csv:Text - txt - csv (StarCalc):44,34,UTF8,1,,0,false,true,false,false,false,-1' file.xls --outdir out` |
| only sheet 2 | same as above with the last field `2` instead of `-1` |
| to .xlsx | `soffice --headless --convert-to xlsx file.xls --outdir out` |
| to .ods | `soffice --headless --convert-to ods file.xls --outdir out` |
| to PDF (to look at it) | `soffice --headless --convert-to pdf file.xls --outdir out` |

The same commands work for `.xlsx` input. The CSV filter options are, in order: field separator (44 = comma,
59 = semicolon, 9 = tab), text delimiter (34 = "), character set (`UTF8`), first line, cell format, language, quote all
text, detect special numbers, save cell contents as shown, export formulas, remove space, sheet (`-1` = all,
`N` = sheet N). Use semicolon when values contain decimal commas.

Then read the CSV like any text file. Sheet names are not in a first-sheet CSV: use the all-sheets form to see them
in the file names.

## 3. Open it for the user

To open the file in the LibreOffice window on the user's screen: `libreoffice --calc file.xls`.

## When nothing is written

- `soffice` prints `convert ... -> ...` for each file it writes; if that line is missing, the conversion did not run.
- If LibreOffice is already open on the user's desktop, a headless run can quietly do nothing. Give it its own
  profile folder: `soffice -env:UserInstallation=file:///tmp/lo-profile --headless --convert-to csv file.xls --outdir out`.
- Password-protected files cannot be converted this way; ask the user to open and save them without a password.

## Writing back

Edit the CSV, then convert it back:
`soffice --headless --infilter="CSV:44,34,76,1" --convert-to xls file.csv --outdir out` (76 = UTF-8 in this
position). Formatting, formulas and other sheets are not kept by a CSV round trip; say so to the user.
