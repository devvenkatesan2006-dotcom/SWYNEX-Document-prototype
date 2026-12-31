# SWYNEX-Document-prototype
# Task 04 — Simulated Sensor Monitor Prototype Documentation

**Synthetic data notice:** All inputs in this repository (`practice-data.csv`, `mock-input.json`, and `data-dictionary.csv`) are fictional practice data provided for the Swynex Technologies Embedded Systems Internship (Curriculum V2, Task 04). No real accounts, personal data, credentials, or production systems are used.

---

## 1. Project Overview & Workflow

This repository documents a simulated sensor monitor prototype without physical hardware deployment.

### Original-to-Output Workflow
```text
inputs/practice-data.csv (24 records, 6 fields)
        │
        ▼
Local / Sandbox Validation & Baseline Reconstruction
        │
        ├──▶ outputs/prototype-output.csv     (working baseline; missing values preserved)
        └──▶ outputs/validation-results.csv   (T01, T02, T03 test log)
                │
                └──▶ evidence/                (screenshots / logs backing each result)
```

### Changes from Original Input
- `inputs/practice-data.csv` is kept **unmodified** as the source of truth.
- Any derived flags or validation statuses are written only to `outputs/`.
- Missing or empty values are **never silently replaced or imputed**.

---

## 2. Data Schema & Units

| Field Name | Example | Description / Notes |
| :--- | :--- | :--- |
| `sample_id` | `SAMPLE-0001` | Unique identifier for each synthetic reading |
| `timestamp` | `2026-01-01T08:00:00Z` | ISO-8601 UTC timestamp (hourly intervals) |
| `sensor` | `voltage` | Sensor channel (`voltage`, `current`, `temperature`) |
| `value` | `42` | Measured reading in fictional practice units |
| `threshold` | `60` | Configured alert/constraint limit for the reading |
| `status` | `open` | Record state (`open`, `pending`, `closed`) |

---

## 3. Virtual Wiring & Signal Mapping (No Physical Deployment)

No physical microcontroller, breadboard, or field wiring was deployed. The table below documents the logical mapping used in the prototype design:

| Sensor Field | Virtual Channel / Pin | Signal Type | Notes / Constraints |
| :--- | :--- | :--- | :--- |
| `voltage` | Virtual `ADC0` (`GPIO34`) | Analog input | Mapped logically to `value`; compare against `threshold` |
| `current` | Virtual `ADC1` (`GPIO35`) | Analog input | Mapped logically to `value`; compare against `threshold` |
| `temperature` | Virtual Digital Bus (`GPIO4`) | Digital / 1-Wire | Mapped logically to `value`; compare against `threshold` |

---

## 4. Validation Summary

Detailed results are recorded in `outputs/validation-results.csv`. Before marking any test as **Pass**, attach the matching observed output screenshot or terminal log in `evidence/`.

| Test ID | Test Case | Expected Result | Observed Result | Status | Evidence Path |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `T01` | Normal input | All 24 valid rows parsed; threshold comparisons computed without errors | Pending local run — record actual count and output | Pending | `evidence/t01-normal-run.png` |
| `T02` | Missing / empty input | Missing field or empty input is flagged clearly; no silent fill | Pending local run — record actual warning/error | Pending | `evidence/t02-missing-input.txt` |
| `T03` | Constraint violation | Readings exceeding `threshold` (e.g., `SAMPLE-0003`: `71 > 56`) or invalid schema flagged | Pending local run — record actual flagged IDs | Pending | `evidence/t03-constraint-err.png` |

---

## 5. Assumptions, Setup & Limitations

### Assumptions
- All 24 records in `inputs/practice-data.csv` represent fictional practice measurements.
- `value > threshold` is treated as a threshold breach / constraint violation for validation purposes.
- Only local or sandbox tools are used.

### Limitations
- **Simulated environment only:** No physical deployment, wiring continuity checks, or field calibration were performed.
- **No hardware noise models:** ADC quantization noise, sensor drift, debounce timing, and power-supply fluctuations are not modeled.
- **Simplified units:** Numeric values use fictional practice units rather than calibrated SI sensor outputs.

---

## 6. How to Reproduce

1. Clone this repository or download the project archive.
2. Verify the original unmodified input in `inputs/practice-data.csv` (24 records, 6 fields).
3. Run your local validation script or spreadsheet check against:
   - The full normal dataset (`T01`).
   - A synthetic copy with a blank/missing `value` field (`T02`).
   - A threshold-breach or invalid-record case such as `SAMPLE-0003` (`T03`).
4. Save screenshots or text logs into `evidence/` and update `outputs/validation-results.csv` with your observed results.
