# README — Sensor Interface Task 01

## Deliverables
- `interface_spec.md` — virtual sensor interface, fields, assumed units, validation rules, and limitations.
- `working_output.csv` — separate output derived from the supplied 24-row practice input.
- `validation_results.csv` — three validation cases with expected result, observed result, pass/fail, and evidence.
- `validation_evidence.txt` — concise execution notes.

## Tools and setup
Prepared with Python 3 and pandas. The supplied CSV files are treated as local practice inputs. No external account, production system, hardware, or network service is used.

To reproduce:
1. Keep the original `practice-data.csv` unchanged.
2. Read it as CSV, preserving `sample_id` as text.
3. Validate required columns, missing values, sensor names, status values, numeric fields, timestamp format, and sample ID format.
4. Create a separate working copy.
5. Add `threshold_exceeded` using `value > threshold`; retain all original columns.
6. Run the normal, empty-input, and invalid-sensor test cases and record outcomes in `validation_results.csv`.

## Input and assumptions
- Input file: `practice-data.csv`, 24 records and 6 fields.
- Field definitions were taken from `data-dictionary.csv`.
- Units were not specified in the data dictionary. The interface spec assumes voltage = V, current = A, temperature = °C; these are simulation assumptions only.
- Threshold is assumed to use the same unit as the corresponding sensor value.
- Allowed status values are the three values present in the supplied practice data: `open`, `pending`, and `closed`.

## Original-to-output workflow
`practice-data.csv` → schema and value validation → separate working copy → add `threshold_exceeded` → `working_output.csv`.

The original input is not modified. Synthetic test-only cases are not included in `working_output.csv`.

## Limitations
This is a data/software interface exercise, not a physical sensor driver. No GPIO/I²C/SPI/UART details, ADC configuration, sensor calibration, accuracy, resolution, operating range, or sampling rate are provided. Confirm these against actual hardware documentation before real deployment.
