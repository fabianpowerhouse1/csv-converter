# Product Requirements Document (PRD): CSV to JSON Converter CLI

## Jobs to be Done (JTBD)
I want to convert very large CSV files (500MB+) with various delimiters into JSON format locally, using a tool that is smart enough to handle defaults but flexible enough for expert parameters, so I can process data without relying on a server or hitting memory limits.

## Target User
Data analysts, developers, and researchers who regularly work with large CSV datasets and need a reliable, local-first tool for format transformation.

## Constraints
1.  **Environment:** Must run as a Command Line Interface (CLI) in a Node.js/TypeScript environment.
2.  **Scalability:** Must handle files >= 500MB through streaming or buffered processing to avoid memory overflow.
3.  **Format:** Output must be valid JSON or NDJSON.
4.  **Flexibility:** Support configurable delimiters (comma, semicolon, tab).
5.  **User Experience:** Intelligent default detection of delimiters with manual override options.

## Assumptions
-   The user has a terminal environment (Linux/macOS/Windows).
-   Memory usage must be kept constant regardless of input file size (O(1) memory complexity relative to file size).
-   The tool does not require a GUI.
-   First row of CSV contains headers.

## User Flows
### 1. Basic Conversion
-   User executes: `csv-json input.csv`
-   System detects delimiter, streams input, and writes `input.json`.

### 2. Expert Parameter Override
-   User executes: `csv-json input.txt --delimiter ';' --output data.json --format ndjson`
-   System uses ';' as delimiter and streams to `data.json` in NDJSON format.

## Success Metrics
-   Successfully process a 1GB CSV file on a machine with 4GB RAM without memory overflow.
-   Correctly identify the delimiter in 90% of standard CSV files without user input.
-   Zero data loss during conversion.
