---
name: satellite-osint
description: >
  Use this skill for any research task that involves monitoring, analysing, or
  investigating a physical location using publicly available satellite or aerial
  imagery. Trigger whenever the user wants to: check construction progress at a
  site, verify claims about what is happening at a location, investigate
  infrastructure projects, monitor land use change, assess environmental
  conditions, or cross-reference ground-truth sources (drone footage, news
  photos) with satellite data. Also trigger for requests phrased as "what does
  X look like from above", "can we verify this using satellite images",
  "OSINT on [place]", or any time a user provides coordinates or a named
  location and wants to know what is currently happening there. This skill
  provides a structured multi-band analysis workflow that extracts far more
  information than a single true-color image, and applies calibrated
  uncertainty to all findings.
version: 1.0.0
metadata:
  hermes:
    tags: [research, analysis, osint, vision]
    category: research
---

# Satellite OSINT Skill

A structured workflow for extracting maximum intelligence from publicly
available satellite imagery, combined with open-source ground-truth sources.
Applies the metacognitive researcher framework: every finding is tagged with
a confidence tier, and the skill distinguishes clearly between what is
confirmed, what is inferred, and what remains open.

---

## Phase 0 — Establish context before looking at any imagery

Before opening a satellite platform, gather background:

1. **Identify the target precisely.** Get coordinates (lat/lon decimal or
   DMS), a place name, and ideally a bounding box or known footprint size.
   Wikipedia infoboxes, government project pages, and news articles are the
   fastest sources for infrastructure projects.

2. **Research the subject.** Use web search to understand:
   - What the site is supposed to look like at this stage
   - Official timelines, completion percentages, recent updates
   - Any known controversies, delays, or disputed claims
   - Who operates/owns the site and what their public statements say

3. **Identify the key questions.** Before imaging, write down 3–5 specific
   things you want the imagery to answer. This prevents fishing and keeps
   analysis focused. Examples:
   - "Has construction started on the terminal building?"
   - "Is the southwestern fill boundary complete?"
   - "Are dredging vessels still present?"

4. **Note the season and weather context.** Tropical sites in wet season will
   show more surface water; arid sites in dry season will show more dust.
   Cloud cover affects optical bands. Record the image date.

---

## Phase 1 — Multi-band satellite analysis workflow

Use **Copernicus Browser** (browser.dataspace.copernicus.eu) as the primary
free platform — Sentinel-2 L2A, updated every ~5 days, 10m resolution, free
with no login for basic use.

Run bands **in this order**. Each layer answers different questions.

### Step 1: True Color (B4, B3, B2)
**Purpose:** Baseline visual. Establishes overall site geometry, gross
features, and orientation.

**Read for:**
- Site extent and boundary shape
- Internal road networks (linear features)
- Large stockpiles or cleared areas
- Water bodies (dark)
- Vegetation (green)
- Obvious structural elements if present

**Limitations:** Cannot distinguish material types. Wet and dry compacted
fill look similar. Built structures blend into bare earth.

---

### Step 2: False Color Urban (B12, B11, B4)
**Purpose:** Material discrimination. The most informative band combination
for construction monitoring.

**Color key:**
- Bright white/cyan = dry, highly reflective surface (concrete, lime/cement
  stabilization, processed aggregate)
- Purple/magenta = built hard surfaces (asphalt, roofing, structures)
- Green/yellow-green = vegetation
- Brown/orange = moist bare soil or recently placed fill
- Dark teal/black = open water or very wet saturated ground

**Read for:**
- Construction pads and hardened surfaces (purple/magenta patches)
- Runway or road subgrade treatment (bright white linear features — far
  brighter than surrounding fill)
- Extent and uniformity of fill consolidation
- Discrete rectangular structures vs. amorphous earthworks
- Where the fill boundary transitions to open water

**Key insight:** Cement or lime stabilization of subgrade produces an
extremely bright white signature that is unmistakable in this band
combination. If runway or road preparation has occurred, it will stand out
clearly against surrounding tan/brown fill.

---

### Step 3: Moisture Index (B8A - B11) / (B8A + B11)
**Purpose:** Quantitative surface moisture mapping. Directly answers where
fill is complete vs. incomplete, and where water management infrastructure is.

**Color key (typical display):**
- Deep blue/black = open water or saturated soil (high moisture, index ~+1)
- Cyan = moist soil, wet vegetation
- Yellow = transitional moisture
- Orange = dry compacted material
- Red/deep red = extremely dry — hardened, processed, or sealed surface

**Read for:**
- Precise spatial extent of incomplete fill (blue patches within platform)
- Confirmation of water bodies identified in True Color
- Retention ponds and drainage cells (discrete blue shapes with sharp edges)
- Most advanced construction zones (deepest red = driest = most processed)
- Runway subgrade corridors (should be deep red if cement-stabilized)
- Subsidence risk context: surrounding land moisture level vs. platform

**Key insight:** The moisture index converts the qualitative True Color
observation into a quantifiable spatial map. It will reveal fill deficits
that are invisible in true color, and will confirm or refute the material
interpretations made in False Color Urban.

---

### Optional Step 4: NDVI (B8 - B4) / (B8 + B4)
Use when vegetation change matters — e.g., has mangrove destruction occurred,
is vegetation colonizing older fill, are buffer zones intact.

