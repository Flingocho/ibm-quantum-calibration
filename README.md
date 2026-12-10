# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-10T14:08:07+00:00 UTC** · 201 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.24% | 6 of 176 | 1.19% | 141 µs | 7.6 h | 1 | — |
| ibm_kingston | Heron r2 | 0.18% | 7 of 176 | 1.00% | 259 µs | 14.3 h | 14 | — |
| ibm_marrakesh | Heron r2 | 0.23% | 7 of 176 | 1.70% | 176 µs | 13.5 h | 0 | — |
| ibm_boston | Heron r3 | 0.12% | 6 of 176 | 0.37% | 267 µs | 7.6 h | 28 | — |
| ibm_pittsburgh | Heron r3 | 0.13% | 9 of 176 | 0.46% | 302 µs | 7.2 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.18% | 14 of 218 | 0.62% | 179 µs | 34.9 h | 482 | none |
| ibm_phoenix | Nighthawk r2 | 0.17% | 9 of 218 | 0.40% | 182 µs | 23.2 h | 499 | none |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 201 | 0.11% / 0.12% / 0.12% | 4–6 | 162 | 00h×6, 01h×5, 02h×6, 03h×6, 04h×7, 05h×8, 06h×7, 07h×7, 08h×9, 09h×8, 10h×8, 11h×8, 12h×8, 13h×9, 14h×9, 15h×8, 16h×4, 17h×7, 18h×8, 19h×4, 20h×6, 21h×4, 22h×5, 23h×5 |
| ibm_chicago | 201 | 0.17% / 0.18% / 0.19% | 13–17 | 69 | 00h, 01h×2, 02h×2, 03h, 04h×4, 05h×2, 06h×3, 07h×4, 08h×6, 09h×3, 10h×4, 11h×5, 12h, 13h, 14h, 15h×3, 17h×5, 18h×6, 19h×4, 20h×4, 21h×3, 22h, 23h×3 |
| ibm_fez | 201 | 0.23% / 0.24% / 0.25% | 6–8 | 178 | 00h×8, 01h×8, 02h×7, 03h×8, 04h×8, 05h×7, 06h×5, 07h×8, 08h×8, 09h×6, 10h×9, 11h×7, 12h×8, 13h×8, 14h×8, 15h×8, 16h×8, 17h×8, 18h×6, 19h×6, 20h×7, 21h×7, 22h×7, 23h×8 |
| ibm_kingston | 201 | 0.16% / 0.19% / 0.21% | 6–8 | 158 | 00h×5, 01h×8, 02h×5, 03h×6, 04h×8, 05h×6, 06h×5, 07h×7, 08h×9, 09h×5, 10h×8, 11h×7, 12h×6, 13h×8, 14h×7, 15h×8, 16h×3, 17h×7, 18h×8, 19h×6, 20h×6, 21h×7, 22h×6, 23h×7 |
| ibm_marrakesh | 201 | 0.23% / 0.24% / 0.25% | 5–8 | 189 | 00h×8, 01h×8, 02h×8, 03h×8, 04h×7, 05h×7, 06h×8, 07h×8, 08h×9, 09h×7, 10h×9, 11h×8, 12h×9, 13h×9, 14h×8, 15h×7, 16h×7, 17h×8, 18h×8, 19h×7, 20h×8, 21h×7, 22h×8, 23h×8 |
| ibm_phoenix | 201 | 0.17% / 0.18% / 0.18% | 9–11 | 78 | 00h×4, 01h×4, 02h×3, 03h, 04h, 05h×3, 06h×2, 07h, 08h×4, 09h×3, 10h×2, 11h×3, 12h×2, 13h×6, 14h, 15h×5, 16h×3, 17h×6, 18h×3, 19h×5, 20h×6, 21h×3, 22h×3, 23h×4 |
| ibm_pittsburgh | 201 | 0.13% / 0.14% / 0.15% | 9–10 | 123 | 00h×5, 01h×5, 02h×6, 03h×3, 04h×3, 05h×3, 06h×5, 07h×4, 08h×5, 09h×4, 10h×4, 11h×7, 12h×4, 13h×6, 14h×7, 15h×5, 16h×3, 17h×6, 18h×6, 19h×5, 20h×8, 21h×7, 22h×6, 23h×6 |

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
