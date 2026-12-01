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

Update v13 - personal live train lookup
- Added Find a Train search by four-character headcode using the Trainiac public REST API (no API key and no Cloudflare Worker).
- Matching train runs can be selected and added to the existing Leaflet map. Multiple runs with a reused headcode are listed so the correct origin/destination can be selected.
- Train map markers use a small black rectangular headcode display with green dot-matrix-style lettering and a green indicator dot.
- Tapping a train marker shows operator, origin, destination, progress, last reported station/time, delay at the last report, platform where available and off-route indication.
- Tracked train lookups refresh every 60 seconds while the app is open. Tracked trains can be removed individually.
- Train markers use the existing GPS search radius. If the last reported location is not a station with known coordinates in the local station dataset, the app explains why it cannot place a marker rather than inventing a location.
- Train lookup requires an internet connection. Positions are railway movement reports, not GPS, and are not operational or safety-critical information.
- Trainiac API terms allow free personal, non-commercial projects. Do not use this integration in a business tool, commercial service or public shared app. The API is independent and may be unavailable or change.


TRAIN MAP UPDATE (v14)
- The Find a Train section now displays trains reported within the current GPS search radius directly on the map.
- Train positions refresh automatically every 60 seconds, with a manual Refresh button.
- Train markers are deduplicated by train ID and rendered as compact black/green headcode boards.
- No headcode search or manual add-to-map workflow is required.
- Live train positions require an internet connection; the positions are railway movement reports, not GPS and may be delayed.


Update v15 (1 December 2026): Search radius now extends to 50 miles (with unit conversion in Settings). Nearest-location results are capped at 100 records to reduce browser memory/rendering load. A map guidance note and compact Refresh map button sit below the map. The full-screen map close control is now positioned at the bottom-right.


Update v16 (1 December 2026): Added a Show on map toggle to the Trains in this area panel. Turning it off hides train headcode markers without stopping train-data refresh; turning it back on restores the markers. Train counts continue to report trains detected in the selected radius.

Update v17 (1 December 2026):
- When several train headcodes share a clustered map location, the map popup now includes a dedicated expandable list of those trains, with each headcode, reported delay category, delay minutes where available, last reported location and report time.
- Train headcode boards are colour-coded from the reported delay: green for on time (1 minute late or earlier), yellow for slightly late (2–5 minutes), and red for very late (more than 5 minutes). Grey is used when no delay value is supplied, so missing data is not presented as on time.
- The same delay colours are used for train headcodes in grouped map markers and the train detail popup. A map legend explains the colours.
- Delay values are read from the available delay, delay_minutes or lateness_minutes field. The display is dependent on the live feed providing a usable delay value.


Update v18 (1 December 2026): Train delay colour thresholds revised: green = on time (0–5 minutes late); yellow = slightly late (more than 5 minutes and up to 20 minutes late); red = very late (more than 20 minutes late). Grey remains for missing delay data. Map legend, headcode labels and train detail wording use the same thresholds.


Update v20 – Flexible train headcode boards (1 December 2026)
- Train headcode boards now size to the headcode text instead of using a fixed-width box, preventing longer values from being clipped.
- Grouped/overlapping train boards now allow flexible-width headcode badges and wrap within a wider marker where necessary.
- Service-worker cache version incremented so installed copies can fetch the updated files.


Update v22 – Automatic GPS on launch (1 December 2026)
- The app now requests the device current GPS location immediately during startup. When permission is granted, the map and nearest-location results centre on the fresh location and nearby train results refresh. If permission is denied or unavailable, the manual Locate me control remains available.
- Service-worker cache version incremented to ensure installed copies receive the change.


Update v24 (1 December 2026):
- Map pin popups now support vertical touch scrolling on mobile, including long crossing details and grouped result/train lists. Popup content has a bounded height, momentum scrolling and contained scroll gestures so the map does not pan instead of the popup.
- Service worker cache version incremented to v24 to force installed copies to receive the update.


