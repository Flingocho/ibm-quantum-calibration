# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-13T11:05:14+00:00 UTC** · 270 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.24% | 6 of 176 | 1.07% | 150 µs | 1.8 h | 0 | — |
| ibm_kingston | Heron r2 | 0.17% | 6 of 176 | 1.10% | 254 µs | 3.8 h | 0 | — |
| ibm_marrakesh | Heron r2 | 0.23% | 6 of 176 | 2.00% | 155 µs | 3.9 h | 0 | — |
| ibm_boston | Heron r3 | 0.11% | 5 of 176 | 0.42% | 267 µs | 4.6 h | 1 | — |
| ibm_pittsburgh | Heron r3 | 0.14% | 10 of 176 | 0.54% | 297 µs | 3.8 h | 1 | — |
| ibm_chicago | Nighthawk r2 | 0.17% | 15 of 218 | 0.61% | 197 µs | 1.0 h | 19 | none |
| ibm_phoenix | Nighthawk r2 | 0.17% | 9 of 218 | 0.44% | 174 µs | 13.2 h | 10 | 0.153 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 270 | 0.11% / 0.12% / 0.12% | 4–6 | 224 | 00h×8, 01h×8, 02h×8, 03h×9, 04h×10, 05h×11, 06h×10, 07h×10, 08h×12, 09h×11, 10h×9, 11h×11, 12h×10, 13h×11, 14h×11, 15h×11, 16h×7, 17h×10, 18h×11, 19h×7, 20h×8, 21h×7, 22h×6, 23h×8 |
| ibm_chicago | 270 | 0.16% / 0.18% / 0.19% | 13–17 | 92 | 00h×3, 01h×4, 02h×4, 03h, 04h×4, 05h×2, 06h×3, 07h×5, 08h×7, 09h×5, 10h×7, 11h×8, 12h×2, 13h, 14h×2, 15h×4, 16h, 17h×5, 18h×6, 19h×5, 20h×4, 21h×3, 22h, 23h×5 |
| ibm_fez | 270 | 0.23% / 0.24% / 0.25% | 6–8 | 238 | 00h×11, 01h×11, 02h×9, 03h×11, 04h×11, 05h×9, 06h×8, 07h×11, 08h×11, 09h×9, 10h×12, 11h×10, 12h×10, 13h×10, 14h×9, 15h×11, 16h×9, 17h×11, 18h×9, 19h×9, 20h×9, 21h×9, 22h×10, 23h×9 |
| ibm_kingston | 270 | 0.16% / 0.19% / 0.21% | 6–8 | 211 | 00h×6, 01h×11, 02h×7, 03h×9, 04h×11, 05h×8, 06h×7, 07h×10, 08h×12, 09h×8, 10h×10, 11h×10, 12h×8, 13h×10, 14h×8, 15h×10, 16h×5, 17h×8, 18h×10, 19h×9, 20h×9, 21h×9, 22h×7, 23h×9 |
| ibm_marrakesh | 270 | 0.23% / 0.24% / 0.27% | 5–8 | 250 | 00h×11, 01h×11, 02h×10, 03h×11, 04h×9, 05h×10, 06h×11, 07h×11, 08h×11, 09h×10, 10h×12, 11h×11, 12h×11, 13h×11, 14h×10, 15h×10, 16h×9, 17h×11, 18h×11, 19h×10, 20h×10, 21h×8, 22h×11, 23h×10 |
| ibm_phoenix | 270 | 0.17% / 0.18% / 0.18% | 9–11 | 106 | 00h×5, 01h×5, 02h×5, 03h×4, 04h×2, 05h×3, 06h×2, 07h×2, 08h×4, 09h×4, 10h×3, 11h×3, 12h×3, 13h×8, 14h×2, 15h×6, 16h×4, 17h×7, 18h×6, 19h×7, 20h×7, 21h×5, 22h×4, 23h×5 |
| ibm_pittsburgh | 270 | 0.13% / 0.14% / 0.15% | 9–10 | 179 | 00h×7, 01h×7, 02h×9, 03h×4, 04h×6, 05h×6, 06h×8, 07h×7, 08h×8, 09h×7, 10h×7, 11h×9, 12h×5, 13h×7, 14h×8, 15h×7, 16h×5, 17h×9, 18h×8, 19h×7, 20h×11, 21h×9, 22h×9, 23h×9 |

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
