# WI-CMM-01: Coordinate measuring inspection of housing HS-220

Document: WI-CMM-01 · Revision A · Caramel Devices, Plant A · Effective 2026-04-03

> Sample document for a classroom demo. All numbers are invented.

## 1. Purpose

This work instruction explains how to check housing HS-220 on the coordinate measuring machine (CMM). The CMM touches the part at many points and calculates the sizes.

Think of checking a table for flatness with a ruler, held at many spots. The CMM does the same job with a probe, and it reads to a few thousandths of a millimeter.

## 2. Before you start

- Check the calibration label on the CMM. The date must be later than today. If the date has passed, stop and tell your supervisor.
- The machine needs 30 minutes after power-on before you measure.
- Wear clean gloves for every part you handle.

## 3. Steps

1. Check the calibration label (section 2).
2. Wait 30 minutes after power-on.
3. Wipe the part with a lint-free cloth.
4. Place the part on fixture F-220-A. The part must sit flat against all three locating pins.
5. Load program CMM-HS220-A.
6. Run the program. Do not touch the part while the program runs.
7. Compare each measured value with the pass limits in section 4.
8. Write the values in the inspection log.
9. If any value is outside its limits, stop. Put a red hold tag on the part and follow QP-08, the nonconformance procedure. Do not try to adjust the result.
10. If every value passes, sign the log and release the part to the next station.

## 4. Pass limits

| Feature | What it is | Nominal (mm) | Lower limit (mm) | Upper limit (mm) | Points measured |
|---|---|---|---|---|---|
| F1 | Bore A, diameter | 6.000 | 5.995 | 6.005 | 8 |
| F2 | Outer diameter B | 12.00 | 11.98 | 12.02 | 8 |
| F3 | Hole C position from datum A | 3.50 | 3.45 | 3.55 | 2 |
| F4 | Flatness of face D (maximum deviation) | 0.000 | not applicable | 0.050 | 9 |
| F5 | Overall length E | 25.00 | 24.90 | 25.10 | 2 |

Total points measured per part: 29.

## 5. Pass rule

A feature passes only if every measured point is within its limits. A value exactly on a limit passes. For example, a Bore A reading of 6.005 mm passes, and 6.006 mm fails. This is like a door frame that must be wide enough: a door that fits exactly still fits.

## 6. Records

The inspection log keeps the date, the shift, the operator's initials, the program name and all 29 values. The log is the record. A value written from memory is not a valid record.
