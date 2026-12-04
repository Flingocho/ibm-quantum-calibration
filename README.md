# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-04T18:05:16+00:00 UTC** · 61 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.24% | 7 of 176 | 1.17% | 148 µs | 31.0 h | 1 | — |
| ibm_kingston | Heron r2 | 0.19% | 6 of 176 | 1.08% | 258 µs | 32.9 h | 2 | — |
| ibm_marrakesh | Heron r2 | 0.24% | 6 of 176 | 1.76% | 171 µs | 20.1 h | 7 | — |
| ibm_boston | Heron r3 | 0.12% | 4 of 176 | 0.37% | 274 µs | 34.5 h | 4 | — |
| ibm_pittsburgh | Heron r3 | 0.15% | 10 of 176 | 0.54% | 295 µs | 47.1 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.19% | 17 of 218 | 0.67% | 192 µs | 36.1 h | 0 | none |
| ibm_phoenix | Nighthawk r2 | 0.18% | 11 of 218 | 0.45% | 185 µs | 42.8 h | 230 | 0.134 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 61 | 0.12% / 0.12% / 0.12% | 4–4 | 49 | 00h, 01h, 02h×2, 03h, 04h×2, 05h×2, 06h×2, 07h, 08h×3, 09h×2, 10h×3, 11h×2, 12h×3, 13h×3, 14h×3, 15h×3, 16h, 17h×3, 18h×3, 19h, 20h×2, 21h, 22h×2, 23h×2 |
| ibm_chicago | 61 | 0.17% / 0.19% / 0.19% | 16–17 | 16 | 02h, 04h, 06h, 07h, 08h, 10h×2, 11h, 12h, 13h, 15h×2, 17h, 18h×2, 21h |
| ibm_fez | 61 | 0.23% / 0.24% / 0.24% | 7–8 | 48 | 00h×2, 01h×2, 02h, 03h×2, 04h×2, 05h, 06h, 07h×2, 08h×2, 09h, 10h×3, 11h×2, 12h×3, 13h×3, 14h×2, 15h×3, 16h×3, 17h×3, 18h×2, 19h, 20h×2, 21h×2, 22h, 23h×2 |
| ibm_kingston | 61 | 0.19% / 0.19% / 0.21% | 6–8 | 51 | 00h×2, 01h×2, 02h, 03h×2, 04h×2, 05h, 06h×2, 07h×2, 08h×3, 09h, 10h×3, 11h×3, 12h×2, 13h×3, 14h×3, 15h×3, 16h×2, 17h×3, 18h×3, 19h, 20h×2, 21h×2, 22h, 23h×2 |
| ibm_marrakesh | 61 | 0.24% / 0.24% / 0.24% | 6–8 | 56 | 00h×2, 01h×2, 02h×2, 03h×2, 04h×2, 05h×2, 06h×2, 07h×2, 08h×3, 09h, 10h×3, 11h×2, 12h×3, 13h×3, 14h×3, 15h×3, 16h×3, 17h×3, 18h×3, 19h×2, 20h×2, 21h×2, 22h×2, 23h×2 |
| ibm_phoenix | 61 | 0.18% / 0.18% / 0.18% | 10–11 | 21 | 00h, 01h, 02h×2, 03h, 05h, 08h×2, 11h, 13h, 15h×2, 16h, 17h×3, 18h, 19h, 20h×2, 23h |
| ibm_pittsburgh | 61 | 0.14% / 0.15% / 0.15% | 10–10 | 28 | 00h, 02h, 05h, 06h, 07h, 08h, 11h×2, 12h, 13h×2, 14h×2, 15h×2, 16h, 17h×2, 18h×3, 19h, 20h×2, 21h×2, 22h, 23h |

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
