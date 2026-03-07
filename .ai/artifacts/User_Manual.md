# CSV Converter User Manual

## Overview
The CSV Converter is a high-performance CLI tool designed to transform large CSV datasets into JSON format while maintaining a low memory footprint.

## Installation
(Instructions based on the final distribution format, e.g., `npm install -g csv-json`)

## Basic Usage
To convert a file with default settings:
```bash
csv-json data.csv
```
This will generate `data.json` in the current directory.

## Advanced Options
- **-o, --output [path]**: Specify a custom output filename or path.
- **-d, --delimiter [char]**: Force a specific delimiter (e.g., `;`, `|`, `	`).
- **--ndjson**: Output Newline Delimited JSON instead of a standard JSON array (recommended for very large files).
- **--encoding [type]**: Specify input file encoding (default: utf-8).
- **--strict**: Terminate processing if a malformed row is encountered.

## Examples
**Convert a pipe-delimited file to NDJSON:**
```bash
csv-json data.csv -d "|" --ndjson
```

**Convert and specify output name:**
```bash
csv-json source.csv -o converted_data.json
```
