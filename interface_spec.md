# Virtual Sensor Interface Specification
**Project:** Simulated Sensor Monitor — Task 01: Define Interfaces  
**Input:** `practice-data.csv` (24 records; fictional practice data)

## 1. Purpose
Define a consistent software interface for three virtual sensor types: voltage, current, and temperature. The supplied data dictionary labels sensor values as fictional practice values and does not provide physical units. Therefore, the units below are explicit project assumptions for this simulation, not facts supplied by the dataset or calibration claims.

## 2. Interface fields

| Field | Type / format | Meaning and rule |
|---|---|---|
| `sample_id` | String | Synthetic identifier. Preserve as text; expected pattern `SAMPLE-` plus four digits. |
| `timestamp` | ISO-8601 string | Sample time. Supplied examples use UTC `Z`; parse as timezone-aware UTC. |
| `sensor` | Enum string | One of `voltage`, `current`, `temperature`. |
| `value` | Numeric | Fictional sensor reading. Unit depends on `sensor` (see table below). |
| `threshold` | Numeric | Fictional comparison threshold, assumed to use the same unit as the associated sensor. |
| `status` | Enum string | One of `open`, `pending`, `closed`; preserve supplied status. |

## 3. Virtual sensor channels and assumed units

| Sensor name | Assumed unit | Example interpretation |
|---|---|---|
| `voltage` | volts (V) | Electrical potential reading |
| `current` | amperes (A) | Electrical current reading |
| `temperature` | degrees Celsius (°C) | Temperature reading |

**Important:** The CSV and data dictionary do not specify units, sensor ranges, accuracy, resolution, sampling hardware, or calibration. V, A, and °C are selected only to make the simulated interface explicit. Confirm units and operating ranges with a real sensor specification before hardware deployment.

## 4. Logical interface
A virtual sensor sample is represented as:
```json
{
  "sample_id": "SAMPLE-0001",
  "timestamp": "2026-01-01T08:00:00Z",
  "sensor": "voltage",
  "value": 42,
  "threshold": 60,
  "status": "open"
}
```
The JSON object is a representation of one CSV row; it is not a live device protocol.

## 5. Validation rules
1. All six input fields must exist and contain values.
2. `sample_id` must be retained as text and match `SAMPLE-` followed by four digits for supplied-format records.
3. `timestamp` must parse as ISO-8601 date/time; supplied timestamps are UTC.
4. `sensor` must be one of `voltage`, `current`, or `temperature`.
5. `value` and `threshold` must be numeric and non-negative.
6. `status` must be `open`, `pending`, or `closed`.
7. A threshold comparison is meaningful only because this project assumes each threshold uses the same unit as its sensor value.

## 6. Derived output
`working_output.csv` preserves the six original fields and adds `threshold_exceeded`:
- `true` when `value` is greater than `threshold`.
- `false` when `value` is less than or equal to `threshold`.

This is a simple software comparison, not a hardware alarm or safety function. Original `status` is not overwritten or inferred from the threshold result.

## 7. Assumptions and limitations
- The project is a fictional practice case; no real client or production sensor is involved.
- Units V, A, and °C are assumptions because the source does not define them.
- No physical sensor interface (GPIO, I²C, SPI, UART, ADC) is specified; this task defines a data/software interface only.
- No sensor min/max range, calibration, accuracy, or sampling frequency is supplied.
- No missing values are silently filled or replaced.
- Synthetic test records are used only for validation and are not appended to the working output.
