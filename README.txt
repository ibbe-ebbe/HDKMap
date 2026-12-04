CITY MAP SITE - files for GitHub Pages
======================================

index.html            the map site (edit the CONFIG block at the top)
data.json             your places (this is the Kulhudhuffushi file you uploaded)
sw.js                 offline support
manifest.webmanifest  lets people install it as an app
icons/                app icons (replace with your own if you like)
picker.html           tool: tap the map to add places, download data.json
calibrate.html        tool: makes the numbers for the blue GPS dot

YOU MUST ADD
  tiles/              your map image cut into tiles (tiles/z/x/y.jpg)
                      vips dzsave map.png tiles --layout google --suffix .jpg
                      (or gdal2tiles.py).  Native zoom = ceil(log2(longest side / 256)).

PUT ON GITHUB PAGES
  1. Create a repository, upload all files and the tiles folder.
  2. Settings > Pages > Deploy from branch > main > / (root).
  3. Open https://YOURNAME.github.io/REPO/

FOR YOUR OWN MAP
  1. Cut your image into tiles, set tiles.w / tiles.h / tiles.native in CONFIG.
  2. Open picker.html, add places, download data.json, replace the old one.
  3. Optional GPS: open calibrate.html, add 4+ points, paste the geo line into CONFIG.
     (or set geo: null to turn GPS features off).
  4. In sw.js change VERSION (map-v2, map-v3...) every time you update data.json.

Open the pages through your site (or a local server), not by double-clicking the files.
