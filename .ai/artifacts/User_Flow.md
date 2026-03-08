# User Flow: CSV Converter

The `csv-converter` is a CLI tool that converts CSV files into JSON or XML formats.

## User Flow
1. **Input**: User provides a CSV file path and the desired output format (JSON or XML).
2. **Parsing**: The tool reads the CSV file and parses it into an internal data structure (array of objects).
3. **Transformation**: The data is transformed into the target format.
4. **Output**: The tool writes the converted data to a new file or prints it to the console.

## Visual Prototype (Mermaid)
```mermaid
graph TD
    A[Start] --> B[Provide CSV File Path]
    B --> C[Select Output Format: JSON/XML]
    C --> D[Read & Parse CSV]
    D --> E[Transform Data]
    E --> F[Output Result to File/Console]
    F --> G[End]
```