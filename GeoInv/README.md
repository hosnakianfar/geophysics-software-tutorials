# GeoInv

GeoInv is a Python workbench for estimating subsurface velocity, resistivity and porosity. Follow a first arrival or an electrode reading into a model, then use the residuals to decide where the interpretation needs another look.

[**Compare two pick sets**](refraction/README.md#topic-compare-picksets) · [Find ERT residuals](ert/README.md#topic-ert-misfit-map) · [Test a joint model](joint/README.md#topic-joint-sections)

## [01 · Seismic refraction and velocity models](refraction/README.md)

Pick first breaks on SEG-2 gathers or start with a VS file. Compare automatic and manual picks, trace rays through the velocity model and test a layered interpretation.

<a href="refraction/README.md"><img src="refraction/images/01-opening.png" width="820" alt="Seismic velocity along a merged profile, rendered from 2,969 model cells and the exported boundary."></a>

[Read guide 1](refraction/README.md) · [Download PDF · 27 pages](refraction/pdf/GeoInv_01_Refraction.pdf?raw=true) · [Inspect ray coverage](refraction/README.md#topic-srt-tomogram)

The combined profile spans **294 m**. With 952 picked arrivals, the 2,969-cell tomogram reaches **1.250 ms RMS**. Turn on rays for one shot, then [return from a residual to its waveform](refraction/README.md#topic-calculated-picks).

### What happens when the picks change?

In a separate one-line test, each pick set had a six-iteration budget. The linked views use one velocity scale. The two fits describe different arrivals, so RMS alone cannot establish which model is more accurate.

| Line A pick set | Arrivals | Travel-time RMS |
| --- | --- | --- |
| Manual | 300 | 1.32 ms |
| Automatic | 310 | 4.95 ms |

## [02 · Electrical resistivity tomography](ert/README.md)

Follow 1,544 readings from a 52-electrode line through geometry checks, quality control and inversion. Inspect residuals before removing a reading or changing the model.

<a href="ert/README.md"><img src="ert/images/01-opening.png" width="820" alt="Line A resistivity below the terrain from a smooth inversion of 1,544 readings."></a>

[Read guide 2](ert/README.md) · [Download PDF · 25 pages](ert/pdf/GeoInv_02_Ert.pdf?raw=true) · [Review convergence](ert/README.md#topic-ert-convergence)

The smooth model has **2,325 cells**, **2.90% RMS** and **χ² = 0.953**. [Compare observed and predicted apparent resistivity](ert/README.md#topic-ert-sections), select suspect measurements, and rerun the inversion to see what changed. The [four archived profiles](ert/README.md#topic-saved-ert-gallery) retain their own fit statistics.

## [03 · Joint inversion for porosity](joint/README.md)

Test whether one porosity model can explain resistivity and travel times on the same profile. Review the two residuals separately and export three properties on one mesh.

<a href="joint/README.md"><img src="joint/images/04-joint-sections.png" width="820" alt="Synthetic porosity section on the common 60 m profile in the Joint 2D workspace."></a>

[Read guide 3](joint/README.md) · [Download PDF · 14 pages](joint/pdf/GeoInv_03_Joint.pdf?raw=true) · [Inspect the two fits](joint/README.md#topic-joint-tt-fit)

On a synthetic 60 m line, Archie and Wyllie relations link porosity to resistivity and velocity. A shared mesh of **448 cells** fits 171 electrical readings to **2.41% RMS** and 100 travel times to **0.467 ms RMS**. [Check the assumptions](joint/README.md#topic-joint-settings) before comparing the derived sections.

---

**Implementation** · Python, pyGIMLi, ObsPy, PySide6, pyqtgraph and Matplotlib. Follow the [Python API workflow](joint/README.md#topic-scripted-workflows), inspect XYZ models and BLN outlines, or [build a PowerPoint report](refraction/README.md#topic-reports).

**Examples** · The field examples use neutral aliases. ERT Line A and refraction Line A belong to different surveys. Only the synthetic example places both methods on the same profile. The guides are self-contained illustrated walkthroughs. Field files and application code are excluded.

### pyGIMLi reference

GeoInv uses pyGIMLi for electrical resistivity inversion, seismic travel-time tomography and joint inversion for porosity.

Rücker, C., Günther, T., & Wagner, F. M. (2017). pyGIMLi: An open-source library for modelling and inversion in geophysics. *Computers & Geosciences, 109*, 106–123. [https://doi.org/10.1016/j.cageo.2017.07.011](https://doi.org/10.1016/j.cageo.2017.07.011)
