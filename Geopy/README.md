# Geopy

Geopy places inverted electrical resistivity tomography (ERT) sections in a shared coordinate system. A fence plot shows how the lines intersect. Open a section to examine a contrast without perspective or compare it with the original samples.

[**Compare the original and gridded section**](gridding/README.md#topic-grid-results) · [Inspect a crossing](sections/README.md#topic-contours) · [Read an annotated profile](figures/README.md#topic-annotation-result)

## [01 · From section files to a checked grid](gridding/README.md)

Assemble four inverted resistivity sections from DAT, terrain and boundary files. Check distances and units, then compare the source cells with a finer display grid.

<a href="gridding/README.md"><img src="gridding/images/02-start-here.png" width="820" alt="Four resistivity panels share a logarithmic scale. Line D crosses the other three at different distances."></a>

[Read guide 1](gridding/README.md) · [Download PDF · 20 pages](gridding/pdf/Geopy_01_Gridding.pdf?raw=true) · [Check the grid report](gridding/README.md#topic-grid-report)

### What changed when the grid got finer?

The four sections contain **6,484 finite cells** inside their boundaries. Linear triangulation at four times the sampling in each direction gives **81,320 finite display samples**. The measurements stay the same. [Compare the ranges before and after interpolation](gridding/README.md#topic-ranges).

| Line | Original grid | Display grid | Finite display samples |
| --- | --- | --- | --- |
| A | 18 × 106 | 72 × 424 | 19,359 |
| B | 19 × 110 | 76 × 440 | 21,922 |
| C | 18 × 100 | 72 × 400 | 20,460 |
| D | 19 × 112 | 76 × 448 | 19,579 |

## [02 · Fence plots and cross-sections](sections/README.md)

Start with a built project. Align the camera, axes and logarithmic color scale across lines. Compare a grid with native filled contours and check a crossing in section.

<a href="sections/README.md"><img src="sections/images/18-contours.png" width="820" alt="Twelve filled intervals beneath the Line A terrain trace. Line D crosses near the middle of the section."></a>

[Read guide 2](sections/README.md) · [Download PDF · 25 pages](sections/pdf/Geopy_02_Sections.pdf?raw=true) · [Change the scale by group](sections/README.md#topic-groups)

On Line A, follow the low-resistivity region near 100–125 ft along the section. The stepped legend shows how 12 intervals divide the same 10–2000 Ω·m scale. [Compare the terrain, mask and crossing](sections/README.md#topic-section-preview) before interpreting the shape.

## [03 · Annotations and publication figures](figures/README.md)

Open a built project with a styled section. Add a synthetic log and note, compare interpolation at crossings, then export individual figures or a batch of saved views.

<a href="figures/README.md"><img src="figures/images/01-opening.png" width="820" alt="A point note, twelve surface markers and a two-layer synthetic borehole sit beside the Line A resistivity scale."></a>

[Read guide 3](figures/README.md) · [Download PDF · 18 pages](figures/pdf/Geopy_03_Figures.pdf?raw=true) · [Export two angles](figures/README.md#topic-views)

The [static figure renderer](figures/README.md#topic-native) clips each face at the terrain and blanking polygon and resolves the front section at crossings. Save a camera angle for a screenshot or redraw it at publication resolution. The guides also cover section batches, interactive HTML and KML/KMZ.

---

**Implementation** · Python, PySide6, NumPy, SciPy, Matplotlib and Plotly. The [command line](figures/README.md#topic-batch-cli) separates building and verifying a dataset from rendering it.

**Examples** · The sections use field-derived resistivity, fictional plan coordinates and shifted elevations. Display proportions are unequal. The overlays are synthetic. Geopy visualizes existing inversions. The space between panels has no inferred 3D resistivity model. The guides are self-contained illustrated walkthroughs. Field files and application code are excluded.
