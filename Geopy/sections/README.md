# 02 · Fence plots and cross-sections

[Download PDF (25 pages)](pdf/Geopy_02_Sections.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Start with a built project. Align the camera, axes and logarithmic color scale across lines. Compare a grid with native filled contours and check a crossing in section.

Choose a project with at least one panel. Use two intersecting lines to follow the crossing example. All plan positions here are illustrative.

<a name="guide-contents"></a>

## Contents

**Perspective and scale**

- [Inspect the 3D arrangement](#topic-camera)
- [Style Easting and Northing independently](#topic-horizontal-axes)
- [Separate vertical display from physical units](#topic-vertical-axis)
- [Use a comparable color scale](#topic-color-scale)
- [Check the palette before comparing lines](#topic-palette)
- [Make the logarithmic colorbar readable](#topic-colorbar-ticks)
- [Place a global, group or individual colorbar](#topic-colorbar-placement)

**Groups and scene features**

- [Assign a shared scale to a group](#topic-groups)
- [Highlight a value with an isoline](#topic-isolines)
- [Apply a feature to the members of a group](#topic-group-features)
- [Customize a 3D line label](#topic-line-labels)
- [Style terrain and blanking borders in 3D](#topic-model-lines)
- [Understand the Render Flags tab](#topic-render-flags)
- [Add a note in 3D scene coordinates](#topic-scene-notes)

**Sections and crossings**

- [Read a complete 2D section](#topic-section-preview)
- [Apply a section style deliberately](#topic-section-style)
- [Choose the scope and verify Undo](#topic-apply-scope)
- [Draw filled contours at native sample positions](#topic-contours)
- [Control terrain, blanking and surface markers](#topic-terrain-markers)
- [Define and validate geophone geometry](#topic-geophones)
- [Tune distance ticks and grid lines](#topic-section-distance)
- [Control the section’s vertical axis](#topic-section-vertical)
- [Show where another line crosses the section](#topic-section-crossings)

<a name="topic-camera"></a>

## Inspect the 3D arrangement

*3. Plot View → 3D Model. Project root → Properties → View*

1. Select the Geopy Showcase root in Lines. Use Camera elevation `22`° and azimuth `-58`° for the opening view. The View menu also provides oblique-sw, oblique-nw, side and top presets.
2. Use Aspect Ratio E = `1.50`, N = `1.10` and Z = `0.65` for this case. These are display proportions. They do not change the stored geometry and should not be interpreted as a measured slope or a calibrated vertical-exaggeration factor.
3. Rotate and compare the parallel lines with transverse Line D. Remember that this crossing arrangement was created for demonstration. Inspect the 2D sections for values and use the publication export for the final axes and legend.

> [!WARNING]
> The earlier fallback screenshot uses projected metres. Current versions support Local, UTM and Geographic display in both previews. Live Plotly interaction was not tested for this guide.

<a href="images/01-camera.png"><img src="images/01-camera.png" width="900" alt="Three parallel sections intersect one transverse section in a perspective view."></a>

*Earlier Matplotlib preview in projected metres. The publication figures use their own display settings.*

**Check** · Three parallel panels and one transverse panel are visible. Camera changes affect the view, not the source resistivity values.

[↑ Contents](#guide-contents) · [Build the four panels and read the checks](../gridding/README.md#topic-build-model)

<a name="topic-horizontal-axes"></a>

## Style Easting and Northing independently

*Project &gt; Properties &gt; Axes &gt; Easting / Northing*

1. Select the axis tab before editing. Set an axis title, title size, bold style, major interval, minor divisions, tick direction/length, label decimals, font and label size.
2. Use the major and minor grid controls to choose visibility, line style, color and width. Keep a restrained grid so it supports distance reading without covering the sections.
3. Coordinate Mode and Output Unit live under Render &gt; Render Flags. Custom title text does not update automatically when units change. Update titles and inspect an exported figure.
4. In Local mode, Reverse Local X Axis and Reverse Local Y Axis change the displayed directions independently. Check the end labels against the same crossing after each change.

> [!NOTE]
> Local X and Y subtract the smallest visible Easting and Northing independently. Hiding a line can move this origin. Geographic display uses longitude and latitude in degrees. Switching into or out of this mode resets horizontal limits and tick spacing to automatic.

<a href="images/02-horizontal-axes.png"><img src="images/02-horizontal-axes.png" width="900" alt="Easting controls. Northing exposes the corresponding independent settings."></a>

*Easting controls. Northing exposes the corresponding independent settings.*

**Check** · Each horizontal axis has a deliberate title and legible ticks in the exported figure.

[↑ Contents](#guide-contents)

<a name="topic-vertical-axis"></a>

## Separate vertical display from physical units

*Project &gt; Properties &gt; Axes &gt; Vertical Axis. View &gt; Aspect*

1. Choose elevation or depth display deliberately. The illustrated case uses shifted elevation, titled Relative elevation (ft). Depth display is a presentation convention and does not change the source DAT’s Z-mode interpretation.
2. Set vertical limits and tick styling only after reviewing the complete section range. Avoid clipping the lowest valid cells or terrain. Restore automatic bounds if the view hides data.
3. View &gt; Aspect controls the visual proportions of the 3D box. The showcase uses `1.5` · `1.1` · `0.65`, with camera elevation `22` and azimuth `-58` degrees. These proportions are not a claim of true geometric scale.

> [!NOTE]
> Depth labels measure down from the highest visible survey elevation. Enter manual vertical limits as elevations. A unit change converts limits, spacing and note positions. Review custom axis titles separately.

> [!WARNING]
> Saved elevation/aspect settings were inspected. Alternate depth displays and manual limits were not independently exercised.

<a href="images/03-vertical-axis.png"><img src="images/03-vertical-axis.png" width="900" alt="The vertical axis combines the display convention, title and tick controls."></a>

*The vertical axis combines the display convention, title and tick controls.*

**Check** · The vertical title, units, range and display aspect are explicit in the figure and caption.

[↑ Contents](#guide-contents)

<a name="topic-color-scale"></a>

## Use a comparable color scale

*Lines → Global color scale → Properties*

1. Use one global scale when comparing these four sections. Select Electrical Resistivity and viridis. The illustrated config defines a logarithmic range from `10` to `2000` ohm-metres. The global numerical limits are stored in the dataset recipe.
2. The color-scale node controls palette, contour bands, title, ticks and placement. Avoid reading equally spaced colors as equal resistivity increments on a logarithmic scale.
3. Line A contains values above `2000` ohm-metres (maximum `3105.73`). Those values use the upper color at this chosen display range. The stored data are unchanged. A color patch alone is not a unique soil or damage classification.

<a href="images/04-color-scale.png"><img src="images/04-color-scale.png" width="510" alt="The global scale editor. Its numerical limits come from the built dataset. Group and individual editors expose separate limits."></a>

*The global scale editor. Its numerical limits come from the built dataset. Group and individual editors expose separate limits.*

**Check** · The sections use the same viridis legend with the same `10-2000` logarithmic range and resistivity units.

[↑ Contents](#guide-contents) · [Separate clipping from color saturation](../gridding/README.md#topic-ranges)

<a name="topic-palette"></a>

## Check the palette before comparing lines

*Data → Scale.clr / Plot View → Lines → Color scale*

1. Use a built-in palette such as viridis for the baseline. Select Custom (.clr file) to use a Surfer palette. A group or individual scale can follow the Global colormap.
2. Check for a ColorMap header and at least two ordered stops from `0` to `100`. Use red, green and blue values between `0` and `255`. Alpha is optional. Repeated stop positions are allowed.
3. Open Build &amp; Check. A blank custom path gives an information message. A missing or invalid file gives a warning. Both cases use turbo on the affected scale. Rebuild after changing a path.
4. After replacing a file in place, reselect the palette or reopen the project and inspect the legend. Recapture any earlier angles whose stored colors no longer match.

> [!WARNING]
> The worked export uses viridis. Custom palette failure paths are described from the current controls.

**Check** · The legend and sections use the same stops. The log tick labels agree with the plotted range.

[↑ Contents](#guide-contents)

<a name="topic-colorbar-ticks"></a>

## Make the logarithmic colorbar readable

*Select Global color scale &gt; Properties &gt; Ticks*

1. Expand Ticks and Colorbar Ticks. Select Mode = explicit and enter one value per line: `10`, `100`, `1000` and `2000`. Select Format = value.
2. Set Label to Resistivity (ohm m), or use the Greek omega symbol as in the illustrated view. Keep the global scale logarithmic from `10` to `2000`. Out-of-range explicit tick values are silently omitted.
3. Auto uses the Frequency control. Step is for linear scales and is not supported for log scales. Contour bands = `0` gives a continuous palette. A positive count deliberately bins colors. It does not increase spatial smoothness.

<a href="images/05-colorbar-ticks.png"><img src="images/05-colorbar-ticks.png" width="900" alt="The saved explicit ticks remove the crowded automatic labels from the first edition."></a>

*The saved explicit ticks remove the crowded automatic labels from the first edition.*

**Check** · The main exports show four non-overlapping labeled ticks and a concise resistivity label.

[↑ Contents](#guide-contents)

<a name="topic-colorbar-placement"></a>

## Place a global, group or individual colorbar

*Color scale node &gt; Properties &gt; Placement*

1. Choose Dock side = right, left, top, bottom or free. Auto orientation follows the dock. Vertical and horizontal can be forced. Length, thickness and gap control the space the bar occupies.
2. Free placement uses normalized Free X and Free Y positions. For a group or individual scale, Use the global placement inherits the project placement. Clear it to provide a separate position.
3. Changing Data type selects resistivity, shear-wave velocity or P-wave velocity metadata and labeling conventions. It does not turn ERT values into a seismic velocity estimate. Keep Electrical Resistivity for this case.

> [!WARNING]
> The shared right-docked placement was exported. Free/different-side placement and alternate property types were source inspected.

<a href="images/06-colorbar-placement.png"><img src="images/06-colorbar-placement.png" width="900" alt="Placement controls are shared across global, group and individual color-scale nodes."></a>

*Placement controls are shared across global, group and individual color-scale nodes.*

**Check** · Each displayed scale is identifiable and its placement leaves all axes and section labels visible.

[↑ Contents](#guide-contents)

<a name="topic-groups"></a>

## Assign a shared scale to a group

*4. Groups → Add Group → line assignment table*

1. Save a copy before changing the global color scheme. In `4`. Groups choose **Add Group** and name it Comparison group.
2. Assign Line A and Line B to Comparison, C to Individual and D to Global. Expand each Color scale child to set its palette, limits, ticks and placement.
3. Group membership is exclusive: a line uses Global, one group or Individual. Rename changes the group name. Removing a populated group returns its members to Global. Reset removes all group/individual assignments after confirmation.
4. Reopen the common-scale project for the main comparison. Identical colors indicate comparable resistivity only when scales, transforms and units agree.

> [!WARNING]
> In the older walkthrough, a saved group could be absent from the tree. Temporarily editing the Render title, restoring it and using **Undo** and **Redo** refreshed the tree. Check actual membership before removing anything.

<a href="images/07-groups.png"><img src="images/07-groups.png" width="900" alt="One group, one individual scale and one global assignment, shown together for comparison."></a>

*One group, one individual scale and one global assignment, shown together for comparison.*

**Check** · The styling case assigns A/B to Comparison group, C to Individual and D to Global. The main case uses one common scale.

[↑ Contents](#guide-contents)

<a name="topic-isolines"></a>

## Highlight a value with an isoline

*Project &gt; Features &gt; Isolines. Line &gt; Features*

1. Enable gridding first. Under the project’s Isolines tab choose **Add Feature**, name it `500` ohm m and enter Value = `500`. Choose a contrasting color, width, dash and inline label size.
2. Global isolines apply across the project. A selected line has its own Features editor for additional line-specific contours. The styling lab adds a `200`-value contour on Line C.
3. Inspect the contour against the continuous color field in a full-resolution 2D export. A contour is a chosen value threshold, not an independently established material contact.

<a href="images/08-isolines.png"><img src="images/08-isolines.png" width="900" alt="A 500 ohm m highlighted isoline in the project-level Features editor."></a>

*A 500 ohm m highlighted isoline in the project-level Features editor.*

**Check** · The styling project retains the named global and line features. Each value is stated explicitly.

[↑ Contents](#guide-contents)

<a name="topic-group-features"></a>

## Apply a feature to the members of a group

*Select Group: Comparison group &gt; Properties &gt; Features*

Create the Comparison group and assign Lines A and B.

1. Select the group itself for Features. Select its Color scale child for colors. **Add Feature** here to apply an additional isoline to every member of the group.
2. The styling lab uses Group `800` at value `800`, cyan, width `1`. Its members are Line A and Line B. Global, group and line-specific isolines are combined rather than replacing one another.
3. Keep the feature list short. Remove an unnecessary feature with Remove Feature, or adjust group membership in the Groups workflow tab.

<a href="images/09-group-features.png"><img src="images/09-group-features.png" width="900" alt="A group’s own Features page controls contours on its member sections."></a>

*A group’s own Features page controls contours on its member sections.*

**Check** · The group feature follows A/B membership and remains separate from the group’s colorbar settings.

[↑ Contents](#guide-contents)

<a name="topic-line-labels"></a>

## Customize a 3D line label

*Select a line &gt; Properties &gt; Label*

1. Enable the line label override to set display text and visibility while keeping the Official ID unchanged. The tutorial uses the clear display name Line A.
2. Choose an anchor at auto, start, middle, end or an indexed point. Adjust offsets, leader-arrow appearance, font, size and color. Check the label in the renderer used for delivery.
3. Disable the override to return to the shared label behavior. Page-space label dragging belongs to **Final Layout** and is separate from this scene-label editor.

<a href="images/10-line-labels.png"><img src="images/10-line-labels.png" width="900" alt="Temporary Line A label customization. The main case retains the standard four labels."></a>

*Temporary Line A label customization. The main case retains the standard four labels.*

**Check** · The reader sees a clear line name, while file assignments and project keys still use the same Official ID.

[↑ Contents](#guide-contents)

<a name="topic-model-lines"></a>

## Style terrain and blanking borders in 3D

*Project &gt; Properties &gt; Features &gt; 3D Lines*

1. Show the top-surface line to trace the terrain along each section. Choose its color and width separately from the BLN border.
2. Show the BLN border to make the valid-data footprint visible. It marks the illustrated blanking polygon, not a geological unit boundary.
3. Use a restrained black terrain trace and light gray BLN outline for the showcase. Tree child checkboxes provide additional per-layer visibility control.

<a href="images/11-model-lines.png"><img src="images/11-model-lines.png" width="900" alt="Independent terrain and BLN appearance controls."></a>

*Independent terrain and BLN appearance controls.*

**Check** · Terrain and blanking remain distinguishable from the resistivity colors.

[↑ Contents](#guide-contents)

<a name="topic-render-flags"></a>

## Understand the Render Flags tab

*Project &gt; Properties &gt; Render &gt; Render Flags*

1. Set the output unit, coordinate mode, title, DPI and label visibility for the delivery view. Keep continuous colors for this smooth example. Higher DPI increases raster detail. It does not increase the underlying grid resolution.
2. In the Plotly renderer, **Show surface from section tops** triangulates a mesh across the visible lines. It follows terrain or the upper sample row and can span unsurveyed gaps. A single straight line cannot enclose a surface. Use Advanced to adjust opacity.
3. Keep that surface off for this geometry. Use the independent Line names and 3D text notes switches to isolate the annotation layer. Verify each saved angle because an older capture preserves its original visibility.

> [!WARNING]
> The inferred surface belongs to Plotly and interactive HTML. The Matplotlib fallback, publication output, **Final Layout**, 2D sections and geographic exports omit it.

<a href="images/12-render-flags.png"><img src="images/12-render-flags.png" width="900" alt="Render controls describe the display and export, separate from the input-unit conversion."></a>

*Render controls describe the display and export, separate from the input-unit conversion.*

**Check** · The showcase uses ft, a declared fictional projected CRS, visible labels and no inferred site-wide terrain surface.

[↑ Contents](#guide-contents)

<a name="topic-scene-notes"></a>

## Add a note in 3D scene coordinates

*Project &gt; Properties &gt; Render &gt; Text Notes*

1. Choose **Add Text** and enter Demonstration only. New notes start at the data center. Set their coordinate anchor, text size, font, color and arrow as needed.
2. A 3D scene note belongs to a coordinate point. A 2D Section Note belongs to a distance/elevation point on one line. A **Final Layout** note belongs to a page position. Choose the editor that matches the intended meaning.
3. Open Annotations → 3D text notes to control the notes independently of line names. Enter elevation even on a depth axis. Use degrees for longitude and latitude in Geographic mode. Check all three limits if a cropped view hides an anchor.

> [!NOTE]
> The current previews, interactive HTML, publication views and **Final Layout** show visible scene notes. **Quick PNG** preserves the capture. Use section notes for 2D. Check KML or KMZ separately because they omit these scene notes.

<a href="images/13-scene-notes.png"><img src="images/13-scene-notes.png" width="900" alt="The native scene-coordinate text editor, populated with a clearly illustrative note."></a>

*The native scene-coordinate text editor, populated with a clearly illustrative note.*

**Check** · The saved scene note can be distinguished from line notes and page-layout text.

[↑ Contents](#guide-contents)

<a name="topic-section-preview"></a>

## Read a complete 2D section

*3. Plot View → 2D Section → Line A*

1. Choose Line A in the Line dropdown. Read distance in feet, shifted relative elevation in feet and resistivity in ohm-metres. The black trace is the terrain surface. The pale polygon boundary shows the illustrated BLN mask.
2. Find the lower-resistivity region near `100-130 ft` chainage and roughly `60-70 ft` relative elevation. This is a visual reading exercise, not a geological interpretation. The dashed crossing marker is the fictional intersection with Line D.
3. The live preview may use a reduced mesh for responsiveness. Exported sections use the full dataset. White regions outside the mask contain no plotted cells. They are not a measured zero.

<a href="images/14-section-preview.png"><img src="images/14-section-preview.png" width="900" alt="The full-resolution Line A export uses 4 x 4 gridding and four explicit colorbar ticks."></a>

*The full-resolution Line A export uses 4 x 4 gridding and four explicit colorbar ticks.*

**Check** · The exported Line A section reaches about `247.31 ft` chainage, with its complete axes, terrain trace, mask and colorbar visible.

[↑ Contents](#guide-contents)

<a name="topic-section-style"></a>

## Apply a section style deliberately

*Project root → Properties → Features → 2D Section Style*

1. Widen Properties if necessary. General controls the vertical mode, title, font, figure dimensions and DPI. Other subtabs contain terrain/blanking, distance axis, vertical axis, crossings and borehole legend settings.
2. Edit the draft, then choose Apply style to…. Select Set as the GLOBAL default to affect lines without their own style, or explicitly check the target lines/groups. A line override takes precedence over a group override and then the global default.
3. For the exercise, changing the title size from `14` to `16` pt, applying it, undoing and redoing yielded `16` → `14` → `16` pt. The final example restores `14` pt, `12` × `4` in and `240` DPI. **Save Style**/**Load Style** provides a reusable style preset.

<a href="images/15-section-style.png"><img src="images/15-section-style.png" width="900" alt="Expanded Properties panel: the section style is a draft until it is applied."></a>

*Expanded Properties panel: the section style is a draft until it is applied.*

**Check** · The live 2D preview reflects the applied style. Editing only the draft is not enough. Existing line/group overrides can still take precedence.

[↑ Contents](#guide-contents)

<a name="topic-apply-scope"></a>

## Choose the scope and verify Undo

*Properties → Features → 2D Section Style → Apply style to…*

1. The default radio option targets only checked lines or groups. For a whole-project default, explicitly select Set as the GLOBAL default. Existing more-specific overrides still take precedence.
2. When using subset mode, review every existing checked item: unchecking an existing override removes it. Confirm the scope before pressing OK.
3. After applying a visible change, use Edit → **Undo** and then Edit → **Redo**. In this walkthrough, the title size returns from `16` pt to `14` pt and then to `16` pt. Reopen the illustrated project to return to its authored `14` pt style.
4. **Reset ALL to default** restores the factory style and removes line and group overrides. Save a project copy first. Use `Ctrl+Z` to reverse an accidental reset.

<a href="images/16-apply-scope.png"><img src="images/16-apply-scope.png" width="804" alt="Explicit scope selection: this capture sets the global default. The list remains visible but is disabled in global mode."></a>

*Explicit scope selection: this capture sets the global default. The list remains visible but is disabled in global mode.*

**Check** · The applied style changes only the intended scope, and **Undo**/**Redo** restores the measured title sizes.

[↑ Contents](#guide-contents)

<a name="topic-contours"></a>

## Draw filled contours at native sample positions

*2D Style → General → Section fill*

1. Start with a copy of the Line A style. Choose **Filled contours** and set Contour intervals to `12`. The allowed range is `2` to `100`. Choose Match color scale to follow the logarithmic legend.
2. Apply the style to Line A. Compare with **Grid cells**, which follows the gridding settings. **Filled contours** interpolate linearly at the survey positions and clip to the terrain and BLN boundaries. Interval spacing sets the levels.
3. Follow the low-resistivity region around `100` to `125 ft` along the profile. Compare both edges with the original grid. A discrete color transition depends on the selected levels.

<a href="images/17-contours.png"><img src="images/17-contours.png" width="790" alt="The General tab uses 12 intervals with spacing tied to the color scale."></a>

*The General tab uses 12 intervals with spacing tied to the color scale.*

<a href="images/18-contours.png"><img src="images/18-contours.png" width="900" alt="Current Line A export with filled contours. The dashed line marks the fictional Line D crossing."></a>

*Current Line A export with filled contours. The dashed line marks the fictional Line D crossing.*

**Check** · The stepped legend and section use the same boundaries. Line D still crosses the profile in the same position.

[↑ Contents](#guide-contents)

<a name="topic-terrain-markers"></a>

## Control terrain, blanking and surface markers

*Line &gt; 2D Style &gt; Terrain &amp; Blanking*

1. Enable This line has its own 2D section style when styling just one line. Use the project Features &gt; 2D Section Style editor and its Apply dialog for a wider scope.
2. Choose the terrain and BLN borders separately. Overhang draws the full terrain profile beyond the data. For a missing terrain file, the optional fallback draws the top of the measured data. Identify that assumption in the caption.
3. Turn on terrain markers and choose Terrain file points, Fixed count or Geophone layout. Marker shape, color, size and sampling affect the overlay, not the resistivity grid. The annotation lab uses `12` square geophone markers.

<a href="images/19-terrain-markers.png"><img src="images/19-terrain-markers.png" width="900" alt="Terrain/blanking controls with the geophone marker mode active."></a>

*Terrain/blanking controls with the geophone marker mode active.*

**Check** · The line’s terrain markers are a distinct annotation layer on the smoothed section.

[↑ Contents](#guide-contents)

<a name="topic-geophones"></a>

## Define and validate geophone geometry

*Line &gt; 2D Style &gt; Terrain &amp; Blanking &gt; Modify geophones*

1. Choose Geophone layout, then open Edit geophone layout. Set Number of geophones = `12`. The dialog reseeds an even spacing of about `6.853 m` across Line A.
2. Coordinates and spacings in this editor are metres even when the section display is in feet. Editing a coordinate adjusts adjacent spacing. Editing a spacing shifts the following points. The first geophone remains at zero.
3. Check the layout-length comparison against the measured line length, about `75.38 m`. Save geometry writes a reusable JSON file. Load geometry restores one. Confirm with OK and inspect all `12` markers.

<a href="images/20-geophones.png"><img src="images/20-geophones.png" width="900" alt="Twelve positions and eleven spacings in metres. The endpoint is 75.383 m after rounding each spacing to 6.853 m."></a>

*Twelve positions and eleven spacings in metres. The endpoint is 75.383 m after rounding each spacing to 6.853 m.*

**Check** · Twelve illustrative markers span Line A, with eleven intervening spaces. Reopen the geometry preset and verify the endpoints.

[↑ Contents](#guide-contents)

<a name="topic-section-distance"></a>

## Tune distance ticks and grid lines

*Line &gt; 2D Style &gt; Distance Axis*

1. The annotation lab sets Major step = `50 ft` and Minor divisions = `4`. Enable the minor grid for a light distance reference. Keep it visually weaker than the major grid.
2. Set a custom title, font, tick direction/length and number formatting if required. Limits can crop the displayed distance interval. Retain the full line for the showcase.
3. Export the figure and check that the distance origin and final extent are visible. Tick interval is a presentation setting, separate from acquisition spacing and gridding resolution.

<a href="images/21-section-distance.png"><img src="images/21-section-distance.png" width="900" alt="Line A distance-axis styling used in the annotation lab."></a>

*Line A distance-axis styling used in the annotation lab.*

**Check** · The annotated figure uses `50`-ft major ticks and a lighter minor grid without changing the sample geometry.

[↑ Contents](#guide-contents)

<a name="topic-section-vertical"></a>

## Control the section’s vertical axis

*Line &gt; 2D Style &gt; Vertical Axis. General*

1. Use General to choose the elevation/depth convention and vertical exaggeration. Use Vertical Axis to set limits, title, tick spacing, decimals, fonts and major/minor grid appearance.
2. For this case retain elevation and the title Relative elevation (ft). If output units change, update this custom title as well. Borehole end depths are still entered in each borehole’s own selected unit.
3. Avoid tight limits that hide the terrain or bottom of the BLN mask. Check the full export rather than relying only on the reduced preview.

> [!WARNING]
> The saved elevation axis was rendered. Alternate depth/exaggeration and cropped-limit combinations were not runtime-tested.

<a href="images/22-section-vertical.png"><img src="images/22-section-vertical.png" width="900" alt="The section’s vertical-axis controls are separate from the 3D vertical-axis controls."></a>

*The section’s vertical-axis controls are separate from the 3D vertical-axis controls.*

**Check** · All valid depths and the terrain are visible, and the vertical title matches the displayed feet values.

[↑ Contents](#guide-contents)

<a name="topic-section-crossings"></a>

## Show where another line crosses the section

*Line &gt; 2D Style &gt; Crossing Lines*

1. Show crossings to mark intersections computed from the assigned line geometry. Line D intersects the three parallel teaching lines. The Line D marker on Line A is illustrative.
2. Set a shared crossing color, width, dash and label font/size. Add a per-crossing override when one marker needs a different label or appearance. Verify the selected line in the override table.
3. These markers describe the fictional plan geometry. They do not establish agreement between independent inversions or continuity of a subsurface unit.

> [!WARNING]
> The default Line D crossing was rendered. Per-crossing appearance overrides were inspected in source but not exercised.

<a href="images/23-section-crossings.png"><img src="images/23-section-crossings.png" width="900" alt="Shared crossing appearance and the per-crossing override table."></a>

*Shared crossing appearance and the per-crossing override table.*

**Check** · The Line D crossing is legible without being mistaken for a borehole or a value contour.

[↑ Contents](#guide-contents) · [Pin a note to a point in one section](../figures/README.md#topic-section-notes) · [Resolve crossings in a static fence plot](../figures/README.md#topic-native)

---

[← 01 · From section files to a checked grid](../gridding/README.md) · [All guides](../README.md) · [03 · Annotations and publication figures →](../figures/README.md)
