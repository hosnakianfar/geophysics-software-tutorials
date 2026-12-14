# Downhole Pro

Downhole Pro is a Python desktop application for interpreting downhole seismic surveys. Pick compressional (P) and shear (S) arrivals, see how each edit changes the velocity profile, and trace the reported values back to the waveforms.

[**See one pick change a layer velocity**](velocity/README.md#topic-live-analysis) · [Compare the four methods](velocity/README.md#topic-velocity-methods) · [View the final profile](reporting/README.md#topic-finished-result)

## [01 · From field records to arrival picks](picking/README.md)

Start with SignalCalc records or reopen a saved project. Group 51 records into 17 receiver stations, check the source geometry and use opposite shear blows to pick the same arrival on both traces.

<a href="picking/README.md"><img src="picking/images/01-opening.png" width="820" alt="Blue and red S waveforms at 17 depths with black first-arrival ticks shifting to the right as depth increases."></a>

[Read guide 1](picking/README.md) · [Download PDF · 26 pages](picking/pdf/Downhole_Pro_01_Picking.pdf?raw=true) · [Compare named readings](picking/README.md#topic-named-readings)

## [02 · From picks to layer velocities](velocity/README.md)

Open a project with saved picks or continue from the first guide. Compare four velocity methods, adjust layer boundaries and check predicted travel times against the arrivals you picked.

<a href="velocity/README.md"><img src="velocity/images/01-opening.png" width="820" alt="Six colored layers align the fitted time-depth segments, the Direct and ASTM profiles and the numerical layer table."></a>

[Read guide 2](velocity/README.md) · [Download PDF · 17 pages](velocity/pdf/Downhole_Pro_02_Velocity.pdf?raw=true) · [Check predicted arrivals](velocity/README.md#topic-travel-time-check)

### How much does one pick matter?

At station 9, the receiver sat 8.85 m below ground. Moving its S first arrival by 0.737 ms changed the Direct fit for the fourth layer by about **13%**. The plot and the layer table updated together.

| Station 9 | First arrival | Layer velocity |
| --- | --- | --- |
| Original | 35.2510 ms | 437.71 m/s |
| Trial edit | 35.9883 ms | 380.71 m/s |
| After Undo | 35.2510 ms | 437.71 m/s |

The [pick-by-pick example](velocity/README.md#topic-live-analysis) tests sensitivity. The report below uses the original fit, rounded to 438 m/s.

## [03 · From interpretation to report](reporting/README.md)

Start with a layered interpretation. Choose the P and S readings for the report, inspect the formulas in Excel and export the profiles, waveform figures and presentation slides. Repeat the exports from Python or the command line.

<a href="reporting/README.md"><img src="reporting/images/14-finished-result.png" width="820" alt="The S-wave export pairs 17 travel-time observations with six layer velocities of 291, 182, 267, 438, 641 and 1049 m/s."></a>

[Read guide 3](reporting/README.md) · [Download PDF · 22 pages](reporting/pdf/Downhole_Pro_03_Reporting.pdf?raw=true) · [Inspect the Excel formulas](reporting/README.md#topic-workbook)

---

**Implementation** · Python, PySide6, pyqtgraph, NumPy and SciPy. The [Python API and command line](reporting/README.md#topic-cli-api) support repeatable exports.

**Field examples** · The two surveys use anonymized names. This repository folder contains 57 illustrated procedures and their printable editions. You can follow the results without the original records or the application.
