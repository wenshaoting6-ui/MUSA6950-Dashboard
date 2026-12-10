NYC Modular Housing Site Screening
Extract the entire ZIP. In the extracted nyc_dashboard folder open a terminal and run:
  python -m http.server 8000
Then open http://localhost:8000 in a browser. Internet access is required for MapLibre and OpenStreetMap tiles. No API key required. For public deployment upload this folder to a static host.
Data: four final exclusive pole files, 141823 candidates; 24240 vacant land records (57 parking facilities excluded). Manhattan has no pole inventory. Pole IDs prefixed by borough. No cross-borough deduplication. Distances precomputed in EPSG:2263 to parcel polygons (zero for interior), up to 200 ft; filters apply to nearby poles regardless of borough display filter. No coverage completeness or ground truth validation. CSV near_count=-1 indicates Manhattan not assessed. Source attributes are retained selectively for display. Browser interaction has not been end-to-end tested.
