# Dinosaur Atlas

Explore 309 dinosaur records on a world map and a geological timeline. The map uses present-day reference coordinates for the countries and regions named in the data. Multiple records can share a marker location.

<img src="dinosaur-geovisualization-preview.gif" alt="Preview of the site" width="600">

## Open the atlas

Clone or download the repository and open [index.html](index.html). The map data are bundled. An internet connection is needed to load D3.

- Drag across the timeline to filter by age, or choose a period from the menu.
- Hover over a point to see a record’s name, group, location, and age.
- Use **Reset** to restore all records. **Focus view** hides the page heading.

## Data and method

The [record CSV](data/dinosaur_records.csv) contains the cleaned records, country reference points, and midpoint ages used by the timeline. The original source records link to the [Natural History Museum’s Dino Directory](https://www.nhm.ac.uk/discover/dino-directory). The [world GeoJSON](data/world.geojson) supplies the present-day boundaries. D3’s Patterson projection positions the points, and the timeline brush filters them by midpoint age.

The records show the coverage of the source collection. Country reference points can be far from a specimen’s discovery site, and continental positions have shifted since the Mesozoic.