**Color key:** High positive values (bright green) = dense vegetation.
Near-zero or negative = bare soil, water, impervious surfaces.

---

### Optional Step 5: SWIR (B12, B8A, B4)
Use when you need to distinguish between rock types, soil mineralogy, or
detect thermal anomalies. Also useful for seeing through thin haze.

---

## Phase 2 — Temporal comparison

After analysing the current scene, load at least one historical comparison:

- Use the Copernicus Browser **time-slider** or split-screen compare tool
- Compare: pre-project baseline → mid-construction → current
- Suggested comparison points for infrastructure projects:
  - Year 0 (before any works)
  - Year of major works commencement
  - 12 months ago
  - Current

**What to document:** Changes in land boundary extent, appearance of
linear features, changes in moisture patterns, emergence of structures.

---

## Phase 3 — Open-source ground truth

Satellite imagery at 10m resolution cannot resolve individual structures,
vehicles, or fine construction details. Always cross-reference with:

**YouTube / drone footage**
- Search: `[site name] drone footage [year]`, `[site name] construction
  update [year]`
- Note: publication date ≠ filming date. Flag this uncertainty explicitly.

**Social media**
- Facebook: local community groups, project official pages
- Twitter/X: journalists, aviation enthusiasts, local residents
- Search by coordinates or place name in image search

**Official project communications**
- Developer press releases (often include aerial photos)
- Government agency progress reports
- PPP center project pages (Philippines), equivalent for other countries

**News photography**
- Site visits by journalists produce ground-level photos that directly
  resolve ambiguities from satellite

---

## Phase 4 — Synthesise with calibrated confidence

Apply the metacognitive framework to every finding. Never state a satellite
interpretation as fact without tagging its confidence tier:

| Label | When to use |
|-------|-------------|
| Confirmed | Independently verified by ≥2 sources OR unambiguous in imagery |
| Likely | Consistent with imagery + background knowledge, one source |
| Uncertain | Plausible interpretation but alternative explanations exist |
| Unknown | Cannot determine from available sources |

**Standard output structure:**

```
## What is confirmed
[Confirmed findings — direct observations, cross-verified]

## What is likely / best estimate
[Likely findings — strong inference, single source]

## What remains uncertain
[Uncertain findings — multiple interpretations possible]

## What follow-up observation would resolve uncertainties
[Specific: which band, which date, what to look for]
```

---

## Phase 5 — Follow-up recommendations

Always close with actionable next steps:

- **Which band to run next** and why (e.g., "SWIR would confirm whether the
  bright white patch is cement stabilization or sand stockpile")
- **What date range to check** (e.g., "A pass from 3 months ago would show
  whether the runway subgrade appeared recently or has been there since 2024")
- **What ground-truth source would resolve the key uncertainty** (e.g.,
  "A drone video showing the NE corner from below 50m altitude would confirm
  or deny pile-driving activity")
- **What resolution upgrade would help** (Planet Labs 3m, Maxar 30cm) and
  whether a free trial or academic access might be available

---

## Platform reference

| Platform | Resolution | Update | Best for | Cost |
|----------|-----------|--------|----------|------|
| Copernicus Browser | 10m | ~5 days | Multi-band analysis, time series | Free |
| NASA Worldview | 15–250m | Daily (MODIS) | Rapid change detection | Free |
| USGS EarthExplorer | 15–30m | 16 days | Historical Landsat archive | Free |
| Google Earth / Maps | 30cm–1m | Irregular | High-res structure detection | Free |
| Sentinel Hub EO Browser | 10m | ~5 days | Custom band combos, scripting | Free tier |
| Planet Labs | 3–5m | Daily | Active construction monitoring | Paid |
| Maxar / Airbus | 30–50cm | On-demand | Fine structural detail | Paid |

**For subsidence/deformation analysis specifically:**
Sentinel-1 SAR (free, Copernicus) enables InSAR ground deformation
measurement. Requires SNAP or ISCE software to process. Can detect mm-scale
vertical movement over time — directly relevant to reclaimed land stability
and flooding risk assessment.

---

## Common interpretation pitfalls

- **Cloud shadows** look like water in True Color. Check False Color Urban —
  cloud shadows appear uniformly dark in all bands, water has a distinct
  spectral signature.
- **Haze / thin cloud** can suppress B2 (blue) and inflate apparent moisture.
  If the whole scene looks uniformly moist, suspect haze rather than
  saturation.
- **Wet season vs. dry season** dramatically affects moisture index readings.
  Always note the month and regional climate context.
- **Publication date ≠ acquisition date** for drone/aerial video. A video
  published today may have been filmed weeks or months ago.
- **Absence of structures ≠ absence of work.** Foundation piling and
  sub-surface works are invisible from any aerial platform. An apparently
  bare site may have active pile-driving at depth.
- **Spectral brightness ≠ elevation.** A bright white patch in False Color
  Urban is a dry hard surface, not necessarily an elevated one. Confirm
  elevation differences using shadow analysis or stereoscopic imagery.
- **Official statements vs. satellite evidence** may conflict. Developers,
  governments, and operators have incentives to present progress optimistically.
  When statements conflict with imagery, flag the discrepancy explicitly,
  present both, and specify what additional imagery or ground-truth would
  resolve it. Do not simply defer to either source.