# Wildfire Atlas data

Online map data for Wildfire Atlas, served as PMTiles from https://omgjoz.github.io/wildfireatlas-data/. The files are split near longitude -100 into west and east. The eastern boundaries are further split near latitude 37 into north and south.

- `data/atlas-places-us-west.pmtiles` and `data/atlas-places-us-east.pmtiles`: places, zoom 10 to 14.
- `data/atlas-boundaries-us-west.pmtiles`, `data/atlas-boundaries-us-east-north.pmtiles` and `data/atlas-boundaries-us-east-south.pmtiles`: boundaries and labels, with full detail through zoom 13.

To use the data, add all five files as sources with the same style layers for each region.

## Sources

- **Fire stations, hospitals, schools and police:** USGS National Map Structures and the HIFLD archive by SeerAI ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Airports and heliports:** FAA data from the same HIFLD archive (public domain).
- **Additional and other places, and neighborhoods:** [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) ([ODbL](https://opendatacommons.org/licenses/odbl/)). The combined data is available here as open downloads.
- **States, counties and towns:** US Census Bureau cartographic boundaries and population estimates (public domain).
- **Fire districts:** public data from Colorado DOLA, CAL FIRE, Oregon State Fire Marshal, Utah AGRC, Kansas Forest Service, Montana DNRC, North Dakota GIS Hub, North Carolina OSFM, Nebraska, Arizona DFFM, Idaho Department of Lands and NIFC.

## Attribution

Places: USGS, HIFLD archive by SeerAI (CC BY 4.0), FAA, © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL). Boundaries: US Census Bureau; fire districts from state agencies (CO DOLA, CAL FIRE, OR OSFM, UT AGRC, KS Forest Service, MT DNRC, ND GIS Hub, NC OSFM, NE, AZ DFFM, ID IDL, NIFC).
