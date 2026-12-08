# Dip Maps

An offline-first Android app for field mapping and survey logging, built for general fieldwork and geological surveys.

## Download

You can download the `.apk` from the **Releases** panel on the right, or go straight to the [latest release](https://github.com/achyardimas2202-prog/DipMaps/releases/latest).

Requires Android 7.0 (API 24) or higher.

## Installation

1. Download `Dip.Maps.apk` from the latest release.
2. Open the file on your Android phone.
3. If prompted, allow installing apps from unknown sources for your browser or file manager.
4. Finish the installation and grant location and camera permissions when the app asks for them.

## What it does

Dip Maps has two modes you can switch between in settings: a general survey mode for GPS tracking and waypoints, and a geology mode that adds outcrop logging, lithology units, layered stratigraphy columns, sample tracking, and a digital compass-clinometer for strike/dip and trend/plunge measurements.

For offline base maps, you can import GeoPDF, GeoTIFF, MBTiles, and KMZ files, plus vector overlays from GeoJSON, KML, GPX, and coordinate-based CSV files. When you have a connection, an optional OpenTopoMap layer is also available.

The built-in field camera stamps coordinates, elevation, and azimuth onto photos and saves them into EXIF metadata, and you can annotate photos or draw outcrop sketches right inside the app. Project data can be exported to PDF, CSV, GeoJSON, KML, GPX, or bundled into a ZIP archive with station photos.

## Permissions

Location access (with a foreground service so track recording keeps running when the screen turns off) and camera access are used for GPS tracking and geotagged photos. Internet access is only used if you switch to the OpenTopoMap base layer; all project records and imported maps stay stored locally on your device.

## Download

![Downloads](https://img.shields.io/github/downloads/achyardimas2202-prog/DipMaps/total)
