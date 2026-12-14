# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-14T06:05:14+00:00 UTC** · 289 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.24% | 6 of 176 | 0.99% | 150 µs | 20.8 h | 4 | — |
| ibm_kingston | Heron r2 | 0.17% | 6 of 176 | 1.03% | 254 µs | 22.8 h | 2 | — |
| ibm_marrakesh | Heron r2 | 0.23% | 6 of 176 | 1.64% | 155 µs | 22.9 h | 0 | — |
| ibm_boston | Heron r3 | 0.11% | 5 of 176 | 0.40% | 274 µs | 23.6 h | 2 | — |
| ibm_pittsburgh | Heron r3 | 0.14% | 10 of 176 | 0.48% | 297 µs | 22.8 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.17% | 15 of 218 | 0.60% | 187 µs | 2.5 h | 27 | none |
| ibm_phoenix | Nighthawk r2 | 0.17% | 9 of 218 | 0.39% | 180 µs | 32.2 h | 8 | 0.158 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 289 | 0.11% / 0.12% / 0.12% | 4–6 | 242 | 00h×9, 01h×9, 02h×9, 03h×10, 04h×11, 05h×12, 06h×11, 07h×10, 08h×12, 09h×11, 10h×9, 11h×11, 12h×11, 13h×12, 14h×12, 15h×12, 16h×8, 17h×11, 18h×12, 19h×7, 20h×9, 21h×8, 22h×7, 23h×9 |
| ibm_chicago | 289 | 0.16% / 0.18% / 0.19% | 13–17 | 100 | 00h×4, 01h×5, 02h×4, 03h, 04h×5, 05h×2, 06h×4, 07h×5, 08h×7, 09h×5, 10h×7, 11h×8, 12h×3, 13h, 14h×2, 15h×4, 16h×2, 17h×6, 18h×7, 19h×5, 20h×4, 21h×3, 22h, 23h×5 |
| ibm_fez | 289 | 0.23% / 0.24% / 0.25% | 6–8 | 255 | 00h×12, 01h×12, 02h×10, 03h×12, 04h×12, 05h×10, 06h×9, 07h×11, 08h×11, 09h×9, 10h×12, 11h×10, 12h×11, 13h×11, 14h×9, 15h×12, 16h×10, 17h×12, 18h×10, 19h×10, 20h×10, 21h×9, 22h×11, 23h×10 |
| ibm_kingston | 289 | 0.16% / 0.19% / 0.21% | 6–8 | 226 | 00h×7, 01h×12, 02h×8, 03h×9, 04h×11, 05h×9, 06h×8, 07h×10, 08h×12, 09h×8, 10h×10, 11h×10, 12h×9, 13h×11, 14h×9, 15h×11, 16h×6, 17h×9, 18h×11, 19h×9, 20h×10, 21h×9, 22h×8, 23h×10 |
| ibm_marrakesh | 289 | 0.23% / 0.24% / 0.27% | 5–8 | 265 | 00h×12, 01h×12, 02h×11, 03h×12, 04h×10, 05h×10, 06h×11, 07h×11, 08h×11, 09h×10, 10h×12, 11h×11, 12h×12, 13h×12, 14h×11, 15h×11, 16h×10, 17h×11, 18h×12, 19h×11, 20h×11, 21h×9, 22h×12, 23h×10 |
| ibm_phoenix | 289 | 0.17% / 0.18% / 0.18% | 9–11 | 112 | 00h×5, 01h×5, 02h×6, 03h×4, 04h×3, 05h×3, 06h×2, 07h×2, 08h×4, 09h×4, 10h×3, 11h×3, 12h×3, 13h×9, 14h×3, 15h×7, 16h×5, 17h×7, 18h×6, 19h×7, 20h×7, 21h×5, 22h×4, 23h×5 |
| ibm_pittsburgh | 289 | 0.13% / 0.14% / 0.15% | 9–10 | 194 | 00h×8, 01h×8, 02h×9, 03h×5, 04h×6, 05h×7, 06h×9, 07h×7, 08h×8, 09h×7, 10h×7, 11h×9, 12h×6, 13h×8, 14h×9, 15h×8, 16h×6, 17h×10, 18h×8, 19h×8, 20h×12, 21h×9, 22h×10, 23h×10 |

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
