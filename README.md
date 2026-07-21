# Groundwater Potential Zone Mapping of Central Bangladesh

**Using an Integrated Analytic Hierarchy Process and Machine-Learning Ensemble
Framework under CMIP6 Climate Projections**

Mashiyat Raunaq Preetom
Department of Environmental Science, Bangladesh University of Professionals, Dhaka

---

An interactive dashboard for a B.Sc. thesis mapping groundwater potential zones
across central Bangladesh. Fifteen conditioning factors are weighted by AHP,
classified by Jenks natural breaks, extended by a Random Forest / Gradient Tree
Boosting / Decision Tree ensemble, projected forward under CMIP6 scenarios, and
validated against Bangladesh Water Development Board monitoring wells for 1990
and 2024.

## Live dashboard

`index.html` is a single self-contained file — well records, all 58 rasters and
the validation statistics are embedded. It runs offline from a double-click, and
serves from GitHub Pages with no build step.

**To publish:** push this repository, then *Settings → Pages → Deploy from
branch → `main` / root*. The dashboard appears at
`https://<username>.github.io/<repository>/`.

## What the dashboard shows

| Section | Contents |
|---|---|
| Potential zone map | Leaflet map with 58 editable raster layers over the BWDB well network |
| Validation & ROC | ROC curves, AUC, confusion matrices, kappa and frequency ratio for every classified raster |
| Districts | Water-table budget across the seven study districts |
| Well register | All 86 paired wells, searchable, with CSV export |
| Water-table cross-section | Per-well 1990 → 2024 depth-to-water drop lines |
| Methods | AHP weights, consistency ratio, and the validation protocol |

### Editing layers in the browser

Rasters are stored as *value* images — greyscale carries the class index or the
quantised value, alpha carries the study-area mask — and are coloured on a canvas
at draw time. Nothing is baked in, so layers can be restacked, recoloured,
re-stretched, classified into 3–10 bins, or exported as a styled PNG with a
`.pgw` world file for QGIS. See [`docs/RASTER_LAYERS.md`](docs/RASTER_LAYERS.md).

## Repository layout

```
index.html                     the dashboard (open or deploy directly)
data/
  GWPZ_Validation_Workbook.xlsx  BWDB source workbook
  wells_86_paired.csv            86 wells monitored in both epochs
  wells_1990.csv                 1990 network
  wells_2024.csv                 2024 network
  validation_metrics.csv         AUC / OA / kappa / frequency ratio per raster
scripts/
  gwpz_layers.py                 publishes rasters into the dashboard
docs/
  RASTER_LAYERS.md               layer publishing and editing guide
```

## Reproducing

```bash
pip install earthengine-api rasterio pillow numpy pandas
earthengine authenticate

# rebuild the raster layers after a pipeline run
python scripts/gwpz_layers.py --tif gwpz_outputs/tif --html index.html --out index.html

# add live Earth Engine tiles as well
python scripts/gwpz_layers.py --gee --script gwpz_v7.py \
       --stretch <p2,p98> --breaks <b1,b2,b3,b4> --html index.html
```

Pass `--stretch` and `--breaks` from `csv/label_stretch.csv` and
`csv/classification_breaks_comparison.csv` so the published layers match the
thesis figures exactly.

## Validation summary

### Well-based ROC on water level

Wells classified as **High or Severe depletion stress** (n = 9) are the positive
group; the score is observed depth to water, and its mirror image, negative
groundwater level. Both rise as the water table deepens.

| Score | AUC 1990 | AUC 2024 |
|---|---|---|
| DTW (m below ground) | 0.798 | 0.988 |
| −GWL (m MSL) | 0.722 | 0.968 |

Discrimination is much sharper in 2024. The stressed wells were not clearly
separable by water level at the start of the record; three decades of drawdown
have pulled them apart. Three alternative positive-class definitions are
selectable in the dashboard.

### Map against observed class

Each classified raster is also sampled at the BWDB wells and compared with the
observed Jenks class. Best AUC is 0.709 in 1990 (Ensemble, modal-filtered) and
0.553 in 2024 — near chance. This is consistent with the thesis argument that
sustained abstraction has decoupled the water table from the static
hydrogeological factors the model is built on: where pumping rather than recharge
setting controls depth to water, a surface derived from geology, terrain and land
cover cannot track it. Reported as a finding, not corrected for.

### Spatial and trend statistics

| Test | Result |
|---|---|
| Mann–Kendall | 73 of 86 wells declining; 52 significant at p < 0.05 |
| Global Moran's I, decline rate (k = 8 NN) | I = 0.209, z = 4.59, p ≤ 0.001 — clustered |
| Global Moran's I, DTW 2024 (k = 8 NN) | I = 0.200, z = 4.63, p ≤ 0.001 — clustered |
| Paired t-test, DTW 2024 − DTW 1990 | d̄ = 3.34 m, t = 8.09, df = 85, p < 0.001 |
| Pearson r, DTW 1990 vs 2024 | 0.804 (Spearman ρ = 0.508, R² = 0.646, slope 1.76) |
| Chi-square, potential class × stress class | χ² = 216.9, df = 16, p < 0.001, Cramér's V = 0.794 |

Depletion is spatially clustered rather than scattered, which is the signature of
a pumping-driven signal rather than random measurement variation.

## Notes on the source rasters

The AHP GeoTIFFs exported by the pipeline were not masked to the study area, so
every pixel outside the basin defaulted to class 1 and the layer rendered as a
rectangle of Very Low. The dashboard applies the ensemble's valid mask when
encoding. To fix it at source, zero the invalid pixels before writing:

```python
_ahp = AHP_CLS[(year, s)].copy()
_ahp[~VALID] = 0
write_tif(_ahp, f"GWP_AHP_{year}_{s}.tif")
```

This also affects reported class areas: inside the basin the 2024 AHP map is
11.5% Very Low, not the 44.5% implied by the unmasked raster.

## Data and licence

Groundwater level records are the property of the **Bangladesh Water Development
Board** and are redistributed here for academic validation only. Satellite inputs
are from Copernicus GLO-30, MERIT Hydro, CHIRPS, Landsat 5/8/9, Dynamic World and
NASA GDDP-CMIP6 under their respective terms.

Code in this repository is released under the MIT Licence. Please cite the thesis
if you use the maps or the dashboard.

```
Preetom, M. R. (2026). Groundwater Potential Zone Mapping of Central Bangladesh
Using an Integrated Analytic Hierarchy Process and Machine-Learning Ensemble
Framework under CMIP6 Climate Projections. B.Sc. thesis, Department of
Environmental Science, Bangladesh University of Professionals, Dhaka.
```
