# CLAUDE.md

Context for picking this project up later. The user-facing docs are in README.md; this file covers how the integration works, what was verified, and what is still open.

## What this is

`spdbf_nearby` is a Home Assistant custom integration, distributed through HACS as `Drakknar/ha-spdbf-nearby`. It shows public transport stops near a tracked person on the Home Assistant map, with live departures, using the author's own [DBF](https://github.com/derf/db-fakedisplay) (db-fakedisplay) server. Home Assistant talks to that DBF server, and only while DBF can't deliver, to Transitous (since 0.9.0).

It belongs with two sibling projects:

- **`Drakknar/db-fakedisplay-patched`:** the DBF image this integration expects. Upstream DBF doesn't return coordinates for HAFAS stops (BVG etc.), so without the patched image only DB stations appear.
- **`Drakknar/ha-dbf-departures-card`:** a dashboard card for db_infoscreen sensors. It is unrelated to this integration's map dialog. When the author talks about "the map" or tapping a stop, they mean this integration.

## Layout

This folder is self-contained, like `ha-audiocpp`: code and these notes. Only `hacs.json` and `README.md` sit at the repository root, because HACS needs them there.

```
<repo root>/
  hacs.json, README.md              HACS metadata (min HA 2026.11.0) and user docs
  custom_components/spdbf_nearby/   <- this folder
    __init__.py         Serves www/ as static files, injects spdbf-loader.js on every page
                        (add_extra_js_url), registers the WebSocket commands, creates the
                        TransportService and the coordinator, runs the status checks every minute,
                        sets up binary_sensor (always) and geo_location (if map stops are on),
                        adds the dashboard resource, migrates 0.8 entries (minor version 2)
    service.py          TransportService: what every feature asks. DBF, else Transitous, else
                        the last known answer, for boards, trips, search and rides; runs checks
    dbf.py              Core: DbfClient talks to DBF only (fast fail), reads boards, searches,
                        caches full boards, fetches trips, async_check (one live board, past caches)
    transitous.py       TransitousClient: boards (v6/stoptimes), trips (v6/trip), stop search and
                        DBF-stop matching (v1/geocode), in the integration's own shapes
    last_known.py       LastKnown: last good boards/trips/searches/rides in HA storage
                        (spdbf_nearby.last_known.<entry_id>), 24 h, capped per kind
    status.py           DbfStatus: per-network check results, "down for real" after problem_after,
                        the Repairs notice
    binary_sensor.py    "spdbf DBF problem" (device class problem), attribute spdbf_status: true
    frontend.py         Adds/updates/removes the loader as a Lovelace resource (storage mode)
    stations.py         Core, no network: Stop/Board, tidy_line, DB + BVG linking, same-board
                        merging, board combining, search ranking
    coordinator.py      The map feature: follows the tracked entity, keeps nearby stops and their
                        departures; with map stops off it only answers "nearby"
    websocket_api.py    spdbf_nearby/search, /nearby, /board and /trip for the cards and the dialog
    llm.py              Assist tools (HA 2026.10 llm platform): departures, line_status,
                        nearby_stops, connection, commutes; read-only, prompt fragment
    assist.py           What the tools answer: where "near me" is, stop lookup, filters,
                        towards (trip lookups), line status, connection plans, dashboard commutes
    geo_location.py     One SpdbfStop entity per stop; added and removed as the stop list changes
    config_flow.py      Setup and options flow
    const.py            Settings, defaults, FRONTEND_VERSION (= manifest version), thresholds
    www/
      spdbf-loader.js           The only extra module: imports the three files below, retrying
                                until they load
      dbf-core.js               Frontend core, window.dbfCore: tidyLine, lineKey, lineStyle (line
                                colours), showStop (departure dialog), showTrip; also replaces
                                more-info for stop entities (window.spdbfShowStop: old name)
      spdbf-stop-search-card.js custom:spdbf-stop-search-card, the stop search card
      spdbf-connection-card.js  custom:spdbf-connection-card: one connection from a db_infoscreen sensor
      marker-{train,bus,stop}.svg   Map marker pictures (entity_picture)
    dashboard_card.yaml Example map card and Markdown departures card
    translations/en.json
    CLAUDE.md           These notes
```

## How it works

- **Following the person:** the coordinator listens to state changes of the tracked entity (a person or device tracker with GPS). Fixes worse than 250 m accuracy are ignored.
  - Moving 100 m or more, or a stop list older than 15 minutes, triggers a new stop lookup.
  - Smaller moves only refresh the distances, without asking DBF.
- **Stop lookup:** `POST <server>/_geolocation` with `lat`, `lon` and `hafas=<service>`. It is called once per HAFAS source. Each call also returns the DB (IRIS) stations, flagged with `hafas == 0`, so DB needs no call of its own.
  - Candidates without `lat`/`lon` are dropped, and a Repairs issue (`missing_coordinates_<entry_id>` since 0.12.0, linked to the entry; the old shared `missing_coordinates` is deleted at setup) explains that the server needs the patched image. Since 0.12.1 unload closes the `DbfClient` (`async_close`, like `DbfStatus`), so a late answer to the old client after a reload no longer creates a notice nobody deletes.
  - Stops are filtered by radius, sorted by distance and capped at the configured maximum.
  - If a lookup fails but stops are already known, the old list is kept.
- **Departures:** `GET <server>/<eva>?mode=json&limit=<3 × departures>[&hafas=<service>]`, refreshed every scan interval (60 s by default). At most 4 requests run in parallel, because DBF's default container has only a few workers.
  - **Why the entity keeps few departures:** they are the next N across all lines, which at a big station is a handful of lines. Alexanderplatz (BVG 900100003) has about 95 departures in 30 minutes across ~20 lines, so 5 rows held 1–2 U2 trains. The dialog therefore loads the full board itself (below) instead of reading the entity.
  - **DB stations:** IRIS first. If IRIS is empty or fails, the integration retries through DBF's ÖBB HAFAS backend, which accepts DB station numbers. Example: Berlin Zoologischer Garten's IRIS board is empty. `departures_via` records when the fallback was used.
  - IRIS boards include arrival-only rows, hence the `3 ×` limit. IRIS times are German local time (`Europe/Berlin`).
- **Merging duplicate stops (since 0.3.0, option `merge_duplicates`, default on):** BVG lists one station several times, and many of these return the same board. Checked 2026-10-14: Alexanderplatz 900100003, …024 (Dircksenstr.) and …026 (Gontardstr.) have identical boards; so do four Hermannplatz stops. Names are no safe guide: the Memhardstr. tram stop has its own board.
  - **How:** on each stop lookup the coordinator fetches departures for up to 2 × max stops candidates and groups stops of the same source whose departure lists (line, destination, scheduled time; at least 2 rows) are identical.
  - **Which stop is kept:** each group keeps its shortest name, usually the station itself. The others go into `merged_stops`, and the groups are capped at max stops.
  - **When:** only at lookup time (move ≥ 100 m or 15 min), so markers don't flicker between refreshes. With departures set to 0 nothing is merged.
