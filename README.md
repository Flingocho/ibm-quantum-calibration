# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-03T08:05:16+00:00 UTC** · 26 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.23% | 7 of 176 | 1.12% | 138 µs | 17.7 h | 1 | — |
| ibm_kingston | Heron r2 | 0.21% | 8 of 176 | 1.07% | 248 µs | 25.0 h | 14 | — |
| ibm_marrakesh | Heron r2 | 0.24% | 7 of 176 | 1.93% | 179 µs | 9.5 h | 0 | — |
| ibm_boston | Heron r3 | 0.12% | 4 of 176 | 0.40% | 274 µs | 0.5 h | 0 | — |
| ibm_pittsburgh | Heron r3 | 0.15% | 10 of 176 | 0.54% | 271 µs | 13.1 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.19% | 17 of 218 | 0.64% | 186 µs | 2.1 h | 285 | none |
| ibm_phoenix | Nighthawk r2 | 0.18% | 11 of 218 | 0.46% | 173 µs | 8.8 h | 339 | 0.126 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 26 | 0.12% / 0.12% / 0.12% | 4–4 | 24 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 09h, 10h, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_chicago | 26 | 0.17% / 0.17% / 0.19% | 16–17 | 9 | 02h, 04h, 06h, 07h, 08h, 10h, 13h, 15h, 21h |
| ibm_fez | 26 | 0.23% / 0.23% / 0.24% | 7–8 | 23 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 10h, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_kingston | 26 | 0.21% / 0.21% / 0.21% | 8–8 | 23 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 10h, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_marrakesh | 26 | 0.24% / 0.24% / 0.24% | 7–7 | 22 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 10h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_phoenix | 26 | 0.18% / 0.18% / 0.18% | 10–11 | 11 | 00h, 01h, 02h, 05h, 08h, 15h, 16h, 17h, 19h, 20h, 23h |
| ibm_pittsburgh | 26 | 0.14% / 0.15% / 0.15% | 10–10 | 12 | 00h, 02h, 05h, 06h, 07h, 11h, 12h, 18h, 19h, 20h, 21h, 22h |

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
