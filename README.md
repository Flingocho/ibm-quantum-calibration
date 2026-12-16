# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-16T14:05:13+00:00 UTC** · 345 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.25% | 6 of 176 | 1.12% | 124 µs | 1.2 h | 19 | — |
| ibm_kingston | Heron r2 | 0.19% | 7 of 176 | 0.98% | 273 µs | 5.6 h | 4 | — |
| ibm_boston | Heron r3 | 0.12% | 5 of 176 | 0.34% | 268 µs | 5.8 h | 33 | — |
| ibm_pittsburgh | Heron r3 | 0.15% | 9 of 176 | 0.49% | 292 µs | 2.9 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.16% | 14 of 218 | 0.60% | 192 µs | 7.8 h | 43 | none |
| ibm_phoenix | Nighthawk r2 | 0.17% | 9 of 218 | 0.46% | 179 µs | 14.9 h | 275 | 0.153 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 345 | 0.11% / 0.12% / 0.13% | 4–6 | 287 | 00h×10, 01h×11, 02h×10, 03h×12, 04h×12, 05h×13, 06h×13, 07h×13, 08h×15, 09h×14, 10h×12, 11h×14, 12h×12, 13h×15, 14h×15, 15h×13, 16h×10, 17h×12, 18h×13, 19h×9, 20h×10, 21h×9, 22h×9, 23h×11 |
| ibm_chicago | 345 | 0.16% / 0.18% / 0.19% | 13–17 | 128 | 00h×4, 01h×7, 02h×6, 03h, 04h×5, 05h×2, 06h×6, 07h×8, 08h×9, 09h×6, 10h×8, 11h×10, 12h×5, 13h×2, 14h×4, 15h×4, 16h×2, 17h×7, 18h×8, 19h×7, 20h×6, 21h×5, 22h, 23h×5 |
| ibm_fez | 345 | 0.23% / 0.24% / 0.25% | 6–8 | 306 | 00h×13, 01h×14, 02h×11, 03h×13, 04h×14, 05h×12, 06h×11, 07h×13, 08h×14, 09h×12, 10h×14, 11h×13, 12h×14, 13h×14, 14h×12, 15h×14, 16h×12, 17h×14, 18h×12, 19h×12, 20h×12, 21h×11, 22h×13, 23h×12 |
| ibm_kingston | 345 | 0.16% / 0.18% / 0.21% | 6–8 | 273 | 00h×9, 01h×13, 02h×8, 03h×10, 04h×13, 05h×10, 06h×8, 07h×13, 08h×14, 09h×11, 10h×13, 11h×13, 12h×12, 13h×13, 14h×12, 15h×13, 16h×8, 17h×11, 18h×13, 19h×11, 20h×12, 21h×11, 22h×10, 23h×12 |
| ibm_marrakesh | 291 | 0.23% / 0.24% / 0.27% | 5–8 | 267 | 00h×12, 01h×12, 02h×11, 03h×12, 04h×10, 05h×10, 06h×11, 07h×12, 08h×12, 09h×10, 10h×12, 11h×11, 12h×12, 13h×12, 14h×11, 15h×11, 16h×10, 17h×11, 18h×12, 19h×11, 20h×11, 21h×9, 22h×12, 23h×10 |
| ibm_phoenix | 345 | 0.17% / 0.18% / 0.18% | 9–11 | 130 | 00h×6, 01h×6, 02h×6, 03h×5, 04h×4, 05h×5, 06h×3, 07h×3, 08h×5, 09h×5, 10h×4, 11h×4, 12h×4, 13h×11, 14h×3, 15h×7, 16h×5, 17h×8, 18h×6, 19h×7, 20h×8, 21h×5, 22h×5, 23h×5 |
| ibm_pittsburgh | 345 | 0.13% / 0.14% / 0.15% | 9–10 | 236 | 00h×10, 01h×9, 02h×10, 03h×6, 04h×7, 05h×8, 06h×10, 07h×10, 08h×9, 09h×10, 10h×10, 11h×11, 12h×9, 13h×11, 14h×12, 15h×10, 16h×8, 17h×11, 18h×10, 19h×9, 20h×13, 21h×10, 22h×11, 23h×12 |

## What each column means

- **2q error**: two-qubit gate (CZ) error reported by IBM, median over healthy couplers.
- **Broken couplers**: error ≥ 5% (IBM reports 100% for couplers it has disabled).
- **2q calibration age**: hours since IBM last measured those gates (median).
- **Best 7×7 predicted** (Nighthawk only, which has square-lattice coupling): predicted fidelity
  of a 49-qubit, 16-layer circuit that uses every healthy coupler of the best 7×7 patch of the
  chip. It is the product of the fidelities of every gate and readout.
- **New calibrations**: readings in which the published calibration changed since the previous one.

## Limitations

- This is IBM's own calibration data. Reported gate errors leave out idling and crosstalk, so
  real circuits usually perform worse. Use it to compare machines and moments.
- Hours without a reading are gaps (the monitor runs on a personal computer).
- Not affiliated with IBM.

## Data

- [`data/summary.jsonl`](data/summary.jsonl): one line per backend and reading.
- [`data/summary.csv`](data/summary.csv): the same as CSV.

## License

- The underlying calibration data belongs to IBM and is subject to IBM's terms. Source: IBM Quantum.
- Our own work (the selection and compilation of fields, and derived values such as
  `best_7x7_predicted_fidelity`, `best_6x6_predicted_fidelity`, `broken_couplers` and the
  calibration ages) is offered under CC BY 4.0.
- Page code: MIT.
- IBM, IBM Quantum, Heron and Nighthawk are trademarks of IBM.
