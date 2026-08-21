# Fora — world land cover tiles

Vector tiles, `landcover/{z}/{x}/{y}.pbf`, zoom 0–6, one layer named `landcover` with a
single `kind` property: `Skog`, `Myr` or `DyrketMark`.

Derived from **ESA WorldCover 2021 v200** (CC BY 4.0) by `Tools/tiles/build-world-landcover.sh`.
Attribution required by that licence:

> © ESA WorldCover project 2021 / Contains modified Copernicus Sentinel data (2021)

Uncompressed on purpose: static hosting sets no `Content-Encoding`, and a renderer handed
gzip where it expects a protobuf draws nothing at all and says nothing about it.