Update – Unified map pin popups:
- Reworked map pin popups into one compact, easy-to-read screen with separate sections for train headcodes, level crossings, railway access points and stations.
- When several categories share a map location, all matching information appears together in the same popup rather than separate dropdowns.
- Train headcodes retain their delay colours and show delay, reported location and report time where available.
- Crossing entries retain crossing type explanations and status where available; access points and stations retain their available identifiers and distance.
- Popups remain vertically scrollable on touchscreens when there is more information than fits in the available screen space.


Update – all enabled railway data displayed on map:
- Map markers are now assembled directly from all enabled data categories: level crossings, railway access points and stations, plus trains when the train-map toggle is enabled.
- The map no longer depends solely on the visible results-list array to decide which non-train locations to draw.
- Existing search terms, category switches, radius filtering and the 100-nearest-result safety limit are retained.
- Added a note beneath the map explaining which data categories are displayed.


Update v25 – automatic train refresh and complete location popups
- Train feed refreshes every 60 seconds while the app is visible, and refreshes when the app returns to the foreground or internet connectivity is restored.
- Train refreshes preserve the map view and reopen the popup the user was reading when possible.
- Map popups now show all populated fields supplied by each crossing, railway access point, station, and train movement record, including coordinates. Missing fields are omitted; nested values are displayed as JSON.
- Train positions remain movement-report-derived, not GPS, and are for reference only.


Latest update (v26):
- Train positions refresh automatically every 60 seconds while the app is visible, and when it returns to the foreground or reconnects to the internet.
- Added a Refresh button at the top-left of the full-screen map. It refreshes the displayed location results and requests updated train positions.
- Map popups show all available fields for crossings, stations and train movement reports. NHD access-point popups now also retain and display every non-empty field from the source regional CSV record, not only the fields used to plot the point.


UPDATE v27 — station popup and display improvements
- Train information is collapsed by default in station popups when more than one train record is associated with the station; tap to expand.
- Station popups include nearby NHD railway access points within 1 km, where access-point data is enabled and available.
- Popup dates use DD/MM/YY and times use 24-hour HH:mm.
- Train popups show a delay reason when the movement feed supplies one; otherwise they explicitly state that the feed did not supply a reason.

Map popup display: location and train sections are collapsed by default and show a compact summary with category, count and example names/headcodes. Tap a section summary to expand full details; tap again to collapse.


UI refresh (v28): refined compact spacing, clearer card hierarchy, improved touch targets and focus states, and a collapsible map legend to reduce clutter. Existing map, data, popups, train refresh and station departure features are retained.


UI update v31: larger map preview; train visibility toggle moved into Categories and search filters; nearest results default to 10; nearest railway locations list collapsed by default.


UPDATE v33 — GPS and map layers
- Device GPS is refreshed every 60 seconds while the app is visible and online, and when returning to the foreground.
- Full-screen map layer selector includes Street map, Satellite imagery and Topographic map, plus optional OpenRailwayMap infrastructure and speed overlays.
- Map markers and train overlays remain on top when changing base map.


Latest train-area display update: the area train list shows up to the 10 nearest reported train positions, ordered by distance from the current GPS position. Each train row opens a custom status dialog with available headcode, operator, status, delay, delay reason, origin, destination, reported location, last report, event and distance fields. Operator badges use distinct background colours where the feed identifies a recognised operator; unavailable or unrecognised operator values are labelled neutrally.


Update v38 (1 December 2026): The 'Trains in this area' train-position feed refreshes automatically every 60 seconds while the app is visible and online. Returning to the foreground also triggers a train-feed refresh. Automatic GPS and general map refresh remain disabled; use Locate me and Refresh map for those actions.


LIVE STATION DEPARTURES (TRAINI)
A collapsible Live station departures panel uses the nearest station from the local GPS fix by default. Users can select another station by name or three-letter CRS code. It requests up to 10 departures from https://api.traini.ac/v1/departures/{CRS}. Each service expands to show operator, headcode, origin, destination, scheduled and estimated departure, delay, platform, delay reason, service class, coach count, formation information and calling points where supplied. Requires internet access.
