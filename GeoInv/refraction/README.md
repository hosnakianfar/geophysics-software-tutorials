# 01 · Seismic refraction and velocity models

[Download PDF (27 pages)](pdf/GeoInv_01_Refraction.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Pick first breaks on SEG-2 gathers or start with a VS file. Compare automatic and manual picks, trace rays through the velocity model and test a layered interpretation.

Use a configured GeoInv environment. The field illustrations use neutral line names. The original recordings and pick files remain external.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="Velocity section beneath three merged lines. The terrain rises to the right above two broad higher-velocity regions."></a>

*The combined profile fits 952 arrival times to 1.25 ms RMS. The section uses the exported velocity model.*

<a name="guide-contents"></a>

## Contents

**The workbench**

- [Find every part of the interface](#topic-navigation)
- [Launch the current interface](#topic-launch)
- [Save a project and reopen it safely](#topic-projects)
- [Experiment, undo and adjust the workspace](#topic-undo-themes)

**Geometry and first breaks**

- [Load waveform records and existing picks](#topic-srt-records)
- [Append lines into a common profile](#topic-srt-merge)
- [Start from picked arrivals without waveforms](#topic-srt-picks-only)
- [Set pick uncertainty and tomography bounds](#topic-srt-errors-model)
- [Tune the automatic-pick windows](#topic-srt-autopick-settings)
- [Pick and revise a first arrival](#topic-manual-picking)
- [Make the gather easy to read](#topic-picking-display)
- [Use correlation, hints and a velocity ruler](#topic-correlation-hints)
- [Keep Manual and Auto picks separate](#topic-auto-pick-sets)
- [Use the opposite-strike S-wave overlay](#topic-s-wave)

**Branches, inversion and interpretation**

- [Assign branches on the travel-time curves](#topic-layer-assignment)
- [Declutter a long travel-time plot](#topic-shot-filtering)
- [Return from model mismatch to a waveform](#topic-calculated-picks)
- [Run tomography and time-terms](#topic-srt-run)
- [Read the velocity model and ray coverage](#topic-srt-tomogram)
- [Inspect the time-terms model critically](#topic-time-terms)
- [Build a simplified layered section](#topic-layered-model)
- [Compare independently inverted pick sets](#topic-compare-picksets)

**Delivery**

- [Export velocity, boundaries and picks](#topic-srt-export)
- [Build a report with the processing context](#topic-reports)
- [Finish with a reproducible delivery](#topic-deliverable-check)

<a name="topic-navigation"></a>

## Find every part of the interface

*Top-right tool selector → stage ribbon*

The default interface contains three workbenches and `18` top-level stages.

1. A: use the top-right selector to choose **ERT 2D**, **Refraction 2D** or **Joint 2D**. Each has its own stages and settings. Joint imports share the ERT and refraction states.
2. B: follow the numbered ribbon. The accent frame marks the active stage. Green marks an available completed artifact. Muted stages still open so you can inspect prerequisites.
3. C: use the stage-specific controls beside or above the canvas. ERT Results and Joint Results add a second row of view tabs. Refraction Results uses a Model selector.
4. D: read the status line for counts, operation messages and fit. A coloured stage is a workflow cue, not a scientific acceptance test.

<a href="images/02-navigation.png"><img src="images/02-navigation.png" width="900" alt="A selects a tool. B selects a stage. C changes inputs. D reports the current state."></a>

*A selects a tool. B selects a stage. C changes inputs. D reports the current state.*

**Check** · Switch through all three tools and count `6` ERT, `7` refraction and `5` joint stages.

[↑ Contents](#guide-contents) · [Load waveform records and existing picks](#topic-srt-records) · [Import Line A and inspect its geometry](../ert/README.md#topic-ert-import) · [Register genuinely co-located surveys](../joint/README.md#topic-joint-registration)

<a name="topic-launch"></a>

## Launch the current interface

*geoinv gui*

Use an environment with the application and its scientific dependencies already installed.

1. In the configured environment, run `geoinv gui`. The Windows launcher opens the same stage-based interface.
2. Run `geoinv info` to identify the backend versions. The package identifies itself as `0.1.0`. The field illustrations come from the `10` December tutorial. This edition also covers changes reviewed on `13` December `2026`.
3. Use the environment provided with the application. pyGIMLi supplies numerical inversion tools, ObsPy supports `SEG-2` input, and PySide6, pyqtgraph and Matplotlib provide the interface and plots.
4. For a separate ERT display test, `geoinv gui --classic` opens the five-tab interface. Use the default command for refraction and joint inversion.

> [!WARNING]
> The examples use an installed environment. The classic ERT comparison covers the Results display. A fresh installation and the full classic workflow were outside this test.

<a href="images/03-launch.png"><img src="images/03-launch.png" width="900" alt="The current interface opens on ERT Settings."></a>

*The current interface opens on ERT Settings.*

**Check** · The tool selector offers **ERT 2D**, **Refraction 2D** and **Joint 2D**.

[↑ Contents](#guide-contents)

<a name="topic-projects"></a>

## Save a project and reopen it safely

*File → Save Project… / Open Project…*

Keep the input files and terrain available. A project is a reproducibility record, not a self-contained result archive.

1. Save a `.ginv` file before changing datasets or closing a session. It records tool sections, settings, input references, pick sets and selected view state.
2. Reopen the file and check the active tool, terrain, shot and pick counts. Waveform projects still need their `SEG-2` files. ERT projects need their `.stg` and terrain references.
3. Run the inversions again to restore computed models. Export your final DAT/BLN, picks, figures and report before closing. Model arrays are not embedded in the project.
4. For repeated shots at the same source position, compare per-set counts after reopening. In this example, `310` automatic picks became `299` because some shots share source/receiver coordinates. Preserve the original inputs and a separate pick export.

> [!WARNING]
> A saved project can reopen with different pick counts. Compare the exported times as well as the source and receiver positions before continuing an interpretation.

<a href="images/04-projects.png"><img src="images/04-projects.png" width="194" alt="Project commands are in File."></a>

*Project commands are in File.*

<a href="images/05-projects.png"><img src="images/05-projects.png" width="900" alt="Reopened inputs are available for review. Recompute results before model export."></a>

*Reopened inputs are available for review. Recompute results before model export.*

**Check** · The one-line example reopened with `300` Manual picks, `299` Auto picks and a six-iteration setting. The computed result was absent.

[↑ Contents](#guide-contents) · [Keep units and file roles explicit](../joint/README.md#topic-file-formats)

<a name="topic-undo-themes"></a>

## Experiment, undo and adjust the workspace

*Edit → Undo / Redo. View → theme*

**Undo** applies to the active workbench. Pure display choices do not necessarily enter the undo history.

1. Use `Ctrl+Z` to undo the named action in Edit. **Redo** with `Ctrl+Y` or Ctrl+Shift+Z. Confirm the menu label before undoing a large edit.
2. Pick edits, layer assignment, many settings and ERT data removal have undo support. The worked check removed three ERT readings and restored all three together with their flags.
3. Shot visibility, pick-set visibility and the picking dock are view state. Hiding a shot declutters a plot. It does not remove that shot from inversion.
4. Choose Light, Gray or Dark in View. Pan and zoom in the plotting area. Keep the same limits and colour scale when comparing models.

<a href="images/06-undo-themes.png"><img src="images/06-undo-themes.png" width="315" alt="Edit names the next undo and redo action."></a>

*Edit names the next undo and redo action.*

<a href="images/07-undo-themes.png"><img src="images/07-undo-themes.png" width="900" alt="Dark theme retains the same picking tools and data."></a>

*Dark theme retains the same picking tools and data.*

**Check** · After undoing a pick edit, its stored time returns. After undoing the ERT removal, the count returns from `1,541` to `1,544`.

[↑ Contents](#guide-contents)

<a name="topic-srt-records"></a>

## Load waveform records and existing picks

*Refraction 2D → Import*

Select **Refraction 2D** at the top right. For the fastest route to the combined result, use the picks-only procedure with an existing VS profile and its matching terrain.

The one-line example contains `12` `SEG-2` records and `48` receiver positions.

1. Choose **Add SEG-2 shot files**… to load records. The reader uses trace headers for receiver positions, source position, sampling interval and delay.
2. The button appends new records and skips files already present. Add pick file(s) (`.vs`)… attaches existing picks by position. Select Manual first so imported picks go into the intended set.
3. Terrain file (optional)… adds topography. Double-click a record in the list to jump to that record in Picking.
4. Remove selected removes chosen records. Clear all removes the loaded survey. Check the record count and geometry after any change.

<a href="images/08-srt-records.png"><img src="images/08-srt-records.png" width="900" alt="The Import stage lists records and plots source/receiver geometry. This overview shows the merged three-line case."></a>

*The Import stage lists records and plots source/receiver geometry. This overview shows the merged three-line case.*

**Check** · The worked Line A contains `300` imported Manual picks on the records matched by `11` pick files. The waveform survey contains `12` records.

[↑ Contents](#guide-contents) · [Start from picked arrivals without waveforms](#topic-srt-picks-only)

<a name="topic-srt-merge"></a>

## Append lines into a common profile

*Refraction 2D → Import → Append line at offset…*

The lines must be collinear and their local origins and directions must be known.

1. Load Line A, then append Line B with its offset from the profile origin. Append Line C with its own offset. Each offset is added to that line’s existing header coordinates.
2. The illustrated merge uses `+0 m`, `+100 m` and `+200 m`. It creates `34` waveform records spanning receiver positions `0-294 m`.
3. Review warnings about overlap or duplicate source positions. The combined pick file contains `33` source positions and `952` picks, so the record and unique-source counts are not identical.
4. Save the merged project. Its line groups and offsets are retained, while the original waveform files remain external dependencies.

<a href="images/09-srt-merge.png"><img src="images/09-srt-merge.png" width="900" alt="Aliased Line A, Line B and Line C records after the offset merge."></a>

*Aliased Line A, Line B and Line C records after the offset merge.*

**Check** · The imported profile has the expected line groups and global positions. `952` reference picks match the merged waveform geometry.

[↑ Contents](#guide-contents)

<a name="topic-srt-picks-only"></a>

## Start from picked arrivals without waveforms

*Refraction 2D → Import → Open picks only (.vs)…*

Use this route when the travel-time picks are available but the original records are not.

1. Open the combined Line_ABC.vs file, then apply the matching terrain. The example has `952` picks, `33` unique source positions and `144` receiver positions.
2. Inspect the geometry and go to Layers to review the travel-time curves and assignments.
3. Picking displays the existing markers without waveform amplitudes and states that records are absent. Review and edit these picks on Layers. Correlation and STA/LTA need actual recorded traces.
4. Tomography, time-terms and model/pick exports remain available from the pick geometry. A picks-only result does not establish that the original first breaks were reviewed.

<a href="images/10-srt-picks-only.png"><img src="images/10-srt-picks-only.png" width="900" alt="The combined picked-arrival profile with terrain."></a>

*The combined picked-arrival profile with terrain.*

<a href="images/11-srt-picks-only.png"><img src="images/11-srt-picks-only.png" width="900" alt="The waveform stage explains the limitation of picks-only mode."></a>

*The waveform stage explains the limitation of picks-only mode.*

**Check** · The import counts match the file and Picking clearly states that waveform records are absent.

[↑ Contents](#guide-contents)

<a name="topic-srt-errors-model"></a>

## Set pick uncertainty and tomography bounds

*Refraction 2D → Settings*

Use milliseconds for the absolute pick error and a fraction for the relative error.

1. The uncertainty for each travel time t is the larger of Absolute floor and Relative fraction × t. At `1.0` ms and `0.02`, a `25` ms arrival gets `1.0` ms and a `100` ms arrival gets `2.0` ms.
2. The tomography controls include **Max iterations**, Smoothness, V/H roughness, a gradient start, top/bottom starting velocities and minimum/maximum velocity bounds.
3. The merged run uses `10` iterations, smoothness `100`, roughness `0.5`, a `300-3`,`000 m/s` gradient and bounds of `100-4`,`500 m/s`.
4. These controls commit when edited. Automatic depth and cell-size heuristics are not exposed in this settings page. Advanced scripts can provide explicit values.

> [!WARNING]
> The tomography conversion uses these global settings. Individual pick uncertainties stored during picking do not propagate through this conversion. Check the effective errors before interpreting chi-squared.

<a href="images/12-srt-errors-model.png"><img src="images/12-srt-errors-model.png" width="651" alt="Pick-error and tomography controls used for the merged-profile run."></a>

*Pick-error and tomography controls used for the merged-profile run.*

**Check** · The units and bounds are appropriate for the selected wave type and the uncertainty is credible for the records.

[↑ Contents](#guide-contents) · [State the petrophysical assumptions](../joint/README.md#topic-joint-settings)

<a name="topic-srt-autopick-settings"></a>

## Tune the automatic-pick windows

*Refraction 2D → Settings → Auto-pick (STA/LTA)*

Automatic picks are suggestions that must be reviewed.

1. Short window measures rapid signal changes. Long window estimates the background level. The defaults are `4` ms and `50` ms.
2. Fastest arrival defines an early-time mute from offset divided by velocity. Keep it above the fastest plausible first arrival. The default is `6,000 m/s`.
3. If noise triggers too early, review the waveform, filtering and window lengths together. A more restrictive mute can also erase genuine arrivals.
4. Time-terms Regularization is a separate control, default `0.1`. It does not tune the STA/LTA trigger.

<a href="images/13-srt-autopick-settings.png"><img src="images/13-srt-autopick-settings.png" width="613" alt="Automatic-picking and time-terms settings are separate groups."></a>

*Automatic-picking and time-terms settings are separate groups.*

**Check** · Run **Auto-pick** shot on a representative record and inspect the picks before applying the settings to every record.

[↑ Contents](#guide-contents)

<a name="topic-manual-picking"></a>

## Pick and revise a first arrival

*Refraction 2D → Picking → Manual / Manual pick*

Choose a waveform record and inspect its source position.

1. Time runs horizontally and receiver distance vertically. Choose Manual in **Pick set** and **Manual pick** in Mode, then click a trace at the first break.
2. `Ctrl+click` removes a pick. The right-click menu can delete the selected trace’s pick or clear all picks on the current shot.
3. Use Prev shot and Next shot to step through records. A click edits the active set. In Both display mode the status line still names the editing target.
4. Save shot picks… writes only that record’s picks. Export → Picks (`.vs`)… writes the whole active line. **Undo** a mistaken pick before moving on.

<a href="images/14-manual-picking.png"><img src="images/14-manual-picking.png" width="900" alt="The manual picking workspace: source star, waveform traces and first-arrival markers."></a>

*The manual picking workspace: source star, waveform traces and first-arrival markers.*

<a href="images/15-manual-picking.png"><img src="images/15-manual-picking.png" width="900" alt="The top row makes the active pick set and click mode explicit."></a>

*The top row makes the active pick set and click mode explicit.*

**Check** · The worked edit/undo check restored the original pick rows exactly. The illustrated record has `38` Manual picks.

[↑ Contents](#guide-contents) · [Return from model mismatch to a waveform](#topic-calculated-picks)

<a name="topic-picking-display"></a>

## Make the gather easy to read

*Refraction 2D → Picking → Display / Controls*

Display choices change the view used for review. They are not a substitute for editing bad picks.

1. Gain offers Trace normalize, AGC and Raw. Low cut and High cut set the review filter in Hz. Zero turns the corresponding cut off.
2. Window sets the starting time view. It does not truncate the record: pan or zoom to inspect later arrivals beyond that initial window.
3. Collapse groups in the left dock to reduce clutter. Controls unpins the dock so the gather uses the full width. Choose it again to restore the controls.
4. The dock layout is saved with the project. Check the full record when an apparent first arrival lies outside the initial view.

<a href="images/16-picking-display.png"><img src="images/16-picking-display.png" width="368" alt="Display controls for gain, filtering and the initial time window."></a>

*Display controls for gain, filtering and the initial time window.*

<a href="images/17-picking-display.png"><img src="images/17-picking-display.png" width="900" alt="Unpinning the dock expands the gather while leaving the top-row edit mode visible."></a>

*Unpinning the dock expands the gather while leaving the top-row edit mode visible.*

**Check** · After changing the view, the stored pick count and times remain unchanged unless you explicitly edit them.

[↑ Contents](#guide-contents)

<a name="topic-correlation-hints"></a>

## Use correlation, hints and a velocity ruler

*Refraction 2D → Picking → Mode / Picking tools / Pick hints*

Start with a clear reference arrival rather than a noisy or atypical trace.

1. Choose **Correlation pick** and click one representative first break. The algorithm propagates picks across the gather and may leave gaps where coherence is poor.
2. Review every propagated segment. In the worked check, the reference operation picked `32` traces. **Undo** restored the original Manual set.
3. Enable **Pick hints** and hover a trace. Dashed lines show picks from nearby receivers. The before/after colour controls distinguish the two directions.
4. **Velocity line** uses two clicked points to estimate apparent velocity from distance/time. It is a geometric ruler, not the inverted layer velocity.

<a href="images/18-correlation-hints.png"><img src="images/18-correlation-hints.png" width="378" alt="The expanded dock provides picking actions, a velocity ruler and neighbour-pick hints."></a>

*The expanded dock provides picking actions, a velocity ruler and neighbour-pick hints.*

**Check** · Propagated picks follow a plausible moveout trend and do not drift onto later wave trains.

[↑ Contents](#guide-contents)

<a name="topic-auto-pick-sets"></a>

## Keep Manual and Auto picks separate

*Refraction 2D → Picking → Auto-pick*

The Auto set provides a second interpretation of the same records.

1. **Auto-pick** shot processes the current record. **Auto-pick** all processes every record. Suggestions always go into Auto and fill only traces without an existing Auto pick.
2. Choose Both to compare Auto and Manual on the gather. Use the colour swatches to keep the sets distinguishable. Both changes visibility. It does not merge the sets.
3. Clear auto-picks offers This shot or All shots and does not clear Manual. Clear shot picks acts on the active set, so read the editing target first.
4. The one-line example contains `300` Manual picks and `310` Auto suggestions before reopening. Review weak or missing arrivals, then compare the independently inverted models.

<a href="images/19-auto-pick-sets.png"><img src="images/19-auto-pick-sets.png" width="900" alt="The same record with both pick interpretations visible."></a>

*The same record with both pick interpretations visible.*

**Check** · The Manual set is unchanged by automatic picking. Each set has its own count and later result.

[↑ Contents](#guide-contents)

<a name="topic-s-wave"></a>

## Use the opposite-strike S-wave overlay

*Refraction 2D → Picking → S-wave overlay*

This branch requires paired opposite-strike records at the same source locations.

1. Expand S-wave overlay and enable **Overlay S-wave**. The paired records are drawn together so opposite-polarity energy can be inspected.
2. Choose distinct colours for directions A and B. Review the onset where the paired traces diverge and verify the acquisition polarity convention.
3. Navigation steps by source location, and picks attach to the primary record of a pair. Confirm which record is primary before saving.
4. Set a window and bounds appropriate for shear waves. Only P-wave records were available in the worked field case.

> [!WARNING]
> The controls and pairing route were inspected, but no suitable opposite-strike S-wave fixture was supplied for a full worked calculation.

<a href="images/20-s-wave.png"><img src="images/20-s-wave.png" width="372" alt="The native controls are included here. The illustrated P-wave case is not presented as an S-wave experiment."></a>

*The native controls are included here. The illustrated P-wave case is not presented as an S-wave experiment.*

**Check** · A valid pair has matching geometry and a defensible opposite-polarity onset.

[↑ Contents](#guide-contents)

<a name="topic-layer-assignment"></a>

## Assign branches on the travel-time curves

*Refraction 2D → Layers*

Layer labels are required for the time-terms interpretation. Inspect the curves before assigning a model.

1. Choose Manual, Auto or Both. In single-set mode colour identifies layer. With Both visible, colour identifies pick set and marker shape identifies layer.
2. Auto-assign branches offers an initial segmentation. Review the breaks and choose Layer `1`, `2`, `3` or Unassign as appropriate.
3. With Layer `2` or `3` selected, click the onset of a branch. The assignment propagates from that travel time onward on that source side. Layer `2` also sets earlier picks to Layer `1` while preserving deeper labels.
4. Shift+left-drag selects an exact box. Right-drag scales the axes. Unassign by click clears that record side. Box unassignment affects only boxed picks. **Undo** one assignment if the break was misplaced.

<a href="images/21-layer-assignment.png"><img src="images/21-layer-assignment.png" width="900" alt="Both sets can be reviewed together without merging their layer labels."></a>

*Both sets can be reviewed together without merging their layer labels.*

**Check** · Layer transitions follow defensible slope changes and the assignment affects the intended set and side.

[↑ Contents](#guide-contents)

<a name="topic-shot-filtering"></a>

## Declutter a long travel-time plot

*Refraction 2D → Layers → Shots*

Shot visibility controls the display only.

1. Uncheck sources in the tree or use Show all, Hide all, Invert, Isolate current and Keep every Nth.
2. Shot labels add names at the ends of curves. Pick info enables the hover readout with source, receiver and travel time.
3. Use **Velocity line** to inspect a branch slope. Zoom and pan to avoid assigning a breakpoint while too many curves overlap.
4. Hidden shots remain in inversion and exports. To exclude measurements scientifically, edit the picks or input records rather than hiding their curves.

<a href="images/22-shot-filtering.png"><img src="images/22-shot-filtering.png" width="900" alt="A subset of visible shots makes branch inspection easier."></a>

*A subset of visible shots makes branch inspection easier.*

<a href="images/23-shot-filtering.png"><img src="images/23-shot-filtering.png" width="350" alt="Show, hide, invert and thin the visible shots without changing data inclusion."></a>

*Show, hide, invert and thin the visible shots without changing data inclusion.*

**Check** · The display becomes less crowded while the underlying pick counts remain unchanged.

[↑ Contents](#guide-contents)

<a name="topic-calculated-picks"></a>

## Return from model mismatch to a waveform

*Refraction 2D → Picking → Calculated times. Layers → Zoom to pick*

Calculated-time overlays require a completed model.

1. Enable Calc picks to overlay predicted arrivals. Tomography and time-terms use different marker styles so the source model remains identifiable.
2. Compare prediction and observation on the same trace. A persistent mismatch can arise from a pick, a modelling assumption or limited coverage.
3. On Layers, right-click a point and choose Zoom to pick to return to that record and receiver in Picking. This closes the review-and-revise loop.
4. Revise a pick only when the waveform supports the change, then re-invert the intended set. Do not move picks merely to coincide with a calculated curve.

<a href="images/24-calculated-picks.png"><img src="images/24-calculated-picks.png" width="900" alt="Calculated arrivals provide a model-based review aid on the waveform gather."></a>

*Calculated arrivals provide a model-based review aid on the waveform gather.*

**Check** · The chosen point leads to the correct record and the revised model is compared with the observed arrival.

[↑ Contents](#guide-contents)

<a name="topic-srt-run"></a>

## Run tomography and time-terms

*Refraction 2D → Invert*

At least `10` picks are needed for the tomography workflow. Time-terms also needs meaningful branch labels.

1. Tick Manual and/or Auto to select the sets to invert. Ticking both queues two independent calculations and retains one result per set.
2. **Run tomography** computes the smoothly varying velocity model. **Run time-terms** (layered) computes layer velocities and delay-time interfaces.
3. Inspect RMS in milliseconds and percent, plus chi-squared. The merged-profile tomography uses `952` picks and `2,969` model cells and ends at `1.250` ms RMS, `3.762`% and chi-squared `1.435`.
4. The GUI time-terms path currently uses a three-layer calculation. Changing the Layered display’s layer count is a different operation and does not rerun this solver.

> [!WARNING]
> The GUI and its time-terms API use three layers here. The layer count in the display editor controls a separate approximation.

<a href="images/25-srt-run.png"><img src="images/25-srt-run.png" width="900" alt="The merged-profile run shows the independent tomography and time-terms summaries."></a>

*The merged-profile run shows the independent tomography and time-terms summaries.*

**Check** · The intended set has a result and the displayed counts and units agree with the inputs.

[↑ Contents](#guide-contents) · [Read the velocity model and ray coverage](#topic-srt-tomogram) · [Inspect the time-terms model critically](#topic-time-terms)

<a name="topic-srt-tomogram"></a>

## Read the velocity model and ray coverage

*Refraction 2D → Results → Tomography*

Select the pick set whose result you intend to interpret.

1. Use Velocity scale to compare models with the same bounds. The refraction palette runs from slower warm colours to faster cool colours. Read the colourbar rather than borrowing ERT’s colour meaning.
2. Enable **Rays** to inspect the calculated propagation paths. Select All shots or one source to reduce clutter.
3. Ray distribution shows where paths sample the model. Sparse rays, deep corners and edges need cautious interpretation even when the section is filled with colour.
4. Overlay time-terms interfaces compares an independent layered interpretation with the tomogram. The two methods have different assumptions and need not coincide.

<a href="images/26-srt-tomogram.png"><img src="images/26-srt-tomogram.png" width="900" alt="One source’s rays provide a readable coverage view."></a>

*One source’s rays provide a readable coverage view.*

<a href="images/27-srt-tomogram.png"><img src="images/27-srt-tomogram.png" width="900" alt="Model, scale and interface-overlay controls."></a>

*Model, scale and interface-overlay controls.*

**Check** · The interpreted feature lies in a region sampled by rays and remains plausible under reasonable settings.

[↑ Contents](#guide-contents)

<a name="topic-time-terms"></a>

## Inspect the time-terms model critically

*Refraction 2D → Results → Time-terms*

The time-terms model depends on the assigned travel-time branches.

1. Choose Time-terms in Model. Read the reported layer velocities and fit alongside the interface shape.
2. The worked GUI calculation reports approximately `565`, `641` and `2,239 m/s`, with a `2.79` ms fit. This three-layer run differs from the archived two-layer calculation.
3. Watch for sharp interface excursions and boundaries crossing the ground surface. Such features are not validated geology. They signal an interpretation requiring review.
4. Compare with the tomogram, revisit branch assignments and inspect poorly fitted picks. Keep an unresolved time-terms model out of the final geological conclusion.

> [!WARNING]
> This example demonstrates the workflow and a model-review problem. It is not an accepted stratigraphic interpretation.

<a href="images/28-time-terms.png"><img src="images/28-time-terms.png" width="900" alt="The three-layer GUI result includes interface excursions above the surface. It is shown as a QC example."></a>

*The three-layer GUI result includes interface excursions above the surface. It is shown as a QC example.*

**Check** · The section’s layer count and velocities are stated. Interface excursions are recognized rather than silently accepted.

[↑ Contents](#guide-contents)

<a name="topic-layered-model"></a>

## Build a simplified layered section

*Refraction 2D → Results → Layered*

First compute tomography or time-terms. A layered display is derived from a model.

1. Choose Layered. In the side panel, choose Tomogram or Time-terms as the source and set the number of layers.
2. Double-click layer velocities to edit them. They must increase with depth. Reset to model suggests velocities from the tomogram again.
3. From Tomogram, layer boundaries follow where the model first reaches each threshold velocity. From Time-terms, the solved interfaces are reused and the assigned velocities recolour them.
4. Treat threshold-derived boundaries as an interpretation. Export → Layered model writes the section and a separate layer-boundary file.

> [!WARNING]
> The layered display was exercised. Independent readback in a receiving modelling application was not performed.

<a href="images/29-layered-model.png"><img src="images/29-layered-model.png" width="900" alt="The Layered panel controls the source and increasing velocity thresholds."></a>

*The Layered panel controls the source and increasing velocity thresholds.*

<a href="images/30-layered-model.png"><img src="images/30-layered-model.png" width="357" alt="The editable layer controls."></a>

*The editable layer controls.*

**Check** · The source, layer count and assigned velocities are documented, and the simplified geometry is compared with the original model.

[↑ Contents](#guide-contents)

<a name="topic-compare-picksets"></a>

## Compare independently inverted pick sets

*Refraction 2D → Results → Compare both sets*

Both pick sets need results for a meaningful comparison.

1. Choose **Compare both sets** to stack the models with linked axes and one colour scale.
2. The one-line demonstration used a six-iteration budget for each set. Manual used `300` picks and reached `1.32` ms RMS. Auto used `310` suggestions and reached `4.95` ms.
3. These numbers assess different pick datasets. A smaller RMS alone does not prove the more accurate subsurface, but the differences identify where to return to the waveforms.
4. Inspect both local structure and individual pick mismatches before accepting automatic suggestions. Keep the chosen result set explicit during export.

<a href="images/31-compare-picksets.png"><img src="images/31-compare-picksets.png" width="900" alt="Separate Manual and Auto models of Line A. Neither set was merged into the other."></a>

*Separate Manual and Auto models of Line A. Neither set was merged into the other.*

**Check** · The shared scale is identical, the two source sets are named, and their counts and fits are reported separately.

[↑ Contents](#guide-contents)

<a name="topic-srt-export"></a>

## Export velocity, boundaries and picks

*Refraction 2D → Export*

Select the intended result/pick set before exporting.

1. Velocity model (.dat + .bln)… writes the tomographic velocity section and its outline. The fresh merged example contains `2,969` finite XYZ rows.
2. Layered model (.dat + .bln)… writes the simplified model. The companion `_layers.dat` records its boundaries.
3. Picks (`.vs`)… uses the Pickwin/Plotrefa convention with milliseconds. Picks (`.sgt`)… writes a pyGIMLi travel-time container in seconds.
4. Set Output folder and Basename for automatic trial captures and reports. Keep data exports, masks and labelled figures together.

> [!WARNING]
> DAT/BLN, VS and SGT content was checked. Import and styling inside Surfer, Geopy or Pickwin were not exercised.

<a href="images/32-srt-export.png"><img src="images/32-srt-export.png" width="900" alt="The Export stage separates model delivery from pick-file delivery."></a>

*The Export stage separates model delivery from pick-file delivery.*

**Check** · Independent readback recovered `300` picks from both the one-line VS and SGT exports. The SGT times were positive.

[↑ Contents](#guide-contents) · [Keep units and file roles explicit](../joint/README.md#topic-file-formats)

<a name="topic-reports"></a>

## Build a report with the processing context

*Each workbench → Export → Build PowerPoint report…*

Set an output folder and a stable basename before collecting trial figures.

1. Once an output folder is configured, successful inversion results can be captured as trial PNGs. Auto-export additionally writes the numerical DAT/BLN files.
2. **Build PowerPoint report**… assembles settings and the available trial figures for the active workbench. The worked ERT, refraction and joint reports contained `14`, `10` and `13` slides respectively.
3. Inspect the generated deck. The report builder can skip a figure when its renderer fails, so a success message alone does not prove that every expected view is present.
4. Before public sharing, review the title, source-path subtitle, metadata, figures and colourbars. Generated reports may contain input paths. The reader edition here uses only selected anonymized images.

> [!WARNING]
> Report contents were checked as files. PowerPoint slideshow playback and printing were not validated.

<a href="images/33-reports.png"><img src="images/33-reports.png" width="449" alt="The Export stage provides output configuration, automatic export and the report command."></a>

*The Export stage provides output configuration, automatic export and the report command.*

<a href="images/34-reports.png"><img src="images/34-reports.png" width="900" alt="Refraction offers the same reporting flow alongside its specialised exports."></a>

*Refraction offers the same reporting flow alongside its specialised exports.*

**Check** · The report contains the intended settings, trial, units and all figures needed to support the interpretation.

[↑ Contents](#guide-contents)

<a name="topic-deliverable-check"></a>

## Finish with a reproducible delivery

*Project + numerical exports + figures + report*

Choose one accepted interpretation and retain the evidence needed to reproduce it.

1. Save the project, preserve input dependencies and independently check pick counts after reopening. Record which set, settings and trial produced the delivered model.
2. Export the numerical property and its boundary, relevant pick files, readable figures and the report. Check masks, units and finite values.
3. Inspect the final images at reading size. State unresolved interface behaviour, poor coverage or coupling assumptions beside the affected result.
4. Reopen each numerical export. For the combined refraction profile, check that all `2,969` XYZ rows contain finite values and that the outline closes. Compare several travel times before and after converting seconds to milliseconds.

<a href="images/35-deliverable-check.png"><img src="images/35-deliverable-check.png" width="900" alt="Closing worked result: 952 picked arrivals produce the illustrated velocity model. The boundaries and coverage still require interpretation."></a>

*Closing worked result: 952 picked arrivals produce the illustrated velocity model. The boundaries and coverage still require interpretation.*

**Check** · A colleague can trace the velocity section to the chosen arrival set, bounds, terrain, ray coverage and saved numerical output.

[↑ Contents](#guide-contents) · [Import Line A and inspect its geometry](../ert/README.md#topic-ert-import) · [Register genuinely co-located surveys](../joint/README.md#topic-joint-registration)

---

### pyGIMLi reference

GeoInv uses pyGIMLi’s `TravelTimeManager` to estimate subsurface velocity from first-arrival times.

Rücker, C., Günther, T., & Wagner, F. M. (2017). pyGIMLi: An open-source library for modelling and inversion in geophysics. *Computers & Geosciences, 109*, 106–123. [https://doi.org/10.1016/j.cageo.2017.07.011](https://doi.org/10.1016/j.cageo.2017.07.011)

[All guides](../README.md) · [02 · Electrical resistivity tomography →](../ert/README.md)
