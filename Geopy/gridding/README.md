# 01 · From section files to a checked grid

[Download PDF (20 pages)](pdf/Geopy_01_Gridding.pdf?raw=true) · [Contents](#guide-contents) · [All guides](../README.md)

Assemble four inverted resistivity sections from DAT, terrain and boundary files. Check distances and units, then compare the source cells with a finer display grid.

Use geophysical Geopy and an inverted section of your own. The example has fictional plan geometry and a shifted elevation datum.

<a href="images/01-opening.png"><img src="images/01-opening.png" width="900" alt="Line A with the terrain, blanking boundary and an illustrative crossing. The color scale is logarithmic."></a>

*Line A with the terrain, blanking boundary and an illustrative crossing. The color scale is logarithmic.*

<a name="guide-contents"></a>

## Contents

**Project and data**

- [Read the four lines in their spatial context](#topic-start-here)
- [Launch the correct Geopy application](#topic-launch)
- [Start with a saved project or a new survey](#topic-open-project)
- [Find your way around the workspace](#topic-workspace)
- [Confirm paths, units and the teaching CRS](#topic-units-paths)
- [Map the coordinate table](#topic-coordinates)
- [Follow a line through measured points](#topic-survey-points)

**Geometry and build**

- [Check one line from end to end](#topic-line-files)
- [Handle direction and missing auxiliary files](#topic-alternative-inputs)
- [Understand multipart lines before stitching](#topic-stitched-lines)
- [Resolve a length mismatch before building](#topic-length-check)
- [Build the four panels and read the checks](#topic-build-model)

**Interpolation and checks**

- [Make the sections smooth with gridding](#topic-global-gridding)
- [Compare the original and gridded section](#topic-grid-results)
- [Choose a method with its implementation in mind](#topic-gridding-methods)
- [Override gridding for one line](#topic-line-gridding)
- [Check the calculation behind the image](#topic-grid-report)
- [Separate clipping from color saturation](#topic-ranges)

<a name="topic-start-here"></a>

## Read the four lines in their spatial context

*3D Model → 2D Section → publication figure*

The illustrations contain everything needed to follow the worked case. To repeat a procedure use your own compatible files. No field inputs accompany these guides.

1. Geopy assembles existing two-dimensional electrical-resistivity sections into a spatial fence plot. This exercise takes already inverted data through input checks, geometry assembly, visual styling and figure export. It does not perform an ERT inversion.
2. Use Line A, Line B and Line C as the three parallel profiles. Line D crosses them. The data values are field-derived, but names, plan positions and elevation datum have been changed for this teaching case. Crossings are illustrative, not evidence about a real site.
3. Start with the four panels on one logarithmic scale. Then compare Line A before and after linear gridding. Use separate copies of the project for group styling and fictional annotations so that the original display remains available.

> [!NOTE]
> This earlier project export shows absolute Easting and Northing. Select UTM to reproduce those labels in the current renderer. The later bounded-linear figure uses Local X and Y.

<a href="images/02-start-here.png"><img src="images/02-start-here.png" width="900" alt="Smoothed publication export: four labeled sections, 4 x 4 linear gridding, a common logarithmic resistivity scale and a shifted elevation datum."></a>

*Smoothed publication export: four labeled sections, 4 x 4 linear gridding, a common logarithmic resistivity scale and a shifted elevation datum.*

**Check** · The deliverable is a traceable visualization of four sections, not a volumetric inversion or a geological diagnosis.

[↑ Contents](#guide-contents) · [Compare the original and gridded section](#topic-grid-results) · [Inspect the 3D arrangement](../sections/README.md#topic-camera) · [Resolve crossings in a static fence plot](../figures/README.md#topic-native)

<a name="topic-launch"></a>

## Launch the correct Geopy application

*Application checkout → geopy.bat, or python -m geopy.gui*

1. Use the geophysical application checkout. The similarly named public Python package serves a different purpose. From the folder containing this application’s pyproject.toml, run `python -m pip install -e ".[gui]"`.
2. Launch with `python -m geopy.gui` from the configured environment. On Windows the application checkout also offers geopy.bat. Choose Help → Open Demo Project for orientation if a demo is available.
3. The screenshots use the application's Matplotlib fallback because embedded WebEngine could not start in the capture environment. If needed in PowerShell, set `$env:GEOPY_VIEWPORT="mpl"` for that terminal before launching. This is an existing application option.

> [!WARNING]
> A fresh environment installation and the normal Plotly/WebEngine viewport were not exercised. The installed source build and supported fallback were exercised.

<a href="images/03-launch.png"><img src="images/03-launch.png" width="900" alt="Geopy welcome screen with project and configuration choices."></a>

*Start a project or open a configuration from the welcome screen.*

**Check** · The welcome screen identifies the app as the ERT fence-plot studio and offers **New Project**, **Open Config** and Open Demo Project.

[↑ Contents](#guide-contents)

<a name="topic-open-project"></a>

## Start with a saved project or a new survey

*File → Open Project… (Ctrl+Shift+O)*

1. Use **File** → **Open Project** to restore a `.geopy` project. The same command reads legacy `.geoproj.json` bundles. Keep old configuration and view files together until the converted project has been checked.
2. To start from scratch, choose **New Project**. Name the project and set the data folder, CRS and units. Add one line at a time and assign its section, terrain, boundary and endpoints.
3. **Open Config** loads the input recipe. Check the current camera, units and colors before assuming a saved view has also loaded. Rebuild the dataset after replacing a file at the same location.
4. Use **Save Project As** to make two copies for the optional labs. Reserve one for the Comparison group and a second for 2D notes and a synthetic log.

**Check** · For the worked case, verify four line IDs, feet for input and display, and horizontal and vertical gridding multipliers of `4`.

[↑ Contents](#guide-contents)

<a name="topic-workspace"></a>

## Find your way around the workspace

*3. Plot View → 2D Section*

<a href="images/04-workspace.png"><img src="images/04-workspace.png" width="900" alt="Workspace key: A Lines. B workflow. C result. D Properties. E next-step guidance. The following pages enlarge the controls used in each procedure."></a>

*Workspace key: A Lines. B workflow. C result. D Properties. E next-step guidance. The following pages enlarge the controls used in each procedure.*

- **A · Lines.** Select a line or the root to choose what Properties edits. Green dots summarize input validation. Checkboxes control visibility.
- **B · Workflow.** Follow Data, Build &amp; Check, Plot View, Groups and Export &amp; Figures.
- **C · Result area.** Switch between the 3D model and one 2D section.
- **D · Properties.** Settings follow the selected item in the tree.
- **E · Guidance.** Check the next action and any warning. Pin the side panels and drag a divider to widen Properties when a long field is clipped.

> [!NOTE]
> The original walkthrough uses the Matplotlib viewport. Additional figures in these guides show the current coordinate dialog, gridding report, contours and saved views. Controls in an older screenshot can differ from the current labels.

**Check** · You can identify the active stage, selected line, visible result and matching properties without leaving the workspace.

[↑ Contents](#guide-contents)

<a name="topic-units-paths"></a>

## Confirm paths, units and the teaching CRS

*1. Data → Setup → Project / Units. Data + Colormap. Geospatial (CRS)*

1. Set the project name to Geopy Showcase. Input ft describes the length columns in DAT, TRN and BLN. Output ft is a display preference. Resistivity stays in ohm-metres. Geopy stores the geometry internally in metres.
2. Use Data Root ./data and Dataset ./outputs/`dataset.npz`. These paths are relative to the saved config. Leave Scale.clr empty for the built-in viridis palette used in this case.
3. The deliberately fictional geometry uses UTM zone `31`, hemisphere N, EPSG `32631`. Keep these settings for the illustrated coordinates. They do not identify the source survey. For your own data, select the CRS that actually matches your survey.

<a href="images/05-units-paths.png"><img src="images/05-units-paths.png" width="900" alt="Input units control numerical conversion. Output units control presentation. The expanded setup panels show the complete teaching configuration."></a>

*Input units control numerical conversion. Output units control presentation. The expanded setup panels show the complete teaching configuration.*

**Check** · The setup summary reads ft → ft, the data folder resolves, and the teaching CRS is UTM 31N / EPSG `32631`.

[↑ Contents](#guide-contents)

<a name="topic-coordinates"></a>

## Map the coordinate table

*1. Data → Setup → 4. Coordinate Mapping*

1. Select a coordinate table. The example has one header row and five columns in order, ID, Start_lat, Start_lon, End_lat, End_lon. The mapping uses one-based column numbers from `1` to `5`.
2. Use **Auto-Match All** in Lines for endpoint IDs on the first sheet, or Select Coordinates on a line card. Verify the assigned pair and the latitude and longitude columns. The teaching project has its endpoints assigned.
3. Match the table ID to the Official ID, including spaces: Line A is the ID. `Line_A.dat` is the filename. The coordinates in this example are fictional. Do not substitute original-site positions into a public copy.

> [!WARNING]
> An endpoint CSV was checked in the coordinate picker. Spreadsheet and automatic matching alternatives follow the source controls.

<a href="images/06-coordinates.png"><img src="images/06-coordinates.png" width="900" alt="One header row and the five mapped columns. The assigned endpoints are checked again on the line card."></a>

*One header row and the five mapped columns. The assigned endpoints are checked again on the line card.*

**Check** · Each card shows a start and end pair, and every intended ID has exactly one matching coordinate-table row.

[↑ Contents](#guide-contents)

<a name="topic-survey-points"></a>

## Follow a line through measured points

*Data → Setup → Coordinate Mapping → Lines → Select Coordinates*

1. Choose a CSV, TSV, TXT, XLSX or XLS table. Select a sheet, count the header rows, choose line endpoints or individual points and check the ID fields. The illustrated endpoints use fictional longitude and latitude in EPSG:`4326`.
2. Map X to longitude or easting and Y to latitude or northing. Enter the source CRS separately from the project UTM zone. Other EPSG or WKT transformations can require pyproj and local grids.
3. Select rows in survey order. Row numbers include headers. Use **Reverse order** to swap direction or **Endpoints only** to omit intermediate points on a straight line. For a bend, keep all measured vertices.
4. Use elevations for terrain replaces TRN or flat terrain. Set the height unit independently of the DAT and check the datum. Review the length, then **Apply coordinates**. **Undo** reverses a selection. Reapply after a workbook edit.

> [!NOTE]
> Height conversion changes units only. Spreadsheets use cached formula values. XLSX uses openpyxl and XLS uses xlrd.

<a href="images/07-survey-points.png"><img src="images/07-survey-points.png" width="900" alt="Line A selected in a fictional coordinate table. Columns 3 and 5 supply the longitudes."></a>

*Line A selected in a fictional coordinate table. Columns 3 and 5 supply the longitudes.*

**Check** · Row `2` gives two endpoints and a length of `75.38 m` for Line A. Check that the first and last IDs agree with the section direction.

[↑ Contents](#guide-contents)

<a name="topic-line-files"></a>

## Check one line from end to end

*1. Data → Lines → expand Line A*

1. For Line A, use Folder ".", DAT `Line_A.dat`, TRN Line_A.trn and BLN Line_A.bln. Repeat with B, C and D. The DAT contains distance, vertical coordinate and resistivity. TRN defines the ground trace. BLN supplies the blanking polygon.
2. Keep Z mode = elevation and leave Flip X, Assume Flat Surface and Synthetic Blanking unchecked for this example. The illustrated datum is shifted but remains an elevation coordinate, not depth below each terrain point.
3. Use type L for A to C and type T for D. These choices organize the tree. Assigned coordinates determine where each panel sits and whether it intersects another.

<a href="images/08-line-files.png"><img src="images/08-line-files.png" width="900" alt="Line A: file triplet, endpoints and interpretation options. A BLN mask removes unsupported cells. Blank space is not zero resistivity."></a>

*Line A: file triplet, endpoints and interpretation options. A BLN mask removes unsupported cells. Blank space is not zero resistivity.*

**Check** · All four IDs, file assignments and coordinate pairs are present. No real project name or instrument-line identifier is needed.

[↑ Contents](#guide-contents)

<a name="topic-alternative-inputs"></a>

## Handle direction and missing auxiliary files

*1. Data &gt; Lines &gt; expand a line*

1. Keep Z mode = Elevation for this teaching case. Depth mode is for a DAT whose vertical column represents depth. Review the terrain datum before building. A label change does not convert an input file.
2. Use Flip X only when the section distance direction is opposite to its assigned start/end coordinates. Recheck the terrain trace, blanking boundary and known endpoints after rebuilding.
3. When measured terrain or blanking is unavailable, the line card exposes Assume flat surface and Synthetic blanking. These are explicit modeling assumptions. Keep them off for the complete DAT/TRN/BLN triplets shown here.
4. **Save Config** and rebuild after changing any of these input settings. Compare the new profile against the source section before saving the project.

> [!WARNING]
> Alternate direction, depth, flat-terrain and synthetic-blanking branches were source inspected. The teaching case uses the complete-file route.

**Check** · The illustrated example retains measured terrain, its BLN mask, elevation input and Flip X off.

[↑ Contents](#guide-contents)

<a name="topic-stitched-lines"></a>

## Understand multipart lines before stitching

*1. Data &gt; Lines &gt; Add Part / Segment*

1. Use Add Part / Segment when one physical profile is represented by multiple section files. Assign the DAT, optional terrain/blanking and coordinate relationship for each part in the same parent line.
2. Keep a clear parent Official ID and a consistent part order. Confirm the local distance origins and physical direction rather than treating unrelated parallel surveys as one line.
3. Run **Quick Check**, build and inspect the join, total length, terrain and blanking. Save the input recipe separately from the view. The illustrated four-line case does not need stitching.

> [!WARNING]
> No multipart field interpretation or stitch calculation was performed for this edition.

**Check** · You can distinguish one multipart line from several independent lines in a fence plot.

[↑ Contents](#guide-contents)

<a name="topic-length-check"></a>

## Resolve a length mismatch before building

*Data → Project / Units → Advanced → Length tolerance*

1. Compare the DAT distance span with the plan length along the selected survey points. Convert both to metres. A bent route can be longer than the straight distance between its ends.
2. Read Relative and Floor. With the current defaults, the tolerance is the greater of `4 m` and `5`% of the longer span. An absolute difference equal to the tolerance passes.
3. Test a DAT span of `75.38 m` against two illustrative routes. At `78 m` the difference is `2.62 m` and passes. At `80 m` it is `4.62 m` and exceeds the `4 m` limit.
4. Check the selected rows, coordinate system, distance units and file pairing. Return to **Quick Check** after each correction. For stitched lines, inspect each part.

> [!WARNING]
> The dialog groups the three lengths together. The current build blocks a survey-to-route mismatch. A terrain-length mismatch alone raises a warning. Review both before interpreting a crossing.

<a href="images/09-length-check.png"><img src="images/09-length-check.png" width="582" alt="Default relative tolerance and absolute floor in Advanced validation settings."></a>

*Default relative tolerance and absolute floor in Advanced validation settings.*

**Check** · Confirm the intended endpoints and terrain extent before rebuilding. Record the tolerance with the project.

[↑ Contents](#guide-contents) · [Follow a line through measured points](#topic-survey-points) · [Build the four panels and read the checks](#topic-build-model)

<a name="topic-build-model"></a>

## Build the four panels and read the checks

*2. Build &amp; Check → Build 3D Model*

1. Read **Quick Check** first. Resolve blocking errors before building. The older screenshot shows a blank Scale.clr warning. The current built-in viridis palette works without a CLR file.
2. Click **Build 3D Model**. The worker compares DAT, terrain and endpoint lengths, builds the blanked panels, verifies them and writes the NPZ cache. Keep the original `5`% / `4 m` tolerance. Do not loosen it to disguise a unit or coordinate error.
3. Read the fresh build log: Line A is `18` × `106` cells. B `19` × `110`. C `18` × `100`. D `19` × `112`. Lengths are reported internally in metres. Editing inputs after a build makes the model stale. Build again before exporting.

> [!WARNING]
> If Custom is active, check the palette path and inspect the result. A missing or invalid custom file can produce turbo colors instead.

<a href="images/10-build-model.png"><img src="images/10-build-model.png" width="900" alt="Build and verification panel for the four anonymous lines."></a>

*Earlier four-panel build with a palette notice. The log below records the dimensions and length checks.*

<a href="images/11-build-model.png"><img src="images/11-build-model.png" width="900" alt="Enlargement: all four panel shapes, lengths and blanked fractions from the actual build log."></a>

*Enlargement: all four panel shapes, lengths and blanked fractions from the actual build log.*

**Check** · The build completes with four panels. Geometry and blanking checks pass. Blanked fractions are approximately `18.4`%, `18.2`%, `18.2`% and `18.0`%.

[↑ Contents](#guide-contents) · [Resolve a length mismatch before building](#topic-length-check) · [Check the calculation behind the image](#topic-grid-report)

<a name="topic-global-gridding"></a>

## Make the sections smooth with gridding

*Select project root &gt; Properties &gt; Gridding*

1. Enable **Global Gridding** / Interpolation. Choose **Linear triangulation**, saved under Triangulation with Linear Interpolation. Set Horizontal Multiplier and Vertical Multiplier to `4`.
2. Select Limits = **Data Min/Max** to clip interpolated values to each source panel’s data range. This differs from the `10-2000` color range, which controls how values are colored.
3. Open Plot View &gt; 2D Section and select Line A. Inspect the blanking edge, terrain trace and small features. **Save Project** to retain the gridding settings in the project. The input DAT and cached source grid remain unchanged.

> [!WARNING]
> The older fallback preview showed the source cells. Current interactive previews use the effective grid with a default `12,000`-cell display budget per panel. Verify fine features in a full-resolution export.

<a href="images/12-global-gridding.png"><img src="images/12-global-gridding.png" width="900" alt="Exact settings used for the revised showcase: linear triangulation, 4 x 4 resolution and source-data limits."></a>

*Exact settings used for the revised showcase: linear triangulation, 4 x 4 resolution and source-data limits.*

**Check** · Line A renders on a `72` × `424` grid from `18` × `106` source cells. Both multipliers remain `4` after reopening.

[↑ Contents](#guide-contents)

<a name="topic-grid-results"></a>

## Compare the original and gridded section

*Line A → compare Grid cells with gridding off and on*

1. Compare the same Line A with gridding disabled and with the `4` x `4` setting. Both exports use the same geometry, logarithmic `10-2000` range, palette and readable colorbar ticks.
2. The finer grid smooths the block boundaries while retaining the BLN footprint. Interpolation adds display samples. It does not add measurements, resolution at depth or confidence in a geological interpretation.
3. Keep the original inputs and record the method and multipliers with any exported figure. If a detail appears only after interpolation, investigate it against the original section.

<a href="images/13-grid-results.png"><img src="images/13-grid-results.png" width="900" alt="The two Line A sections preserve the low-resistivity region at the center of the profile."></a>

*Line A on its original grid above and after 4 × 4 linear gridding below. Both use the same scale.*

**Check** · The same broad contrasts remain visible on both grids. Only the interpolation and masking change the boundaries between colored cells.

[↑ Contents](#guide-contents) · [Draw filled contours at native sample positions](../sections/README.md#topic-contours)

<a name="topic-gridding-methods"></a>

## Choose a method with its implementation in mind

*Project or line &gt; Gridding &gt; Method*

1. Triangulation with Linear Interpolation is the transparent baseline used here. Nearest Neighbor retains nearest-sample values and remains blocky. Inverse Distance to a Power uses distance weights. Modified Shepard uses local modified weights.
2. Moving Average and Data Metrics average local values. Local Polynomial fits neighborhoods. Polynomial Regression fits a global cubic trend. These choices can change local structure substantially.
3. The saved IDs Kriging, Natural Neighbor and Cokriging describe a cubic interpolator, a smoothed triangulation and a single-variable RBF in log space. The current menu reports the calculation. No variogram or secondary variable enters those fits.
4. Read the effective method in the per-panel grid report. For RBF fits, the repeatable sample selection uses at most `2,000` points. Save the report with any fitted surface used for comparison.

> [!WARNING]
> The gridded comparison uses linear triangulation. The other twelve methods were checked against the implementation, without a comparative performance test.

**Interpolation options**

| Saved method ID | Current calculation |
| --- | --- |
| Kriging | Cubic (Clough–Tocher) |
| Inverse Distance to a Power | Inverse distance squared, up to `16` neighbors |
| Minimum Curvature | Thin-plate radial basis function (RBF) |
| Natural Neighbor | Smoothed linear triangulation, Gaussian width `0.75` cells |
| Nearest Neighbor | Closest sample, original grid at `1`× |
| Modified Shepard's Method | Modified Shepard weights, up to `16` neighbors |
| Radial Basis Function | Multiquadric RBF, epsilon `2` |
| Triangulation with Linear Interpolation | **Linear triangulation** |
| Polynomial Regression | Cubic trend fitted to log values |
| Moving Average | Arithmetic mean in a radius of `5`% of the sample diagonal |
| Local Polynomial | Local quadratic fit to log values, a plane with `3–5` samples |
| Data Metrics | Local geometric mean |
| Cokriging | Linear RBF fitted to log values |

**Check** · Confirm that the saved ID and the reported calculation agree. The worked example uses linear triangulation on all four panels.

[↑ Contents](#guide-contents)

<a name="topic-line-gridding"></a>

## Override gridding for one line

*Select Line A &gt; Properties &gt; Gridding*

1. Enable the line’s gridding override to choose its own method, horizontal/vertical multipliers and None / **Data Min/Max** / Custom value limits. The example capture temporarily uses `3` horizontally and `2` vertically.
2. A line override takes precedence over the global setting. Turning off the line override restores global gridding. It does not force an ungridded line while global gridding remains enabled.
3. Use Custom limits only with justified values and document the clipping. Return this example to the global `4` x `4` setting before export. Higher multipliers increase the grid in both dimensions and can make rendering much slower.

<a href="images/14-line-gridding.png"><img src="images/14-line-gridding.png" width="900" alt="A temporary Line A override demonstrates independent resolution. It is disabled in the delivered main case."></a>

*A temporary Line A override demonstrates independent resolution. It is disabled in the delivered main case.*

**Check** · The final main case has no per-line grid override and all four sections inherit global `4` x `4` interpolation.

[↑ Contents](#guide-contents)

<a name="topic-grid-report"></a>

## Check the calculation behind the image

*3D Grid in the status bar / 2D Grid below a section / Show Details after export*

1. Read the method for each panel. A line override applies to all its stitched parts. Nearest fill counts target nodes filled before masking. Grid fallback means the entire panel switched to nearest neighbor. Investigate the stated reason.
2. The grid has `16` times as many locations before masking at `4` × `4`. Reapply the BLN mask and count finite samples. Do not count hidden nearest fills as observations.
3. Data Metrics and the log-linear RBF scale vertical distances using the ratio of median horizontal to vertical spacing. The default is one when spacing cannot be measured. This adjustment accounts for sampling geometry.

<a href="images/15-grid-report.png"><img src="images/15-grid-report.png" width="800" alt="All four panels used linear triangulation. The counts precede the spatial masks."></a>

*All four panels used linear triangulation. The counts precede the spatial masks.*

**Source cells and interpolated display samples**

| Line | Source grid | Finite | Display grid | Finite after BLN |
| --- | --- | --- | --- | --- |
| Line A | `18` × `106` | `1,557` | `72` × `424` | `19,359` |
| Line B | `19` × `110` | `1,709` | `76` × `440` | `21,922` |
| Line C | `18` × `100` | `1,473` | `72` × `400` | `20,460` |
| Line D | `19` × `112` | `1,745` | `76` × `448` | `19,579` |
| Total | `7,926` locations | `6,484` | `126,816` locations | `81,320` |

**Check** · The current build returns `6,484` source cells and `81,320` finite display samples. Line A has `9,432` nearest fills before masking and no panel fallback.

[↑ Contents](#guide-contents)

<a name="topic-ranges"></a>

## Separate clipping from color saturation

*Project Gridding → Limits / Color scale → Colors*

1. Keep the original data limits and color range in your comparison. None permits interpolated overshoot. **Data Min/Max** clips each panel to its own source range. Custom applies the limits you enter.
2. The displayed scale runs from `10` to `2000` Ω·m. A value of `3105.73` Ω·m uses the top color but retains its stored magnitude. A white cutout beyond a BLN edge has a different meaning.
3. Compare runs using the same sample locations and software version. The original tutorial and current rebuild give identical finite counts but different interpolated extrema. Use the table to identify the run.

> [!NOTE]
> The current publication renderer samples the survey distances directly. Record the software version and output route as well as the method for any repeat comparison.

**Resistivity ranges in Ω·m**

| Line | Source | Earlier 4 × 4 | Current 4 × 4 |
| --- | --- | --- | --- |
| Line A | `11.345` – `3105.73` | `11.4588` – `3100.5387` | `11.6853` – `3102.0197` |
| Line B | `99.6552` – `1515.63` | `116.0496` – `1351.6035` | `110.6579` – `1349.2944` |
| Line C | `67.5337` – `1674.12` | `67.9189` – `1572.5292` | `70.2825` – `1574.0968` |
| Line D | `26.8051` – `1334.16` | `34.3748` – `1324.5219` | `34.9127` – `1329.0764` |

**Check** · All interpolated extrema in both runs lie within the corresponding source ranges. Each pair gives minimum to maximum resistivity in Ω·m.

[↑ Contents](#guide-contents) · [Inspect the 3D arrangement](../sections/README.md#topic-camera) · [Use a comparable color scale](../sections/README.md#topic-color-scale)

---

[All guides](../README.md) · [02 · Fence plots and cross-sections →](../sections/README.md)
