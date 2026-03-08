# Implementation Plan: CSV to JSON Converter CLI

## Strategy: Strict Vertical Slicing
This plan focuses on delivering functional value in incremental slices, ensuring each slice is a working, testable unit.

### Slice 1: Core Stream Pipeline [FEAT-001]
-   **Goal:** Establish the foundation for streaming data from file to file.
-   **Tasks:**
    -   Set up project boilerplate (CLI framework, streaming utilities).
    -   Implement a basic file-to-file stream that reads an input file and writes to an output file without transformation.
-   **Verification:** Confirm that a large file can be "copied" through the stream without memory spikes.

### Slice 2: Basic CSV Parser & JSON Formatter [FEAT-002]
-   **Goal:** Add the ability to parse a comma-separated stream and output valid JSON.
-   **Tasks:**
    -   Implement a streaming CSV parser that handles the comma delimiter.
    -   Implement a JSON formatter that wraps row objects into an array.
-   **Verification:** Convert a standard 100MB CSV to a JSON array.

### Slice 3: Configurable Delimiters & Auto-Detection [FEAT-003]
-   **Goal:** Support multiple delimiters and intelligent default detection.
-   **Tasks:**
    -   Add CLI flags for manual delimiter selection.
    -   Implement a "sniffer" logic to guess the delimiter from the first few lines of the file.
-   **Verification:** Successfully convert files using ';', '\t', and ',' without manual flags.

### Slice 4: NDJSON Support & Large File Optimization [FEAT-004]
-   **Goal:** Enhance scalability for extremely large files using NDJSON.
-   **Tasks:**
    -   Add support for the NDJSON format output.
    -   Optimize the buffer sizes for the stream pipeline.
-   **Verification:** Convert a 1GB CSV file to NDJSON and verify structure.