- **Merging DB and BVG stations (since 0.4.0, option `merge_networks`, default on):** a DB station and the BVG rail stop of the same station are one stop. Boards can't be compared here: DB (IRIS) has regional and long-distance trains, BVG has U-Bahn, trams and buses, and both have the S-Bahn.
  - **Matching** (`_link_networks`, `_station_names`): the BVG stop's name must start with a rail prefix (`S `, `U `, `S+U `), and the two must be at most 300 m apart.
    - **Name normalisation:** lower case; brackets dropped (`(Berlin)`, `(S)`, `[Bus]`); the rail prefix dropped; `straße`/`str.` → `str`; `Hbf` → `hauptbahnhof`; `Bhf` dropped.
    - **City prefix:** DB names may also match without their first word, the town ("Berlin Savignyplatz" → "savignyplatz").
    - **Effect:** bus and tram stops of the same name stay separate.
  - **Checked against live DBF data (2026-10-14):** Savignyplatz, Alexanderplatz (both DB entries), Hauptbahnhof (`S+U Berlin Hauptbahnhof` ↔ `Berlin Hbf`, `Berlin Hbf (S-Bahn)`), Friedrichstraße, Brandenburger Tor, Zoologischer Garten, Spandau (`Berlin-Spandau`), Ostkreuz, Rummelsburg, Südkreuz, Potsdamer Platz, Gesundbrunnen (`Berlin Gesundbrunnen(S)`) and Humboldthain all matched. No bus or tram stop did.
  - **The kept stop:** the BVG stop stays, with its key, name and link. The DB stations go into `linked` and `merged_stops`, and `networks` becomes e.g. `["BVG", "DB"]`.
  - **Departures** (`_combine_boards`): the BVG board as is, plus the DB rows whose line (spaces ignored: `S 7` = `S7`) isn't on it. Taking each line from one board avoids showing an S-Bahn train twice without matching trips.
    - **Applies to:** the entity's departures and the dialog's `board` command for that stop.
    - **While on the public fallback:** only the own board is fetched.
  - **When:** it runs at lookup time after the same-board merge. Unlike that one, it also works with departures set to 0.
  - **Search and nearby results (since 0.4.1):** the same linking applies to `search` results and to a fresh `nearby` lookup elsewhere, since it needs no departures.
    - **Linked stops:** results carry `linked` (`[{eva, network}]`), and the dialog sends it with `board`, so a searched DB + BVG station shows both networks.
    - **Exit stops** of one station (Dircksenstr., Gontardstr., …) still appear separately in search: telling them apart would take a board per result.
  - **Search ranking (since 0.4.1):** DB's station list matches loosely, and DBF lists DB before BVG. Live on 2026-10-14, "Alexanderplatz" started with "Neanderthal" and "Hauptbahnhof" with Düsseldorf.
    - **Order:** first the station itself (its normalised name equals the query, "Hbf" = "Hauptbahnhof"), then other names containing the query (e.g. its exits), then the rest; nearest first within each group. Distance is measured from the card's position, else the tracked person.
- **Stop search (since 0.3.0):** `POST <server>/_geolocation` with `q=<name>` and `hafas=<service>`, once per HAFAS source like the coordinate lookup. This needs the `station-name-search.pl` patch of `Drakknar/db-fakedisplay-patched`. Upstream answers `{"error": "Invalid lon/lat received"}`, which the coordinator turns into a "use the patched image" message. Upstream's own name search only renders HTML, and its JSON mode returns just an error for ambiguous names.
- **Your server down (since 0.3.0):** all DBF requests go through `DbfClient.request_json`.
  - **Fast fail:** a connection error, a timeout (5 s to connect, 20 s in total) or a gateway status (502/503/504) marks the server down (`ServerUnreachable`). Any other HTTP error comes from DBF itself (a failing backend: `DbfError`, board `failed=True`).
  - **Retry:** while down, the server is skipped for `PRIMARY_RETRY_AFTER` (60 s), then the next request probes it. An outage therefore costs one round of at most 4 timeouts, not one per stop. Status checks always reach the server and end the window on success.
  - **At startup (since 0.9.0):** a failed stop lookup no longer fails setup (before, `UpdateFailed` kept the entry in setup retry, so no status checks, fallbacks or card boards). The map starts empty and the lookup is retried every refresh. `not_ready` remains for entries in setup retry for other reasons.
  - **Options while down:** they can be saved if the server URL is unchanged.
