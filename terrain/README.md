# Terrain for Moon spots

Heights in metres on a 30″ grid (about 0.9 km), in 5° squares named by their south-west corner (N50E010 is 50–55°N,
10–15°E), from 60°S to 85°N; a square that is not here is open sea. Each file is 600 × 600 cell centres, north row
first, each row as differences from the cell before (the first from 0) in zigzag varints, gzipped. Made by
tools/terrain.js in the Moon spots repository, and read by its src/engine/terrain.js.

The sea is set to at least sea level; the land keeps its height. The data was resampled (bilinear) from zoom 8 of the
Terrain Tiles, so peaks come out lower than they are and anything finer than about 1 km is smoothed away.

## Sources

Terrain Tiles (Mapzen, AWS open data), resampled to 30″: SRTM, GMTED2010 and 3DEP courtesy of the U.S. Geological Survey; ETOPO1, U.S. National Oceanic and Atmospheric Administration; produced using Copernicus data and information funded by the European Union - EU-DEM layers; © Commonwealth of Australia (Geoscience Australia) 2017; © offene Daten Österreichs – Digitales Geländemodell (DGM) Österreich; contains information licensed under the Open Government Licence – Canada; © Environment Agency copyright and/or database right 2015, all rights reserved; © Kartverket; Copyright 2011 Crown copyright (c) Land Information New Zealand and the New Zealand Government, all rights reserved; INEGI, Continental relief, 2016; ArcticDEM terrain data DEM(s) were created from DigitalGlobe, Inc., imagery and funded under National Science Foundation awards 1043681, 1559691, and 1542736.

The Terrain Tiles: https://registry.opendata.aws/terrain-tiles/ (attribution: https://github.com/tilezen/joerd/blob/master/docs/attribution.md).
Neither the U.S. Geological Survey nor any other source has approved or endorsed these changes.
