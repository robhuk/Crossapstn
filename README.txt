RAILWAY LOCATION FINDER — UNIFIED PWA

ONE SCREEN
- Crossings, National Hazard Directory access points and railway stations appear together in one distance-sorted results list.
- Category filters let you show/hide any of the three groups without changing screens.
- Search covers crossing name/UID/ELR, access point name/Hazard ID/ELR/item code/mileage, and station name/CRS.
- One GPS fix powers all three categories. Map markers use separate emojis for crossings, access points and stations.

DATA
- 6,121 level crossing records from the supplied August 2025 risk assessment spreadsheet.
- 2,605 station records with coordinates from the supplied UK station CSV.
- National Hazard Directory access points are downloaded by region from the public infrastructureclub/nr-national-hazard-directory GitHub mirror using its 2025 CSV header format. The app converts British National Grid Easting/Northing to WGS84 coordinates and saves each region in IndexedDB.
- Access-point records are not bundled in this ZIP: the app automatically starts downloading all 12 regional datasets on first online launch. You can also use “Update all UK access points” to refresh manually. Saved regions are then available offline. Regions that cannot be downloaded are reported; previously saved copies are retained.
- Mind the Gates catalogue and crossing detail are fetched on demand; live status requires internet.

INSTALL
1. Extract the ZIP. Upload the CONTENTS of the railway-location-finder folder to the root of an HTTPS static site (e.g. GitHub Pages).
2. Open the HTTPS address in Safari/Chrome and allow GPS.
3. The app automatically downloads the 12 regions on first online launch; use “Update all UK access points” for a manual refresh.
4. Add to Home Screen / Install app.
5. Reopen online once to cache the app shell and crossing/station databases.

LIMITATIONS & SAFETY
- GPS distance is straight-line distance, not walking distance.
- Map tiles and Mind the Gates live status require internet. The local crossing/station datasets and downloaded NHD access-point records can be searched offline.
- Access-point records are reference data only, not permission or authority to access railway infrastructure. They do not replace approved safe-work packs, authorised access arrangements, current railway systems, or local safety controls.
- Mind the Gates forecasts are estimates. Never use this app or a forecast to decide whether it is safe to cross. Always obey crossing lights, signals, barriers and railway instructions.
- Location is processed locally. The GPS position is not sent to the NHD data mirror or Mind the Gates.


Update v7 - live map status and collapsible fields
- Level crossing map markers now carry a green dot for live OPEN, red dot for live CLOSED, and grey dot when status is unknown. The map popup also displays the current Mind the Gates status. Map markers refresh as live status data is retrieved.
- GPS, category/search filters, database totals and nationwide NHD download sections can each be collapsed independently.
- Each result card keeps its name and live crossing status visible while its other fields and actions can be expanded or minimised. Live status detail panels retain their own minimise/expand control.
- Live status is informational only and does not replace crossing lights, barriers, signals or railway instructions.

Update: Database totals section removed. Nationwide access-point data update controls are now inside Settings at the bottom. Results limit includes Show all, which removes the 100-result cap for both results and map pins.


LIVE TRAIN MAP (EXPERIMENTAL)
-----------------------------
The map includes an optional "Show live trains in search radius" layer.
It requests estimated train positions from Railinfo UK:
https://api.railinfo.uk/map/trains

Train markers are filtered locally against the app's current GPS position and
selected search radius. The layer refreshes approximately every 60 seconds.
The service requires an internet connection and device GPS. It is an
experimental third-party feed; positions are estimates based on reported
railway movements, not continuous GPS. The app shows an unavailable message
if the feed cannot be reached or its response cannot be interpreted.

ROLLBACK
--------
The previous release is preserved separately as
Railway-Location-Finder-Previous-Version.zip. To revert, replace the hosted
files with the contents of that previous ZIP.


LIVE TRAIN MAP FIX (EXPERIMENTAL)
--------------------------------
The train layer now supports GeoJSON FeatureCollection responses as well as
plain JSON arrays. GeoJSON coordinates are read in the required [longitude,
latitude] order and feature properties are used for headcodes and train details.
The app filters positions against the device GPS position and selected search
radius. If the provider returns no usable coordinate features, the status
message explains that rather than silently showing zero trains.

The full-screen map close (X) control is forced above the map tiles and
remains visible in full-screen mode. Escape also closes the full-screen map.
