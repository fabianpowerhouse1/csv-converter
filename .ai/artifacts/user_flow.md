# User Flow: CSV to JSON Converter (CLI)

## Scenario: Converting a large CSV file to JSON with custom settings.

1. **Initialization:** The user opens their terminal.
2. **Command Execution:** The user enters the command: 
   `csv-conv ./large_data.csv --output ./data.json --delimiter ";" --pretty`
3. **Validation & Pre-flight:** 
   - The tool checks if the input file exists and is readable.
   - It validates the output path (ensuring parent directories exist).
   - It analyzes the first few lines to confirm the delimiter and header row.
4. **Execution Feedback:** 
   - The tool displays a progress bar (e.g., "Processing: 45% [====>    ]").
   - Memory usage remains low due to streaming/buffered reading.
5. **Completion:**
   - Once the last row is processed and the JSON array is closed, the tool confirms success.
   - Example: `Successfully converted 1,245,000 rows to ./data.json in 4.2 seconds.`
6. **Verification:** The user verifies the output JSON file.

## Mermaid Flow Diagram

```mermaid
graph TD
    A[Start: User runs command] --> B{Validate Input & Output}
    B -- Invalid --> C[Error: Exit with Message]
    B -- Valid --> D[Detect Headers & Initialize Stream]
    D --> E[Read CSV Chunk]
    E --> F[Parse Rows to JSON Objects]
    F --> G[Write JSON Chunk to File]
    G --> H{More Rows?}
    H -- Yes --> E
    H -- No --> I[Finalize JSON Structure & Close File]
    I --> J[Success: Display Stats]
    J --> K[End]
```
