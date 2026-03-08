## User Flow: CSV Converter CLI

1. **Initialization**: The user invokes the tool via CLI, providing the path to a CSV file.
   - Example: `csv-json data.csv`
2. **Auto-Detection**: The tool performs a 'pre-flight' scan of the first few lines to detect:
   - Delimiter (e.g., ",", ";", "\t").
   - Presence of a header row.
   - Initial data structure.
3. **Execution (Streaming)**:
   - If auto-detection succeeds, the tool begins streaming the conversion immediately.
   - If auto-detection is ambiguous, it prompts the user for manual overrides (or the user provides them via flags, e.g., `--delimiter=;`).
4. **Progress Monitoring**: The tool provides a visual indicator (progress bar or line count) for large files.
5. **Completion**: The tool writes the final JSON (or NDJSON) to a file and provides a summary (rows processed, time taken, file path).

## Prototype: CLI Interface Mockup

```text
$ csv-json large-dataset.csv --output result.json

[INFO] Input: large-dataset.csv (520 MB)
[INFO] Detected delimiter: ','
[INFO] Detected headers: [id, timestamp, event_type, payload]

Converting...
[########################################] 100% (4,500,000 rows)

[SUCCESS] Conversion complete in 14.2s.
[SUCCESS] Output saved to: result.json
```
