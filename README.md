===============================
 README - CSV Age Filter Tool
===============================

This program processes a CSV file containing rows in the format:

    name,age

It filters the rows, and outputs only those where the age is less than or
equal to the maximum age specified by the user.

The program can read from a file or from standard input, and it can write
to a file or to standard output. It is meant to be simple and easy to use
from the command line.

How it works internally:
- Command-line arguments are parsed to determine max-age and optional file paths.
- Each line is read with fgets().
- The CSV fields are split using strtok().
- The age value is parsed with sscanf().
- Lines with valid ages <= max-age are written to the output.
- Lines with missing or invalid data produce an error message


===============================
 USAGE
===============================

Syntax:
    program max-age [input-file] [output-file]

Examples:

1. Filter rows with age <= 17, read from input.csv, write to output.csv:
    prog.exe 17 input.csv output.csv

2. Read from input.csv and write to standard output:
    prog.exe 10 input.csv

3. Read from standard input and write to standard output:
    prog.exe 54


Notes:
- If no input file is provided, the program uses standard input.
- If no output file is provided, the program uses standard output.
