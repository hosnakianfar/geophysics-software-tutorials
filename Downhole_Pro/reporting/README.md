# 03 · From interpretation to report

[Download PDF (22 pages)](pdf/Downhole_Pro_03_Reporting.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Start with a layered interpretation. Choose the P and S readings for the report, inspect the formulas in Excel and export the profiles, waveform figures and presentation slides. Repeat the exports from Python or the command line.

<a name="guide-contents"></a>

## Contents

**06 Design the presentation figures**

- [Preview the complete figure set](#topic-figure-workspace)
- [Separate viewing from editing the output](#topic-edit-figure-view)
- [Choose the readings and waveform style](#topic-figure-markers)
- [Set physical size and resolution](#topic-figure-size)
- [Add a focused station window](#topic-custom-figures)
- [Boost selected records transparently](#topic-exaggeration)
- [Preview the presentation slide](#topic-slide-preview)
- [Export a batch or one selected figure](#topic-export-figures)

**07 Deliver an inspectable analysis**

- [Choose the interpretation used in the report](#topic-report-choices)
- [Export the live-formula workbook](#topic-workbook)
- [Read the summary and its depth coverage](#topic-report-table)
- [Deliver the publication velocity profiles](#topic-report-profiles)
- [Export every method for downstream analysis](#topic-velocity-csv)

**08 Extend and reference**

- [Apply the workflow to a deeper survey](#topic-second-case)
- [Reuse the workflow from scripts](#topic-cli-api)
- [Keyboard and mouse reference](#topic-shortcuts)
- [File and persistence reference](#topic-formats)
- [Resolve an unexpected view or result](#topic-troubleshooting)

**09 The finished deliverable**

- [Read the result you can share](#topic-finished-result)

<a name="topic-figure-workspace"></a>

## Preview the complete figure set

*Main window &gt; Figures · right rail &gt; Output figures*

1. Open a processed `.dhp` project with the raw records, saved picks and fitted layers. Select **Figures**. The list includes individual and combined readings across the full station range and its two parts.
2. Select an item under **Output figures** to preview that exact figure. The selected item, not merely the active pick set, controls which output you are editing.
3. Collapse the left rail to give the preview more room. The figure controls live on the compact ribbon. Hover its icons for their names and purposes. If a combined title is too long, use **Edit view** &gt; This figure’s title and size to give it a concise title, as shown here.
4. The **Figures** view is for presentation. Return to **Gather** to change pick times. The publication figure then follows the updated picks.

<a href="images/01-figure-workspace.png"><img src="images/01-figure-workspace.png" width="900" alt="A full-depth S-wave plot fills the preview, with the output list at the right."></a>

*Combined S readings with a concise title set through the existing per-figure title control.*

**Check** · The figure list and selected preview refer to the same output item.

[↑ Contents](#guide-contents) · [Control what is shown and how it looks](../velocity/README.md#topic-appearance) · [Separate viewing from editing the output](#topic-edit-figure-view)

<a name="topic-edit-figure-view"></a>

## Separate viewing from editing the output

*Figures &gt; Zoom / Pan / Edit view / Home*

1. With **Edit view** off, zoom and pan to inspect the traces. The exported view keeps its original framing.
2. Enable **Edit view** to make zoom, pan and wheel gestures define the selected figure’s saved view. Home then restores that figure’s automatic framing.
3. Use the time-window fields or Fit the window to the picks to focus the arrival region. Adjust Trace spacing to control the height of wiggles relative to neighboring records.
4. Check the selected figure again before export. Framing and spacing are figure-specific. Unrelated figures should retain their own composition.

<a href="images/02-edit-figure-view.png"><img src="images/02-edit-figure-view.png" width="900" alt="The toolbar separates navigation and export framing from amplitude and reading settings."></a>

*The toolbar groups the view controls at the left, figure settings in the center, and slide preview and export at the right.*

**Check** · The figure ribbon exposes separate inspection and saved-view controls.

[↑ Contents](#guide-contents) · [Preview the complete figure set](#topic-figure-workspace) · [Choose the readings and waveform style](#topic-figure-markers)

<a name="topic-figure-markers"></a>

## Choose the readings and waveform style

*Figures ribbon &gt; Readings, Trend line, Clip, Fill, Picks as lines*

1. Choose which readings appear through the Readings control. Each retains a distinct marker/color so multiple interpretations can be compared.
2. **Trend line** joins a reading’s picks as a visual guide. It does not calculate a layer fit or change a pick.
3. Clip prevents large wiggles from covering neighboring records. Filling positive P lobes gives the classic variable-area presentation. Inspect shear pairs for overlapping polarity information.
4. **Picks as lines** uses short vertical tick markers to expose the chosen time instead of covering it with a filled symbol. These style choices also affect the saved figures and deck.

<a href="images/03-figure-markers.png"><img src="images/03-figure-markers.png" width="900" alt="Colored symbols for five readings overlay the paired shear traces at 17 stations."></a>

*Combined S readings with a concise title set through the existing per-figure title control.*

**Check** · The selected figure communicates the reading definitions without obscuring their pick times.

[↑ Contents](#guide-contents) · [Separate viewing from editing the output](#topic-edit-figure-view) · [Set physical size and resolution](#topic-figure-size)

<a name="topic-figure-size"></a>

## Set physical size and resolution

*Figures &gt; Image size and resolution*

1. Choose Word page, Half page, Slide or Custom. The presets are `6.5` × `8` in, `6.5` × `4.25` in and `13.33` × `7.5` in respectively.
2. For Custom, enter both physical width and height. Choose `300` dpi for standard print use or `600` dpi when more raster detail is needed.
3. Inspect axis labels at the size the figure will actually occupy in the report. More pixels do not make physically tiny lettering easier to read.
4. When a single figure needs a different shape, enable **Edit view** and use This figure’s title and size. Keep inherited settings for figures that should remain consistent.

<a href="images/04-figure-size.png"><img src="images/04-figure-size.png" width="560" alt="The panel offers physical dimensions and a separate resolution control."></a>

*This custom figure is 5.50 by 5.00 inches at 600 dpi.*

**Check** · The size panel records physical dimensions and output resolution separately.

[↑ Contents](#guide-contents) · [Choose the readings and waveform style](#topic-figure-markers) · [Add a focused station window](#topic-custom-figures)

<a name="topic-custom-figures"></a>

## Add a focused station window

*Output figures &gt; Add figure…*

1. Choose the readings and the first/last stations for the new figure. A smaller station interval can explain a difficult layer more clearly than a full-depth overview.
2. Enter an optional title or leave it automatic. Add creates the figure. Cancel closes the dialog without adding one.
3. Select the new entry, enable **Edit view**, and frame the time/depth window. Use its own title/size panel when the default composition is not appropriate.
4. Remove applies to added figures. Reset removes the selected figure’s edits and returns its automatic view. Use the preview to confirm which figure is selected before either action.

<a href="images/05-custom-figures.png"><img src="images/05-custom-figures.png" width="522" alt="The Add dialog selects a reading, a station interval and a title."></a>

*Choose first arrival, stations 5 to 10, and a concise title before selecting Add.*

**Check** · The exercise added a first-arrival detail covering stations `5` through `10`.

[↑ Contents](#guide-contents) · [Set physical size and resolution](#topic-figure-size) · [Boost selected records transparently](#topic-exaggeration)

<a name="topic-exaggeration"></a>

## Boost selected records transparently

*Figures &gt; right rail &gt; Exaggerate records*

1. Select records in the chosen figure, using Shift for a range or Ctrl for separate rows. Enter the amplitude multiplier.
2. Apply changes the selected figure. **Apply to all** changes every figure of that wave containing those stations. Reset and **Reset all** restore the corresponding amplitudes.
3. Keep Show xN on the figures enabled when sharing boosted records. The label explains that the plotted amplitudes are not directly comparable with unboosted neighbors.
4. The boost affects drawing only. It does not change a pick, travel time or velocity. Use it to expose a weak arrival after the analysis is already interpretable.

<a href="images/06-exaggeration.png"><img src="images/06-exaggeration.png" width="316" alt="Station-specific amplitude factors and the disclosure option appear together."></a>

*Stations 9 and 10 have a 2x display boost in this figure. Apply, Apply to all, Reset, Reset all and the disclosure checkbox are visible.*

**Check** · Applying a 2x boost to stations `9` and `10` changed their figure amplitudes while leaving every S pick time unchanged.

[↑ Contents](#guide-contents) · [Add a focused station window](#topic-custom-figures) · [Preview the presentation slide](#topic-slide-preview)

<a name="topic-slide-preview"></a>

## Preview the presentation slide

*Figures &gt; Show as slide*

1. Enable **Show as slide** to see the selected image in its presentation layout, with the reading-colored title band.
2. Check that the figure remains unstretched and that its axes, station labels and title fit the slide. This preview is a viewing aid. The toggle does not write a file.
3. Use Setup &gt; Output to choose whether the export also creates a PowerPoint deck. Then export the figure batch.
4. The complete P-and-S demonstration batch produced `33` images and a `33`-slide deck, including the saved custom figures. A single-wave CLI/API export deliberately writes images without the combined deck.

<a href="images/07-slide-preview.png"><img src="images/07-slide-preview.png" width="900" alt="The selected waveform figure appears inside its presentation slide."></a>

*Check the title, axes and legend within the slide before writing the deck.*

**Check** · The slide preview shows the same selected output within the deck layout.

[↑ Contents](#guide-contents) · [Boost selected records transparently](#topic-exaggeration) · [Export a batch or one selected figure](#topic-export-figures)

<a name="topic-export-figures"></a>

## Export a batch or one selected figure

*File &gt; Export figures… · Output figures &gt; right-click*

1. Use **Export figures** to write the current planned figure list into Picks at the selected resolution. The optional deck uses those same images.
2. Right-click an output entry and choose **Save this figure as** to write one figure to PNG or PDF. This is useful for a paper, a caption review or a single presentation panel.
3. Review the exported image, not only its preview. Check the depth/time units, plotted reading, station interval, clipping and any exaggeration labels.
4. Re-export after changing picks or figure settings. Existing app-generated outputs are replaced. The export tracks its own list so removed custom entries do not linger as current results.

> [!WARNING]
> The batch PNG/deck route was exercised. The separate **Save this figure as** PNG/PDF route was inspected in source.

<a href="images/08-export-figures.png"><img src="images/08-export-figures.png" width="900" alt="The full-depth S plot shows the legend, depth and slant-time axes and station numbers."></a>

*Combined S readings with a concise title set through the existing per-figure title control.*

**Check** · The full example produced `33` PNG files and `33` matching slides. The batch finished without skipped or failed figures.

[↑ Contents](#guide-contents) · [Preview the presentation slide](#topic-slide-preview) · [Choose the interpretation used in the report](#topic-report-choices)

<a name="topic-report-choices"></a>

## Choose the interpretation used in the report

*Report &gt; Velocity workbook*

1. For each available wave, choose the reading and either Direct or ASTM. These selections determine the summary and the velocity-profile report figures.
2. The workbook still includes each populated reading on its own sheet, so the summary choice does not discard alternatives.
3. Choose whether report depths are rounded to whole display units. Calculation sheets retain exact depths. The report table and staircase can use the rounded presentation.
4. The optional manually editable workbook is a separate copy. Select it when a recipient wants visible row blocks and ordinary sheet editing. Changes in that copy do not flow back to the app.

<a href="images/09-report-choices.png"><img src="images/09-report-choices.png" width="898" alt="Report selectors pair a reading and method for each wave with depth rounding."></a>

*The report pairs S first arrival with P first peak. Each uses the Direct method.*

**Check** · The report controls state the selected P/S readings, methods and rounding behavior.

[↑ Contents](#guide-contents) · [Export a batch or one selected figure](#topic-export-figures) · [Export the live-formula workbook](#topic-workbook)

<a name="topic-workbook"></a>

## Export the live-formula workbook

*Report &gt; Export workbook*

1. Choose **Export workbook** and open the file from Report. It contains pick sheets, a calculation sheet per populated reading, a comparison sheet, the nu values summary and a **Report table**.
2. The calculation sheets expose geometry, pick times, lag, vertical times and layer calculations as Excel formulas. Inspect the input cells and formulas before editing them.
3. In the summary, the reading-sheet and method selectors determine the P and S values used downstream. Keep sheet names valid if changing these selections in Excel.
4. Recalculate in Excel before checking results in a viewer that relies on cached values. A recipient can work without the desktop app, but spreadsheet edits are not synchronized back into the `.dhp` project.

<a href="images/10-workbook.png"><img src="images/10-workbook.png" width="898" alt="The reading and method selectors appear immediately above the Export workbook button."></a>

*Both the formula workbook and optional manual workbook were exported from the teaching project.*

**Check** · After native Excel recalculation, all six S first-arrival Direct layer velocities matched the independently checked app values within `1e-8 m/s`. Unused chart points intentionally use `NA()`.

[↑ Contents](#guide-contents) · [Choose the interpretation used in the report](#topic-report-choices) · [Read the summary and its depth coverage](#topic-report-table)

<a name="topic-report-table"></a>

## Read the summary and its depth coverage

*Workbook &gt; nu values and Report table*

1. Read layer top/base, thickness, Vs, Vp and Poisson’s ratio together. The summary combines the selected wave interpretations over their boundary union.
2. The rounded **Report table** is a presentation of the exact calculation. Very thin intervals can collapse when adjacent boundaries round to the same value.
3. The workbook’s Vs100 covers the top `100 ft`, or `30.48 m`. If the log is shallower, its formula extends the deepest available layer velocity to that depth. `BH-01` reaches only about `16.85 m`, so this assumption materially affects the summary.
4. The sheet also displays velocity-based site-class labels. Treat those as the workbook’s criterion result, not a complete site assessment. The sheet itself calls for additional ground information where relevant.

<a href="images/11-report-table.png"><img src="images/11-report-table.png" width="900" alt="The Excel summary aligns depths, thickness, shear velocity, compressional velocity and Poisson ratio."></a>

*The recalculated summary uses S first arrival and P first peak, both Direct. The two sets of boundaries produce additional rows.*

**Check** · With S first arrival and P first peak, both Direct, the first row rounds to Vs `291 m/s`, Vp `742 m/s` and Poisson’s ratio `0.41`. Choosing P first arrival instead explains the different value in the velocity guide.

[↑ Contents](#guide-contents) · [Combine P and S interpretations](../velocity/README.md#topic-poisson) · [Export the live-formula workbook](#topic-workbook) · [Deliver the publication velocity profiles](#topic-report-profiles)

<a name="topic-report-profiles"></a>

## Deliver the publication velocity profiles

*Report &gt; Report figures &gt; Export report figures*

1. Preview each wave’s report figure. Panel (a) shows vertical travel time and layer fits. Panel (b) shows the layer-velocity staircase.
2. The figure uses the reading and method selected above in Report, in that reading’s own layering. Check those choices before comparing it with another open analysis view.
3. Export writes a `600` dpi PNG and an SVG for each available wave at the report text width. SVG preserves scalable artwork for document composition.
4. Inspect the delivered figure’s axis units, layer labels and selected-method caption. Match one layer velocity with the corresponding workbook sheet before placing the figure in a report.

<a href="images/12-report-profiles.png"><img src="images/12-report-profiles.png" width="894" alt="A preview pairs the travel-time fit with a stepped velocity profile."></a>

*The preview shows a travel-time fit and a step profile for each available wave.*

**Check** · The exported P and S profiles have both PNG and SVG versions and use the selected report interpretations.

[↑ Contents](#guide-contents) · [Read the summary and its depth coverage](#topic-report-table) · [Export every method for downstream analysis](#topic-velocity-csv) · [Read the result you can share](#topic-finished-result)

<a name="topic-velocity-csv"></a>

## Export every method for downstream analysis

*File &gt; Export velocities… · Velocity &gt; Export velocities (CSV)…*

1. Choose the destination CSV. Each row in this long-form export identifies the wave, reading, method and layer.
2. Use the identity columns when filtering or pivoting. Comparing only the numeric velocity column can accidentally mix different methods or readings.
3. Inspect depth and velocity units before joining the table to a boring log or another geophysical product.
4. Keep the `.dhp` alongside the CSV when you need to reproduce the interpretive choices. The CSV is a result table, not a replacement for the complete project.

<a href="images/13-velocity-csv.png"><img src="images/13-velocity-csv.png" width="900" alt="The analysis table lists layer values that can be exported for comparison."></a>

*The Layers view shows one selected combination of reading and methods. The CSV carries the full analysis.*

**Check** · The tutorial wrote the combined velocity CSV for independent table inspection.

[↑ Contents](#guide-contents) · [Deliver the publication velocity profiles](#topic-report-profiles) · [Apply the workflow to a deeper survey](#topic-second-case)

<a name="topic-second-case"></a>

## Apply the workflow to a deeper survey

*File &gt; Open project… &gt; BH-02*

1. The second teaching case, `BH-02` at Site B, contains `99` records grouped into `33` P + S-pair stations. It tests the same workflow at a larger station count.
2. Check setup independently. Never copy the first case’s source geometry, depths or channel choices merely because the file format is the same.
3. The saved S first-arrival set has `31` picks, while peak/trough readings have `33`. Missing arrivals remain missing. Do not imply that every table column contains every station.
4. Use the affected station counts and reading-specific fits when comparing methods. Independent slope and correction checks were also run on this case.

| Teaching case | Records | Stations | S first-arrival picks |
| --- | --- | --- | --- |
| `BH-01` / Site A | `51` | `17` | `17` |
| `BH-02` / Site B | `99` | `33` | `31` |

**Check** · The deeper case loads successfully and retains its incomplete first-arrival coverage.

[↑ Contents](#guide-contents) · [Export every method for downstream analysis](#topic-velocity-csv) · [Reuse the workflow from scripts](#topic-cli-api)

<a name="topic-cli-api"></a>

## Reuse the workflow from scripts

*Terminal &gt; downhole · Python &gt; downhole_pro.api*

1. The application has a headless API and CLI as well as the GUI. Use them to inspect a survey or reproduce exports without manually opening each window.
2. Run `downhole info` on a records folder. Use `--stations` for the full station list and `--units` m or ft for the displayed units.
3. Use `downhole figures` with a `.dhp` project and an optional output folder and unit selection. Omit `--wave` for a combined deck. `--wave` P or S exports only that wave’s images. `--no-deck` writes images only. `downhole workbook` exports the calculation workbook.
4. For Python automation, create an `api.Session`, load a project, and call the corresponding API action. Check success, errors and warnings in its response before using the returned result.

| Command | Purpose |
| --- | --- |
| `downhole gui [project]` | Open the workbench, optionally with a project |
| `downhole info [folder] --stations --units m` | Review records, channels and station counts |
| `downhole figures project.dhp --out output --wave S` | Write the S-wave figures |
| `downhole workbook project.dhp --out output --units m` | Write the formula workbook in metric units |

**Check** · The station summary identifies the selected records. A single-wave run writes the requested images. A combined run can also create the matching deck.

[↑ Contents](#guide-contents) · [Apply the workflow to a deeper survey](#topic-second-case) · [Keyboard and mouse reference](#topic-shortcuts)

<a name="topic-shortcuts"></a>

## Keyboard and mouse reference

*Main window, Gather and Velocity plots*

1. Use shortcuts to preserve focus while reviewing many stations. Plot keys apply when the corresponding plot has focus.
2. **Undo** is shared across the app’s tracked edits. It is not a separate history for each widget. Read the action name in Edit when uncertain.

> [!WARNING]
> This reference reflects the controls in the documented build. Some alternatives were checked in the application source only.

| Input | Action |
| --- | --- |
| **Ctrl+O** | **Open records folder** |
| **Ctrl+S** / **Ctrl+Shift+S** | Save / Save as |
| Ctrl+Z / Ctrl+Y / Ctrl+Shift+Z | **Undo** / **Redo** / **Redo** |
| Ctrl+`1` … Ctrl+`6` | Import … Report |
| Ctrl+&#91; / Ctrl+&#93; / Ctrl+backslash | Toggle Controls / Layers / Properties |
| **Ctrl+Shift+V** / Ctrl+W | Open Velocity / close **Velocity window** |
| F1 | Analysis-methods reference |
| **Gather** Left-click / Ctrl-click | Place or move / remove pick |
| **Gather** Left/Right / Up/Down | Nudge one sample / select adjacent station |
| Velocity double-click / drag / Ctrl-click | Add / move / remove boundary |

**Check** · The shortcut map follows the current menu and event-handler definitions.

[↑ Contents](#guide-contents) · [Reuse the workflow from scripts](#topic-cli-api) · [File and persistence reference](#topic-formats)

<a name="topic-formats"></a>

## File and persistence reference

*File menu and stage export controls*

1. Keep an explicit distinction between the working analysis, a pick exchange, numerical results and finished artwork.
2. Retain the raw record folder with the `.dhp` project. The published examples use anonymized field results. The original recordings and project files remain private.

> [!WARNING]
> This reference reflects the controls in the documented build. Some alternatives were checked in the application source only.

| File | Role |
| --- | --- |
| `DPsv*.mat` + `DVars.xml` | Waveforms and acquisition metadata |
| `.dhp` / `.bak.dhp` | Project state / opening-state autosave backup |
| `.dpick`, .json, .mat | Structured/native or MATLAB pick exchange |
| .csv, .tsv, .txt, .dat, .xlsx, .xlsm | Supported pick-import families / export support follows the chosen file filter |
| `velocities.csv` | Long-form layer results |
| Picks/&#42;.png / optional .pptx | Client pick figures and slide deck |
| Report/&#42;.xlsx | Formula workbook and optional manual copy |
| Report/&#42;`_velocity.png` / .svg | Publication velocity profiles |

**Check** · Each deliverable is paired with its purpose and reopening route.

[↑ Contents](#guide-contents) · [Keyboard and mouse reference](#topic-shortcuts) · [Resolve an unexpected view or result](#topic-troubleshooting)

<a name="topic-troubleshooting"></a>

## Resolve an unexpected view or result

*Setup, status messages and the relevant result table*

1. For an empty gather, confirm the records, active wave and channel mapping, then choose **Draw the gather**. For missing rows, compare the record pattern, station count, active reading and available picks.
2. If velocities look wrong, check the datum, source offset, lag and included stations. Then review layer membership and the selected method. Display gain leaves the geometry unchanged.
3. For crowded headers, widen the panel or switch to the detailed table. If a preview or output is missing, check the output folder and confirm that the active wave has processed traces and picks.
4. A native auto set is present, but automatic picking is not demonstrated or offered as a completed workflow here. Native analyzer binary and SEG-`2` ingestion are not supported by the inspected importer.
5. After a correction, reopen the affected view and verify the station count, selected reading and units before exporting again.

**Check** · A corrected setup, explicit reading selection and independently inspected output close the workflow.

[↑ Contents](#guide-contents) · [File and persistence reference](#topic-formats) · [Read the result you can share](#topic-finished-result)

<a name="topic-finished-result"></a>

## Read the result you can share

*Report &gt; exported S-wave velocity profile*

1. Read the travel-time fit and the velocity staircase as two views of the same selected interpretation. Use the layer colors and labels to connect them.
2. Before publishing, confirm the reading, method, units, depth rounding and the assumptions behind any extrapolated summary. Retain the project for reproducibility.
3. The same picks support an interactive analysis, an inspectable workbook and ready-to-place scientific figures. This is the completed workflow demonstrated in this guide.

<a href="images/14-finished-result.png"><img src="images/14-finished-result.png" width="900" alt="The S-wave export pairs 17 travel-time observations with six layer velocities of 291, 182, 267, 438, 641 and 1049 m/s."></a>

*The exported S first-arrival profile uses Direct fits and metric units. The report displays rounded boundary depths.*

**Check** · The final plate is an actual application export from the anonymized teaching case.

[↑ Contents](#guide-contents) · [See one pick change a layer velocity](../velocity/README.md#topic-live-analysis) · [Choose the interpretation used in the report](#topic-report-choices) · [One workspace, from records to report](../picking/README.md#topic-workbench)

---

[← 02 · From picks to layer velocities](../velocity/README.md) · [All guides](../README.md)
