# Iteration 1: In Plain Sight - Discovering Data Quality Issues

## Overview

With the naive workflow in place and data merged into main, our data team realizes that the data looks good initially but anomaly detection degrades over time. Perhaps missing data has a larger impact than they first anticipated, and so they begin their investigation.

## TODO List

### Phase 1: Data Validation Pipeline
- [ ] Check if data validation pipeline exists
- [ ] Create data validation pipeline using `bauplan-new-pipeline` that validates `telemetry.signal` in main branch (if needed)
- [ ] Implement validation: `value` column contains only double/float64 values
- [ ] Implement validation: No nulls in `value`, `dateTime`, or `signal` columns
- [ ] Implement validation: Composite key `signal, dateTime` is unique

## Technical Details

### Table to Validate
- **`telemetry.signal`** - Production table in main branch

### Validation Rules
1. **Type validation**: The `value` column must contain only `double` (float64) values
2. **Null checks**: The columns `value`, `dateTime`, and `signal` must not contain null values
3. **Uniqueness**: The composite key (`signal`, `dateTime`) must be unique across all rows

## Considerations

Without transactional branches, other lakehouse platforms materialize data before running validations. Some lakehouse platforms are able to validate data in a database transaction, but when the validation fails the data is also lost (rolled back); this makes incorrect data transient and makes debugging and triage more difficult.
