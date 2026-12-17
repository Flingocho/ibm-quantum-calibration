# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-17T17:05:34+00:00 UTC** · 372 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.24% | 9 of 176 | 0.96% | 157 µs | 6.2 h | 1 | — |
| ibm_kingston | Heron r2 | 0.17% | 9 of 176 | 1.06% | 269 µs | 8.2 h | 0 | — |
| ibm_boston | Heron r3 | 0.11% | 6 of 176 | 0.44% | 262 µs | 5.9 h | 4 | — |
| ibm_pittsburgh | Heron r3 | 0.14% | 10 of 176 | 0.42% | 294 µs | 6.2 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.17% | 14 of 218 | 0.60% | 184 µs | 13.9 h | 2 | none |
| ibm_phoenix | Nighthawk r2 | 0.17% | 9 of 218 | 0.45% | 183 µs | 41.9 h | 228 | 0.155 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 372 | 0.11% / 0.12% / 0.13% | 4–6 | 311 | 00h×10, 01h×12, 02h×11, 03h×13, 04h×13, 05h×14, 06h×14, 07h×13, 08h×16, 09h×15, 10h×13, 11h×15, 12h×13, 13h×16, 14h×16, 15h×15, 16h×12, 17h×14, 18h×14, 19h×9, 20h×11, 21h×10, 22h×10, 23h×12 |
| ibm_chicago | 372 | 0.16% / 0.18% / 0.19% | 13–17 | 149 | 00h×4, 01h×8, 02h×7, 03h×2, 04h×6, 05h×3, 06h×7, 07h×8, 08h×9, 09h×7, 10h×9, 11h×11, 12h×6, 13h×3, 14h×5, 15h×6, 16h×3, 17h×8, 18h×9, 19h×8, 20h×7, 21h×6, 22h×2, 23h×5 |
| ibm_fez | 372 | 0.23% / 0.24% / 0.25% | 6–9 | 330 | 00h×13, 01h×15, 02h×12, 03h×14, 04h×15, 05h×13, 06h×11, 07h×14, 08h×15, 09h×13, 10h×15, 11h×14, 12h×15, 13h×15, 14h×13, 15h×16, 16h×14, 17h×16, 18h×13, 19h×13, 20h×13, 21h×11, 22h×14, 23h×13 |
| ibm_kingston | 372 | 0.16% / 0.18% / 0.21% | 6–9 | 298 | 00h×9, 01h×14, 02h×9, 03h×11, 04h×14, 05h×11, 06h×9, 07h×14, 08h×15, 09h×12, 10h×14, 11h×14, 12h×13, 13h×14, 14h×13, 15h×15, 16h×10, 17h×13, 18h×14, 19h×12, 20h×13, 21h×11, 22h×11, 23h×13 |
| ibm_marrakesh | 291 | 0.23% / 0.24% / 0.27% | 5–8 | 267 | 00h×12, 01h×12, 02h×11, 03h×12, 04h×10, 05h×10, 06h×11, 07h×12, 08h×12, 09h×10, 10h×12, 11h×11, 12h×12, 13h×12, 14h×11, 15h×11, 16h×10, 17h×11, 18h×12, 19h×11, 20h×11, 21h×9, 22h×12, 23h×10 |
| ibm_phoenix | 372 | 0.17% / 0.18% / 0.18% | 9–11 | 137 | 00h×6, 01h×7, 02h×6, 03h×5, 04h×4, 05h×5, 06h×3, 07h×3, 08h×5, 09h×5, 10h×4, 11h×4, 12h×5, 13h×12, 14h×3, 15h×7, 16h×7, 17h×10, 18h×6, 19h×7, 20h×8, 21h×5, 22h×5, 23h×5 |
| ibm_pittsburgh | 372 | 0.13% / 0.14% / 0.15% | 9–10 | 258 | 00h×10, 01h×10, 02h×11, 03h×7, 04h×8, 05h×9, 06h×10, 07h×11, 08h×10, 09h×11, 10h×11, 11h×12, 12h×10, 13h×12, 14h×12, 15h×12, 16h×10, 17h×13, 18h×11, 19h×10, 20h×13, 21h×11, 22h×11, 23h×13 |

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
