# User Flow: CSV to JSON Converter

## Flow 1: Simple Conversion (Happy Path)
1. **User Input:** User runs the CLI command with only the source file path.
   - Example: `csv-convert data.csv`
2. **Auto-Detection:** The tool analyzes the first few rows to detect the delimiter (comma, semicolon, or tab).
3. **Execution:** The tool streams the CSV data, converting each row into a JSON object.
4. **Output:** A JSON file (`data.json`) is created in the same directory, containing an array of objects.
5. **Feedback:** The CLI displays a progress bar and a final summary (rows processed, output path).

## Flow 2: Expert Configuration (Custom Delimiter & NDJSON)
1. **User Input:** User specifies a custom delimiter and requests NDJSON output for a massive file.
   - Example: `csv-convert --file big_data.log --delimiter "|" --format ndjson --output processed.json`
2. **Validation:** The tool verifies the input file exists and the delimiter is a single character.
3. **Execution:** The tool streams the data, writing each JSON object followed by a newline to `processed.json`.
4. **Feedback:** Real-time updates on processing speed (rows/sec) and total progress.

## Flow 3: Header Management
1. **User Input:** User converts a file that lacks a header row, providing custom column names.
   - Example: `csv-convert data_no_header.csv --no-header --columns "id,name,email"`
2. **Execution:** The tool uses the provided column names as keys for the resulting JSON objects.
3. **Output:** JSON file with correctly mapped keys.