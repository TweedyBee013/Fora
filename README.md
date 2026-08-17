# Fora — map packs

Offline map packs for the Fora foraging app, published as release assets.
The app reads `releases/latest/download/catalog.json` and offers each listed
region for download.

## Sources and licences

- **Norway:** Kartverket N50 Kartdata — © Kartverket, CC BY 4.0
- **Everywhere else:** OpenStreetMap via Geofabrik extracts — © OpenStreetMap
  contributors, ODbL 1.0
- **Heights:** Copernicus GLO-30 (© European Union) · **Sea:** osmdata.openstreetmap.de

Packs are built by `Tools/tiles/build-n50-tiles.sh` and `build-osm-tiles.sh` in the
app repository, and published with `publish-packs.sh`. Region ids are stable across
rebuilds, so a weekly refresh updates vintages without changing identities.
