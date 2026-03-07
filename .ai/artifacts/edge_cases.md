# Edge Cases & Mitigations: CSV to JSON Converter

| Edge Case | Product/UX Mitigation |
| :--- | :--- |
| **Insufficient Disk Space:** The output JSON can be significantly larger than the source CSV (especially if formatted). | **Pre-check:** Estimate output size before starting; provide a warning if the destination drive has less than 3x the source file size in free space. |
| **Malformed CSV Rows:** A row has more or fewer columns than the header row or provided column names. | **Strict Mode:** User can choose between `--skip-errors` (logs the bad row and continues) or the default (abort with a clear error showing the line number). |
| **Character Encoding Issues:** CSV files often use non-UTF-8 encodings (like UTF-16 or Windows-1252). | **Auto-detection:** Attempt to detect common encodings; allow the user to manually specify `--encoding` if auto-detection fails. |
| **Memory Overflow on Massive JSON:** Reading the resulting 1GB+ JSON file into memory in other tools. | **Format Default:** Encourage NDJSON for files over a certain threshold (e.g., 250MB) via a CLI recommendation during execution. |
| **Quoted Delimiters/Newlines:** Commas or newlines appearing *inside* quoted fields. | **Robust Parser:** Use a battle-tested CSV streaming parser that correctly handles RFC 4180 escapes. |