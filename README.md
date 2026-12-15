SWYNEX VLSI Internship – Task 1: Specify Logic

## 1. Project Overview

This project is part of the SWYNEX VLSI Internship Program. The task focuses on specifying Boolean logic, preparing a truth table, and performing basic validation using Microsoft Excel.

## 2. Project Objective

- Understand the given input data.
- Define the Boolean logic expression.
- Prepare a truth table.
- Perform basic input validation.
- Record expected and observed results.

## 3. Boolean Logic Expression

**Output:**

`Y = NOT(Reset) AND Enable AND Input_A AND Input_B`

The output is 1 only when:
- Reset = 0
- Enable = 1
- Input_A = 1
- Input_B = 1

For all other valid input combinations, the output is 0.

## 4. Design Assumptions

- Reset is active HIGH.
- When Reset = 1, the output is 0.
- Enable is active HIGH.
- When Enable = 0, the output is 0.
- Input_A and Input_B accept binary values (0 and 1).
- The supplied dataset does not contain a clock signal.
- Clock timing is not verified in this task.

## 5. Tools Used

- **Microsoft Excel:** Truth table preparation and formula-based validation.
- **Microsoft Word:** Project report preparation.
- **Visual Studio Code:** Installed for future Verilog coding activities; not used for this task.

## 6. Validation Methodology

The following checks were performed using Excel formulas:

1. Normal operation
2. Missing input detection
3. Invalid input detection
4. Reset condition
5. Enable condition
6. Input_A condition
7. Input_B condition

Synthetic test cases were created separately for missing and invalid input validation.

## 7. Repository Structure

- `01_Original_Data` – Original supplied datasets.
- `02_Working_Files` – Working data files and truth table.
- `03_Validation` – Validation results and synthetic test cases.
- `04_Evidence` – Screenshots of validation checks.
- `05_Report` – Detailed project report.

## 8. Limitations

- Validation was performed using Excel formulas.
- No Verilog implementation or hardware simulation was performed.
- Clock timing was not verified because the supplied dataset has no clock signal.
- Missing and invalid input test cases used synthetic data.

## 9. Conclusion

The Boolean logic was specified and checked using a truth table and Excel-based validation. The expected results were documented, and supporting screenshots were captured.

