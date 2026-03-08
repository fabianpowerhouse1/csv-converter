# User Manual: CSV to JSON Converter CLI

## Overview
A lightweight, high-performance CLI tool designed to convert large CSV files into JSON or NDJSON formats with minimal memory footprint.

## Installation
(Refer to the installation script or package manager documentation for your specific environment.)

## Usage

### Simple Conversion
To convert a CSV file with default settings (auto-detect delimiter):
```bash
csv-json mydata.csv
```
This will create a `mydata.json` file in the same directory.

### Specify Delimiter
If the auto-detection fails or you want to be explicit:
```bash
csv-json mydata.txt --delimiter ';'
```

### Output Formats
The tool supports standard JSON (array of objects) and Newline Delimited JSON (NDJSON).
```bash
csv-json data.csv --format ndjson --output data.ndjson
```

## Commands & Options
-   `--delimiter, -d`: Specify the character used to separate values (e.g., ',', ';', '\t').
-   `--format, -f`: Output format (`json` or `ndjson`). Default: `json`.
-   `--output, -o`: Specify the output filename.
-   `--verbose, -v`: Enable detailed logging for debugging.
