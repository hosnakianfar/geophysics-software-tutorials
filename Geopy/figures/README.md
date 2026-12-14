# 03 · Annotations and publication figures

[Download PDF (18 pages)](pdf/Geopy_03_Figures.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Open a built project with a styled section. Add a synthetic log and note, compare interpolation at crossings, then export individual figures or a batch of saved views.

Use a separate copy for annotations. The borehole, material properties and geophone positions are fictional. Field-derived resistivity is preserved.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="The annotation example adds geophone markers, a point note and a synthetic two-layer log to Line A."></a>

*The annotation example adds geophone markers, a point note and a synthetic two-layer log to Line A.*

<a name="guide-contents"></a>

## Contents

**Notes and boreholes**

- [Pin a note to a point in one section](#topic-section-notes)
- [Create reusable material styles](#topic-materials)
- [Place a fictional borehole beside a section](#topic-boreholes)
- [Enter the layers from top to bottom](#topic-borehole-properties)
- [Explain material styles with a legend](#topic-borehole-legend)
- [Reuse a section style without copying the data](#topic-style-presets)
- [Review the finished annotation lab](#topic-annotation-result)

**From scene to page**

- [Manage visibility and recover a removed line](#topic-visibility)
- [Resolve crossings in a static fence plot](#topic-native)
- [Compose an annotated figure in metres](#topic-layout)
- [Save two angles and export a batch](#topic-views)
- [Export the 3D figure and all four sections](#topic-export)
- [Choose Google Earth and interactive delivery deliberately](#topic-earth-export)

**Repeatable delivery**

- [Save a project and verify recovery](#topic-save-reopen)
- [Repeat the build and exports from a terminal](#topic-batch-cli)
- [Inspect the deliverable as a reader](#topic-finish)

<a name="topic-section-notes"></a>

## Pin a note to a point in one section

*Select Line A &gt; Properties &gt; 2D Notes*

1. On a copy of Line A choose **Add Note**. Enter Illustrative note, Distance = `115` and Elevation = `66` in the current feet display.
2. Set Label offset X = `-45` and Y = `12`, enable Show arrow and use a `10`-pt font. The point stays fixed while the offsets move the label away from the colored feature.
3. Review the arrow and text in the full-resolution export. Use neutral wording unless the note is supported by independent interpretation. Here it is intentionally descriptive only.

<a href="images/02-section-notes.png"><img src="images/02-section-notes.png" width="900" alt="Distance/elevation anchor and label offsets for the illustrative section note."></a>

*Distance/elevation anchor and label offsets for the illustrative section note.*

**Check** · The exported note points to the requested section coordinate and survives saving/reopening.

[↑ Contents](#guide-contents) · [Read a complete 2D section](../sections/README.md#topic-section-preview) · [Define and validate geophone geometry](../sections/README.md#topic-geophones)

<a name="topic-materials"></a>

## Create reusable material styles

*Project &gt; Properties &gt; Features &gt; Materials*

1. Choose Add Material. Create Demo sand with plot label Demo sand, color &#35;d9c778, dots texture and full opacity. Add Source = Illustrative only as an optional property.
2. Create Demo clay with color &#35;7cb7ba and horizontal texture. Materials define names and appearance for borehole layers. Resistivity colors do not automatically assign these materials.
3. Use Save Material Pack to write the reusable library. Load a pack to reuse styles in another teaching project. Review the material names before assigning them to a borehole.

<a href="images/03-materials.png"><img src="images/03-materials.png" width="900" alt="Material definition with a clear illustrative provenance property."></a>

*Material definition with a clear illustrative provenance property.*

**Check** · Two explicitly fictional material styles are available in the borehole layer dropdowns.

[↑ Contents](#guide-contents)

<a name="topic-boreholes"></a>

## Place a fictional borehole beside a section

*Select Line A &gt; Properties &gt; Boreholes*

1. Choose **Add Borehole** and name it `Demo BH-1`. Set Input unit = ft, Distance = `185`, End depth = `30` and Strip width = `4`. Keep Show this borehole enabled.
2. The borehole is referenced to the line terrain at its selected distance. Its own input unit is converted to the plot unit automatically. Its end depth is below ground, not an absolute elevation.
3. Set label offsets X = `14` and Y = `4`, size `10` pt. Review opacity, leader color and width so the log is legible but does not obscure a large part of the section.

<a href="images/04-boreholes.png"><img src="images/04-boreholes.png" width="900" alt="Borehole placement and display settings. Scroll down for layer definitions."></a>

*Borehole placement and display settings. Scroll down for layer definitions.*

**Check** · A `30`-ft illustrative log is positioned at distance `185 ft`, with a separate label and leader.

[↑ Contents](#guide-contents)

<a name="topic-borehole-properties"></a>

## Enter the layers from top to bottom

*Line &gt; Boreholes &gt; scroll to Layers and layer properties*

1. Add the first layer with End depth = `10` and material Demo sand. Add the second with End depth = `30` and material Demo clay. Enter each layer’s ending depth. Start depth and start elevation are derived.
2. Select a layer to edit its properties. The lab attaches Example N = `8` to the first layer solely to demonstrate property storage. It is fabricated and is not a field measurement or a derived resistance value.
3. Use the shown-property controls to choose which fields appear in a log. Divider visibility, line width, color and dash control the separators between displayed property columns. Keep layer depths ordered and within the intended log extent.

<a href="images/05-borehole-properties.png"><img src="images/05-borehole-properties.png" width="710" alt="Both layer rows are visible: ending depth, derived start depth/elevation and assigned material."></a>

*Both layer rows are visible: ending depth, derived start depth/elevation and assigned material.*

<a href="images/06-borehole-properties.png"><img src="images/06-borehole-properties.png" width="900" alt="Selected first-layer property: Example N = 8 is fabricated for this demonstration."></a>

*Selected first-layer property: Example N = 8 is fabricated for this demonstration.*

**Check** · The log has two ordered layers, `0-10` and `10-30 ft`, with the selected material styles.

[↑ Contents](#guide-contents)

<a name="topic-borehole-legend"></a>

## Explain material styles with a legend

*Line &gt; 2D Style &gt; Borehole Legend*

1. Enable Show the borehole material legend. In the lab, use Position = bottom, Layout = horizontal list, Font size = `10` and show the label property.
2. Choose a table layout and column count for a larger library. Adjust swatch size, opacity, font and optional table grid lines. Select which material properties should be written alongside the swatches.
3. Export and inspect the whole page. Demo sand and Demo clay must match the borehole fills. The legend identifies the synthetic log styles, not the resistivity palette.
4. **Save legend settings** stores a `.bh-legend.json` preset. Use **Load legend settings** to reuse the layout. Confirm that its selected properties exist in the target material library.

<a href="images/07-borehole-legend.png"><img src="images/07-borehole-legend.png" width="900" alt="The material legend is a dedicated section-style subtab."></a>

*The material legend is a dedicated section-style subtab.*

**Check** · The annotation export has two readable material swatches below the section.

[↑ Contents](#guide-contents)

<a name="topic-style-presets"></a>

## Reuse a section style without copying the data

*2D Section Style &gt; Save Style / Load Style*

1. Choose **Save Style** to write the current editor settings to a JSON preset. Include the annotation exercise’s terrain markers, axes, crossings and legend appearance.
2. **Load Style** restores those style controls. In the project editor, review the draft and use Apply style to with an explicit scope. In a line’s enabled 2D Style override, changes are applied to that line.
3. A style preset does not contain DAT measurements, boreholes, section-note text or geophone geometry. Use the saved project for the complete example. Material and geophone packs are separate reusable files.

> [!WARNING]
> Preset saving was exercised. Loading was inspected in source. Complete project reopen was used to verify the delivered example.

**Check** · You can reuse the presentation while keeping each project’s measurements and overlays explicit.

[↑ Contents](#guide-contents)

<a name="topic-annotation-result"></a>

## Review the finished annotation lab

*2D Section → annotated Line A export*

1. Check the smooth resistivity section first, then identify the terrain markers, Line D crossing, illustrative point note and `Demo BH-1` log. Each overlay has a distinct visual purpose.
2. Confirm the two material swatches, readable four-tick resistivity bar, feet labels and complete blanking footprint. The borehole, its properties and the geophone positions were created only for this demonstration.
3. Save a separate annotated project. Reopen it to check the overlay positions. Return to the original project for the simpler four-line comparison.

<a href="images/08-annotation-result.png"><img src="images/08-annotation-result.png" width="900" alt="Completed optional lab: 4 x 4 gridding, point note, 12 illustrative markers, a synthetic two-layer log and its material legend."></a>

*Completed optional lab: 4 x 4 gridding, point note, 12 illustrative markers, a synthetic two-layer log and its material legend.*

**Check** · The finished figure demonstrates the additional features without implying that fictional overlays are field evidence.

[↑ Contents](#guide-contents)

<a name="topic-visibility"></a>

## Manage visibility and recover a removed line

*Lines tree. Edit. View. Help*

1. Selecting a tree row chooses its Properties page. Checking or unchecking its box controls visibility. Expand a line to find the resistivity surface, top-surface line and BLN border children.
2. Right-click a line and choose Remove line to remove it from the project. View → Restore Removed Lines recovers removed entries. To hide a line temporarily, clear only its checkbox.
3. Use Edit → **Undo** or **Redo** for supported edits. Pin or resize the side panels. View → **Show Hover Hints** controls field guidance. Open Help → How to Use / Data Requirements to check input formats.

> [!WARNING]
> Selection and **Undo**/**Redo** were exercised. Remove/restore and every visibility combination were not exhaustively runtime-tested.

**Check** · Selection, visibility and removal are treated as different actions, and the delivered main case retains all four lines.

[↑ Contents](#guide-contents)

<a name="topic-native"></a>

## Resolve crossings in a static fence plot

*Export &amp; Figures → 3D figure interpolation*

1. Select Project gridding to follow the project and line overrides. Use Bounded linear (original samples) to interpolate within neighboring sample values independently of the display grid.
2. Inspect the terrain edge and lower BLN boundary at the final DPI. The static renderer chooses the front section at each crossing pixel. A preview may order whole cells instead.
3. Compare the two runs at the same camera angle and limits. Switching the static interpolation setting leaves the interactive scene and the 2D style unchanged. Save the choice before capturing a view.

> [!NOTE]
> PDF and SVG use the export DPI for panel faces and strokes. Text and axes are drawn separately.

<a href="images/09-native.png"><img src="images/09-native.png" width="900" alt="Current bounded-linear export at 22° elevation and −58° azimuth. The local plan geometry is fictional and the display aspect is unequal."></a>

*Current bounded-linear export at 22° elevation and −58° azimuth. The local plan geometry is fictional and the display aspect is unequal.*

**Check** · Line D passes across the three parallel panels. Faces stop at the terrain and BLN boundaries. The axes remain in feet and the common legend spans `10` to `2000` Ω·m.

[↑ Contents](#guide-contents)

<a name="topic-layout"></a>

## Compose an annotated figure in metres

*5. Export &amp; Figures → Final Layout / Annotate… (Ctrl+L)*

1. For this optional layout, select the project root, Render &gt; Render Flags &gt; Output Unit = m. Under Axes &gt; Vertical Axis, change the custom title to Relative elevation (m). Keep the camera at `22` / `-58` degrees. Custom axis titles do not update automatically when units change.
2. Open **Final Layout**. Choose **Add Text**, enter Demonstration geometry and set `12` pt. Check the base camera after dragging. If the scene moves, choose Apply &amp; Close and reopen the layout to restore the configured camera.
3. Export Figure writes PNG, PDF or SVG. Inspect the four labels, annotation, metre axes and legend. Widen the layout if the vertical title meets the colorbar. Restore Output Unit = ft and Relative elevation (ft) for the original view.

> [!WARNING]
> The earlier feet layout misplaced labels. The illustrated layout uses metres. Inspect each label after a unit change, especially when reopening an older project.

<a href="images/10-layout.png"><img src="images/10-layout.png" width="900" alt="Current Final Layout with local axes in metres. A wide canvas leaves room for the elevation ticks and the resistivity scale."></a>

*Current Final Layout with local axes in metres. A wide canvas leaves room for the elevation ticks and the resistivity scale.*

**Check** · The page note and all four labels are visible. The relative elevation axis is separate from the logarithmic colorbar.

[↑ Contents](#guide-contents)

<a name="topic-views"></a>

## Save two angles and export a batch

*Plot View → 3D Model → Capture View / Export &amp; Figures → Saved 3D views*

1. Set the visible lines, palette, angle and static interpolation before **Capture View**. Rotate to a second angle and capture again. Double-click a name to rename the view.
2. Use **Select None**, check the desired rows and choose **Quick PNG** for the original screenshot. Publication redraws at the saved angle as PNG or PDF with its own axes. Both writes the screenshot and a new figure.
3. Choose **Export Selected** and a folder. Inspect Export result and hover for details. Duplicate names are numbered. Cancel retains completed files and may wait for a running render.
4. **Remove Selected** affects the saved list only. `Ctrl+Z` restores removed entries and `Ctrl+Y` repeats the removal. Files on disk and Files this session remain available.

> [!WARNING]
> The saved list and project round trip were checked. Export and cancellation options follow the current interface. Recapture old logarithmic screenshots before relying on their tick spacing.

<a href="images/11-views.png"><img src="images/11-views.png" width="810" alt="Two Matplotlib views restored from a .geopy project. Both rows are checked for a dual export."></a>

*Two Matplotlib views restored from a .geopy project. Both rows are checked for a dual export.*

**Check** · Two selected views reopen with four lines each. In Both mode expect a `_screen.png` and a `_figure.png` or `_figure.pdf` for each successful view.

[↑ Contents](#guide-contents) · [Save a project and verify recovery](#topic-save-reopen)

<a name="topic-export"></a>

## Export the 3D figure and all four sections

*5. Export &amp; Figures → Export Publication Figure… / Export 2D Section(s)…*

1. Export Publication Figure writes PNG, PDF or JPEG. KML/KMZ are separate geospatial delivery options. A .view.json sidecar records presentation settings alongside the ordinary figure export.
2. For the batch, choose Export 2D Section(s), check Line A through Line D, select an output folder and confirm. The worker writes one full-resolution section per selected line. The file list on Export &amp; Figures records outputs produced in this session.
3. Open the actual image after export. Check all four labels, complete axes, feet units, shifted elevation label, palette and legend. The display aspect is deliberately non-isometric. The custom **Final Layout** export is the route for the placed annotation.

> [!WARNING]
> The HTML export is structurally checked. Browser behavior was not verified. See the next procedure for Google Earth delivery.

<a href="images/12-export.png"><img src="images/12-export.png" width="630" alt="Select the intended line scope before batch export. The machine-specific output path is masked."></a>

*Select the intended line scope before batch export. The machine-specific output path is masked.*

**Check** · Compare the 3D figure, all four sections and the annotated Line A export. The cached source retains `6,484` finite cells. Gridded rendering contains `81,320` finite samples.

[↑ Contents](#guide-contents)

<a name="topic-earth-export"></a>

## Choose Google Earth and interactive delivery deliberately

*Export Figure / Google Earth &gt; KML or KMZ*

1. KML describes geographic geometry. KMZ compresses that delivery. The export dialog offers a full-resolution file and an optional lightweight overview. Review the export-only vertical exaggeration before confirming.
2. The lightweight test used a `2,000`-cell budget per line and vertical exaggeration `1`. All positions are fictional. KML and KMZ use geographic positions and metric altitudes relative to ground.
3. For an interactive figure export a Plotly HTML view and open it in a compatible browser. Check the camera, scale and labels. Verify any geographic delivery in the intended GIS before sharing it.

> [!WARNING]
> KMZ archive/coordinate structure was checked. Google Earth placement and browser interaction were not exercised.

**Check** · The overview KMZ contains parseable KML with the four anonymous line IDs. It is not represented as a checked real-world site location.

[↑ Contents](#guide-contents)

<a name="topic-save-reopen"></a>

## Save a project and verify recovery

*File → Save Project / Save Project As / Autosave*

1. Choose **Save Project** (`Ctrl+S`) to store the current Data tab, point selections, view and captures in one `.geopy` file. **Save Project As** (`Ctrl+Shift+S`) makes a second copy. **Save Config** and **Save View File** retain separate portable recipes.
2. Save once before relying on Autosave. The default interval is three minutes, adjustable from `1` to `60` minutes. After reopening, the first autosave keeps the version you opened as a sibling .bak.geopy file. Open the backup and use **Save Project As** for recovery.
3. Use **File** → **Open Project**. Check line IDs, units, gridding, camera, colorbar, notes and saved views. Check the log, materials and geophone layout on the annotation copy. If paths have moved, browse to relink and rebuild.
4. Keep raw inputs, terrain, BLN, coordinate table, palette and cache separately. A screenshot may still work when the source has changed. Recapture the rebuilt view for a new publication render.

> [!WARNING]
> Discard returns to the most recent save, which can be an autosave. Projects and backups can contain coordinates and readable paths. Keep them private.

**Check** · The current four-line test reopened with both saved angles. Compare their line lists and names before exporting.

[↑ Contents](#guide-contents)

<a name="topic-batch-cli"></a>

## Repeat the build and exports from a terminal

*Configured application environment → geopy command*

1. Substitute your own configuration name and dataset location. Run `geopy build --config survey.json`. Relative inputs resolve from the configuration folder.
2. Run `geopy verify --dataset dataset.npz --verbose` and `geopy info --dataset dataset.npz`. Check the panel names, geometry and blanking before rendering.
3. Use `geopy render --dataset dataset.npz --output fence.png --view-file survey.view.json`. Choose --multiview for several angles. Use --backend plotly for HTML or --backend kml for geographic output with the matching filename.
4. Use `geopy render-section --dataset dataset.npz --out-dir sections --suffix .pdf` for separate profiles. Choose .png or .svg as needed. Select specific IDs with --lines.

> [!WARNING]
> These commands follow the application parser. The four-line rebuild and new renders in this guide used the Python functions.

**Check** · Each section has the intended units, scale, terrain and mask. Compare the gridding report with the saved view.

[↑ Contents](#guide-contents)

<a name="topic-finish"></a>

## Inspect the deliverable as a reader

*Compare the 3D publication figure with individual 2D sections*

1. Start with the overall 3D arrangement, then use a 2D section to inspect detail without perspective. The common logarithmic color scale makes the four panels visually comparable. Values above `2000` ohm-metres saturate at the top color.
2. Confirm that blanking boundaries remain visible and every caption states the coordinate and elevation conventions. The sample preserves field-derived values but intentionally replaces the real site geometry and datum.
3. Compare the final output with the archived settings. Record the ranges, scale, units, grid calculation, visible lines and camera. Include the section overlays only when the caption explains their origin.

<a href="images/13-finish.png"><img src="images/13-finish.png" width="900" alt="Delivered smooth four-line figure in feet. Global linear gridding is 4 x 4. Plan coordinates are fictional, elevation is shifted and display aspect is non-isometric."></a>

*Delivered smooth four-line figure in feet. Global linear gridding is 4 x 4. Plan coordinates are fictional, elevation is shifted and display aspect is non-isometric.*

**Check** · A reader can identify the input quantity, terrain reference, interpolation method, display scale and limitations of the example.

[↑ Contents](#guide-contents) · [Check the calculation behind the image](../gridding/README.md#topic-grid-report) · [Draw filled contours at native sample positions](../sections/README.md#topic-contours)

---

[← 02 · Fence plots and cross-sections](../sections/README.md) · [All guides](../README.md)