- **Fallbacks (since 0.9.0, `service.py`; owner's order, 2026-10-22: DBF → Transitous → last known):**
  - **When:** a board falls back when DBF is unreachable or `failed` (answered with an error). An empty board (no service right now, DBF's HTTP 300 "no data") is an answer. Search falls back on `ServerUnreachable`, or on a `DbfError` while a status check fails (an unpatched server's refusal is no outage). Trips: Transitous refs (`{transitous: id}`) go to Transitous; DBF trips fall back to last known only (a DB/BVG trip can't be looked up on Transitous). Rides: last known while degraded.
  - **Transitous (option `fallback`, default on):** `api.transitous.org`, User-Agent `spdbf-nearby-home-assistant/<version>`. A DBF stop is matched by `v1/geocode` (name + position bias): BVG/VBB numbers are part of VBB stop ids (`de-VBB_de:11000:900110001`), so they match exactly; others by `station_names` and ≤500 m when the position is known. Never "first result": geocoding is Europe-wide. Matches are cached per process. Boards: `v6/stoptimes?stopId&n&radius=50` (the station's platforms, not nearby bus stops), 60 s cache. Search results are stops with network `Transitous` (accepted by `board`; no DBF link).
  - **Map politeness:** while `degraded` (fast-fail window or a failing check), only the `FALLBACK_STOPS` (3) nearest map stops are fetched live (DBF → Transitous); the others get their last known board (`live=False`). Map stops keep only `departures` (5) rows, so those run out within minutes (seen live 2026-10-22: 5 of 9 paused stops empty after 7 min); since 0.9.1 such a stop then asks Transitous at most every `PAUSED_STOP_REFRESH` (5 min).
  - **Last known (`last_known.py`):** good answers per key (board: `source_eva` plus linked; trip: the ref as JSON; search: `search_text(query)`; ride: start/end/lines), 24 h, at most 200/100/50/50, saved 60 s after a change, deleted with the entry. Departures carry `expected` (ISO), so a kept board is shown with minutes from now and departed rows dropped. A map stop's few rows don't replace a dialog's longer board younger than 5 min.
  - **Marking:** boards have `origin` (`dbf`, `transitous`, `last_known`) and `as_of`; `fallback` stays as `origin != "dbf"`. Entities show `fallback`, `origin`, `as_of` (unrecorded). The dialog, search card and connection card show "from Transitous (DBF can't deliver)" / "last known, as of HH:MM" (`dbfCore.originNote`).
  - **Why not dbf.finalrewind.org any more (owner, 2026-10-22):** same upstreams as yours (it fails together with them, which is the outage actually seen), no name search, no BVG trip ids, 10 requests/min. Entries from 0.8 are migrated: `fallback_url` dropped, `fallback` set on (the old on/off meant something else).
- **Status checks (since 0.9.0, `status.py`):** every `STATUS_INTERVAL` (60 s) `async_check` fetches one live board per network: `STATUS_STATIONS` (Berlin Hbf: DB 8011160, BVG 900003201) else the nearest map stop of that network. The URL carries `spdbf_check=<epoch>`, so a cache in front of DBF (the owner's SWAG `spdbf` site serves stale boards up to 15 min) can't answer. 5xx, timeouts and gateway errors fail; HTTP 300 counts as working.
  - **Per network:** a network failing for `problem_after` (option, default 10 min) makes DBF "down for real", even if the other works. One working check of that network ends it.
  - **Shown as:** the *DBF problem* sensor (since 0.11.1 native naming: `has_entity_name`, translation key `dbf_problem`, on the service device "spdbf Public Transport", so new installs get `binary_sensor.spdbf_public_transport_dbf_problem`; older installs keep their entity id; unique id `<entry>_dbf_problem`; attributes `failing_since`, `failing` {network: since, reason}, `last_check`, `fallback`, `spdbf_status: true` for the frontend to find it), the Repairs issue `server_unreachable_<entry_id>` (now "DBF isn't delivering departures"; its `since` is local time, "23:40" until 0.12.0; since 0.12.1 always with the date, "Nov 6, 23:40", because the notice keeps its text until the problem ends; the log line adds the date only before today), and the cards' and dialog's warning line. All clear on recovery. Since 0.12.0 (HA 2026.11) the issue is linked to its config entry (`config_entry_id`): HA hides it while the entry is disabled and deletes it with the entry (and at startup for entries that no longer exist). Unload no longer deletes it; after a reload the first round with no failing network does (also a round with nothing to check by design: no DB/BVG source and map stops off). With map stops on, an empty round only means the lookup found no stop to check, so it keeps the previous state, as before 0.12.0 (`DbfStatus(map_stops=...)`). It also ends when the problem clears while a newer failure is still under problem_after. `DbfStatus.async_close` still drops late rounds, and both notices are only created while their entry exists, because an issue can't be linked to a removed entry (HA raises).
  - **Known limitation (not fixed): reload during an outage.** The kept notice stays, but the new `DbfStatus` starts fresh: `failing_since` resets, so the *DBF problem* sensor is off for up to `problem_after` while the notice still shows.
- **WebSocket commands (`websocket_api.py`):**
  - **`search`** `{query}` and **`nearby`** `{latitude?, longitude?}` return `stops` with name, eva, network, coordinates, `distance_km`, `entity_picture`, `url`, `merged_stops` and `networks`.
  - **`nearby` without a position,** or within 100 m of the tracked entity, returns the coordinator's current (merged) stops. Elsewhere it does a fresh, unmerged lookup.
  - **`board`** `{eva, network, linked?, name?, latitude?, longitude?}` returns up to 80 departures (150 rows asked from DBF), cached for 20 s per stop (not while unreachable). It also returns `fallback`, `origin`, `as_of` and `server_unreachable`. `network` must be a configured source or `Transitous`; name and position help find the stop on Transitous.
  - **`search`** also returns `origin` and `as_of`; **`trip`** accepts `{transitous: id}` and returns `origin` (and `as_of` when last known).
  - **Errors:** `server_unreachable`, `dbf_error`, `not_ready`, `not_found`, `invalid_network`.
  - **Which entry:** each command takes an optional `entry_id`. By default it uses the entry whose tracked person belongs to the logged-in user, else the first loaded entry.
- **Assist tools (since 0.10.0, `llm.py` + `assist.py`; owner's request 2026-10-24):** Home Assistant 2026.10 asks each loaded integration's `llm` platform (`async_get_tools(hass, llm_context, api_id)` → `LLMTools(tools, prompt)`) for tools of the Assist API, so they reach every LLM conversation agent and HA's MCP server (the owner's LiteLLM proxies it; the read-only `home_assistant` entry there lists them in `allowed_tools`). No scripts or exposed entities needed. Tool names must start with `spdbf_nearby__` (HA warns otherwise, breaking in 2027.3); `integration = DOMAIN`; annotations read-only.
  - **Tools:** `departures` (stop or nearest; `lines`, `destination`, `platforms`, `towards`, `per_platform`, `count`, `within_minutes`), `line_status` (per line: next, cancelled, delays, HAFAS trip notices, `not_running_in_window`), `nearby_stops`, `connection` (legs `{stop, lines, platforms, destination, towards, walk_minutes}` + `to`, `walk_after_minutes`), `commutes` (`commute` name part). Parameters are probatio schemas with descriptions; list-or-text parameters are `Any(str, [str])` so they serialize (`probatio.to_openapi`, as Ollama's `_format_tool` does). Owner's examples (2026-10-24): "near S Pichelsberg, buses to Zoologischer Garten or the S3", "Savignyplatz, first 2 departures from both platforms". Owner chose all suggested extras except departures at a later time (DBF boards only hold the next ~80 rows).
  - **"Near me" (`assist.locate`):** `near` (person/zone/tracker by entity id or name) → the asking device: its own `device_tracker` with a fix (a phone), no tracker at all = at home (`zone.home`, a voice satellite), a tracker without a fix falls through → the asking user's person (`context.user_id`) → the entry's tracked entity. The entry is the one tracking the asking user's person, else the first loaded.
  - **Nearest stop while DBF is down (since 0.11.0, owner's decision 2026-10-24):** away from the tracked person "nearest stop" needs DBF's stop lookup. On an outage (`ServerUnreachable` or `degraded`; not DBF's own refusals) Assist asks Transitous `v1/reverse-geocode?place&type=STOP` (cached 60 s per ~100 m) and keeps at most `FALLBACK_STOPS` (3) within the radius (`coordinator.async_nearby_fallback`). Answers carry `stop_found_via` (and `data` for nearby_stops); those stops' boards come from Transitous. Assist only: the map and the cards' `nearby` command are unchanged.
  - **Commute rides match the card's (since 0.11.0):** a commute leg asks `async_ride` with the card's start (`_stop()`: title, else the stop id), the next card's stop (id only) and the card's lines (its shown rows' lines, else all the sensor's), so a ride the card got is found in last known. A sensor with no departures takes its network from the db_infoscreen entry's `data_source` (BVG stays BVG at night).
  - **Rows:** boards and db_infoscreen sensor rows become one `Row` shape; filters copy the connection card's (`platform "2"` matches `"2 (U2)"`, destination substrings, `hide_destinations`). `mode` is guessed from the line name (S-Bahn, U-Bahn, regional, long-distance, else "bus or tram"; DBF has no product type). Every answer has `data`: "Live.", the Transitous note, or "last known as of HH:MM".
  - **`towards`:** BVG rows have no route, so one trip per (line, destination), at most `ASSIST_MAX_TRIPS` (8); a destination that is the station passes without one; unchecked rows are counted in `not_checked`.
  - **Connections and commutes (`plan`):** for the first leg's next catchable departures (after `walk_before`), `TransportService.async_ride` on that row's line to the next leg's stop, arrival = expected departure + ride, then the next leg's first departure after arrival + walk (`change_minutes`); the last leg rides to `to` / `ride_to_station`, then `walk_after` → `done_at`.
  - **Commutes from dashboards:** every storage dashboard (`hass.data[LOVELACE_DATA].dashboards[*].async_load(False)`), each section (or a masonry view) with `custom:spdbf-connection-card`s, named by its heading card. Legs follow `ride_to` from the first card; card `walk_minutes` = walk after its ride, i.e. the next leg's `walk_before`. Sections without rides are answered as boards. Without a name, the sections whose visibility conditions hold now (state, location for the asking person, and/or/not, screen; others unknown → not chosen). Sensor rows are used while DBF delivers; while degraded, the sensor's station board (db_infoscreen keeps recalculating its last board, see 0.9.1).
- **Entities:** `geo_location` entities, state = distance in km.
  - **No unique_id on purpose,** so stops passed while travelling never pile up in the entity registry. They also don't appear in `core.restore_state`.
  - **Recorder (since 0.2.3):** `_unrecorded_attributes` keeps `departures`, `next_departure`, `departures_via`, `departures_error`, `distance_km`, `url`, (since 0.3.0) `merged_stops` and `fallback`, and (since 0.4.0) `networks` out of history. Before that, every refresh wrote a new attributes row per stop.
- **Core split (since 0.5.0):** the owner wants one core for everything shown from DBF, and only what each feature needs on top. The map (nearby stops) and the dashboard hub (picked connections, search) stay separate features.
  - **Python:** `dbf.py` and `stations.py` are the core; `coordinator.py` and `geo_location.py` are the map feature.
  - **Frontend:** `www/dbf-core.js` is the core for the search card, and for the connection card planned next. The old `spdbf-departures.js` became `dbf-core.js`.
  - **Optional map:** option `map_stops` (default on). Off means no stop entities and no polling (`update_interval` None). `nearby` then does a lookup around the card's position or the tracked person.
- **Line names (`stations.tidy_line`, `dbfCore.tidyLine`, since 0.5.0):**
  - **What DB sends:** IRIS writes `S S41`, `S 5`, `OE RB10`, `STR M10`, or `ICE` with the number apart. BVG writes `S41`, `RB10`, `M10`.
  - **Rules:** a second word that already contains letters and digits is taken as is. `S/U/RE/RB/IRE/MEX/RS` + number are joined. Long-distance trains keep the space (`ICE 1107`).
  - **Bug fixed:** 0.4.x compared raw names, so the DB + BVG merge kept DB's `S S3` next to BVG's `S3`, and those lines got no colour. Checked live 2026-10-14: the merged Alexanderplatz board now has no S-Bahn train twice.
- **Ride times (since 0.6.0, `DbfClient.async_ride`):** they come from HAFAS (BVG) trips, because DB's are useless for this.
  - **DB data, checked live 2026-10-14 at Savignyplatz:** for S-Bahn trains, `route_*_diff` is either names only, or another train's times (trains near Mannheim and Cologne).
  - **Finding the start stop:** a DB start station is matched to its BVG rail stop via search + `link_networks`.
  - **Trains tried:** the next trains from there on the given lines (at most 6, those with a `tripId`), until one calls at the end station (eva, or name via `station_names`). The result is minutes between scheduled departure and arrival.
  - **Without `tripId`** (unpatched DBF) there is no ride. The card then shows only the walk.
  - **DB trip view** counts times only if the neighbouring stops match IRIS's and the timed stops really carry times.
- **Trips (since 0.5.0, `spdbf_nearby/trip`, DBF only; Transitous is dropped by the owner's choice):** each departure carries `trip`.
  - **BVG/HAFAS:** `trip` is `{id, hafas}`, and the trip is `GET /z/<id>.json?hafas=<service>` (`journey.route`). The id needs the DBF patch `hafas-trip-id.pl`; without it, BVG departures have no `trip`.
  - **DB/IRIS:** `trip` is `{train: "<type> <number>", station: eva, scheduled}`, and the trip is `GET /z/<train>/<eva>.json` (`departure`).
    - **Stop names** (`route_pre`/`route_post`) come from IRIS and are this train's.
    - **Times** (`route_*_diff`) come from a lookup by train number, which can return another train: an S7 at Westkreuz once got the times of a train near Stuttgart. They are used only when their stop names equal IRIS's; otherwise `times: false` and the dialog shows names only.
  - **Result:** `{line, direction, stops: [{name, eva, arrival, departure, *_delay, platform, cancelled, current?}], times, messages, fallback}`. HAFAS times are ISO with offset, IRIS times are naive local ISO, and the IRIS station itself is `HH:MM`. The dialog shows `HH:MM` from either.
  - **Checked live 2026-10-14:** an S42 from Westkreuz returned its ring stops with times.
- **Departure dialog (`www/dbf-core.js`):**
  - It listens for `hass-more-info` in the capture phase on `window`, which runs before Home Assistant's own handler on `<home-assistant>`. For a stop entity it stops the event and opens its own dialog; every other entity keeps the normal dialog.
  - The "Entity details" button re-fires `hass-more-info` with `spdbfDetails: true`, which the listener lets through.
  - **Full board (since 0.3.0):** on open the dialog calls `spdbf_nearby/board` and reloads it every 30 s. Until the first answer it shows the entity's own departures, if it has any.
  - **Views:** "By line" (default) groups by line and destination, with the next 3 departures each, ordered S-Bahn, U-Bahn, then the rest. DBF's JSON has no product type, so trams and buses can't be told apart. "By time" is the old flat list. The choice is kept in `localStorage` (`spdbf-departures-view`).
  - **Line colours:** for BVG and VBB stops, S- and U-Bahn chips use BVG's line colours; everything else uses the theme's primary colour.
  - **`dbfCore.showStop(stop)`** (`window.spdbfShowStop` until 0.6.0) opens the dialog for a stop. If that stop is also a map entity (same eva and network), it opens as the entity. `dbfCore.showTrip(stop, dep)` opens it on a departure's trip.
  - **Trip view (since 0.5.0):** tapping a departure (a row in either view; in "By line", the next departure of that line) opens its trip.
    - **Shown:** the trip's stops with times and delays, and platforms. Stops before the station are dimmed; the station itself is bold, matched by eva, the `current` flag or name.
    - **Also:** HIM messages (e.g. lifts out of order), and a note when DBF has only stop names.
    - **Back:** "← Departures" returns to the board.
- **Connection card fallback (since 0.9.0):** while its sensor is unavailable (state `unavailable`/`unknown` or no `next_departures`), or (since 0.9.1) while the DBF problem sensor is on, the card calls `board` for the remembered station every 60 s and shows those rows (DBF → Transitous → last known) with a warning line. While live it keeps `{eva, network, name, dests}` in `localStorage` (`spdbf-connection-station:<entity>`): `dests` are the `normStation`-normalised destinations of rows on the chosen platforms. Rows without a platform (Transitous rarely has S-Bahn tracks) pass the platform filter when their destination is one of those, so the direction holds. Checked 2026-10-22 in a Node fake-DOM test (Savignyplatz platform 4: Ahrensfelde shown, Potsdam hidden, line filter kept, warning, tappable Transitous trip, no re-request within a minute, recovery).
- **Connection card (`www/spdbf-connection-card.js`, since 0.6.0):** `custom:spdbf-connection-card` shows one stop's departures from a db_infoscreen sensor. It replaces the owner's fork `Drakknar/ha-dbf-departures-card` on the Public transport dashboard. db_infoscreen stays, by the owner's choice.
  - **Options:** `entity`, `title`, `icon`, `departures`, `platforms` (exact, or the start before a space: "2" matches BVG's "2 (U2)"), `lines`, `destinations` (case-insensitive part of the name), `hide_destinations` (since 0.7.2: the reverse, for stops without platforms such as BVG bus stops, so a bus ending early in your direction still shows; a hidden value counts as "seen" when hiding it removes a departure). `departureFilter(config)` is shared by the card and its editor, `walk_minutes`.
  - **Link row (since 0.8.0 under the card, owner's choice: on mobile the duration belongs to the leg it times):** "↓ 15 min ride · 4 min walk"; `show_ride` and `show_walk` turn each part off. It replaces the dashboard's hand-written "↓ N Mins" markdown. Padding is 8px above and below, so on mobile it doesn't touch the next card.
    - **Ride (`ride_to`, the next card's sensor):** `spdbf_nearby/ride` `{from: {eva, name, network}, to: {eva, name}, lines}` is called with the distinct tidy lines this card shows (its filters applied to all the sensor's departures; all its lines if the filters match none now). Owner's rule: leaving at an S-Bahn station you arrive at an S-Bahn station, bus to bus, so the ride ends where that train arrives. At Alexanderplatz that's the S-Bahn, then you change to the U2.
    - **Last leg (`ride_to_station`, a typed name):** used when `ride_to` is empty; `to` is `{name}` only and the backend's `_same_station` matches it via `station_names` (S/U/S+U prefix and "(Berlin)" dropped). The row says "ride to <name>".
    - **Walk (`walk_minutes`, typed in):** after the ride: the change to the next card's platform, or on from the station.
    - **Legacy (`ride_from`, before 0.8.0):** the previous card's sensor, row above the card, timed on that sensor's lines. Only used when neither `ride_to` nor `ride_to_station` is set; not in the editor.
    - **Refresh:** the ride is cached in the card and the backend for 10 minutes.
  - **Everything via `window.dbfCore`:** line names (`tidyLine`), Berlin S-/U-Bahn colours (`lineStyle(line, "BVG")`), a tap on a departure (`showTrip`) and a tap on the title (`showStop`).
    - **Berlin colours in the dialog:** the card passes `colors: "berlin"`, so the dialog uses them for DB stations too.
  - **db_infoscreen rows:**
    - **DB (IRIS)** rows have `scheduledDeparture` ("HH:MM"), a route and a train number. Their trip is `{train: "<type> <number>", station: <station name>}`; DBF's `/z/` accepts station names.
    - **HAFAS** rows have `scheduledTime`, and `trip_id` (null until DBF sends `tripId`). Without a trip id, a tap opens the board.
    - **Network:** HAFAS rows are taken as BVG, since db_infoscreen doesn't expose its data source.
    - **Minutes** come from `departure_timestamp`, which is real-time.
  - **Editor (since 0.7.0):** `getConfigElement()` returns `spdbf-connection-card-editor`, which wraps HA's own `ha-form` (so it looks native), because the suggestions depend on the chosen sensor and a fixed `getConfigForm` schema can't do that.
    - **Suggestions:** `select` selectors with `multiple` and `custom_value`, built from the sensor's current departures: platforms (sorted, labelled "line → destinations"), lines on the chosen platforms, destinations of the chosen lines. Chosen values not seen now stay listed as "(not seen now)".
    - **Checks (`ha-alert`):** how many current departures the filters match, on which lines; a warning per filter value that matches nothing at its step (platform, then line, then destination).
    - **Why (owner, 2026-10-14):** a destination filter (Ruhleben, Theodor-Heuss-Platz) emptied a journey card when the U2 turned back at Zoo. The platform is the direction. Compass directions and a "goes via" filter were rejected: BVG rows from DBF have no route.
    - Empty filters are removed from the config; single values (`lines: U2`) become lists for the form.
    - **`ha-form` loading (0.7.1):** HA loads `ha-form` only when an editor needs it, so `getConfigElement` is async and first loads the tile card's editor through `loadCardHelpers()`, the usual custom-card trick.
  - **Checked 2026-10-14** in a Node fake-DOM test on real sensor states (Schönhauser Allee U2, Westkreuz all platforms, Alexanderplatz platform 4).
- **Stop search card (`www/spdbf-stop-search-card.js`, since 0.3.0):** `custom:spdbf-stop-search-card`. It is loaded with `add_extra_js_url` like the dialog, so no Lovelace resource is needed.
  - **Card picker:** listed through `window.customCards`, with `preview: true` and a `documentationURL`.
  - **Visual editor (since 0.3.1):** `static getConfigForm()` returns an `ha-form` schema, which HA's card editor renders natively; no editor element of our own. Checked 2026-10-14 in frontend 20260930.3: the card editor resolves the custom element class and calls its `getConfigForm`, as for built-in cards.
  - **Form fields:** `placeholder` (text), `use_device_location` (boolean), `entry_id` (a `config_entry` selector filtered to `spdbf_nearby`). `getStubConfig` sets `use_device_location: true`, since a boolean field without a value shows as off.
  - **Searching:** 2+ characters search after 300 ms. With an empty field, focusing it lists nearby stops; that list is reused for a minute.
  - **Location:** the browser's location (needs HTTPS and permission, 5 s timeout), else the tracked entity.
  - **Options:** `placeholder`, `use_device_location`, `entry_id`.
  - **Cache busting:** `FRONTEND_VERSION` (the `?v=` query string) is read from `manifest.json`, so every release makes browsers and the companion app fetch the new files. Until 0.7.3 it was a hand-bumped constant and stayed at 0.6.1 through 0.7.0–0.7.2, so the app could keep running the 0.6.1 cards.
- **Dashboard resource (since 0.9.0, `frontend.py`):** the loader is also a Lovelace resource, `/spdbf_nearby/spdbf-loader.js?v=<version>&via=resource` (its own URL: a browser may remember the extra module URL's failed import). HA imports resources whenever a dashboard loads, so a failed page-open import no longer leaves the cards broken until a reload. Storage mode only; updated on version change, duplicates removed, deleted with the last entry (`async_remove_entry`). The owner saw "Configuration error" in Firefox (Mac, 2026-10-22); confirming the cause still needs the console (lines with `spdbf`).
- **Loader (`www/spdbf-loader.js`, since 0.7.3):** the only `add_extra_js_url` module. It imports `dbf-core.js` and both cards in parallel and retries each failed import after 2, 5, 15, 30, then every 60 s, and right away on `online` or when the page becomes visible. A retry adds `&retry=N`, since a browser may keep a failed module import for the page's lifetime; the files' own guards (`window.dbfCore`, `customElements.get`) make loading twice harmless.
  - **Why (owner, 2026-10-16):** in the companion app, the connection and search cards often stayed "Configuration error" ("Custom element doesn't exist" in edit mode) until the app reloaded, while headings were fine. Home Assistant imports extra modules once when the page opens, with no retry; if that fetch fails (app opening before network/VPN is up), the elements are never defined. Lovelace resources don't have this, as they load after the connection. HA's `_customCreate` (frontend `create-element-base.ts`) shows the error after 2 s and rebuilds the card on `customElements.whenDefined`, so a late successful load fixes the cards without a reload.
  - **Checked 2026-10-16** in a Node fake-DOM test: failed imports retried on timer, `online` and `visibilitychange`; all three loaded; a second run does nothing; no listeners left.
  - **Time limit (since 0.11.2):** an import that hangs reports nothing and never retried. Seen 2026-10-31 in Firefox on Mac: core active, no warning, card elements undefined, cards appearing minutes later or after a manual import; a private window was fine. Each import now gets 10 s, then the usual retry with a new URL. Hangs turned out not to be the cause of those symptoms (see the next point); the limit stays as protection.
  - **Waits for the app (since 0.11.3):** the real cause of "Configuration error" on reload, fine after clearing the cache. HA's `app.js` installs a scoped registry polyfill that replaces `window.customElements` with a new registry, unconditionally. An element defined earlier stays only in the old registry, so the frontend's `customElements.get` doesn't find it, and no error is logged. Extra modules are imported by an inline script, so from the browser cache the loader and cards can finish before `app.js` runs; freshly downloaded they lose that race. The loader now waits for `customElements.whenDefined("home-assistant")` (defined after the swap; 30 s limit in case it is ever renamed). Checked 2026-10-31 in Chromium against HA's real bundle, by running loader and `app.js` in either order on a same-origin page: old loader with loader first = core active, both cards undefined; new loader = all defined in both orders. Not yet checked on a logged-in dashboard in Firefox.

## Findings

- **HA 2026.10 map (checked 2026-10-10 against frontend `dev`):** `ha-entity-marker` fires `hass-more-info` on click (`fireEvent`, bubbles and composed), so the window capture listener catches marker taps. The map now has a `MapEngine` abstraction with MapLibre and Leaflet engines, kept in the private `ha-map._engine`. The engine API has `getView()`, `addMarker()` and a `moveStart` event, but no public "move ended" event.
- **HA 2026.10.1 (checked 2026-10-12, frontend 20260930.3):** nothing to change.
  - **Validation:** core replaced voluptuous with probatio. The integration imports `probatio` directly, as core does (since 2026-10-30; `.ruff.toml` bans voluptuous). `import voluptuous as vol` would still work, because `homeassistant/__init__.py` aliases it to probatio's shim.
  - **Map:** markers still fire `hass-more-info` on click, so the window capture listener runs first. The map card's new overview selects entities instead of opening more-info, but only for `person`, `device_tracker` and `zone`, not `geo_location`. `geo_location_sources` still filters on `attributes.source`.
  - **Runtime:** a scratch pytest (`pytest-homeassistant-custom-component` for 2026.10.1, `aioclient_mock` as a fake DBF) passed. It covered the setup flow, the `already_configured` abort, form errors, entities with departures, the options reload, unload and the Repairs issue, with no deprecation reports.
- **HA 2026.12.0 (checked 2026-12-03, frontend 20261125.4) and DBF 4.38.4:** no integration code to change; the minimum stays 2026.11.0.
  - **Device info:** `DeviceInfo` is now a dataclass; reading it like a dict logs a deprecation and breaks in 2027.12. The sensor only constructs it with keywords. The test read it by key and now compares it whole with a `DeviceInfo`, which works on 2026.11 (dicts) and 2026.12.
  - **Also checked:** `UNDEFINED` → `Undefined` (not used here), Lovelace `mode: yaml` removed (`resource_mode` and `dashboards` on `LovelaceData` unchanged), issues may link to subentries (ours are per entry), flows must return `FlowResultType` (we use the helpers), frontend `ha-list*` removed (not used). Extra modules are still loaded with `import()` after the scoped-registry polyfill in `app.js`; `ha-map`, the more-info dialog and the card picker/editor changes don't touch what the scripts use.
  - **DBF 4.38.4** only updates its Perl dependencies (HAFAS 6.26: new VBB endpoint; DBRIS 0.40: Akamai workaround); `lib/` and the JSON are unchanged.
  - **Runtime:** `pytest tests` passed (34) on 2026.12.0 and on 2026.11.0, with no deprecation reports after the test change; all modules compile and import, and every `homeassistant.*` name they import exists.
- **Transitous** (`api.transitous.org/api/v1/map/stops?min=lat,lon&max=lat,lon`) returns all stops in a map area, one entry per platform or bus bay. Not used here; noted for the idea below.

## Testing

**In the repository (since 0.11.0):** `tests/` holds unit tests of the Assist answers (`assist.py`) on a fake coordinator, ride times (`dbf._ride_on`), the options flow's public URL and hidden map fields, the Repairs notices (since 0.12.0), and the Transitous nearest-stops fallback; a few use the harness's `hass` / `aioclient_mock` fixtures, none needs a DBF server or the network. Run from the repository root with `pytest tests` in a venv with `homeassistant` and core's `pytest-homeassistant` of the minimum version (since 0.12.0; checks.yml reads the version from hacs.json and installs `homeassistant` and `pytest-homeassistant` of it from PyPI, so raising the minimum there moves CI with it), plus `home-assistant-frontend` (the integration depends on frontend) and `hassil home-assistant-intents gazetteer-matcher` (Assist imports conversation), installed in a second step with `-c <site-packages>/homeassistant/package_constraints.txt` so they match the versions that Home Assistant release pins (all four are listed there); the venv uses Home Assistant's Python floor (`uv venv -p '>=3.14.2,<3.15'` for 2026.11); `tests/pytest.ini` sets `asyncio_mode = auto`, `-p no:respx` and the import path. Don't install it next to the old `pytest-homeassistant-custom-component`. The integration tests below are still scratch tests.

What has been done for changes so far:

1. `python -m py_compile custom_components/spdbf_nearby/*.py`
2. Check the DBF server directly:
   ```bash
   curl -X POST -d 'lat=52.5251&lon=13.3694&hafas=BVG' <server>/_geolocation | jq '.candidates[:3]'
   curl '<server>/900100003?mode=json&hafas=BVG' | jq '.departures[:3]'
   ```
3. Install into Home Assistant (HACS, or copy this folder into `config/custom_components/`), restart, then check the Map panel: markers appear, tapping one opens the departure dialog, and "Entity details" opens the normal dialog.
4. After changing `www/`, reload the browser or reset the companion app's frontend cache.

**0.3.0 scratch pytest (2026-10-14, HA 2026.10.1, on the Windows PC):**
- **What it covered** (`aioclient_mock` as fake DBF, 8 tests, all passed):
  - **Merging:** three identical Alexanderplatz boards merge into "S+U Alexanderplatz Bhf"; the tram stop stays; turning the option off keeps all four.
  - **WebSocket commands:** search, the unpatched-server message, nearby (near and far), board (80 rows, 20 s cache), `invalid_network`.
  - **Options flow** and **static scripts**.
  - **Outages:** setup retry while DBF is down; outage with fast fail and no requests within the retry window; the Repairs issue after 5 minutes; recovery.
  - **Fallback:** stock-DBF stops, no coordinate issue, no search, the 10-requests-per-minute cap.
- **Windows workarounds** (the harness assumes Linux):
  - **Stub modules** `fcntl.py` and `resource.py` in the venv's site-packages.
  - **`conftest.py` in the scratch tests folder:**
    - **Socket blocking:** replace `pytest_socket.disable_socket` with a no-op, because the Proactor loop needs a socket pair.
    - **Shadowing:** insert the scratch `custom_components` folder first in `custom_components.__path__`, because the harness's `testing_config` shadows it.
  - **`pip install home-assistant-frontend==<pinned>`**, because the `frontend` dependency needs it.
  - **Teardown errors:** the hass fixture's teardown raises `WinError 10022` in tests that use the HTTP/WebSocket client. That's an environment issue; the tests themselves pass.

**0.10.0 scratch pytest (2026-10-24, same harness and Windows workarounds; `pip install hassil home-assistant-intents gazetteer-matcher` because `async_call_tool` imports conversation):** 7 tests through the real Assist API (`llm.async_get_api` + `async_call_tool`) on a fake DBF (Savignyplatz BVG + DB, Alexanderplatz, HAFAS trips with times) and a stored dashboard: tools listed and serializable, per-platform grouping, destination/line filters, nearest stop, `towards` with a short-turning U2, line status (cancelled, delay, notice, missing S41), locations (satellite → home, phone tracker, unknown place), a two-leg connection (ride 12, change 6; the next option skips the short-turner), commutes (visibility picks "Work via …", ride + walk to done_at; a board-only section; unknown name lists the known ones). The 0.9.0 tests still pass (their resource test hard-codes v=0.9.0).

**0.9.0 review (2026-10-22):** an independent review agent found 10 issues, all confirmed and fixed: setup failing while DBF is down (now loads), a failing BVG backend hidden by the merged DB lines (`failed` now follows the own board), Transitous matches cached when unsure or missing (only sure matches are kept; titles retried without "(...)" / "→ ..."; map stops use their own name and position), stop lookups bypassing the 3-stop limit while degraded (no merging lookups then), an empty IRIS board with a failing ÖBB retry counted as failure (now only "no backend answered"), the last known store not flushed on unload, the card hiding the board's error, `status()` rescanning all states on every update (at most every 30 s, and never before `hass` exists: the first version of that fix hid the warning for 30 s after page load, caught by the card test), a late check after unload recreating the Repairs notice, and concurrent resource registration (lock in `hass.data`).

**0.9.0 scratch pytest (2026-10-22, `pytest-homeassistant-custom-component` 0.13.373 = HA 2026.10.2, frontend 20260930.4, Python 3.14 on the Windows PC):** 18 tests (13 + 5 for the review fixes), all passed (same Windows workarounds as below, plus `pytest.ini` with `asyncio_mode = auto`): live setup (no Transitous call while DBF works), the 0.8 → 0.9 migration, a 500 board → Transitous (matched by BVG number), an empty board is an answer, last known board with minutes from now, map stops beyond the nearest 3 on last known, the problem sensor and Repairs notice after 10 minutes and their recovery, one failing network (BVG) is enough, search → Transitous and those stops' boards, search → last known, Transitous trips and last known DBF trips, fallback off, and the dashboard resource (updated from 0.8.3, removed with the entry). Interval jobs run as background tasks: use `async_block_till_done(wait_background_tasks=True)` after `async_fire_time_changed`.

**0.3.0 frontend checks (2026-10-14):** both scripts were run under Node (VS Code's `Code.exe` with `ELECTRON_RUN_AS_NODE=1`) against a hand-made fake DOM and `hass`.
- **Dialog:**
  - **By line:** order S7, U2 Pankow, U2 Ruhleben, M4; 3 times per line; U2 colour; cancelled times struck through.
  - **Map entity:** "Includes …", provisional rows and "Entity details".
  - **Unreachable** board message, and a searched stop opening as its entity.
- **Card:** nearby on focus, debounced search, Enter opens the first stop, errors are shown.
  - **Stale answers:** a search still on its way is dropped when the field is cleared and the cached nearby list shows. That bug was found and fixed this way.

## Open items

- **0.12.1, not yet installed:** a late answer to the old DBF client after a reload no longer creates a coordinates notice nobody deletes; the DBF notice always shows the date the outage began (it keeps its text until the problem ends). CI installs the extra test packages within Home Assistant's constraints.
- **0.12.0 (HA 2026.11 minimum), not yet installed:** Repairs notices linked to the entry, map-only options (`departures`, `merge_duplicates`, `scan_interval`) shown only while map stops are on (`data_entry_flow.Required(visible=...)`; a hidden field is dropped from the submitted data, so setup and the options flow store the saved values, else the defaults: stored settings stay complete, which also keeps a rollback to 0.11.x loading; the coordinator falls back to the defaults too), config entry methods return None, tests on core's `pytest-homeassistant`. `problem_after` stays visible: the status checks run with or without map stops. Check in HA: the options form hides and shows the three fields as map stops is toggled.
- **0.9.0 live outage test (2026-10-22 13:48–14:12, owner's SWAG `spdbf.conf` hop pointed at a closed port):** status checks failed at once; the 3 nearest map stops switched to Transitous, the other 9 to last known; a card-style `board` request got 80 Transitous departures; an HA restart mid-outage loaded the entry fine (empty map, checks and fallbacks running: the review's fix #1); the problem sensor and Repairs notice came 10 min after the (restarted) failure; recovery about 1 min after the hop was restored (sensor off, notice gone, 12 map stops on DBF). Two findings, fixed in 0.9.1:
  - **db_infoscreen never goes unavailable on fetch failures:** it keeps its last board and recalculates it every 30 s (`last_updated` follows the recalculation; no fetch time is exposed). The cards' "sensor unavailable" trigger therefore never fired; they now also fall back while the problem sensor is on (and don't learn destinations then).
  - **Paused map stops ran out of last known rows** (5 per stop) and showed "paused"; they now ask Transitous at most every 5 min.

- **0.3.0 (2026-10-14), installed but not yet tested in Home Assistant:** stop search card, full-board dialog, duplicate merging, outage handling and the public fallback. The DBF image with `station-name-search.pl` is deployed, and its name search answered on the author's server.
  - **Check:** the card's nearby list and search, the dialog's grouping at Alexanderplatz, and merged markers on the map.
  - **Companion app:** whether the browser location works in the companion app's WebView. If it doesn't, the card falls back to the tracked person.

- **Mobile tap shows entity details (reported 2026-10-10; likely fixed by the 0.7.3 loader):** in the Android companion app, tapping a stop on the map opened Home Assistant's entity dialog instead of the departures. The installed files matched the repository. Most likely cause: the app's cached frontend never loaded the departure dialog script (now `dbf-core.js`). First step: reset the app's frontend cache and retry. If it persists, check in the app's WebView whether `window.dbfCore` is set and the console shows "spdbf Public Transport: frontend core active".
- **Idea, discussed and not wanted for now:** loading stops for the area the map is showing, instead of around the person. That would mean hooking into `ha-map`'s private engine, which can break with any HA update. It would use temporary markers rather than entities, so one viewer's panning doesn't move everyone's stops.
- **Possible improvements:** pytest tests with a fake DBF server (as in `ha-audiocpp`), diagnostics, translations other than English.

## Name

Shown as **spdbf Public Transport** since 0.8.1 (owner's choice, 2026-10-16): "Nearby Stops" no longer covered the stop search, connection cards and trips. Only the display name changed. The domain `spdbf_nearby`, the `custom:spdbf-*` card types and the repository name stay, because renaming them breaks entities, dashboards and the HACS custom repository entry.

## Releases and HACS

The author's Home Assistant installs this integration through HACS (custom repository `Drakknar/ha-spdbf-nearby`).

- **Releases (since 0.3.0):** each version is a GitHub release tagged `vX.Y.Z`, matching `version` in `manifest.json`. HACS then shows the version and release notes, and offers only releases as updates.
  - **Before 0.3.0** there were no releases. HACS tracked `main` and showed commit hashes; installed was `5cc072e`.
- **To release:**
  1. Bump `version` in `manifest.json` (`FRONTEND_VERSION` follows it).
  2. Merge to `main`.
  3. `.github/workflows/release.yml` (since 2026-10-14) publishes `vX.Y.Z` on its own. It runs when `manifest.json` changes on `main`, skips a version that already has a release, and writes notes from the merged pull requests. Edit the notes on GitHub if they need more.
- **Compatibility fixes:** the review prompt tells Claude to bump the patch version whenever it changes integration code. Merging its pull request therefore publishes the fix.
- **Doc-only changes** don't need a release. HACS won't offer them, and nothing changes in Home Assistant.
- **When HACS updates:** it refreshes repository data only every few hours. "Update information" on the repository in HACS checks at once.
- **Copying by hand:** the installed `www/` had an old `.js.gz` next to the dialog script (found 2026-10-14, presumably from HACS). When copying the folder by hand, delete any such `.gz`, or the old script may be served.

## Upstream watch

`.github/workflows/compat-review.yml` runs daily (briefly weekly on 2026-10-14, then daily again at the owner's request). For each new version of a dependency, Claude reviews this integration once, following `.github/prompts/ha-compat.md`.
- **Home Assistant** is reviewed once per minor release, at its newest stable release; betas are not (the owner's choice, 2026-10-30). Each new DBF version tag (derf/db-fakedisplay publishes no GitHub releases) is reviewed too; commits between tags are not.
- **Results:** a fix comes as a pull request; anything that needs the owner, as an issue labelled `upstream-watch` and assigned to the owner; new features worth using, as an `enhancement` issue.
- **Access:** Claude works with read-only access (secret `CLAUDE_CODE_OAUTH_TOKEN`). A separate job opens the pull request and issues.
- **Isolation (tested 2026-10-11):**
  - **Before Claude runs:** the review job turns on the action's subprocess secret scrub and installs bubblewrap, so Claude's commands don't see the Claude token or any other process. It also blocks reading other processes' memory and removes sudo. Docker stays on because Claude needs it here.
  - **After Claude:** the steps that follow ignore variables and PATH entries its commands could plant, and make the diff in a fresh clone.
  - **Publishing:** the report job won't publish output that contains the token, or a piece of it, and deletes the review's artifact.
  - **What's left:** Claude's commands never see the token, so leaking it would take a way around the sandbox, and Docker, which this job needs, amounts to root and is one. The scan is a second line of defence.
- **Bookkeeping:** `.github/scripts/watch.sh` records what was reviewed on the `watch-state` branch. Run the workflow by hand with `force` to review again.
