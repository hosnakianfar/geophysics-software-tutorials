# 02 · Electrical resistivity tomography

[Download PDF (25 pages)](pdf/GeoInv_02_Ert.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Follow 1,544 readings from a 52-electrode line through geometry checks, quality control and inversion. Inspect residuals before removing a reading or changing the model.

Start with a resistivity survey and its matching terrain. The field example uses anonymized identifiers. The archived comparison uses a different set of runs.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="Resistivity beneath Line A on a logarithmic scale, with a central conductive zone above a resistive base."></a>

*The worked Line A inversion fits 1,544 readings to 2.90% RMS. The section uses the exported model and boundary.*

<a name="guide-contents"></a>

## Contents

**Survey and inversion settings**

- [Import Line A and inspect its geometry](#topic-ert-import)
- [Check coordinates and terrain conventions](#topic-ert-geometry)
- [Set defensible data-removal criteria](#topic-ert-qc-settings)
- [Choose the inversion behaviour](#topic-ert-methods)
- [Control mesh size and model depth](#topic-ert-mesh)
- [Keep the model domain fixed between trials](#topic-depth-trials)
- [Set errors and stopping criteria](#topic-ert-stopping)
- [Set the starting model and regularization](#topic-ert-regularization)

**Fit and review**

- [Review QC and flag individual readings](#topic-ert-qc-flags)
- [Run the ERT inversion](#topic-ert-run)
- [Read measured, calculated and inverted views](#topic-ert-sections)
- [Set colour limits and display boundaries](#topic-ert-inverted)
- [Locate systematic residual patterns](#topic-ert-misfit-map)
- [Select, remove and restore suspect data](#topic-ert-scatter)
- [Use residual thresholds and electrode ranking](#topic-ert-removal)
- [Read convergence without overclaiming quality](#topic-ert-convergence)

**Acquisition and model diagnostics**

- [Inspect electrode contact resistance](#topic-contact-resistance)
- [Review repeat error, current and voltage](#topic-raw-diagnostics)
- [Check geometric factors and acquisition pairs](#topic-geometry-diagnostics)
- [Compare raw mesh cells with a smooth section](#topic-classic-mesh)

**Figures and delivery**

- [Export a usable ERT result](#topic-ert-export)
- [Compare four archived ERT sections](#topic-saved-ert-gallery)
- [Prepare a figure that can be read independently](#topic-scientific-figures)

<a name="topic-ert-import"></a>

## Import Line A and inspect its geometry

*ERT 2D → Import*

Launch `geoinv gui` and select **ERT 2D** at the top right. Use an STG file of your own for practice. Save a separate project and keep the original terrain and data files available.

The worked input is an already filtered field-data file with `1,544` readings and `52` electrodes.

1. Choose Open `.stg` data file… and select the aliased Line_A.stg. Import automatically applies the current QC settings.
2. Choose **Add terrain** (.trn)… and select its matching terrain file. Check the line shape, electrode spacing, origin and vertical units before interpreting any model.
3. This line spans `0-76.5 m` in the instrument geometry at about `1.5 m` spacing. The terrain is marked as tape-measure distance, so the app converts it to horizontal distance.
4. Click an electrode to disable or enable it, then reapply QC to change the inversion dataset. Clear loaded data removes the current input and its derived state.

<a href="images/02-ert-import.png"><img src="images/02-ert-import.png" width="900" alt="The terrain drapes the electrode positions. The plot uses horizontal distance."></a>

*The terrain drapes the electrode positions. The plot uses horizontal distance.*

<a href="images/03-ert-import.png"><img src="images/03-ert-import.png" width="455" alt="Import controls and the geometry summary."></a>

*Import controls and the geometry summary.*

**Check** · The import summary shows `52` electrodes and terrain. QC retains `1,544` of `1,544` readings in this teaching run.

[↑ Contents](#guide-contents) · [Save a project and reopen it safely](../refraction/README.md#topic-projects)

<a name="topic-ert-geometry"></a>

## Check coordinates and terrain conventions

*ERT 2D → Settings → Initial Settings → Geometry*

Confirm the input convention from the survey records rather than choosing a switch by appearance.

1. Y axis positive downward in file flips the input vertical sign when appropriate. Distance Scale Factor multiplies chainage. Minimum Electrode Spacing controls snapping and merging of nearly coincident positions.
2. Terrain can encode horizontal or tape-measure distances. On a slope, those distances differ: the import summary tells you when conversion is active.
3. After a geometry change, apply settings and rebuild QC. Inspect the electrode positions again. A plausible looking profile alone does not establish correct geometry.
4. Do not treat pseudo-depth in a QC pseudosection as physical model depth. Actual model sections use elevation.

> [!NOTE]
> The `76.500 m` tape length in this example ends at `75.381 m` horizontally. With the current reader, a profile shortfall over `0.01 m` triggers a warning. On tape terrain the final slope continues past the measured end. Verify coverage before accepting those elevations.

<a href="images/04-ert-geometry.png"><img src="images/04-ert-geometry.png" width="703" alt="The Geometry group controls interpretation of input coordinates."></a>

*The Geometry group controls interpretation of input coordinates.*

<a href="images/05-ert-geometry.png"><img src="images/05-ert-geometry.png" width="442" alt="For this line the input summary explicitly identifies tape-measure terrain."></a>

*For this line the input summary explicitly identifies tape-measure terrain.*

**Check** · The selected units and sign convention match the field notes. The terrain profile and electrode count remain plausible.

[↑ Contents](#guide-contents)

<a name="topic-ert-qc-settings"></a>

## Set defensible data-removal criteria

*ERT 2D → Settings → Initial Settings*

Set criteria before import, or reapply QC after editing them.

1. Minimum Voltage excludes weak measured voltages. Minimum abs(V/I) excludes very small resistance values. Max Repeat Error limits the instrument repeat error.
2. Min App Res and Max App Res constrain apparent resistivity for QC. These are different from the model resistivity bounds used during inversion.
3. Remove Neg Res rejects nonpositive readings. Remove Spikes adds a local outlier filter. Skip Data deliberately decimates the dataset. Keep All bypasses the normal filtering choices.
4. Choose **Apply settings**, return to QC and choose Apply QC. Read the retained count and filter summary. Removing more data can reduce fit error while also reducing coverage.

<a href="images/06-ert-qc-settings.png"><img src="images/06-ert-qc-settings.png" width="696" alt="All removal criteria, with the defaults used in the worked ERT run."></a>

*All removal criteria, with the defaults used in the worked ERT run.*

**Check** · The worked settings are `0.200` mV, `0.00050` Ω, `3.0`% repeat error, and apparent resistivity `1-10`,`000` Ω·m. Negative-resistivity removal is on.

[↑ Contents](#guide-contents)

<a name="topic-ert-methods"></a>

## Choose the inversion behaviour

*ERT 2D → Settings → Initial Settings → Inversion Method*

The tutorial starts with **Smooth Model Inversion**.

1. **Smooth Model Inversion** seeks a smoothly varying resistivity model. Use it as the baseline before exploring other assumptions.
2. Robust Inversion reweights data residuals. It is distinct from **Blocky model**, which changes model roughness. A robust fit need not produce a blocky section.
3. Damped Least Squares uses the Damping Factor and a decaying damping schedule. **Apply settings** before the next run.
4. Compare runs using the same dataset, colour limits and displayed geometry. Record the method and the data-removal decisions alongside the final figure.

> [!WARNING]
> The fresh worked inversion uses **Smooth Model Inversion**. The alternative methods are documented from the current controls and solver mapping.

<a href="images/07-ert-methods.png"><img src="images/07-ert-methods.png" width="701" alt="The three method choices."></a>

*The three method choices.*

**Check** · The active radio choice is visible and agrees with the settings used for the next inversion.

[↑ Contents](#guide-contents)

<a name="topic-ert-mesh"></a>

## Control mesh size and model depth

*ERT 2D → Settings → Forward Modeling. Invert → Depth*

Mesh refinement increases computational cost. Model depth is a modelling choice, not an achieved investigation depth.

1. Number of Mesh Divisions controls cell fineness between electrodes. The worked run uses `2`. Increase it only when geometry and data justify the extra resolution.
2. The forward method, equation solver and boundary-condition fields are read-only because the backend manages them.
3. Set an explicit Depth in the Invert stage when required. Automatic leaves depth selection to the backend.
4. For spacing s and division count d, the maximum parameter cell area is (2s/d)². With `1.5 m` spacing and two divisions, the limit is `2.25` m². Inspect the mesh extent after solving.

> [!WARNING]
> The automatic GUI path does not supply an automatic depth to **Depth Factor**. Set Depth explicitly when the mesh extent matters. A positive value is retained across re-inversions in the current build.

<a href="images/08-ert-mesh.png"><img src="images/08-ert-mesh.png" width="900" alt="Forward-model controls and the read-only backend choices."></a>

*Forward-model controls and the read-only backend choices.*

<a href="images/09-ert-mesh.png"><img src="images/09-ert-mesh.png" width="443" alt="Explicit model depth is available on Invert."></a>

*Explicit model depth is available on Invert.*

**Check** · Check the plotted model extent after the run. Do not infer reliable depth solely from the bottom of the mesh.

[↑ Contents](#guide-contents) · [Compare raw mesh cells with a smooth section](#topic-classic-mesh)

<a name="topic-depth-trials"></a>

## Keep the model domain fixed between trials

*ERT 2D → Settings → Forward Modeling / Invert → Depth*

1. Choose a domain before comparing removal strategies. Leave Depth at zero for backend selection or enter a positive depth in metres. **Apply settings** and check the value again in Invert.
2. In a separate flat-profile check, an `8 m` domain put the bottom at `−8 m`. Re-invert, **Remove &amp; re-invert** and removal by checked electrode preserved that limit. A `12 m` API override moved it to `−12 m`.
3. To check edit order, leave a `4`% noise change pending in Settings and choose Smoothness `50` and **Max iterations** `7` in Invert. Return to Settings. The quick edits should be visible alongside the pending noise value.
4. **Apply settings** and undo once. Verify that the pending edit reverses and that the earlier quick edits remain. Compare trial reports at the same depth and scale.

> [!NOTE]
> These are separate control checks. The worked Line A inversion uses its own settings and terrain.

**Check** · The depth in the trial and report agrees with the displayed domain. The mesh bottom alone says nothing about resolution.

[↑ Contents](#guide-contents)

<a name="topic-ert-stopping"></a>

## Set errors and stopping criteria

*ERT 2D → Settings → Resistivity Inversion*

Choose uncertainty from measurement quality. A low residual is meaningful only in relation to that uncertainty.

1. Number of Iterations sets the iteration budget. Stop at target misfit stops when chi-squared reaches approximately `1` under the chosen error model.
2. **Estimated Noise** is the relative error percentage and therefore affects weighting and stopping. Add error floors includes voltage/instrument contributions. Suppress Noisy Data downweights high-repeat-error readings.
3. Error Reduction stop adds a small-improvement criterion. Extra Warm Restarts launches additional seeded runs and can create seams in the convergence history.
4. The worked run uses `20` maximum iterations, `3`% estimated noise, target stopping on, error floors off and no extra warm restarts.

<a href="images/10-ert-stopping.png"><img src="images/10-ert-stopping.png" width="900" alt="Stopping and weighting controls."></a>

*Stopping and weighting controls.*

**Check** · The fresh ERT run ends at RMS `2.90`% and chi-squared `0.953`, with `18` stored convergence entries.

[↑ Contents](#guide-contents)

<a name="topic-ert-regularization"></a>

## Set the starting model and regularization

*ERT 2D → Settings → Resistivity Inversion*

Keep one baseline run so changes in settings have a clear comparison.

1. Set **Smoothness Factor** to `100` for the reference run. The smooth solver receives λ = `0.05` × `100` = `5`. Record both numbers when comparing with scripts. The damped method scales Damping Factor instead and uses `0.8` decay.
2. Starting Model offers median apparent resistivity, average apparent resistivity or a custom homogeneous value. Custom Start Value is used with the custom choice.
3. Min Resistivity and Max Resistivity bound the inverted model. Horizontal/Vertical Roughness Ratio maps to the backend vertical weighting. The default `0.5` favours horizontally continuous structures.
4. **Blocky model** applies L1 model roughness. **Resolution Factor** controls fading in the publication image. Inspect it separately from the default interactive section. The classic interface has its own coverage switch.

> [!WARNING]
> Sensitivity shading indicates where the data provide weaker constraints. It cannot give a confidence interval for a cell.

<a href="images/11-ert-regularization.png"><img src="images/11-ert-regularization.png" width="900" alt="Model and regularization fields, including choices that affect display or weighting."></a>

*Model and regularization fields, including choices that affect display or weighting.*

**Check** · The example uses a median start, `1-100`,`000` Ω·m model bounds, smoothness `100` and roughness weighting `0.5`.

[↑ Contents](#guide-contents)

<a name="topic-ert-qc-flags"></a>

## Review QC and flag individual readings

*ERT 2D → QC*

Start with the QC count and pseudosection visible.

1. Apply QC rebuilds the working data from the imported survey and current criteria. Read the summary before interpreting the image.
2. Move near a dot to enlarge the closest reading, then click to flag it. Flagged dots are red with a white rim. Click a flagged dot again to clear that flag.
3. Zoom to separate crowded points. Several readings can occupy one plotted location. The visible point does not necessarily represent a unique measurement.
4. Re-apply QC without flagged removes the flagged working readings. `Ctrl+Z` restores the removed readings and their flags. Running inversion with pending flags also removes those readings before solving.

<a href="images/12-ert-qc-flags.png"><img src="images/12-ert-qc-flags.png" width="900" alt="Red outlined points identify the hand-flagged readings."></a>

*Red outlined points identify the hand-flagged readings.*

<a href="images/13-ert-qc-flags.png"><img src="images/13-ert-qc-flags.png" width="456" alt="QC actions and the flagged-data summary."></a>

*QC actions and the flagged-data summary.*

**Check** · Flag three readings, confirm their red marks, then undo the removal. The worked count returns to `1,544`.

[↑ Contents](#guide-contents)

<a name="topic-ert-run"></a>

## Run the ERT inversion

*ERT 2D → Invert → Run inversion*

QC data must be available. Save a baseline project and choose an output destination if you want automatic trial captures.

1. Review Smoothness, **Max iterations** and Depth. The quick fields update the active inversion settings. A positive Depth explicitly sets the model domain depth.
2. Choose **Run inversion** and allow the worker to finish. The run button is disabled while the ERT operation is busy. Expand Log to inspect operation messages and the result summary.
3. On completion, Results opens. Return to Invert to inspect the convergence curve and summary.
4. For this run, all `1,544` working readings were inverted into `2,325` model cells. The final RMS is `2.90`%, with chi-squared `0.953`. These are fresh-run values, not the older saved verification values.

<a href="images/14-ert-run.png"><img src="images/14-ert-run.png" width="900" alt="Convergence for the fresh ERT run."></a>

*Convergence for the fresh ERT run.*

**Check** · A finite result exists, the data count is unchanged, and the status and convergence summary agree.

[↑ Contents](#guide-contents)

<a name="topic-ert-sections"></a>

## Read measured, calculated and inverted views

*ERT 2D → Results → Sections*

The three stacked sections answer different questions.

1. The measured apparent-resistivity pseudosection summarizes the data. The calculated pseudosection shows what the model predicts at the same measurement geometry.
2. The inverted section is the subsurface resistivity model. Its elevation axis represents model coordinates. The pseudosections use a plotting pseudo-depth.
3. Use the apparent-resistivity scale controls to compare measured and calculated patterns. Check both broad structure and localized mismatch.
4. Choose Save view as PNG… to export the views. Sections writes separate measured, calculated and inverted images rather than one inseparable screenshot.

<a href="images/15-ert-sections.png"><img src="images/15-ert-sections.png" width="900" alt="Top: measured data. Middle: calculated response. Bottom: inverted model."></a>

*Top: measured data. Middle: calculated response. Bottom: inverted model.*

**Check** · Measured and calculated patterns broadly correspond. The model is read using its own quantity and elevation axis.

[↑ Contents](#guide-contents)

<a name="topic-ert-inverted"></a>

## Set colour limits and display boundaries

*ERT 2D → Results → Inverted*

A display crop limits what is shown. It does not rerun the inversion.

1. Untick Auto in Resistivity scale to set comparable minimum and maximum values. A log colour scale distributes resistivity over orders of magnitude.
2. Crop edges uses separate left and right angles measured from horizontal. The crop changes the view, PNG and exported blanking polygon.
3. Bottom limit can be an Elevation or a Depth. Here Depth means below the highest surface point. It is not a constant depth beneath every terrain point.
4. Use the separate publication plate for a legible report figure. Gridding interpolates the computed cell values for display. It does not add measured resolution.

<a href="images/16-ert-inverted.png"><img src="images/16-ert-inverted.png" width="900" alt="The interactive section with crop controls."></a>

*The interactive section with crop controls.*

<a href="images/17-ert-inverted.png"><img src="images/17-ert-inverted.png" width="900" alt="Colour scale, edge angles and the bottom-limit convention."></a>

*Colour scale, edge angles and the bottom-limit convention.*

**Check** · The chosen limits, edge angles and bottom convention are stated with the figure. The DAT values and BLN mask remain a pair.

[↑ Contents](#guide-contents)

<a name="topic-ert-misfit-map"></a>

## Locate systematic residual patterns

*ERT 2D → Results → Misfit map*

Inspect where the model disagrees with the data, not just the final RMS.

1. The signed misfit is `100` × (calculated − measured) / measured. Positive and negative zones indicate opposite directions of disagreement.
2. Auto uses a fixed ±`20`% display range in this view. Set a consistent manual range to compare trials without changing the meaning of a colour.
3. Look for coherent zones or electrode-related patterns. A local anomaly can reflect geology, geometry, noise or an inadequate model. The misfit map alone does not decide which.
4. Save the view for the report. After deleting readings without re-inverting, retained readings still show responses from the previous model.

<a href="images/18-ert-misfit-map.png"><img src="images/18-ert-misfit-map.png" width="900" alt="Signed residuals plotted in pseudosection coordinates."></a>

*Signed residuals plotted in pseudosection coordinates.*

**Check** · The displayed range is stated, and interpretation distinguishes residual structure from the resistivity model.

[↑ Contents](#guide-contents)

<a name="topic-ert-scatter"></a>

## Select, remove and restore suspect data

*ERT 2D → Results → Misfit scatter*

Keep the previous model as the reference while reviewing individual readings.

1. Hover near a square to enlarge the nearest datum. Click to flag it. Click a flagged square again to unflag it.
2. Right-drag a rectangle to add flags to several readings. A selection box adds flags. It does not toggle existing flags off.
3. **Delete flagged** (Del) removes the selected readings. Re-invert computes a model for the reduced dataset. The old section remains until that calculation finishes.
4. Use the context menu to delete flagged points or clear flags. `Ctrl+Z` restores a data-removal action. Choose a defensible rejection criterion instead of trimming solely to obtain a lower RMS.

<a href="images/19-ert-scatter.png"><img src="images/19-ert-scatter.png" width="900" alt="Each square represents a reading. The controls below separate deletion from re-inversion."></a>

*Each square represents a reading. The controls below separate deletion from re-inversion.*

**Check** · Check the flag count before deletion and the retained data count before rerunning.

[↑ Contents](#guide-contents)

<a name="topic-ert-removal"></a>

## Use residual thresholds and electrode ranking

*ERT 2D → Results → Data removal*

Threshold and electrode tools use the current model response and the working dataset.

1. Move the vertical threshold marker or change the percentage field. The count tells you how many readings exceed the absolute-misfit limit.
2. **Remove &amp; re-invert** drops the selected outliers and any hand-flagged readings, then starts the next trial.
3. The electrode table ranks the worst `15` electrodes by mean absolute misfit. Check the intended rows and choose Remove checked &amp; re-invert. Those readings and pending flags are removed together.
4. If the app requests re-invert first, the response no longer matches the required operation. Recompute before making another model-based removal decision.

> [!NOTE]
> After deleting readings, GeoInv matches surviving quadrupoles to the fitted response by electrode identities. New, unfitted readings require a fresh inversion. To reverse a successful removal trial, undo the result, trial start and removal in sequence.

<a href="images/20-ert-removal.png"><img src="images/20-ert-removal.png" width="900" alt="Histogram threshold and electrode ranking are complementary review tools."></a>

*Histogram threshold and electrode ranking are complementary review tools.*

**Check** · The next trial has a documented rejection rule and retained count. Compare coverage as well as RMS.

[↑ Contents](#guide-contents) · [Select, remove and restore suspect data](#topic-ert-scatter) · [Keep the model domain fixed between trials](#topic-depth-trials)

<a name="topic-ert-convergence"></a>

## Read convergence without overclaiming quality

*ERT 2D → Results → Convergence*

A small fitting error does not uniquely identify the true subsurface.

1. Read chi-squared against iteration. Its meaning depends on the error model, so changing **Estimated Noise** changes the reference for convergence.
2. The RMS progression line compares trials. A trial with fewer retained readings is not a controlled comparison unless that removal is explained.
3. Warm restarts, if used, can introduce seams. Preserve the settings and trial history with the exported figures.
4. Treat the `5`% RMS target in the ERT interface as a prompt to review the result. Judge the spatial residuals, resistivity range, geometry and sensitivity before accepting the model.

<a href="images/21-ert-convergence.png"><img src="images/21-ert-convergence.png" width="900" alt="Fresh ERT convergence reaches chi-squared approximately 0.95."></a>

*Fresh ERT convergence reaches chi-squared approximately 0.95.*

**Check** · The final values agree across the result summary and report. Changes in count or error weighting are disclosed.

[↑ Contents](#guide-contents)

<a name="topic-contact-resistance"></a>

## Inspect electrode contact resistance

*ERT 2D → Edit → View contact resistance*

A matching AGI .crs file is required.

1. Choose By electrode address to inspect the electrode-based contact-resistance summary.
2. Choose By data line number to inspect the recorded sequence. Read the axes carefully: these are different aggregations of the contact file.
3. The app first looks for a .crs beside the active `.stg` with the same stem. Otherwise select a file when prompted.
4. Use Save PNG… in the chart dialog. A high-contact-resistance reading is an acquisition/QC clue. It is not the inverted ground resistivity.

<a href="images/22-contact-resistance.png"><img src="images/22-contact-resistance.png" width="900" alt="Contact resistance by electrode address."></a>

*Contact resistance by electrode address.*

<a href="images/23-contact-resistance.png"><img src="images/23-contact-resistance.png" width="900" alt="The same contact file by record number."></a>

*The same contact file by record number.*

**Check** · The chart source is the intended Line_A.crs and the vertical unit is Ohm.

[↑ Contents](#guide-contents)

<a name="topic-raw-diagnostics"></a>

## Review repeat error, current and voltage

*ERT 2D → Edit → Debug surface raw data*

These charts inspect the raw survey quantities.

1. Repeat error scatter plot displays instrument repeat error in percent. Injected current scatter plot displays current in mA.
2. Measured voltage scatter plot displays absolute voltage in mV on a logarithmic colour distribution. Compare low-voltage zones with unstable data before choosing removal criteria.
3. Set colour limits in the units printed on the chart. Logarithmic display does not mean that you should type logarithms into the limit fields.
4. Use Save PNG… in each dialog to keep the QC evidence with the line report.

<a href="images/24-raw-diagnostics.png"><img src="images/24-raw-diagnostics.png" width="900" alt="Repeat error highlights unstable repeated measurements."></a>

*Repeat error highlights unstable repeated measurements.*

<a href="images/25-raw-diagnostics.png"><img src="images/25-raw-diagnostics.png" width="900" alt="Voltage helps identify weak signal levels."></a>

*Voltage helps identify weak signal levels.*

**Check** · Read each colourbar’s quantity and unit. A colour in one diagnostic does not mean the same value in another.

[↑ Contents](#guide-contents)

<a name="topic-geometry-diagnostics"></a>

## Check geometric factors and acquisition pairs

*ERT 2D → Edit → Debug surface raw data*

Use these views when an apparent-resistivity pattern may be related to acquisition geometry.

1. Geometric factor scatter plot shows the magnitude of the geometric factor in metres with a log colour distribution.
2. Tx-Rx AppRes scatter plot shows apparent resistivity in transmitter/receiver channel space. Its axes are pair IDs rather than distance and pseudo-depth.
3. Inspect repeated bands, extreme values or acquisition-group patterns before attributing them to geology.
4. Save the relevant chart and retain its axes. Cropping away the labels can make a channel-space plot look like a spatial section.

<a href="images/26-geometry-diagnostics.png"><img src="images/26-geometry-diagnostics.png" width="900" alt="Geometric-factor magnitude in spatial plotting coordinates."></a>

*Geometric-factor magnitude in spatial plotting coordinates.*

<a href="images/27-geometry-diagnostics.png"><img src="images/27-geometry-diagnostics.png" width="900" alt="Tx-Rx apparent resistivity uses channel IDs."></a>

*Tx-Rx apparent resistivity uses channel IDs.*

**Check** · The Tx-Rx view is identified as a data-channel diagnostic and is not interpreted as a subsurface image.

[↑ Contents](#guide-contents)

<a name="topic-classic-mesh"></a>

## Compare raw mesh cells with a smooth section

*geoinv gui --classic → Results → Inverted Section*

This separate API test used the `171` synthetic electrical readings from the joint example. The ERT-only run returned `320` cells in four iterations. Both pictures use that result.

1. In the optional five-tab interface, follow Import, QC and Invert with an STG file. Open Results. The other tabs here include Sections, Misfit Pseudosection, Misfit Scatter and Data Removal.
2. Turn on **Show inversion mesh (raw cells)**. The triangles show where cell size increases with depth. Toggle **Shade poorly-constrained areas** to see how the coverage display affects the margins.
3. Clear the mesh checkbox. The smooth view interpolates the same model and uses `16` logarithmic intervals between its 1st and 99th percentiles. The coverage option fades the low-sensitivity tail using **Resolution Factor**.
4. Compare the central resistive region by position. The two views use different color limits. The raw axis increases downward despite its Elevation label. The smooth axis shows negative elevations below zero.

<a href="images/28-classic-mesh.png"><img src="images/28-classic-mesh.png" width="900" alt="Raw cells with coverage shading. Read the vertical ticks downward from zero in this flat example."></a>

*Raw cells with coverage shading. Read the vertical ticks downward from zero in this flat example.*

<a href="images/29-classic-mesh.png"><img src="images/29-classic-mesh.png" width="900" alt="Smooth view with coverage shading. Check the negative elevation ticks and the sparse colorbar labels."></a>

*Smooth view with coverage shading. Check the negative elevation ticks and the sparse colorbar labels.*

**Check** · Both displays show the same trial, `2.40`% RMS and χ² of `0.61`. Changing the display leaves the fitted model intact.

[↑ Contents](#guide-contents) · [Set the starting model and regularization](#topic-ert-regularization) · [Register genuinely co-located surveys](../joint/README.md#topic-joint-registration)

<a name="topic-ert-export"></a>

## Export a usable ERT result

*ERT 2D → Export*

A completed inversion is required. Choose a clear basename, such as Line_A.

1. Choose a Folder and Basename, then Export .dat + .bln + PNG. Keep the resulting files together.
2. DAT holds x, elevation and resistivity. BLN describes the blanking boundary. A display crop is represented by the boundary. Do not assume every DAT row is already removed outside that crop.
3. For a specific diagnostic, use Save view as PNG… in Results. The publication section and interactive section use different renderers. Inspect both the colourbar and mask.
4. The checked export contains `2,325` finite rows with three columns and a closed BLN boundary. Placement in Surfer or Geopy was not tested with this export.

> [!TIP]
> Choose **Build PowerPoint report** after the trial. The example produced `14` slides. Check the settings, units, axes and figures individually. A failed render can leave a slide missing. A saved GINV project needs its original files and a new calculation to restore the model.

> [!WARNING]
> Logarithmic colourbar labels can be sparse on the native publication PNG. Check that the limits and units remain legible before delivery.

<a href="images/30-ert-export.png"><img src="images/30-ert-export.png" width="900" alt="Select an output folder and basename. The current model is ready to export."></a>

*Select an output folder and basename. The current model is ready to export.*

**Check** · Check units, column order, row count and the blanking outline before using the result downstream.

[↑ Contents](#guide-contents) · [Build a report with the processing context](../refraction/README.md#topic-reports) · [Keep units and file roles explicit](../joint/README.md#topic-file-formats)

<a name="topic-saved-ert-gallery"></a>

## Compare four archived ERT sections

*Saved-output gallery → Lines A-D*

These are previously generated exports, separate from the fresh Line A calculation.

1. Use this gallery to see how four profiles can be presented with one resistivity colour scale. Every line keeps its own geometry and elevation axis.
2. The four archived RMS values are `8.30`%, `3.95`%, `4.15`% and `3.45`% in line order A to D. Keep these values with the archived figures.
3. The worked Line A example reached `2.90`% RMS with the documented settings. It is a separate calculation. Retain both results with their respective settings and input histories.
4. A lower RMS across different runs is not a controlled accuracy comparison. Changes in geometry handling, settings or data selection must be accounted for.

<a href="images/31-saved-ert-gallery.png"><img src="images/31-saved-ert-gallery.png" width="900" alt="Saved Lines A-D, redrawn from their supplied XYZ exports on a common logarithmic scale."></a>

*Saved Lines A-D, redrawn from their supplied XYZ exports on a common logarithmic scale.*

**Check** · Every figure identifies whether it is an archived output or a fresh calculation.

[↑ Contents](#guide-contents)

<a name="topic-scientific-figures"></a>

## Prepare a figure that can be read independently

*Results → Save view as PNG…. Export → DAT + BLN*

Use native views for explaining controls and numerical exports for independently labelled publication figures.

1. Retain axes, units, colourbar, mask and a descriptive caption. Record any vertical exaggeration or unequal axis scaling. A full-screen view is not necessarily true aspect ratio.
2. Use a common scale for comparisons. Interpolation gives a continuous display between model values. It does not create additional information.
3. The plates in this guide use linear interpolation of exported values, logarithmic interpolation for resistivity, and the exported outline. They are separate figure renders, not altered screenshots of the application.
4. State that coverage and sensitivity limit interpretation. The complete outlined model can extend beyond well-constrained material.

<a href="images/32-scientific-figures.png"><img src="images/32-scientific-figures.png" width="900" alt="Fresh ERT model rendered from the exported XYZ values and BLN boundary."></a>

*Fresh ERT model rendered from the exported XYZ values and BLN boundary.*

<a href="images/33-scientific-figures.png"><img src="images/33-scientific-figures.png" width="900" alt="Fresh refraction model rendered from its exported values and boundary."></a>

*Fresh refraction model rendered from its exported values and boundary.*

**Check** · A reader can identify the method, quantity, units, producing run and display limits without opening the app.

[↑ Contents](#guide-contents) · [Register genuinely co-located surveys](../joint/README.md#topic-joint-registration)

---

### pyGIMLi reference

GeoInv uses pyGIMLi’s `ERTManager` to invert apparent resistivity measurements and compute the model response.

Rücker, C., Günther, T., & Wagner, F. M. (2017). pyGIMLi: An open-source library for modelling and inversion in geophysics. *Computers & Geosciences, 109*, 106–123. [https://doi.org/10.1016/j.cageo.2017.07.011](https://doi.org/10.1016/j.cageo.2017.07.011)

[← 01 · Seismic refraction and velocity models](../refraction/README.md) · [All guides](../README.md) · [03 · Joint inversion for porosity →](../joint/README.md)
