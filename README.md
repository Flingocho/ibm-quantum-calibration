# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-02T18:05:01+00:00 UTC** · 12 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.23% | 7 of 176 | 1.01% | 138 µs | 3.7 h | 0 | — |
| ibm_kingston | Heron r2 | 0.21% | 8 of 176 | 1.07% | 248 µs | 11.0 h | 2 | — |
| ibm_marrakesh | Heron r2 | 0.24% | 7 of 176 | 1.78% | 177 µs | 11.5 h | 1 | — |
| ibm_boston | Heron r3 | 0.12% | 4 of 176 | 0.43% | 270 µs | 10.4 h | 1 | — |
| ibm_pittsburgh | Heron r3 | 0.14% | 10 of 176 | 0.45% | 309 µs | 16.4 h | 1 | — |
| ibm_chicago | Nighthawk r2 | 0.17% | 16 of 218 | 0.59% | 180 µs | 11.7 h | 97 | none |
| ibm_phoenix | Nighthawk r2 | 0.18% | 10 of 218 | 0.44% | 175 µs | 29.4 h | 505 | 0.107 (3 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 12 | 0.12% / 0.12% / 0.12% | 4–4 | 10 | 09h, 10h, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h |
| ibm_chicago | 12 | 0.17% / 0.17% / 0.17% | 16–16 | 3 | 10h, 13h, 15h |
| ibm_fez | 12 | 0.23% / 0.24% / 0.24% | 7–8 | 9 | 10h, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h |
| ibm_kingston | 12 | 0.21% / 0.21% / 0.21% | 8–8 | 9 | 10h, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h |
| ibm_marrakesh | 12 | 0.24% / 0.24% / 0.24% | 7–7 | 8 | 10h, 12h, 13h, 14h, 15h, 16h, 17h, 18h |
| ibm_phoenix | 12 | 0.18% / 0.18% / 0.18% | 10–10 | 3 | 15h, 16h, 17h |
| ibm_pittsburgh | 12 | 0.14% / 0.14% / 0.14% | 10–10 | 3 | 11h, 12h, 18h |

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
