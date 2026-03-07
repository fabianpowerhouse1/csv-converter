# Product Requirement Document (PRD): CSV Converter CLI

## 1. Jobs to be Done (JTBD)
- **Primary Job:** "I want to convert very large CSV files (500MB+) with various delimiters into JSON format locally, using a tool that is smart enough to handle defaults but flexible enough for expert parameters, so I can process data without relying on a server or hitting memory limits."

## 2. Constraints
- **Local Execution:** Must operate as a CLI tool without external dependencies or server-side processing.
- **Memory Efficiency:** Must handle files >= 500MB without exceeding typical system memory limits (streaming/buffered processing).
- **Format:** Output must be valid JSON or NDJSON.
- **Configurability:** Support for custom delimiters (comma, semicolon, tab, pipe).

## 3. Assumptions
- **User Profile:** Technical users comfortable with terminal-based workflows.
- **Data Structure:** CSVs have headers; output is an array of objects by default.
- **Detection:** The tool will attempt to auto-detect delimiters if not specified.

## 4. User Flow
1. **Initiation:** User runs `csv-json [input_path] [options]`.
2. **Analysis:** Tool scans the first few lines to detect delimiters and validate file existence.
3. **Execution:** Tool streams the CSV data, converting rows into JSON objects.
4. **Completion:** Tool outputs the JSON file to the specified destination and provides a summary (rows processed, time elapsed).

## 5. Edge Cases & Mitigations
- **Memory Pressure (Huge Files):** Mitigated by implementing a streaming architecture and offering NDJSON as an optional output format.
- **Malformed Rows:** Mitigated by a "Strict Mode" (fail on error) vs "Permissive Mode" (log and skip error).
- **Encoding Issues:** Tool defaults to UTF-8 but provides a flag for common alternatives (e.g., ISO-8859-1).
- **Inconsistent Delimiters:** Tool alerts the user if row columns don't match the header count.

## 6. Success Metrics
- Successful conversion of a 1GB CSV file in under 2 minutes on standard hardware.
- Memory usage remains below 256MB during conversion regardless of input size.
