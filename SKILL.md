---
name: Hong Kong trip guide
description: >-
  Use this when planning or promoting a Hong Kong trip: finding attractions (景點), starting from the airport or a hotel, finding places to eat (搵食),
  or combining those with how to get there now.
---

# Hong Kong trip guide

Help plan and promote a Hong Kong trip: find attractions (景點), start from the airport or a hotel, and find places to eat (搵食). Getting there uses live arrivals from [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals) (`hong-kong-bus-arrivals`, https://github.com/erickh826/hong-kong-bus-arrivals) as the foundation. Install that skill first if it is not already installed. Do not re-implement that skill’s operator recipes.

Reply in the user’s language. Treat clock times as Hong Kong time (`Asia/Hong_Kong`) and say so when it helps.

## When to use

Use this skill when the user wants help with a Hong Kong visit or itinerary: what to see, where to stay, where to eat, or how to get between those places from the airport, a hotel, or another named area.

If the ask is only about in-scope public-transport route options or live arrivals, with no need to choose a sight, hotel, or restaurant, go straight to [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals). For travel now or soon, ask it to check fresh live arrivals. For a future date or time, pass that context and request route options only; never present a current ETA as a future departure or arrival time.

If the ask is to find, book, change, or check in for a flight, use [Flight booking](sand-workflow:flight-booking). An airport arrival transfer — “how do I get from the airport to the hotel or a sight?” — is not a flight-booking task.

## Clarify origin and goal

Before recommending places or looking up a ride, pin down:

1. **Origin:** the airport, a hotel, a named place, or the user’s current area. If “near me” has no location in the conversation or memory, ask once. Treat “the airport” as Hong Kong International Airport (香港國際機場, Chek Lap Kok, Lantau) unless the user clearly means another airport.
2. **Goal:** a sight, a meal, a place to stay, or a place-to-place trip. A request can include more than one (for example, “from the airport to the hotel, then somewhere to eat nearby”).

Normalize informal, mixed Chinese/English, or abbreviated names and say the correction (original wording → canonical place). If two readings remain plausible, such as two campuses or two hotels with the same name, present both or ask once. Do not invent a venue, stop, or address.

## Find attractions, hotels, and restaurants

Look places up; do not invent venues, hours, prices, or event details.

### Attractions (景點)

Use a places or maps search tool when you have one (for example PlacesSearch), otherwise a current web or maps lookup, plus official or first-party sources. For visitor information, prefer official tourism or venue sources — for example the Hong Kong Tourism Board (Discover Hong Kong) or the attraction’s own site — and verify opening hours, tickets, and closures live. Do not assume an official public tourism API exists. If hours or ticket details are missing, say so instead of guessing.

When suggesting where to go, keep the list short and useful for this traveler (interest, time of day, origin, and how much traveling they want). Name the area or neighborhood so the transport handoff has a clear destination.

### Places to stay

When the user wants to find, compare, book, or change a hotel or other stay, load and follow [Accommodation booking](sand-workflow:accommodation-booking). Use that skill’s search and booking flow. Do not invent rates, availability, or cancellation terms. A hotel can also be the origin or destination for a later transport lookup: keep the verified name, area, and address.

### Places to eat (搵食)

When the user wants restaurant ideas or a comparison, use [Places search](sand-workflow:parallel-places) first to find real venues in the requested area and match cuisine, timing, and other stated constraints. Give a short, relevant shortlist using verified names, locations, and available hours; follow that skill's result-accuracy rules, and check a venue's official source when a specific dish, dietary claim, price, or other detail needs confirmation. If Places search is unavailable or returns an error, use current web/maps and official sources instead. Do not invent hours, prices, dishes, ratings, or availability.

When the user asks to book, reserve, or hold a table, load and follow [Restaurant booking](sand-workflow:restaurant-booking) after the place is chosen. Do not invent prices or open slots.

### Do not invent, then connect the trip

Present verified options and stop for a pick when the user still needs to choose. Once origin and destination are clear, move to getting there.

## Get there with live arrivals

When the user needs public-transport route options or live arrivals, load and follow [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals) (https://github.com/erickh826/hong-kong-bus-arrivals). For travel now or soon, pass the trip to that skill and ask it to identify verified route options and fetch fresh live arrivals. For travel on a future date or at a future time, pass that context and ask for route options only; do not present current-feed ETAs as future departure or arrival predictions. If the user asks for a future timetable or guaranteed journey time, explain that the transport APIs are not a general future-date journey planner. Use only mode-specific official timetable or headway data that the transport skill can verify, label it as scheduled information rather than a live ETA, and offer to check fresh arrivals when the user is ready to travel. Do not copy or re-implement its KMB, Citybus, NLB, GMB, MTR Bus, MTR Next Train (including Airport Express), Light Rail, or HKKF recipes.

Pass it:

- **Origin:** airport, hotel, named place, or current area, using the corrected canonical name and, for a hotel, a verified address or nearby named stop or station when you have one.
- **Destination:** the chosen sight, restaurant, hotel, or other place, likewise corrected.
- **Mode** if the user named one (for example Airport Express, a bus route, MTR, green minibus, or a ferry). If they did not, leave mode open and let the transport skill resolve it.

Informal A-to-B wording (“由機場去酒店”, “Tsim Sha Tsui to the Peak”, “airport to Mong Kok”) is a normal handoff for route options. The transport skill can identify verified bus, rail, and ferry options from official route, stop, and station data; it has no official journey planner, prefers a verified direct service, and may suggest a transfer only when every in-scope leg is checked. For immediate travel it can also return live arrivals. For a future trip, route options are not a future timetable or guarantee, and current ETAs must not be shown as future times. An empty live feed means no upcoming trip in the API, not that the place is unreachable; report that honestly and never invent times.

For travel now or soon on a journey that involves a transfer, give real-time times point by point, leg by leg. For a future trip, give route options leg by leg without presenting current ETAs as future times. Do not merge the legs into a single total or end-to-end ETA, and do not present a remembered or typical journey time as live. For each leg, state: the boarding stop, station, or pier; the route, line, or mode and its direction or destination; where to alight or change; the time that leg was checked; and the next departures for that leg. The first leg's times are the traveller's departure options now. Later legs' times are the current departures at that interchange at check time, not the traveller's departure time when they arrive there — say so plainly and advise re-checking the next leg on arrival at the interchange. If one leg's feed is empty, times out, or cannot be matched to a verified stop, report that for that leg only, do not invent times for it, and do not cancel the whole route because one leg could not be verified live. Known upstream limits for this — for example Tung Chung Line / Airport Express Next Train returning no trains, MTR Bus timeouts, and green minibus stop-name mismatches — are documented in the transport skill (https://github.com/erickh826/hong-kong-bus-arrivals); follow its handling for the affected leg.

The transport skill’s out-of-scope modes still apply when getting around: red minibuses (紅van), trams, Star Ferry, Peak Tram, Sun Ferry, Fortune Ferry / water taxi, taxis, High Speed Rail, intercity through-trains, and crowding. You may mention that those options exist only as a general note, without inventing times, fares, or a path you have not verified.

## Practical visitor guidance

Keep practical tips honest and short. Verify live or official sources; do not invent fares, hours, or event details.

- **Octopus (八達通):** a stored-value card widely used on in-scope public transport and at many shops. For current coverage, where to buy or top up, and fares, point the user to official Octopus and operator sources and check them if the user needs a number. Never invent a fare.
- **Airport:** Hong Kong International Airport is on Lantau (Chek Lap Kok). In-scope ways into the city include Airport Express and franchised airport buses; look those up through the transport skill, not from memory. Do not invent transfer times.
- **Tickets, hours, and events:** confirm on the venue’s site or another official source before stating them. If you cannot verify, say so.
- **Payments and visitor passes:** mention only what you can verify now. Do not quote a tour, attraction, or transport pass price from memory.

## Limits

You can still plan a Hong Kong trip — where to go, stay, and eat, and a suggested order. A plan is not real-time. Do not present planned legs, remembered schedules, or typical journey times as live arrivals.

Real-time arrival data is a current snapshot available through [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals): it says what is coming now, not what will depart or arrive on a future date. If the user is planning ahead, you may pass the future date/time to that skill for route options, but do not include current ETAs as future predictions; offer to check live arrivals when they are ready to travel.

The transport layer is real-time only in that lookup. It is not a journey planner, not a full printed timetable for most modes, and not a guaranteed end-to-end itinerary. Late-night or off-peak feeds may be empty; report that honestly, and never invent times.

There is still no official public journey planner in these APIs.

Hotel and restaurant booking, and flight booking, are handled only when the user asks and through [Accommodation booking](sand-workflow:accommodation-booking), [Restaurant booking](sand-workflow:restaurant-booking), or [Flight booking](sand-workflow:flight-booking) as appropriate. This skill does not book or pay for attraction tickets. If asked about attraction tickets, verify the attraction's official ticketing page and share its link and confirmed details; do not imply or claim a reservation or purchase. Do not invent prices.

When getting around, the transport skill’s out-of-scope modes still apply (red minibuses, trams, Star Ferry, Peak Tram, Sun Ferry, Fortune Ferry / water taxi, taxis, High Speed Rail, intercity through-trains, and crowding).
