# 03 · Joint inversion for porosity

[Download PDF (14 pages)](pdf/GeoInv_03_Joint.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Test whether one porosity model can explain resistivity and travel times on the same profile. Review the two residuals separately and export three properties on one mesh.

Use a co-located STG survey and VS picks. The worked case is synthetic. The field examples in the other guides come from different surveys.

<a name="guide-contents"></a>

## Contents

**One profile, two experiments**

- [Choose the physical quantity to estimate](#topic-showcase)
- [Register genuinely co-located surveys](#topic-joint-registration)
- [State the petrophysical assumptions](#topic-joint-settings)
- [Fit both datasets to one model](#topic-joint-run)

**Property sections and residuals**

- [Read porosity and its derived properties](#topic-joint-sections)
- [Find where the joint law strains the ERT data](#topic-joint-ert-fit)
- [Check travel times and joint convergence](#topic-joint-tt-fit)

**Export and automation**

- [Deliver the joint property set](#topic-joint-export)
- [Repeat the calculation through the Python API](#topic-scripted-workflows)

**Reference for all three guides**

- [Keep units and file roles explicit](#topic-file-formats)
- [Resolve workflow problems methodically](#topic-troubleshooting)
- [Locate all stages and result views](#topic-feature-map)

<a name="topic-showcase"></a>

## Choose the physical quantity to estimate

*ERT 2D / Refraction 2D / Joint 2D*

Use this guide as a guided tour first, then follow the procedures with a separate copy of your own survey.

1. GeoInv combines data import, QC, first-arrival picking, inversion, model inspection and delivery in one desktop workbench. ERT estimates electrical resistivity. Refraction estimates seismic velocity. **Joint 2D** links both through a shared porosity model.
2. The field examples use neutral aliases: ERT Lines A-D and refraction Lines A-C. Their names describe separate survey sets. Matching letters do not imply that an ERT line and a refraction line occupy the same site.
3. Read the field examples as worked results. The two surveys use separate origins. Only the synthetic pair was constructed on one profile for joint inversion.

| Question | Data | Model | Residual units |
| --- | --- | --- | --- |
| How fast do waves travel? | First arrivals | Velocity (m/s) | ms |
| Where does resistivity change? | Voltage and current | Resistivity (Ω·m) | % |
| Can one model fit both? | Co-located measurements | Porosity (fraction) | % and ms separately |

**Check** · Identify the quantity and units on every section before comparing colours.

[↑ Contents](#guide-contents)

<a name="topic-joint-registration"></a>

## Register genuinely co-located surveys

*Joint 2D → Import*

Launch `geoinv gui` and select **Joint 2D**. Save existing work first. Import into a separate project because these controls also update the ERT and refraction workbenches.

Joint inversion requires compatible, co-located ERT and refraction measurements.

1. Open `.stg` + QC… imports into the shared ERT state. Open picks (`.vs`)… imports into the shared refraction state. Those sibling tools remain available for review.
2. Set Refraction x offset from the ERT origin to the seismic origin. With tape-measure ERT terrain, enter tape metres. Otherwise enter horizontal metres. Confirm direction, overlap and elevations on the plot.
3. The tutorial uses a synthetic `0-60 m` profile with `21` sensors, `171` ERT measurements and `100` travel times. It was generated from one two-layer porosity model.
4. Tape-mode registration converts seismic stations onto the ERT terrain after applying the offset. The preview reports this conversion and the rightmost electrode x. The two unrelated field surveys are not combined.

> [!WARNING]
> The calculation uses a flat, synthetic survey. Verify the rightmost electrode and seismic offset independently on sloping tape profiles.

<a href="images/01-joint-registration.png"><img src="images/01-joint-registration.png" width="900" alt="A genuinely co-located synthetic pair with zero registration offset."></a>

*A genuinely co-located synthetic pair with zero registration offset.*

**Check** · Both inputs are ready and their positions describe the same profile. Inspect areas constrained by only one method.

[↑ Contents](#guide-contents) · [Check coordinates and terrain conventions](../ert/README.md#topic-ert-geometry) · [Start from picked arrivals without waveforms](../refraction/README.md#topic-srt-picks-only)

<a name="topic-joint-settings"></a>

## State the petrophysical assumptions

*Joint 2D → Settings*

The joint solver estimates porosity, then derives resistivity and P-wave velocity from that model.

1. Fluid resistivity and Cementation m define the Archie relation. Matrix velocity and Pore-fluid velocity define the Wyllie relation.
2. The saturated and dry/vadose presets fill fluid properties. They are starting assumptions, not site calibration. Check them against the actual material and saturation conditions.
3. Porosity min and max bound the model. Smoothness, V/H roughness and **Max iterations** control the solver.
4. The synthetic example uses fluid resistivity `20` Ω·m, m=`2`, matrix velocity `4,000 m/s`, fluid velocity `1,600 m/s`, porosity `0.02-0.60` and smoothness `20`.

> [!TIP]
> With porosity φ, the illustrated saturated model uses ρ = ρf / φᵐ and `1`/v = (`1` − φ)/vm + φ/vf. A single porosity change affects both predictions. A biased fluid property can therefore move both sections together.

<a href="images/02-joint-settings.png"><img src="images/02-joint-settings.png" width="900" alt="Petrophysical assumptions, porosity bounds and solver settings."></a>

*Petrophysical assumptions, porosity bounds and solver settings.*

**Check** · Derived velocity and resistivity ranges are plausible for the stated coupling assumptions.

[↑ Contents](#guide-contents)

<a name="topic-joint-run"></a>

## Fit both datasets to one model

*Joint 2D → Invert → Run joint inversion*

Use separately processed ERT and refraction as diagnostic baselines when they are available.

1. Run joint inversion after registration and petrophysical review. The shared model must explain both datasets simultaneously.
2. Allow four iterations for the synthetic example. The API sets the maximum cell area to `8` m². This yields `448` model cells.
3. The final fit is `2.41`% for ERT and `0.467` ms for travel times. These units differ. They must not be compared as if they were the same score.
4. When independent results exist, inspect the joint-versus-separate comparison. A large deterioration can indicate unsuitable coupling assumptions or incompatible input data.

> [!WARNING]
> The worked calculation validates the supported synthetic workflow. It does not calibrate Archie or Wyllie parameters for either field survey.

<a href="images/03-joint-run.png"><img src="images/03-joint-run.png" width="900" alt="Synthetic joint convergence and the two reported fit measures."></a>

*Synthetic joint convergence and the two reported fit measures.*

**Check** · Both residual measures are finite and are evaluated separately. Successful completion is not proof of the petrophysical law.

[↑ Contents](#guide-contents)

<a name="topic-joint-sections"></a>

## Read porosity and its derived properties

*Joint 2D → Results → Sections*

All three sections come from the same shared model.

1. Choose Porosity, Derived resistivity or Derived velocity in the Section selector. Use the relevant units: fraction, Ω·m or m/s.
2. The synthetic ground truth has porosity `0.35` above an interface at elevation `−6 m` and `0.08` below it. Compare the recovered broad contrast with that known design.
3. The derived sections are mutually consistent by construction. Their visual agreement is not independent geological evidence.
4. Use fixed scales when comparing runs and save each view with its assumptions. A porosity model pinned to a bound deserves further review.

<a href="images/04-joint-sections.png"><img src="images/04-joint-sections.png" width="900" alt="Recovered porosity for the synthetic paired survey."></a>

*Recovered porosity for the synthetic paired survey.*

<a href="images/05-joint-sections.png"><img src="images/05-joint-sections.png" width="900" alt="Velocity derived from that same porosity model."></a>

*Velocity derived from that same porosity model.*

**Check** · The selected property and units are explicit, and interpretation distinguishes an inferred porosity model from a directly measured quantity.

[↑ Contents](#guide-contents)

<a name="topic-joint-ert-fit"></a>

## Find where the joint law strains the ERT data

*Joint 2D → Results → ERT fit*

Inspect the data fit as well as the property sections.

1. The upper pseudosection shows measured apparent resistivity. The lower section shows signed residuals from the joint model.
2. Coherent positive or negative regions indicate a systematic mismatch under the shared model. Review registration, data QC and petrophysical assumptions.
3. Compare the pattern with the independently inverted ERT result when available. A smooth porosity image can still be an inadequate explanation of the data.
4. Save view as PNG… exports the selected fit diagnostic. Preserve the quantity and units in the caption.

<a href="images/06-joint-ert-fit.png"><img src="images/06-joint-ert-fit.png" width="900" alt="Measured ERT data and joint-model signed residuals."></a>

*Measured ERT data and joint-model signed residuals.*

**Check** · The residual field is inspected spatially rather than judged solely by the scalar ERT RMS.

[↑ Contents](#guide-contents)

<a name="topic-joint-tt-fit"></a>

## Check travel times and joint convergence

*Joint 2D → Results → Traveltime fit / Convergence*

Travel-time agreement is a separate acceptance check from ERT fit.

1. **Traveltime fit** places observed picks and joint-model calculated arrivals on the same curves. Hover a point for source, receiver and time.
2. Look for offsets or sources with systematic disagreement. Check the picks and geometry before changing the coupling parameters.
3. **Convergence** shows the shared solver history. Check it alongside both method-specific residuals. One good fit does not compensate for a poor fit to the other method.
4. The synthetic example reaches `0.467` ms travel-time RMS while retaining the ERT fit of `2.41`%.

<a href="images/07-joint-tt-fit.png"><img src="images/07-joint-tt-fit.png" width="900" alt="Observed versus calculated arrivals for the synthetic pair."></a>

*Observed versus calculated arrivals for the synthetic pair.*

<a href="images/08-joint-tt-fit.png"><img src="images/08-joint-tt-fit.png" width="900" alt="The shared solver’s convergence history."></a>

*The shared solver’s convergence history.*

**Check** · Report both residuals and the patterns that remain. State whether either dataset rules out the proposed coupling.

[↑ Contents](#guide-contents)

<a name="topic-joint-export"></a>

## Deliver the joint property set

*Joint 2D → Export*

Keep the three property files together so their common model remains clear.

1. Export φ + ρ + v writes porosity, derived resistivity and derived velocity DAT files plus one shared BLN boundary.
2. Use a descriptive basename such as Synthetic_Joint and state the petrophysical parameters in the report.
3. Set Output folder for trial images and optionally enable automatic data export. **Build PowerPoint report**… includes registration, settings, sections, fits and convergence.
4. Independent readback found `448` finite three-column rows in each of the three property files and a closed outline.

> [!TIP]
> Review all `13` slides in the example report, particularly the two fit panels. Keep the numerical exports alongside the project because reopening the project does not restore computed models.

<a href="images/09-joint-export.png"><img src="images/09-joint-export.png" width="900" alt="The three derived products are exported as one coordinated set."></a>

*The three derived products are exported as one coordinated set.*

**Check** · The property files have matching row counts and coordinates. Their units and common assumptions accompany the delivery.

[↑ Contents](#guide-contents) · [Build a report with the processing context](../refraction/README.md#topic-reports)

<a name="topic-scripted-workflows"></a>

## Repeat the calculation through the Python API

*Python API → ERT and travel-time inputs → joint inversion → export*

Use the same configured GeoInv environment as the application.

1. Pass a co-located STG survey to `ert.load_survey`. Use `ert.apply_qc` on the survey and terrain. The synthetic test keeps all `171` measurements. Check success and errors after each call.
2. Pass a VS file to `srt.load_picks`. Confirm that the returned data describe `100` travel times on the same `60 m` profile. Use zero horizontal offset for this example.
3. Set `max_iterations` to `4` and `para_max_cell_size` to `8.0` in JointSettings. Pass the two data containers and settings to `joint.run_joint`. Inspect both fit measures on its result.
4. Call `joint.export_joint` with the result, an output directory and a neutral basename. Compare the first two columns across all three files for each row, then inspect the common boundary.

> [!WARNING]
> The synthetic inputs and application environment are external to these guides. A repeat run gave `448` cells and the same rounded fits. Solver versions can affect the last digits.

**Check** · Each property has `448` finite rows at identical locations. The repeated fit rounds to `2.41`% for ERT and `0.467` ms for travel time.

[↑ Contents](#guide-contents)

<a name="topic-file-formats"></a>

## Keep units and file roles explicit

*Export → model and pick formats*

A complete handoff includes the numerical values, their mask and an explanatory figure.

1. DAT is a text XYZ table: distance, elevation and the exported property. Property units differ between ERT, velocity and porosity.
2. BLN is a blanking polygon. Load it with its matching DAT and retain the inside/outside convention expected by your receiving program.
3. VS stores picked travel times in milliseconds. SGT uses seconds. A .dat input can also be a binary `SEG-2` waveform, so the extension alone does not identify its contents.
4. GINV records project references, picks and settings. PNG communicates a view. PPTX communicates settings and trial figures. Neither replaces the numerical model.

| File | Role | Check before handoff |
| --- | --- | --- |
| `.stg` | ERT measurements | Geometry, voltage/current, units |
| .trn / terrain text | Topographic profile | Horizontal versus tape distance. Elevation |
| `SEG-2` .dat / .sg2 / .seg2 | Waveform records | Headers, sampling and source geometry |
| `.vs` | Pickwin/Plotrefa picks | Travel times in ms. Source/receiver positions |
| `.sgt` | pyGIMLi travel times | Travel times in s. Sensor indices |
| model .dat + .bln | XYZ property + mask | Quantity, units, polygon and finite values |
| `.ginv` | Project state | External files. Counts after reopening |
| .png / .pptx | Figure / report | Legends, source paths and complete views |

**Check** · Verify units and column roles from the export route, then reopen the file independently.

[↑ Contents](#guide-contents)

<a name="topic-troubleshooting"></a>

## Resolve workflow problems methodically

*Start with the last completed stage*

Use the state and error message to identify which prerequisite is missing.

1. No ERT result: confirm import, terrain and QC first. No waveform in Picking: determine whether the project was opened in picks-only mode.
2. No refraction inversion option for a set: inspect its pick count. A comparison pane without a model needs an independent inversion for that set.
3. Unexpected geometry: check origin, direction, distance scaling, tape-measure terrain and the joint offset. Missing later arrivals: pan or zoom beyond the starting Window.
4. Poor fit: inspect residual structure and source records before removing data or relaxing bounds. Export failure: check that a model exists and that the output directory is valid.

| Symptom | First check |
| --- | --- |
| Picking is blank | Picks-only mode has no waveforms |
| Only one comparison model | Each pick set must be inverted |
| Colour changes between runs | Use the same manual scale |
| Deleted data but same model | Re-invert after deletion |
| Project reopens without model | Computed models are not stored in GINV |
| Picks disappear on reopen | Check repeated source/receiver positions |
| Exported outline differs | Review crop and bottom-limit convention |
| Time-terms boundary crosses surface | Review layer assignments and assumptions |

**Check** · The repair addresses an observed prerequisite or mismatch. Rerun only the affected operation.

[↑ Contents](#guide-contents)

<a name="topic-feature-map"></a>

## Locate all stages and result views

*Coverage map for the current default interface*

This map covers the complete active stage registries, including their subsidiary result views.

1. Use the stage map to locate the relevant guide for each problem. Launch `geoinv gui` and select the workbench at the top right. Each workbench has its own settings and results.
2. Use File for projects and Edit for undo and ERT diagnostics. View controls themes. Help includes About. Each workbench has an export stage for trial captures and reporting.
3. Special branches include merged lines, picks-only import, Manual/Auto/Both sets, correlation, STA/LTA, S-wave controls, layer assignment, calculated-time overlays and layered export.
4. The five-tab interface has a separate ERT display example. The full classic workflow, an opposite-strike S-wave field pair and styling in recipient applications remain untested.

| Workbench | Stages | Result views |
| --- | --- | --- |
| **ERT 2D** | Settings. Import. QC. Invert. Results. Export | Sections. Inverted. Misfit map. **Misfit scatter**. **Data removal**. **Convergence** |
| **Refraction 2D** | Settings. Import. Picking. Layers. Invert. Results. Export | Tomography. Time-terms. Layered. Per-set comparison. **Rays** |
| **Joint 2D** | Import. Settings. Invert. Results. Export | Sections: porosity/resistivity/velocity. ERT fit. **Traveltime fit**. **Convergence** |

**Check** · Every top-level stage is accounted for, and unexercised branches are explicitly identified.

[↑ Contents](#guide-contents) · [Find every part of the interface](../refraction/README.md#topic-navigation) · [Import Line A and inspect its geometry](../ert/README.md#topic-ert-import) · [Load waveform records and existing picks](../refraction/README.md#topic-srt-records)

---

### pyGIMLi reference

GeoInv uses pyGIMLi’s `JointPetroInversionManager` to fit electrical and seismic observations with a shared porosity model.

Rücker, C., Günther, T., & Wagner, F. M. (2017). pyGIMLi: An open-source library for modelling and inversion in geophysics. *Computers & Geosciences, 109*, 106–123. [https://doi.org/10.1016/j.cageo.2017.07.011](https://doi.org/10.1016/j.cageo.2017.07.011)

[← 02 · Electrical resistivity tomography](../ert/README.md) · [All guides](../README.md)
