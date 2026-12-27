# Military Flights Monitor

![Military Flights Monitor live map over Europe on the dark basemap: tankers, transports, VIP jets, trainers, helicopters, a drone and a reconnaissance aircraft with their flight paths, beside the ranked contacts list](assets/military-flights-monitor-live-map-europe-dark.png)

Live: [logicencoder.com/military-flight-tracker](https://logicencoder.com/military-flight-tracker/)

I was interested in what is happening above my head and around me. It is good to know these things.

Aircraft tell the world where they are by radio, but as a plain list it is only codes and numbers. Military Flights Monitor picks the military ones and puts them on a live map, says what each of them is and why it may be interesting, and remembers what flew before. Just open it and look around.

## Tech stack

| Layer | Technologies |
|---|---|
| Worker | Python, SQLite, ClickHouse |
| Live service | Python, WebSocket |
| Plugin | PHP 7.4+, WordPress 6.0+, shortcode |
| Interface | JavaScript, MapLibre GL JS (WebGL, bundled), SVG charts |
| Basemaps | Own dark and night tiles from Natural Earth and NASA Blue Marble; Esri satellite and terrain |
| Data sources | adsb.fi, adsb.lol, FlyItalyADSB, OpenSky Network, Plane Alert DB |
| Tests | Python, Node.js and PHP |

## Live map

The live map is where you start. Every aircraft is a small plane turned the way it flies and coloured by what it does or how high it is. Above the map you see how many are on it, how many are tracked, how many are worth a closer look, whether somebody has declared an emergency and how old the data is.

**Trails** draws the path of the current flight and **Labels** puts names to the aircraft. Between two updates the planes keep moving by their last known speed and direction, for 60 seconds at most, and an older position is drawn faded so you do not take it for a fresh one. The map remembers how you left it.

## Basemaps

The dark map keeps the aircraft in front. The other three are one click away.

**Satellite** shows the ground under a flight, from mountains to coastline.

![Military Flights Monitor live map over Europe on the satellite basemap with aircraft and flight paths](assets/military-flights-monitor-live-map-europe-satellite.png)

**Night** is a deep blue map with the relief under it, easy on the eyes in a dark room.

![Military Flights Monitor live map over Europe on the night basemap with aircraft and flight paths](assets/military-flights-monitor-live-map-europe-night.png)

**Terrain** has the relief, regions, seas and the names of mountains.

![Military Flights Monitor live map over western and central Europe on the terrain basemap with aircraft and flight paths](assets/military-flights-monitor-live-map-europe-terrain.png)

## Layers and measuring

An aircraft makes more sense when you know what is under it. You can switch on military air bases, the areas where tankers were seen refuelling, the places where aircraft circle, the density of the last 14 days, and the restricted and training areas of the United States.

**Measure** gives the distance and direction between two points or two aircraft. **Near me** tells you what is above your head right now: it lists the five aircraft nearest to you.

![Military Flights Monitor map of Europe with the air base and refuelling area layers switched on and flight paths off](assets/military-flights-monitor-air-bases-refuelling-layers.png)

## Aircraft detail

When something interesting flies by, click it and you get its card: how high and how fast it flies, where it is heading, which networks hear it, the nearest airfields, the weather below, when it was seen before and what else is in the area. If there is a photo of that very aircraft, it is shown with the name of its photographer.

Each aircraft has a score from 1 to 10, and the card always says why. It can be an aircraft that listens to signals, one that circles in one place, or an emergency code. You can also keep the aircraft in the middle of the map, hide all the others, send somebody a link to exactly this one, or download its path as KML or GPX.

![Military Flights Monitor card of a signals-intelligence aircraft over the Black Sea with its flight path, nearest airfields, history, reasons for score 9 and aircraft in the area](assets/military-flights-monitor-aircraft-card-black-sea.png)

## Airfields

Airfields can be opened too. The panel shows what is near the airfield now, everything seen there in the last 12 hours, which types come most often and where they fly from and to. If one of them interests you, **Watch this base** adds it to your watchlist, and every airfield also has a full page of its own.

![Military Flights Monitor airfield panel of San Javier in Spain with trainers on the satellite map, visitors of the last 12 hours, most frequent types and busiest routes](assets/military-flights-monitor-airfield-panel-san-javier.png)

## Replay

You do not have to sit at the map all day. **Replay** plays the recorded traffic: the last 1, 3, 6, 12 or 24 hours, 3 or 7 days, or one whole day from the archive. Move the slider, change the speed, and a morning over Europe is over in a minute.

![Military Flights Monitor replay of the last 24 hours over Europe with recorded positions, trails, time slider and speed control](assets/military-flights-monitor-replay-24-hours.png)

## Board

The Board is the same traffic as a table, including the aircraft that do not send a position and so cannot be on the map. It has the callsign, type, registration, country, altitude, speed, squawk, score and more, and every column can be sorted.

You can search, filter and hide the columns you do not need, and **CSV** downloads exactly what you see. A click on a row takes you to the aircraft on the map.

![Military Flights Monitor board: callsign, category, type, airframe, registration, ICAO, country, altitude, speed, track, squawk, position and score, with search, filters, columns and CSV export](assets/military-flights-monitor-board-desktop.png)

## Activity

Is today busy, or is it always like this? The Activity view says it in one sentence and shows the aircraft per hour over the last 48 hours. Under it is what is flying by role, how that differs from the same hour on previous days, how high the aircraft are and which types are the most common.

![Military Flights Monitor activity: aircraft tracked now against yesterday and the 48-hour average, aircraft per hour over 48 hours, aircraft by role, roles against a usual hour, altitude bands and the most common types](assets/military-flights-monitor-activity-desktop.png)

## Regions and countries

The Regions view divides the aircraft between parts of the world and picks the most interesting ones in each. Hotspots are the places where they crowd together. Countries are counted by the address the aircraft sends, which belongs to the country where it is registered.

![Military Flights Monitor regions: aircraft by region with Europe first, hotspots near airfields, the most interesting aircraft per region and countries](assets/military-flights-monitor-regions-desktop.png)

## Missions

Transport and training make up a lot of the traffic, so this view leaves them out. What stays are bombers, reconnaissance, airborne radars, maritime patrol, drones, tankers and fighters, sorted by interest, with the time they have been circling in one area. Airfield activity shows who is on the ground, who is arriving and who is leaving.

![Military Flights Monitor missions: every mission aircraft by role, a table ranked by interest, time on station and airfield activity](assets/military-flights-monitor-missions-desktop.png)

## Signal

Not every position is equally good. Some aircraft send their own GPS position, some are located by receivers on the ground and some are only heard. The Signal view shows how many there are of each, what they transmit, how old the last position is and how strong the signal was.

![Military Flights Monitor signal: how aircraft are located, what they transmit, age of the last position and signal strength](assets/military-flights-monitor-signal-desktop.png)

## Intelligence

The Intel view puts together what stands out: special missions and VIP flights with their operators, aircraft flying close to each other, which may be refuelling or in formation, aircraft that stay over one place, very high flyers, and mystery contacts that send nothing but an address.

It also shows which aircraft are new in the log and which were tracked the most in the last 14 days. A click opens any of them on the map.

![Military Flights Monitor intel: aircraft that stand out by signal, special missions and VIP flights with operators, and close pairs](assets/military-flights-monitor-intel-desktop.png)

## History

After a while the traffic has a rhythm. The History view draws it by weekday and hour, for all aircraft or only for one role or one country. It sums up yesterday, lists rare types, new faces and regulars, and keeps logs of emergencies, refuelling, formations and circling.

![Military Flights Monitor history: weekly rhythm heatmap by weekday and hour, summary of yesterday, rare types, new faces and regulars](assets/military-flights-monitor-history-desktop.png)

## About the data

The About view explains the marks on the map, the roles and the scores, and follows the data from the receivers to the page. It also says what the picture cannot tell you: the country is where the aircraft is registered, not where it flies, and a flight path breaks when there was no report for more than 20 minutes.

## Settings and watchlist

You can have feet or metres, knots or km/h, three dark themes, another accent colour, denser rows or bigger aircraft, and choose which view opens first. A watchlist follows an aircraft, a type or the beginning of a callsign, and can send you a browser notification when it appears. Every tool has a keyboard shortcut.

## Sharing and embedding

Every aircraft type, every airfield and the emergency codes have their own page with data to download as CSV or JSON. The link in the address bar holds the view, the aircraft, the filters and the place on the map, so whoever opens it sees the same thing as you.

It is a WordPress plugin, and the whole console goes into a page with one shortcode, `[mil_live]`. New positions arrive by themselves.

## Scope and limits

Everything here comes from public ADS-B, the signal aircraft send out themselves, caught by volunteers with receivers. The sources are adsb.fi, adsb.lol, FlyItalyADSB and OpenSky, and one often hears an aircraft that the others do not.

Many military aircraft fly with the transponder off, and where there is no receiver there is nothing to show. An empty map does not mean an empty sky. Transmitters on the ground are left out.

## Where to start

If you are only curious, stay on the map, click what catches your eye and read why it is interesting. If you want to go deeper, the board, the replay and the history are there for that. And if you have a website of your own, one shortcode puts the whole thing on it.

---

Private code: [military-flights-monitor-bridge](https://github.com/logicencoder/military-flights-monitor-bridge)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
