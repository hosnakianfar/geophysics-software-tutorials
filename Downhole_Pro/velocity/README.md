# 02 · From picks to layer velocities

[Download PDF (17 pages)](pdf/Downhole_Pro_02_Velocity.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Open a project with saved picks or continue from the first guide. Compare four velocity methods, adjust layer boundaries and check predicted travel times against the arrivals you picked.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="Six colored layers align the fitted time-depth segments, the Direct and ASTM profiles and the numerical layer table."></a>

*The travel-time fits on the left and the velocity profiles on the right share a depth scale. The Layers table lists the values for each interval.*

<a name="guide-contents"></a>

## Contents

**05 Interpret velocities live**

- [Open the analysis beside the gather](#topic-velocity-workspace)
- [Choose readings and onset-to-peak lag](#topic-velocity-data)
- [Read the station-by-station corrections](#topic-corrections)
- [Place and refine layer boundaries](#topic-layer-boundaries)
- [Give each reading its own layering](#topic-own-layerings)
- [Follow the crossing of adjacent trendlines](#topic-crossings)
- [Extend fitted lines to chosen interfaces](#topic-extended-lines)
- [Exclude, share or locate a point](#topic-point-use)
- [Compare all four velocity methods](#topic-velocity-methods)
- [See one pick change a layer velocity](#topic-live-analysis)
- [Build Low, Best and High ranges](#topic-velocity-ranges)
- [Decide which readings count in a range](#topic-range-selection)
- [Run the profile back to predicted times](#topic-travel-time-check)
- [Combine P and S interpretations](#topic-poisson)
- [Control what is shown and how it looks](#topic-appearance)

<a name="topic-velocity-workspace"></a>

## Open the analysis beside the gather

*Velocity &gt; Open the Velocity window · Ctrl+Shift+V*

1. Open a `.dhp` project with its records and saved arrivals, or continue after picking. Keep the gather and the **Velocity window** visible together. The left plot shows travel times and the right plot shows velocity versus depth.
2. The top sections are Data, Layers, Methods, Check, Show and Look. Below the plots, switch among **Travel times**, Layers and Poisson.
3. Color distinguishes readings and layer shading. Line styles distinguish the compared methods. Use the legend instead of inferring meaning from color alone.
4. Start with one reading and Direct. Add comparison methods or readings deliberately so the plotted disagreement remains easy to interpret.

<a href="images/02-velocity-workspace.png"><img src="images/02-velocity-workspace.png" width="900" alt="The analysis ribbon sits above the paired plots, with the selected layer results below them."></a>

*A marks the analysis controls, B the linked travel-time and velocity plots, and C the results tables.*

**Check** · The worked first-arrival profile has six S-wave layers, with its fitted slopes and velocity range visible.

[↑ Contents](#guide-contents) · [Export the readings at the right scope](../picking/README.md#topic-export-picks) · [Choose readings and onset-to-peak lag](#topic-velocity-data)

<a name="topic-velocity-data"></a>

## Choose readings and onset-to-peak lag

*Velocity window &gt; Data · Travel times &gt; Reading*

1. Choose the wave and tick the readings to compare. The **Travel times** Reading selector determines which reading’s corrections and station-use flags appear in that table.
2. For first arrivals, onset-to-peak lag is zero. For a later feature, measure it from a suitable onset reading or enter a deliberate value using the lag control.
3. The measure it option estimates the mean lag from paired stations. Inspect the number of overlapping picks and the differences table before accepting the average.
4. A later reading’s own correction is kept separate from other readings. Avoid subtracting a lag twice when bringing in already corrected times.

<a href="images/03-velocity-data.png"><img src="images/03-velocity-data.png" width="900" alt="The data controls pair a selected reading with its time correction."></a>

*The selected reading determines which correction is displayed. The wave selector is at the left.*

**Check** · The Data controls and **Travel times** selector identify both the comparison readings and the reading being corrected.

[↑ Contents](#guide-contents) · [Open the analysis beside the gather](#topic-velocity-workspace) · [Read the station-by-station corrections](#topic-corrections)

<a name="topic-corrections"></a>

## Read the station-by-station corrections

*Velocity window &gt; Travel times*

1. Read the receiver depth, source separation where applicable, slant distance, cosine, picked time and lag-corrected time before looking at a layer velocity.
2. The application’s straight-ray vertical time is (picked time - lag) × cosine. The cosine is vertical source-to-receiver separation divided by slant length.
3. For `BH-01` station `1`, the first-arrival pick is about `10.760 ms`, the cosine is about `0.2726`, and vertical time is about `2.933 ms`. The large correction reflects the shallow receiver and roughly `3 m` horizontal offset.
4. Check an independent calculation on one shallow and one deep station. The correction decreases in relative importance as the ray becomes more nearly vertical.

<a href="images/04-corrections.png"><img src="images/04-corrections.png" width="900" alt="The travel-time grid shows station geometry and the conversion of slant times to vertical times."></a>

*Read across one row to connect the inclined path, measured arrival and corrected travel time.*

**Check** · Independent geometry and cosine calculations match both teaching cases.

[↑ Contents](#guide-contents) · [Choose readings and onset-to-peak lag](#topic-velocity-data) · [Place and refine layer boundaries](#topic-layer-boundaries)

<a name="topic-layer-boundaries"></a>

## Place and refine layer boundaries

*Velocity window &gt; Layers*

1. Double-click a plot to add a boundary, drag a boundary to move it, or Ctrl-click it to remove it. The Layer at field and Add / Remove / Move controls provide numerical alternatives.
2. **Snap** places boundaries at station-gap midpoints. **Split into 4** supplies an initial four-layer arrangement. It is a starting model for inspection.
3. Read the Layers table for top, base, thickness and number of contributing stations. A useful velocity fit needs enough independent time-depth information within its layer.
4. Adjust boundaries while watching the points and fitted lines. Use **Undo** when a trial split makes the interpretation worse. Keep the plot zoom focused on the transition being reviewed.

<a href="images/05-layer-boundaries.png"><img src="images/05-layer-boundaries.png" width="900" alt="Layer controls provide boundary depth, add, remove, snap and split actions."></a>

*Add and Remove edit individual interfaces. Snap and Split into 4 act on the layer arrangement.*

**Check** · The selected layering is reflected simultaneously in the plot bands and Layers table.

[↑ Contents](#guide-contents) · [Read the station-by-station corrections](#topic-corrections) · [Give each reading its own layering](#topic-own-layerings)

<a name="topic-own-layerings"></a>

## Give each reading its own layering

*Velocity window &gt; Layers &gt; Layering / Copy from*

1. Choose whose layering is on screen. First arrival, first peak, first trough and average can have different boundaries because their travel-time trends differ.
2. Use **Copy from** to start the selected reading from another interpretation. Copying supplies a starting set of boundaries. Then refine the selected reading as needed.
3. Do not confuse selecting a visible layering with selecting the reading used by the report. Best in the velocity-range controls is linked to the Report reading choice.
4. When comparing readings, inspect both their own layerings and the common Best layering used by a range calculation. The question being answered changes when the partition changes.

<a href="images/06-own-layerings.png"><img src="images/06-own-layerings.png" width="900" alt="The Layering selector and Copy from control are adjacent on the Layers ribbon."></a>

*Check the active name under Layering before using Copy from.*

**Check** · The **Layering** selector names the interpretation whose boundaries are being edited.

[↑ Contents](#guide-contents) · [Place and refine layer boundaries](#topic-layer-boundaries) · [Follow the crossing of adjacent trendlines](#topic-crossings)

<a name="topic-crossings"></a>

## Follow the crossing of adjacent trendlines

*Velocity window &gt; Layers &gt; Boundaries at line crossings*

1. Choose the reading whose fitted lines should define the crossings, then enable **Boundaries at line crossings**.
2. A boundary moves only when the adjacent lines cross within the allowable gap between their edge picks. Read the status message to see which boundaries moved.
3. These boundaries follow changes in the picks. While this mode is on, direct manual layer edits ask to release the held arrangement first.
4. Inspect the fitted lines and boundary labels after enabling the mode. A crossing is a feature of the current fits. It is not independent confirmation of a geological contact.

<a href="images/07-crossings.png"><img src="images/07-crossings.png" width="900" alt="Fitted segments intersect where eligible layer boundaries can be repositioned."></a>

*Inspect where the fitted segments intersect in relation to the nearest stations.*

**Check** · The crossing exercise recalculates eligible boundary positions and records the resulting analysis.

[↑ Contents](#guide-contents) · [Give each reading its own layering](#topic-own-layerings) · [Extend fitted lines to chosen interfaces](#topic-extended-lines)

<a name="topic-extended-lines"></a>

## Extend fitted lines to chosen interfaces

*Velocity window &gt; Layers &gt; Extend trendlines to layer boundaries*

1. Enable Extend trendlines to project the fits beyond the first and last included points to the chosen boundaries.
2. Move an interface within its permitted station gap, for example to compare it with a known boring-log boundary. In this mode, retaining the same fit members keeps the slope unchanged.
3. Away from a line crossing, adjacent fits may reach the same depth at different times. That visible step is informative and should not be hidden by an unexplained adjustment.
4. Switching from crossings to extended lines starts from the crossing positions, then returns boundary placement to the analyst.

<a href="images/08-extended-lines.png"><img src="images/08-extended-lines.png" width="900" alt="The time-depth trend lines extend toward their adjacent layer boundaries."></a>

*Extending the fitted segments makes it easier to compare neighboring slopes at each boundary.*

**Check** · The plot displays extended fits while retaining the current layer membership.

[↑ Contents](#guide-contents) · [Follow the crossing of adjacent trendlines](#topic-crossings) · [Exclude, share or locate a point](#topic-point-use)

<a name="topic-point-use"></a>

## Exclude, share or locate a point

*Velocity &gt; Travel times &gt; Use · point context menu*

1. Clear Use to set a station aside for the selected reading. The pick remains stored and exportable. Only its participation in the fit changes.
2. At a layer edge, the point context menu can include that station in the neighboring layer as well. A shared boundary is marked on the plot. Unshare chooses the layer that should stop using it.
3. Use the reveal-on-gather action to return to the waveform behind a suspicious point. Check the raw arrival interpretation before deciding to exclude it.
4. Exclusion and sharing are interpretive choices. Record the reason, check the affected slope, and use **Undo** to compare with the previous result.

> [!WARNING]
> The exercise toggled exclusion. Shared points were present in the saved worked interpretation. Adding and removing a new shared point was source-inspected.

<a href="images/09-point-use.png"><img src="images/09-point-use.png" width="900" alt="An empty Use checkbox at station 9 leaves the adjacent stations checked."></a>

*Station 9 is excluded from the fit. Neighboring stations remain selected. The pick itself is retained.*

**Check** · The station-`9` exclusion exercise leaves its pick present while changing its analysis-use state.

[↑ Contents](#guide-contents) · [Extend fitted lines to chosen interfaces](#topic-extended-lines) · [Compare all four velocity methods](#topic-velocity-methods)

<a name="topic-velocity-methods"></a>

## Compare all four velocity methods

*Velocity window &gt; Methods*

1. **Direct (slope)** fits depth on corrected vertical time within each layer. Its slope is the layer velocity, matching the trendline orientation used by the workbook.
2. **ASTM interval** uses raypath and travel-time differences between stations. **Refracted ray** uses the application’s layered refracted-path treatment. **Smoothed interval** fits across a rolling station window.
3. When **Smoothed interval** is on, choose the station-window width. More stations stabilize the trend but can blur a thin layer.
4. Compare the profiles and table values together. Agreement supports consistency. Disagreement directs attention to picks, offsets, layering and the assumptions of each method. The report workbook offers Direct and ASTM as final-method choices.

<a href="images/10-velocity-methods.png"><img src="images/10-velocity-methods.png" width="900" alt="Four velocity profiles share a depth scale with the first-arrival fit."></a>

*The four profiles use different line styles. Compare the steps on the right at a common depth.*

**Check** · All four methods are available together in the analysis view.

[↑ Contents](#guide-contents) · [Exclude, share or locate a point](#topic-point-use) · [See one pick change a layer velocity](#topic-live-analysis)

<a name="topic-live-analysis"></a>

## See one pick change a layer velocity

*Pick &gt; Gather, with the Velocity window open*

1. Start with S first arrival and the Direct method. Keep both windows open and locate station `9` near `8.85 m`.
2. Move the station `9` marker slightly later. In this trial, the original time of `35.2510 ms` changed to `35.9883 ms`. The fitted velocity for that layer fell from `437.71` to `380.71 m/s`.
3. Read the change in the plot and in the Layers table. The plot rounds the velocities to `438` and `381 m/s`. The change of about `13`% measures sensitivity to this one picking decision.
4. Choose **Undo**, then **Redo** to compare the two states. **Undo** the trial again before saving. This keeps the original interpretation for the report.

<a href="images/11-live-analysis.png"><img src="images/11-live-analysis.png" width="900" alt="After the trial edit, the fourth layer reads 381 m/s and the step at the right moves left."></a>

*The trial fit reads 381 m/s in the fourth layer. Compare the same interval with the 438 m/s fit in the four-method view.*

**Check** · **Undo** restores `35.2510 ms` and `437.71 m/s`. **Redo** returns the trial pick to `35.9883 ms` and the fitted velocity to `380.71 m/s`.

[↑ Contents](#guide-contents) · [Place, move and remove exact picks](../picking/README.md#topic-place-picks) · [Compare all four velocity methods](#topic-velocity-methods) · [Build Low, Best and High ranges](#topic-velocity-ranges) · [Read the result you can share](../reporting/README.md#topic-finished-result)

<a name="topic-velocity-ranges"></a>

## Build Low, Best and High ranges

*Velocity window &gt; Layers &gt; Velocity range*

1. Choose Best, which is the reading selected for the report. The range is evaluated in Best’s layering and the report’s selected method.
2. **From pick sets** takes the slowest and fastest included reading velocities. The fixed rules apply plus/minus a percentage or velocity. Pick accuracy explores the effect of a specified timing error.
3. Select one or several layer rows to customize the counted readings for those layers. With no selected row, the inclusion choice is general. Type Low or High in the table for a deliberate manual override.
4. Inspect warning markers when a counted reading is poorly constrained by tightly spaced times. These ranges describe the selected readings or pick accuracy. They do not include shared errors in geometry or triggering.

<a href="images/12-velocity-ranges.png"><img src="images/12-velocity-ranges.png" width="900" alt="The Layers table displays low, best and high bounds for the first-arrival model."></a>

*Read across each layer to compare the bounds with the best estimate and the selected method.*

**Check** · For the first S layer, `±0.40 ms` pick accuracy gives about `266` / `291` / `321 m/s` for Low / Best / High.

[↑ Contents](#guide-contents) · [See one pick change a layer velocity](#topic-live-analysis) · [Decide which readings count in a range](#topic-range-selection)

<a name="topic-range-selection"></a>

## Decide which readings count in a range

*Velocity window &gt; Layers &gt; From pick sets*

1. Set **Velocity range** to **From pick sets** and inspect **Range with**. Best always contributes. The additional checked readings can widen the envelope.
2. Select a layer in the table to make a local inclusion choice. A layer with its own selection is distinguished from the general rule.
3. Read the warning thresholds expressed as a percentage at a stated timing uncertainty. A warning asks for review. It does not silently remove the reading.
4. If a reading has fewer than two usable picks in a layer, it cannot constrain that fitted range in the same way as a populated reading. Read the explanatory notes instead of treating a dash as a zero velocity.

<a href="images/13-range-selection.png"><img src="images/13-range-selection.png" width="900" alt="Range controls determine which readings contribute to the bounds."></a>

*Use the range controls to inspect which readings contribute at a particular depth.*

**Check** · The range controls distinguish general reading choices from the choices for selected layers.

[↑ Contents](#guide-contents) · [Build Low, Best and High ranges](#topic-velocity-ranges) · [Run the profile back to predicted times](#topic-travel-time-check)

<a name="topic-travel-time-check"></a>

## Run the profile back to predicted times

*Velocity window &gt; Check · Travel times*

1. Enable **Straight path**, **Refracted path** or both. The app predicts arrivals from the interpreted profile and compares them with the reading shown in **Travel times**.
2. Read the predicted-minus-picked residual. A positive value means the model arrives later. A negative value means it arrives earlier.
3. Use the maximum and mean residual summary, then inspect the station columns to locate the mismatch. Compare both path assumptions when the source offset or velocity contrast matters.
4. The prediction is an internal consistency check built from the current interpretation. It helps locate questionable layers or picks, but it does not turn an underconstrained fit into independent validation.

<a href="images/14-travel-time-check.png"><img src="images/14-travel-time-check.png" width="900" alt="The check view compares predicted travel times with the observed arrivals."></a>

*Compare the path predictions with the measured points along the depth axis.*

**Check** · Both path predictions and their residuals appear in the plot/table without changing the picks.

[↑ Contents](#guide-contents) · [Decide which readings count in a range](#topic-range-selection) · [Combine P and S interpretations](#topic-poisson)

<a name="topic-poisson"></a>

## Combine P and S interpretations

*Velocity window &gt; Poisson*

1. Choose the P and S readings in the selectors beneath the Poisson table. Confirm they describe the same survey and geometry.
2. The table uses the union of their layer boundaries, so a layer boundary present in either wave can create a row. It is normal for this table to have more rows than one wave alone.
3. Read Vs, Vp and ν together. The app calculates `ν = (Vp² - 2Vs²) / [2(Vp² - Vs²)]`. With both first-arrival readings selected, the first interval gives Vs about `291 m/s`, Vp about `697 m/s` and ν about `0.395`.
4. A missing or unsuitable wave result prevents a meaningful paired value. Inspect the underlying P and S fits before interpreting an unusual ratio.

<a href="images/15-poisson.png"><img src="images/15-poisson.png" width="900" alt="The layer table pairs shear and compressional velocities with the calculated Poisson ratio."></a>

*A row starts wherever either wave introduces a boundary. Check both selected readings before comparing ratios.*

**Check** · Independent evaluation of the Poisson formula agrees with the exported analysis values.

[↑ Contents](#guide-contents) · [Run the profile back to predicted times](#topic-travel-time-check) · [Control what is shown and how it looks](#topic-appearance) · [Read the summary and its depth coverage](../reporting/README.md#topic-report-table)

<a name="topic-appearance"></a>

## Control what is shown and how it looks

*Velocity window &gt; Show and Look*

1. Show switches slopes, layer shading, the velocity-range band and hover readout. These help focus attention without changing the measured times.
2. Look controls line appearance, colors, widths, styles and markers, plus legend and grid settings. Select the intended line before editing its appearance.
3. Click a layer-color swatch in the Layers table to change a layer’s shading. **Reset layer colors** restores the default palette. **Undo** reverses style edits tracked by the state.
4. Keep method distinctions legible when several readings are shown. Use color and line pattern together, and check the appearance again in the final publication figure. Save the project to continue with the report guide.

<a href="images/16-appearance.png"><img src="images/16-appearance.png" width="900" alt="The Look ribbon contains separate style and display controls."></a>

*Use Look to distinguish the readings visually while keeping their calculated values fixed.*

**Check** · The Look section presents the style controls separately from the analysis methods.

[↑ Contents](#guide-contents) · [Combine P and S interpretations](#topic-poisson) · [Preview the complete figure set](../reporting/README.md#topic-figure-workspace)

---

[← 01 · From field records to arrival picks](../picking/README.md) · [All guides](../README.md) · [03 · From interpretation to report →](../reporting/README.md)
