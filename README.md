# IBM Quantum calibration, hour by hour

A public log of the calibration data IBM publishes for its quantum processors
(Heron and Nighthawk families), read every hour. Maintained by
[Jaime Vidal](https://github.com/Flingocho).

Source: calibration data published by IBM Quantum (created using IBM Quantum).

**Interactive charts: [https://flingocho.github.io/ibm-quantum-calibration/](https://flingocho.github.io/ibm-quantum-calibration/)**

Latest reading: **2026-12-03T10:05:32+00:00 UTC** · 28 readings since 2026-12-02T09:32:27+00:00 UTC.

## Latest reading

| Backend | Family | 2q error (median) | Broken couplers | Readout error (median) | T1 (median) | 2q calibration age | Queue | Best 7×7 predicted |
|---|---|---|---|---|---|---|---|---|
| ibm_fez | Heron r2 | 0.23% | 7 of 176 | 1.12% | 138 µs | 19.8 h | 1 | — |
| ibm_kingston | Heron r2 | 0.19% | 6 of 176 | 1.07% | 258 µs | 0.9 h | 2 | — |
| ibm_marrakesh | Heron r2 | 0.24% | 8 of 176 | 1.93% | 179 µs | 11.5 h | 0 | — |
| ibm_boston | Heron r3 | 0.12% | 4 of 176 | 0.36% | 274 µs | 2.5 h | 0 | — |
| ibm_pittsburgh | Heron r3 | 0.15% | 10 of 176 | 0.54% | 271 µs | 15.1 h | 0 | — |
| ibm_chicago | Nighthawk r2 | 0.19% | 17 of 218 | 0.71% | 186 µs | 4.1 h | 237 | none |
| ibm_phoenix | Nighthawk r2 | 0.18% | 11 of 218 | 0.46% | 173 µs | 10.8 h | 345 | 0.126 (2 omitted) |

## History by backend

| Backend | Readings | 2q error: min / median / max | Broken couplers: min–max | New calibrations seen | Hours (UTC) when it changed |
|---|---|---|---|---|---|
| ibm_boston | 28 | 0.12% / 0.12% / 0.12% | 4–4 | 26 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 09h×2, 10h×2, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_chicago | 28 | 0.17% / 0.17% / 0.19% | 16–17 | 10 | 02h, 04h, 06h, 07h, 08h, 10h×2, 13h, 15h, 21h |
| ibm_fez | 28 | 0.23% / 0.23% / 0.24% | 7–8 | 25 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 09h, 10h×2, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_kingston | 28 | 0.19% / 0.21% / 0.21% | 6–8 | 25 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 09h, 10h×2, 11h, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_marrakesh | 28 | 0.24% / 0.24% / 0.24% | 7–8 | 24 | 00h, 01h, 02h, 03h, 04h, 05h, 06h, 07h, 08h, 09h, 10h×2, 12h, 13h, 14h, 15h, 16h, 17h, 18h, 19h, 20h, 21h, 22h, 23h |
| ibm_phoenix | 28 | 0.18% / 0.18% / 0.18% | 10–11 | 11 | 00h, 01h, 02h, 05h, 08h, 15h, 16h, 17h, 19h, 20h, 23h |
| ibm_pittsburgh | 28 | 0.14% / 0.15% / 0.15% | 10–10 | 12 | 00h, 02h, 05h, 06h, 07h, 11h, 12h, 18h, 19h, 20h, 21h, 22h |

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
