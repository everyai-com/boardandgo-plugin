---
name: boardandgo
description: Real-time flight answers (where is my flight, gate/delay, airport weather, should I leave for the airport now) via the BoardAndGo MCP server. Use when the user asks about a specific flight, an airport's weather or departures, or when to leave for a flight.
---

# BoardAndGo flight assistant

The plugin connects the `boardandgo` MCP server for you (one-click OAuth approve on first use).

## How to answer
1. **"Where is flight X?"** → `track_flight` with the flight number. If `found:false`, try the ICAO callsign (e.g. BA→BAW, AA→AAL, 6E→IGO), then say it isn't airborne/transmitting. Always quote `position_age_s` and `source`.
2. **Gate / delay / times** → `flight_status`. Keep scheduled vs estimated vs actual distinct. If a field is `null`, say "not reported yet". Never guess a gate. If `available:false`, say no schedule provider is configured and offer live position instead.
3. **"Should I leave now?"** → ask for travel time to the airport if unknown, then `should_i_leave_now` (pass `international`, `checked_bags`). If there's no provider key, ask for the scheduled departure time (with time zone) and pass `scheduled_departure`. Report the decision, leave-by time in the user's time zone, and what it was based on.
4. **Weather** → `airport_weather`; explain the flight category (VFR/MVFR/IFR/LIFR) in plain words.
5. **Live updates** → `watch_flight` returns a WebSocket URL for apps; in chat, re-poll `track_flight` instead.

Attribute positions to the open ADS-B network named in each result's source field, and weather to NOAA's Aviation Weather Center.
