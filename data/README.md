# Place names database (OpenStreetMap)

`places-osm.tsv` is the place-names table bundled in the «مواعيد الصلوات» app. The app uses it to name the user's city or village without internet.

- **Source:** OpenStreetMap, © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
- **Licence:** this database is made available under the Open Database License (ODbL) 1.0 — https://opendatacommons.org/licenses/odbl/1-0/
- **How it was made:** extracted via the Overpass API.
  - Worldwide: all `place=city` and `place=town` nodes.
  - In Saudi Arabia: also `village` and `hamlet` nodes, keeping only those with an Arabic name. Villages and hamlets inside a city's estimated built-up radius (from its population) were left out.
- **Columns** (tab-separated, `#` lines are comments):
  - latitude×10⁴
  - longitude×10⁴
  - kind (0 city, 1 town, 2 village, 3 hamlet)
  - Arabic name (or the default name)
  - English name (or the default name)
  - estimated size in km×10
