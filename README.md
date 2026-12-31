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

import csv
from pathlib import Path

# ---------------------------------------------------------
# Configuration (adjust filename if needed)
# ---------------------------------------------------------
INPUT_CSV = Path("practice-data (2).csv")
OUTPUT_DIR = Path("outputs")
EVIDENCE_DIR = Path("evidence")

OUTPUT_DIR.mkdir(exist_ok=True)
EVIDENCE_DIR.mkdir(exist_ok=True)

REQUIRED_FIELDS = ["sample_id", "timestamp", "sensor", "value", "threshold", "status"]


def load_rows(path: Path):
    with path.open(mode="r", newline="", encoding="utf-8") as f:
        reader = csv.DictReader(f)
        return reader.fieldnames or [], list(reader)


def validate_record(row: dict):
    """Check missing values and threshold constraint without silent imputation."""
    missing = [field for field in REQUIRED_FIELDS if str(row.get(field, "")).strip() == ""]
    if missing:
        return "MISSING_INPUT", f"Missing fields: {', '.join(missing)}"

    value = float(row["value"])
    threshold = float(row["threshold"])
    if value > threshold:
        return "CONSTRAINT_VIOLATION", f"value ({value}) > threshold ({threshold})"

    return "OK", "Within threshold"


def main():
    fieldnames, rows = load_rows(INPUT_CSV)

    # ---------------------------------------------------------
    # T01: Normal input run (all 24 records)
    # ---------------------------------------------------------
    output_rows = []
    t01_violations = []
    for row in rows:
        flag, note = validate_record(row)
        out = dict(row)
        out["validation_flag"] = flag
        out["validation_note"] = note
        output_rows.append(out)
        if flag == "CONSTRAINT_VIOLATION":
            t01_violations.append(row["sample_id"])

    proto_out = OUTPUT_DIR / "prototype-output.csv"
    with proto_out.open(mode="w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=REQUIRED_FIELDS + ["validation_flag", "validation_note"])
        writer.writeheader()
        writer.writerows(output_rows)

    t01_observed = (
        f"Parsed {len(rows)} records and {len(fieldnames)} fields cleanly; "
        f"flagged {len(t01_violations)} rows with value > threshold without modifying source values."
    )
    t01_pass = "Pass" if len(rows) == 24 and fieldnames == REQUIRED_FIELDS else "Fail"
    (EVIDENCE_DIR / "t01-normal-run.txt").write_text(
        f"TEST ID: T01 (Normal input)\n"
        f"INPUT: {INPUT_CSV}\n"
        f"ROWS PARSED: {len(rows)}\n"
        f"FIELDS: {fieldnames}\n"
        f"OUTPUT FILE: {proto_out}\n"
        f"STATUS: {t01_pass}\n",
        encoding="utf-8",
    )

    # ---------------------------------------------------------
    # T02: Synthetic missing/empty input case (no silent fill)
    # ---------------------------------------------------------
    missing_row = dict(rows[0])
    missing_row["sample_id"] = "SYNTH-MISSING-01"
    missing_row["value"] = ""  # intentionally blank
    t02_flag, t02_note = validate_record(missing_row)
    t02_pass = "Pass" if t02_flag == "MISSING_INPUT" else "Fail"
    t02_observed = f"Detected {t02_flag} ({t02_note}); blank value preserved without silent fill."
    (EVIDENCE_DIR / "t02-missing-input.txt").write_text(
        f"TEST ID: T02 (Missing or empty input)\n"
        f"SYNTHETIC ROW: {missing_row}\n"
        f"FLAG: {t02_flag}\n"
        f"NOTE: {t02_note}\n"
        f"STATUS: {t02_pass}\n",
        encoding="utf-8",
    )

    # ---------------------------------------------------------
    # T03: Constraint violation case (value > threshold)
    # ---------------------------------------------------------
    t03_target = next(r for r in rows if float(r["value"]) > float(r["threshold"]))
    t03_flag, t03_note = validate_record(t03_target)
    t03_pass = "Pass" if t03_flag == "CONSTRAINT_VIOLATION" else "Fail"
    t03_observed = (
        f"Flagged {t03_target['sample_id']} ({t03_target['sensor']}): {t03_note}. "
        f"Total breaches in dataset: {len(t01_violations)}."
    )
    (EVIDENCE_DIR / "t03-constraint-err.txt").write_text(
        f"TEST ID: T03 (Constraint violation)\n"
        f"FIRST BREACH RECORD: {t03_target}\n"
        f"FLAG: {t03_flag}\n"
        f"NOTE: {t03_note}\n"
        f"ALL BREACH IDS ({len(t01_violations)}): {', '.join(t01_violations)}\n"
        f"STATUS: {t03_pass}\n",
        encoding="utf-8",
    )

    # ---------------------------------------------------------
    # Write outputs/validation-results.csv
    # ---------------------------------------------------------
    val_csv = OUTPUT_DIR / "validation-results.csv"
    results = [
        {
            "test_id": "T01",
            "test_case": "Normal input",
            "expected": "All 24 valid rows parsed with 6 fields preserved; no errors",
            "observed": t01_observed,
            "pass_fail": t01_pass,
            "evidence": "evidence/t01-normal-run.txt",
        },
        {
            "test_id": "T02",
            "test_case": "Missing or empty input",
            "expected": "Missing field or empty input is detected and flagged without silent fill",
            "observed": t02_observed,
            "pass_fail": t02_pass,
            "evidence": "evidence/t02-missing-input.txt",
        },
        {
            "test_id": "T03",
            "test_case": "Constraint violation",
            "expected": "Record violating value > threshold is flagged in output and log",
            "observed": t03_observed,
            "pass_fail": t03_pass,
            "evidence": "evidence/t03-constraint-err.txt",
        },
    ]

    with val_csv.open(mode="w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(
            f,
            fieldnames=["test_id", "test_case", "expected", "observed", "pass_fail", "evidence"],
        )
        writer.writeheader()
        writer.writerows(results)

    print("Done! Generated:")
    print(f" - {proto_out}")
    print(f" - {val_csv}")
    print(f" - {EVIDENCE_DIR / 't01-normal-run.txt'}")
    print(f" - {EVIDENCE_DIR / 't02-missing-input.txt'}")
    print(f" - {EVIDENCE_DIR / 't03-constraint-err.txt'}")


if __name__ == "__main__":
    main()

