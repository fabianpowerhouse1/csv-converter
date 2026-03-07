# Implementation Plan: CSV Converter

This plan follows a strict vertical slicing approach to ensure early value delivery and testability.

## [SLICE-001]: CLI Core & File Streaming
- **Objective:** Establish the CLI entry point and implement the streaming reader for large files.
- **Tasks:**
  - Initialize project and CLI argument parser.
  - Implement a buffered file reader that doesn't load the entire file into memory.
  - Verify that a 500MB+ file can be read without a memory spike.

## [SLICE-002]: Delimiter Detection & Parsing Logic
- **Objective:** Correctlly parse CSV rows into raw data structures.
- **Tasks:**
  - Implement auto-detection for common delimiters (,, ;, 	).
  - Create the row-to-object transformation logic based on headers.
  - Add support for custom delimiter overrides via CLI flags.

## [SLICE-003]: JSON Output Generation
- **Objective:** Serialize parsed data into valid JSON or NDJSON.
- **Tasks:**
  - Implement a streaming JSON writer (opening bracket, objects, closing bracket).
  - Implement the NDJSON output option.
  - Ensure the output file is written incrementally to disk.

## [SLICE-004]: Error Handling & Validation
- **Objective:** Handle edge cases like malformed rows and encoding.
- **Tasks:**
  - Add "Strict" vs "Permissive" modes for handling row length mismatches.
  - Implement character encoding detection/configuration.
  - Provide a progress indicator and final execution summary.
