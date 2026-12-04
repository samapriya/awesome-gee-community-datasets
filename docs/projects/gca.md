# Global Canopy Atlas (GCA)

Airborne laser scanning (ALS) is the reference standard for measuring the three-dimensional structure of forests, but ALS data have historically been scattered across hundreds of providers, processed with different algorithms and shared under inconsistent formats. The **Global Canopy Atlas (GCA)** brings these data together into a single, harmonized database of **3,458 ALS acquisitions covering 56,554 km²** of the world's woody ecosystems across 56 countries and 224 ecoregions. Every acquisition was reprocessed from the raw point clouds through the same robust pipeline (LAStools and the R packages lidR and terra), producing standardized, analysis-ready maps of canopy height and ground elevation at **1-meter resolution**, together with spatial quality layers. All biogeographic realms and most woody ecosystem types are represented, about 19% of the area was scanned more than once, and 87% of the products (95% of the area) are openly available. The atlas was used to validate global satellite-derived canopy height maps (which performed poorly at native 1–30 m resolution), to study the scaling of canopy-gap sizes, and to quantify gap turnover from repeat scans. Read the [paper here](https://doi.org/10.1038/s41559-026-03218-8) and the [processing pipeline paper here](https://doi.org/10.1111/2041-210X.14416).

This Earth Engine collection ingests the openly shared GCA canopy height products hosted on the [European Space Agency's Multi-mission Algorithm and Analysis Platform (ESA MAAP)](https://explorer.maap.eo.esa.int/mode/stac-browser/collections/GCA/items). Each image is **one ALS acquisition**, kept in its native UTM projection at 1 m, with the canopy height model variants and the combined quality mask as bands. The collection holds **1,872 images from 59 data providers in 37 countries**, flown between 2006 and 2024, covering roughly 40,500 km² (about 72% of the atlas by area). It includes every canopy height item published on MAAP; large surveys split into parts on MAAP (`_PART_n`) remain separate images.

#### Bands

| Band | Source file | Description | Pyramiding |
|------|-------------|-------------|------------|
| `canopy_height` | `chm_lspikefree.tif` | **Default CHM** (m), locally adaptive spike-free algorithm; performed best in the authors' robustness assessment | MEAN |
| `canopy_height_tin` | `chm_tin.tif` | CHM (m) from Delaunay triangulation of first returns | MEAN |
| `canopy_height_highest` | `chm_highest.tif` | CHM (m) from the highest return per pixel; **underestimates height where pulse density is low**, use with caution | MEAN |
| `mask_combined` | `mask_combined.tif` | Minimum quality mask combining cloud/noise, no-ground and low pulse density (< 2 pulses/m²) masks. **A value means keep; masked (no data) means exclude** | SAMPLE |

Each CHM is the corresponding digital surface model minus the default digital terrain model (`dtm.tif`), so canopy heights are independent of the vertical datum. Pixels are float32; no-data pixels are masked.

#### Image Properties

| Property | Description |
|----------|-------------|
| `gca_id` | Original GCA / ESA MAAP item name (asset IDs replace `.` with `_`; 30 IDs longer than 100 characters drop the `GCA_PROCESSED_` prefix) |
| `continent`, `country`, `provider` | Parsed from the item name |
| `instrument`, `platform` | Lidar sensor and platform from the STAC metadata |
| `license`, `license_commercial` | License of the data provider; `license_commercial` = 1 (open, commercial use allowed), 0 (non-commercial only) or -1 (custom provider terms, not listed by ESA MAAP) |
| `system:time_start`, `system:time_end` | Acquisition dates |
| `epsg`, `crs`, `pixel_size_m` | Native projection and resolution |
| `provisional`, `qc_notes` | Flags for provisional items and metadata corrections |
| `stac_url` | Link to the source ESA MAAP STAC item |

![gca](../images/gca.png)

#### Citation

```
Fischer, F.J., Banbury Morgan, R., Jackson, T. et al. A global atlas of 3D woody ecosystem structure.
Nat Ecol Evol (2026). https://doi.org/10.1038/s41559-026-03218-8

Fischer, F.J., Jackson, T., Vincent, G. & Jucker, T. Robust characterisation of forest structure from
airborne laser scanning—A systematic assessment and sample workflow for ecologists.
Methods Ecol Evol (2024). https://doi.org/10.1111/2041-210X.14416
```

#### Earth Engine Snippet

```js
var gca = ee.ImageCollection("projects/sat-io/open-datasets/GLOBAL-CANOPY-ATLAS/CHM");

// Default canopy height with the recommended minimum quality mask applied
var chm = gca.map(function(img) {
  return img.select('canopy_height').updateMask(img.select('mask_combined'));
});

// Optional: keep only openly licensed acquisitions (1 = open, 0 = non-commercial, -1 = custom)
var chmCommercial = chm.filter(ee.Filter.eq('license_commercial', 1));

var viridis = [
  '#440154', '#482777', '#3f4a8a', '#31688e', '#26828e',
  '#1f9e89', '#35b779', '#6ece58', '#fde725'
];

// Acquisition footprints, useful for finding data at small scales
var footprints = ee.FeatureCollection(gca.map(function(img) {
  return ee.Feature(img.geometry(), {gca_id: img.get('gca_id')});
}));

Map.setCenter(-54.935, -3.511, 15);
Map.addLayer(chm.mosaic(), {min: 0, max: 50, palette: viridis}, 'GCA canopy height (m)');
Map.addLayer(footprints.style({color: 'red', fillColor: '00000000'}), {}, 'Footprints', false);
```

Sample Code: https://code.earthengine.google.com/?scriptPath=users/sat-io/awesome-gee-catalog-examples:agriculture-vegetation-forestry/GLOBAL-CANOPY-ATLAS

Earth Engine App: https://sat-io.earthengine.app/view/gca

#### License & Usage

The GCA products carry the **license of each original data provider**, recorded on every image in the `license` property. Most acquisitions are under open licenses that allow commercial use (CC0, CC-BY 3.0/4.0, U.S. Government public domain, NASA/EOSDIS open data, UK/Canada/Ontario Open Government Licences, Etalab 2.0, dl-de/by-2-0 and similar), as listed in the [ESA MAAP license table for the Global Canopy Atlas](https://portal.maap.eo.esa.int/licenses/). The **211 WWF acquisitions over the Democratic Republic of Congo** are restricted to **non-commercial use, including derivative data**, and are flagged with `license_commercial = 0`; filter them out with `ee.Filter.eq('license_commercial', 1)` for commercial work. The **253 acquisitions from providers not listed in the ESA MAAP license table** (mainly GWW / GWWDRONE drone lidar in Australia, SYSSIFOSS, the National Land Survey of Finland, NOAA, BayernAtlas and others) are labelled `license = "Custom: ..."` and `license_commercial = -1`; check the terms with the data provider before reuse beyond research. Please cite both papers above and acknowledge the original data providers.

Created by: Fischer et al 2026

Curated in GEE by: Samapriya Roy

Keywords: Canopy Height, CHM, Airborne Laser Scanning, ALS, Lidar, Forest Structure, Global Canopy Atlas, GEO-TREES, ESA MAAP

Last updated: 2026-12-04
