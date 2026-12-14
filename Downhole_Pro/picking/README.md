# 01 · From field records to arrival picks

[Download PDF (26 pages)](pdf/Downhole_Pro_01_Picking.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Start with SignalCalc records or reopen a saved project. Group 51 records into 17 receiver stations, check the source geometry and use opposite shear blows to pick the same arrival on both traces.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="Blue and red S waveforms at 17 depths with black first-arrival ticks shifting to the right as depth increases."></a>

*The black markers follow the S first arrivals down the borehole. Each blue and red pair records opposite directions of the shear source.*

<a name="guide-contents"></a>

## Contents

**01 Start with the result**

- [One workspace, from records to report](#topic-workbench)
- [Launch and open a survey](#topic-open-project)
- [Navigate without losing your place](#topic-navigation)
- [Save, recover and reopen](#topic-save-autosave)
- [Switch units and reverse edits](#topic-units-undo)
- [Choose a theme and get contextual help](#topic-themes-help)

**02 Describe the survey**

- [Import records and inspect acquisition](#topic-import-records)
- [Tell the app how the blows repeat](#topic-record-pattern)
- [Map channels and choose A or X records](#topic-channels)
- [Set the receiver depths and datum](#topic-depth-schedule)
- [Understand individual station depths](#topic-individual-depths)
- [Make the source geometry explicit](#topic-source-geometry)
- [Recognize an unfinished setup](#topic-setup-status)
- [Name and organize the deliverables](#topic-output-settings)

**03 Prepare the waveforms**

- [Apply the per-wave filter chain](#topic-filters)
- [Make weak traces readable](#topic-gain)

**04 Read and compare arrivals**

- [Place, move and remove exact picks](#topic-place-picks)
- [Keep multiple interpretations together](#topic-named-readings)
- [Use the derived average reading](#topic-average)
- [Measure differences between readings](#topic-differences)
- [Use hints, a ruler and predicted arrivals](#topic-picking-aids)
- [Bring archived picks into the project](#topic-import-picks)
- [Export the readings at the right scope](#topic-export-picks)

<a name="topic-workbench"></a>

## One workspace, from records to report

*Main window &gt; stage ribbon and Gather / Stations / Figures*

1. Follow Import, Setup, Process, Pick, Velocity and Report across the top of the window. Each stage works on the same survey.
2. Use **Gather** for trace inspection and picking, **Stations** for the numerical geometry, and **Figures** for the client-facing output. The right rail holds pick sets, output figures and Properties.
3. The first field example uses the aliases Site A and `BH-01`. Its `51` records contain a P blow and two opposing S blows at each of `17` stations. The examples retain the field waveforms and measured times.
4. For a short demonstration, open a project with saved picks. Display the **Velocity window** beside the gather. Move a pick, inspect the change in the profile and undo the edit.

<a href="images/02-workbench.png"><img src="images/02-workbench.png" width="900" alt="The stage ribbon spans the window above the gather. Controls sit on the left and named readings on the right."></a>

*A marks the stage ribbon, B the controls for the current stage and C the named pick sets. The gather stays in the center.*

**Check** · The main view shows `51` records and `17` stations, with the S-wave pair drawn in blue and red.

[↑ Contents](#guide-contents) · [Launch and open a survey](#topic-open-project) · [See one pick change a layer velocity](../velocity/README.md#topic-live-analysis) · [Read the result you can share](../reporting/README.md#topic-finished-result)

<a name="topic-open-project"></a>

## Launch and open a survey

*downhole_gui.bat &gt; File &gt; Open project…*

1. With Downhole Pro installed, double-click `downhole_gui.bat` in the application folder. The launcher selects the `downhole-env` environment. You can follow the illustrated examples without the software or survey files.
2. Choose **Open project** to restore a `.dhp` analysis. Choose **Open records folder** or press **Ctrl+O** to begin with exported SignalCalc records.
3. A project contains setup, processing choices, named picks, layers and figure/report settings. Its waveform files remain separate, so keep them available when moving the project.
4. For your own exercise, use **Save project as** before changing an archived interpretation. Use a neutral project name if the result will be shared publicly.

<a href="images/03-open-project.png"><img src="images/03-open-project.png" width="488" alt="The File menu lists actions for opening records and saved projects."></a>

*Open records folder and Open project appear as separate entries in the File menu.*

**Check** · The project name appears on the ribbon. The record/station counts and saved picks reappear.

[↑ Contents](#guide-contents) · [One workspace, from records to report](#topic-workbench) · [Navigate without losing your place](#topic-navigation)

<a name="topic-navigation"></a>

## Navigate without losing your place

*View &gt; stage, Controls, Layers, Properties or Velocity window*

1. Click a stage or use Ctrl+`1` through Ctrl+`6`. Collapse the Controls, Layers or Properties rail when the plot needs more room. Drag the dividers when a table needs wider columns.
2. Use the wheel over a plot to zoom and drag to pan. **Home view** restores the opening extent. Scrolling over a setting moves the surrounding panel and preserves its value.
3. Open the **Velocity window** with **Ctrl+Shift+V**. It can stay beside the main window or on a second monitor. Closing it does not discard the interpretation.
4. Read the status bar for operation progress, geometry warnings and hover values. An empty or unavailable control may be hidden until its prerequisites exist.

<a href="images/04-navigation.png"><img src="images/04-navigation.png" width="444" alt="The View menu shows stages, panels and the separate velocity window."></a>

*The first six commands move between stages. The next three toggle the side panels.*

**Check** · Switching stages keeps the survey loaded. The separate **Velocity window** follows the active wave.

[↑ Contents](#guide-contents) · [Launch and open a survey](#topic-open-project) · [Save, recover and reopen](#topic-save-autosave)

<a name="topic-save-autosave"></a>

## Save, recover and reopen

*File &gt; Save project / Save project as… / Autosave*

1. Use **Ctrl+S** to save. The first save asks for a file. Subsequent saves update that project. **Ctrl+Shift+S** creates a differently named copy and makes it the working file.
2. In File &gt; Autosave, switch automatic saving on and choose an interval from `1` to `60` minutes. Autosave runs when a project has unsaved changes and the app is not holding an unfinished interaction.
3. The first autosave of an opened project keeps its opening state beside it as a `.bak.dhp` backup. Keep the backup and raw records when archiving important work.
4. Reopen the saved `.dhp` and check the project identity, station count, picks and layering. The tutorial exercised explicit save and reopen. Timed recovery is a documented alternative.

> [!WARNING]
> The timed autosave and recovery branches were source-inspected. The tutorial used explicit Save and reopen.

<a href="images/05-save-autosave.png"><img src="images/05-save-autosave.png" width="488" alt="The File menu contains Save project, Save project as and the Autosave submenu."></a>

*Save project as creates a working copy. Autosave has its own submenu.*

**Check** · The saved teaching project reopens successfully with the pick restored after the live-edit exercise.

[↑ Contents](#guide-contents) · [Navigate without losing your place](#topic-navigation) · [Switch units and reverse edits](#topic-units-undo)

<a name="topic-units-undo"></a>

## Switch units and reverse edits

*View &gt; Units · Edit &gt; Undo / Redo*

1. Switch between Feet (ft, ft/s) and Meters (m, m/s) at any stage. Depths, geometry, velocity values and plot axes follow the selected display unit. Pick times remain in milliseconds in the GUI.
2. Use Ctrl+Z to undo and Ctrl+Y or Ctrl+Shift+Z to redo. Pick edits, setup/filter changes, layer edits and many figure/style changes participate in the shared history.
3. View-only choices, such as the active stage and current zoom, are separate from interpretation changes. Report reading/method and rounding choices are saved but are not undo-tracked in this version. Change those controls back explicitly.
4. Check a familiar depth after a unit switch. A physical depth of `1 m` corresponds to approximately `3.28084 ft`. The value changes units, not its physical position.

<a href="images/06-units-undo.png"><img src="images/06-units-undo.png" width="900" alt="The station grid lists receiver depths and geometry in metric units."></a>

*Station geometry in meters. Compare the first, transition and last rows when reviewing the complete table in the app.*

**Check** · The live-edit exercise restored the exact original pick with **Undo** and the exact changed pick with **Redo**.

[↑ Contents](#guide-contents) · [Save, recover and reopen](#topic-save-autosave) · [Choose a theme and get contextual help](#topic-themes-help)

<a name="topic-themes-help"></a>

## Choose a theme and get contextual help

*View &gt; Theme · Help &gt; Analysis methods…*

1. Choose Light, Gray, Dark or System. The theme changes the workbench chrome. P traces remain blue and paired S traces remain blue/red so their meaning stays recognizable.
2. Hover controls and column headers to read the teaching help. This is particularly useful for geometry, onset-to-peak lag, velocity methods and uncertainty rules.
3. Press F1 for the analysis-methods reference. Help &gt; About identifies the application. These are useful orientation routes when reviewing an unfamiliar result.
4. Publication figures have their own appearance controls. Do not confuse a workbench theme change with an edit to the exported chart style.

<a href="images/07-themes-help.png"><img src="images/07-themes-help.png" width="900" alt="The velocity plots and layer rows in the dark interface use the same layer colors."></a>

*The dark theme retains the color mapping between layers, plots and the numerical table.*

**Check** · The same loaded interpretation is visible in the dark Velocity workspace.

[↑ Contents](#guide-contents) · [Switch units and reverse edits](#topic-units-undo) · [Import records and inspect acquisition](#topic-import-records)

<a name="topic-import-records"></a>

## Import records and inspect acquisition

*Import &gt; Records, Acquisition and Channels*

1. Choose the survey folder containing the DPsv MATLAB exports, either directly or under its MATLAB subfolder. The supported input is the exported waveform, not the analyzer’s native layout file.
2. In Acquisition, review the sample rate, sample count, pre-trigger, averaging and metadata from `DVars.xml`. The example has `16,384` samples at `25,600 Hz`. Its first sample is at about `-64.06 ms`.
3. Review every channel’s name, sensitivity, unit and coupling. Acquisition names alone do not establish its field role. Confirm that role in Setup.
4. A new import starts a new interpretation. Its provisional geometry is not a completed setup, even if the records already draw.

<a href="images/08-import-records.png"><img src="images/08-import-records.png" width="876" alt="The Import panel displays record and station counts alongside the acquisition settings."></a>

*Acquisition shows the sampling settings before any filtering or gain adjustments.*

**Check** · A fresh import of `BH-01` yields `51` records and `17` provisional stations.

[↑ Contents](#guide-contents) · [Choose a theme and get contextual help](#topic-themes-help) · [Tell the app how the blows repeat](#topic-record-pattern)

<a name="topic-record-pattern"></a>

## Tell the app how the blows repeat

*Setup &gt; Record pattern*

1. Choose the preset that matches the field log. In `BH-01`, P + S pair places one compression blow before the two opposite-direction shear blows at each depth.
2. Other presets cover P only, S only in one or two directions, and P + S in one direction. Verify the sequence against the acquisition log.
3. A pattern change regroups the records into stations and can change the active wave. Inspect the station count and available waves immediately afterward.
4. For paired shear, compare both polarities at the same depth. Opposite motion is a useful visual cue, but the analyst still chooses the arrival consistently.

> [!WARNING]
> The full tutorial uses P + S pairs. The alternative presets are catalogued here. Their suitability still depends on the actual record sequence.

<a href="images/09-record-pattern.png"><img src="images/09-record-pattern.png" width="854" alt="The record pattern assigns one P blow and two shear blows to a receiver."></a>

*The selected pattern uses three records at each depth, with the compression blow first.*

**Check** · The P + S pair setup groups `51` records into `17` stations.

[↑ Contents](#guide-contents) · [Import records and inspect acquisition](#topic-import-records) · [Map channels and choose A or X records](#topic-channels)

<a name="topic-channels"></a>

## Map channels and choose A or X records

*Setup &gt; Channel roles*

1. Assign each channel to the vertical, horizontal `1`, horizontal `2`, trigger or unused role as appropriate. Confirm which horizontal component supplies the shear gather.
2. For `BH-01`, the saved setup uses channel `1` as vertical and channel `3` as horizontal `1`. Channel `2` is the other horizontal component and channel `4` is the trigger. These choices are case-specific.
3. Suggest from the signals provides a starting interpretation of the channel roles. Check the resulting mapping and any missing/ambiguous-role warning before trusting it.
4. Leave the last-single-blow option clear to use averaged A records. Select it to use X records when inspecting the final strike. Reprocess and inspect the waveform when changing this choice.

<a href="images/10-channels.png"><img src="images/10-channels.png" width="854" alt="The channel table assigns vertical, horizontal and trigger inputs."></a>

*Channel 1 feeds the P gather and channel 3 feeds S. The unchecked option keeps the averaged records.*

**Check** · The channel-readout text identifies the inputs used for P and S. The selection remains a project setting.

[↑ Contents](#guide-contents) · [Tell the app how the blows repeat](#topic-record-pattern) · [Set the receiver depths and datum](#topic-depth-schedule)

<a name="topic-depth-schedule"></a>

## Set the receiver depths and datum

*Setup &gt; Depths*

1. State whether measured depths refer to the ground surface or the top of the casing/rods. For casing measurements, enter the casing height above ground. The app subtracts that stickup.
2. Enter the first geophone depth, then the increment and the station where each increment regime ends. The depth refers to the receiver itself, not the cone tip.
3. Use additional regime rows when the spacing changes. Inspect the first station, each regime transition and the last station in **Stations**.
4. The teaching case starts near `0.85 m` and advances near `1 m` to about `16.85 m`. Its saved measurements contain more precision than these rounded prose values.

<a href="images/11-depth-schedule.png"><img src="images/11-depth-schedule.png" width="854" alt="Depth settings show the datum and a schedule of receiver increments."></a>

*With zero casing stickup, the first geophone sits 0.850 m below ground. The increment is 1 m.*

**Check** · **Stations** shows the measured and ground-referenced depths produced by the setup.

[↑ Contents](#guide-contents) · [Map channels and choose A or X records](#topic-channels) · [Understand individual station depths](#topic-individual-depths)

<a name="topic-individual-depths"></a>

## Understand individual station depths

*Setup &gt; Depths · Stations*

1. A saved project can store an individual depth for each station. Read the individual-depth notice before editing the schedule.
2. When individual values are active, they are the authoritative receiver positions. The regular start/increment controls are not a separate set of positions to combine with them.
3. If a record-pattern change changes the station count, read the warning about how many individual depths are supplied. Resolve the mismatch before interpreting velocities.
4. Use **Stations** as the final numerical check of every receiver position. If the field log is irregular, retain the measured positions.

> [!WARNING]
> The example uses a regular schedule. The instructions for individual depths come from the application source.

<a href="images/12-individual-depths.png"><img src="images/12-individual-depths.png" width="854" alt="The regular 1 m depth schedule provides a reference for checking individual depths in the station list."></a>

*The example shows a regular 1 m schedule. Compare the station list against the field log before changing it.*

**Check** · The receiver count and depth list must agree, with no unresolved individual-depth warning.

[↑ Contents](#guide-contents) · [Set the receiver depths and datum](#topic-depth-schedule) · [Make the source geometry explicit](#topic-source-geometry)

<a name="topic-source-geometry"></a>

## Make the source geometry explicit

*Setup &gt; Source · Stations*

1. Enter the horizontal distance from the source to the borehole and the source height above ground. A source above ground has a positive height in this convention.
2. Use the scaled sketch to check the plank, ground, casing and receiver. Read the station-`1` check line for vertical separation, ray length and cosine.
3. The straight-path correction uses vertical separation d, horizontal offset X, ray length L = sqrt(d² + X²), and cosine d/L. With a raised source, d is receiver depth below ground plus source height.
4. Open **Stations** to inspect the same geometry numerically. Fix geometry before using velocities to justify a pick. A consistent time pick cannot repair an incorrect source offset.

<a href="images/13-source-geometry.png"><img src="images/13-source-geometry.png" width="900" alt="A section through the ground shows the source, receiver and inclined ray beside the geometric inputs."></a>

*Explicit horizontal offset and source elevation, with the first geophone depth, ray length and cosine shown together.*

**Check** · The sketch and station table describe the same source-to-receiver geometry.

[↑ Contents](#guide-contents) · [Understand individual station depths](#topic-individual-depths) · [Recognize an unfinished setup](#topic-setup-status)

<a name="topic-setup-status"></a>

## Recognize an unfinished setup

*Setup · Pick and Velocity setup banners*

1. A new record import has no confirmed depth schedule or source distance. Review the required fields and the Setup stage status before declaring the analysis ready.
2. Picking may be possible before geometry is complete. The warning on Pick or Velocity means those velocity results are provisional.
3. When a mapping is inconsistent, use the Channel roles readout to locate the absent or ambiguous role. When an individual depth count is inconsistent, compare it with the station count.
4. Resolve the warning, process the affected wave, and inspect **Stations** again. Keep the interpretation tied to a field log with an explicit datum and source geometry.

<a href="images/14-setup-status.png"><img src="images/14-setup-status.png" width="870" alt="The fresh import shows setup instructions before entering the geometry."></a>

*The newly imported survey still has default receiver and source values. Enter the field geometry before fitting.*

**Check** · The fresh-import exercise exposes unfinished setup. The saved worked case supplies its depth and source geometry.

[↑ Contents](#guide-contents) · [Make the source geometry explicit](#topic-source-geometry) · [Name and organize the deliverables](#topic-output-settings)

<a name="topic-output-settings"></a>

## Name and organize the deliverables

*Setup &gt; Output*

1. Choose the output folder and enter the neutral site and borehole ID. The ID is used in filenames, so choose it before exporting a batch.
2. Set the report text width. Choose whether the site and ID appear in figure titles and whether the figure export also writes a PowerPoint deck.
3. The figure batch goes into Picks. The workbook and velocity-profile figures go into Report. Open output folder is also available from File.
4. Use a dedicated output folder. Re-export replaces the app’s generated files and can remove obsolete figures tracked by its export manifest. Do not use this as a folder for unrelated work.

<a href="images/15-output-settings.png"><img src="images/15-output-settings.png" width="854" alt="The output panel contains the site, hole ID, report width and figure options."></a>

*The report text width is 6.50 in. The presentation option is selected and the local folder path is hidden.*

**Check** · The worked outputs use Site A and `BH-01`, with Picks and Report subfolders.

[↑ Contents](#guide-contents) · [Recognize an unfinished setup](#topic-setup-status) · [Apply the per-wave filter chain](#topic-filters)

<a name="topic-filters"></a>

## Apply the per-wave filter chain

*Process &gt; Wave and Filters*

1. Choose P or S before changing settings. Each wave retains its own processing choices. The MATLAB-derived starting low-pass values are `800 Hz` for P and `400 Hz` for S.
2. Enable any needed `60`, `120` or `180 Hz` notch independently. Low-pass removes higher frequencies. Optional high-pass suppresses low-frequency drift. High-pass starts at `10 Hz` when enabled in this version.
3. The order control changes the band filters’ sharpness. The initial order is `7`. The implementation uses stable second-order sections and forward/backward filtering.
4. Choose **Draw the gather**, then inspect the arrival neighborhood. Processing always starts from raw records. Although zero-phase filtering avoids phase delay, it can change waveform shape. Compare interpretations after a material filter change.

<a href="images/16-filters.png"><img src="images/16-filters.png" width="876" alt="The per-wave controls show notch frequencies, pass filters and order."></a>

*The S filter uses a 400 Hz low-pass at order 7. The notch and high-pass options are off.*

**Check** · The processed S gather redraws from the selected settings. Raw waveform files remain unchanged.

[↑ Contents](#guide-contents) · [Name and organize the deliverables](#topic-output-settings) · [Make weak traces readable](#topic-gain)

<a name="topic-gain"></a>

## Make weak traces readable

*Process &gt; Display gain*

1. Trace normalize scales each trace to a comparable height. AGC adjusts the amplitude envelope within a trace. Raw preserves relative amplitudes before the selected display scale.
2. Use gain regimes to change the factor over record ranges. The limit is a record number here, whereas the depth schedule uses station numbers.
3. **Draw the gather** after changing processing. Keep gain moderate enough that one trace does not hide the next receiver’s arrival.
4. Display gain changes amplitude presentation, not the timestamp of an existing pick. For a client figure, use the separate Exaggerate records tool when only chosen records need a visible boost.

<a href="images/17-gain.png"><img src="images/17-gain.png" width="876" alt="The gain panel controls the display amplitude of the traces."></a>

*Trace normalization and the gain schedule affect how large the wiggles appear.*

**Check** · All stations remain at their original depths and picked times after a gain-mode change.

[↑ Contents](#guide-contents) · [Apply the per-wave filter chain](#topic-filters) · [Place, move and remove exact picks](#topic-place-picks)

<a name="topic-place-picks"></a>

## Place, move and remove exact picks

*Pick &gt; Picking into · Gather*

1. Choose the wave and active named reading, then zoom to the arrival. Left-click near a receiver trace to place its pick. Clicking that trace again moves the pick.
2. This build takes the clicked time exactly. It does not snap a first arrival, crest or trough to an inferred event. Use the visible waveform and a consistent definition.
3. Use Ctrl-click or the right-click removal command to remove a pick. The Clear action removes the active set’s picks. **Undo** restores the change.
4. Use Up/Down to move between stations and Left/Right to nudge the current pick by one sample. At `25,600 Hz`, one sample is about `0.03906 ms`. Derived readings cannot be edited by clicking.

<a href="images/18-place-picks.png"><img src="images/18-place-picks.png" width="900" alt="Black arrival markers progress down opposing red and blue S traces."></a>

*Follow the black arrival markers across the paired waveforms. The exact picked time is stored for each station.*

**Check** · The tutorial’s actual gather click changed station `9`. **Undo** and **Redo** reproduced the original and changed times exactly.

[↑ Contents](#guide-contents) · [Make weak traces readable](#topic-gain) · [Keep multiple interpretations together](#topic-named-readings)

<a name="topic-named-readings"></a>

## Keep multiple interpretations together

*Pick &gt; Picking into &gt; New set… · Pick sets and Properties*

1. Name the reading and choose first arrival, first peak, first trough or crossover. Keep alternative interpretations in separate sets.
2. Select the set that should receive clicks. In the right rail, use each set’s checkbox to control its visibility. Inspect its Properties to confirm what it holds.
3. Show arrival, peak and trough together when checking consistency. Their colored markers are distinct from the blue/red shear waveforms.
4. The auto set is reserved. An empty auto row does not mean an automatic picking routine has been run. This build’s illustrated workflow is manual picking with analytical feedback.

<a href="images/19-named-readings.png"><img src="images/19-named-readings.png" width="344" alt="Colored checkboxes and pick counts distinguish first arrival, peak, trough, crossover and average."></a>

*Named S readings, visibility checkboxes, colors and pick counts. The auto set is empty in this version. The derived average has 17 values.*

**Check** · Several readings can appear on the same gather while only the active editable set receives a new pick.

[↑ Contents](#guide-contents) · [Place, move and remove exact picks](#topic-place-picks) · [Use the derived average reading](#topic-average)

<a name="topic-average"></a>

## Use the derived average reading

*Pick &gt; select average · edit its parent readings*

1. The average reading combines the configured paired source readings, normally the first peak and first trough. It is a derived result, so edit the parent readings to change it.
2. At each common station, the average time is the arithmetic mean of its two source times. Missing parent picks reduce the number of stations that can contribute.
3. Compare the average with first arrival and crossover on the gather. A smooth average curve is useful for comparison. It does not by itself establish which event was picked correctly.
4. Give the average its own layer interpretation when appropriate. It can participate in velocity comparisons, ranges, the report selection and exports like other populated readings.

<a href="images/20-average.png"><img src="images/20-average.png" width="344" alt="The average row has one value for each of 17 stations in the S reading list."></a>

*Compare the count in the average row with the counts in the source readings.*

**Check** · The worked S-wave average has `17` station values and remains a derived, non-clickable reading.

[↑ Contents](#guide-contents) · [Keep multiple interpretations together](#topic-named-readings) · [Measure differences between readings](#topic-differences)

<a name="topic-differences"></a>

## Measure differences between readings

*Pick &gt; Pick differences*

1. Expand **Pick differences** and choose which readings are visible in the comparison. Read each station’s time difference in milliseconds.
2. Use the mean, standard deviation and station count below the table to judge consistency. A systematic lag and an isolated outlier tell different stories.
3. For the worked S data, first arrival to first peak is about `7.23 ms` on average. This is a measured comparison, not a value to reuse automatically in another survey.
4. Widen the controls rail if headers are abbreviated. Reversing the order of the readings reverses the sign of the difference.

<a href="images/21-differences.png"><img src="images/21-differences.png" width="900" alt="Signed time differences for four comparisons with mean, standard deviation and count below the grid."></a>

*All four lag columns and the station-count summaries are visible. Negative lags retain their sign.*

**Check** · The full-width detail shows both the station differences and the mean/standard-deviation summaries.

[↑ Contents](#guide-contents) · [Use the derived average reading](#topic-average) · [Use hints, a ruler and predicted arrivals](#topic-picking-aids)

<a name="topic-picking-aids"></a>

## Use hints, a ruler and predicted arrivals

*Pick &gt; Show*

1. Enable **Neighbor picks** to show the three stations above and three below the hovered receiver. The shallower/deeper color controls distinguish the two directions.
2. Use **Velocity ruler** to measure the slope between two points on the gather. It is a quick visual slope check. It is not a replacement for the corrected layered analysis.
3. **Straight path** and **Refracted path** add predicted arrival ticks from the active reading’s velocity profile. Compare an unusual pick with the neighboring residual pattern.
4. Prediction ticks depend on the interpreted picks. Use them to assess internal agreement, not as independent evidence that an arrival must occur at the tick. These switches are separate from the **Velocity window**’s Check switches.

<a href="images/22-picking-aids.png"><img src="images/22-picking-aids.png" width="854" alt="Options include neighboring picks, a velocity ruler and path predictions."></a>

*Neighbor picks, the velocity ruler and predicted arrivals can be toggled independently.*

**Check** · The gather can show neighboring picks and predicted arrivals without changing stored pick times.

[↑ Contents](#guide-contents) · [Measure differences between readings](#topic-differences) · [Bring archived picks into the project](#topic-import-picks)

<a name="topic-import-picks"></a>

## Bring archived picks into the project

*File &gt; Import picks… or Pick &gt; Pick files*

1. Select the intended wave and reading, then choose a native `.dpick`/.json, MATLAB .mat, delimited text or Excel file. The illustrated CSV contains only S first-arrival picks.
2. Confirm time, depth, station and set columns. Select seconds or milliseconds, the depth unit, and whether depth is positive or negative. Choose the intended worksheet for a multi-sheet workbook.
3. Inspect the preview and matched-station count. A mistaken sign, unit or depth datum can produce plausible-looking numbers at the wrong positions.
4. Choose the destination and whether to replace the existing set or merge the incoming picks. Cancel leaves the project unchanged. After import, compare the overlay at shallow and deep stations.

> [!WARNING]
> For multiple sets, use native `.dpick`. A combined CSV can show an inaccurate preview count or group readings across waves. The example uses a single S reading.

<a href="images/23-import-picks.png"><img src="images/23-import-picks.png" width="900" alt="The preview maps columns to a single reading and shows 17 matched rows."></a>

*The S first-arrival CSV matches all 17 rows to stations. Import is available.*

**Check** · All `17` stations import successfully. The largest CSV time difference after import is less than `0.000005` ms, consistent with the export precision.

[↑ Contents](#guide-contents) · [Use hints, a ruler and predicted arrivals](#topic-picking-aids) · [Export the readings at the right scope](#topic-export-picks)

<a name="topic-export-picks"></a>

## Export the readings at the right scope

*Pick &gt; Pick files &gt; Export · File &gt; Export picks…*

1. Export the active set, every set for the current wave or all sets for both waves. Confirm the active wave before choosing a limited scope.
2. Use native `.dpick` for a structured exchange, CSV or text for tabular tools, Excel for spreadsheet users, and .mat for MATLAB workflows.
3. Keep units and the meaning of depth with the exported file. A pick time alone does not encode source geometry, filters or the analyst’s layer interpretation.
4. The example produced `.dpick`, CSV, XLSX, MAT and TXT exports. Keep the `.dhp` project and the raw records together to reopen the full interpretation in the velocity guide.
5. Use native `.dpick` to move multiple sets between projects. For CSV imports, keep each file to one reading and one wave.

<a href="images/24-export-picks.png"><img src="images/24-export-picks.png" width="854" alt="Pick file controls provide export options for the selected readings."></a>

*All five illustrated export formats were written successfully from the teaching project.*

**Check** · The five formats were exported. The native pick file restores the editable readings, and the app recomputes the derived average.

[↑ Contents](#guide-contents) · [Bring archived picks into the project](#topic-import-picks) · [Open the analysis beside the gather](../velocity/README.md#topic-velocity-workspace)

---

[All guides](../README.md) · [02 · From picks to layer velocities →](../velocity/README.md)
