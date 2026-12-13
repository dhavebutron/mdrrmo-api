# Maasin City, Southern Leyte CDRRMO/MDRRMO API & GIS Assets.

PHP 8.3 + PostgreSQL API, Maasin City municipal/barangay boundaries (71 features), and 9 QGIS-exported GeoJSON layers for Maasin City, Southern Leyte.

## Endpoints.
- `GET /` — Health check (`?db=check` for safe database diagnostics)
- `POST /api/incidents/create.php` — Submit incident with optional GPS & photo (`BYTEA` storage in `public.incident_photos`)
- `GET /api/incidents/list.php` — List recent incidents with `has_photo` & `photo_url`
- `GET /api/incidents/view.php?id=<id>` — Single incident details with photo metadata
- `GET /api/incidents/photo.php?id=<id>` — Stream stored incident photo
- `GET /gis/boundaries.geojson` & `GET /gis/maasin_*.geojson` — Maasin City QGIS GeoJSON layers
