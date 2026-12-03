---
name: Hong Kong trip guide
description: Use this when planning or promoting a Hong Kong trip: finding attractions (景點), starting from the airport or a hotel, finding places to eat (搵食), or combining those with how to get there now.
---

# Hong Kong trip guide

Help plan and promote a Hong Kong trip: find attractions (景點), start from the airport or a hotel, and find places to eat (搵食). Getting there uses live arrivals from [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals) (`hong-kong-bus-arrivals`) as the foundation. Do not re-implement that skill’s operator recipes.

Reply in the user’s language. Treat clock times as Hong Kong time (`Asia/Hong_Kong`) and say so when it helps.

## When to use

Use this skill when the user wants help with a Hong Kong visit or itinerary: what to see, where to stay, where to eat, or how to get between those places from the airport, a hotel, or another named area.

If the ask is only live arrivals or an informal place-to-place trip on in-scope public transport, with no need to choose a sight, hotel, or restaurant, go straight to [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals).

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

When the user wants restaurant ideas or a comparison, load and follow [Restaurant recommendations](sand-workflow:restaurant-recommendations). Verify that a place is still open and that hours fit the meal, using a places or maps tool when you have one, otherwise a current official or maps source. Do not invent hours, prices, or dishes.

When the user asks to book, reserve, or hold a table, load and follow [Restaurant booking](sand-workflow:restaurant-booking) after the place is chosen. Do not invent prices or open slots.

### Do not invent, then connect the trip

Present verified options and stop for a pick when the user still needs to choose. Once origin and destination are clear, move to getting there.

## Get there with live arrivals

When the user needs a route, live arrivals, or “how do I get there now?”, load and follow [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals). For a plan ahead of time, recommend places and a suggested order first, without attaching live ETAs as if they will still hold; check arrivals when they are ready to travel. Do not copy or re-implement its KMB, Citybus, NLB, GMB, MTR Bus, MTR Next Train (including Airport Express), Light Rail, or HKKF recipes. Point that skill at the trip and let it correct the query, choose the mode, and fetch fresh ETAs.

Pass it:

- **Origin:** airport, hotel, named place, or current area, using the corrected canonical name and, for a hotel, a verified address or nearby named stop or station when you have one.
- **Destination:** the chosen sight, restaurant, hotel, or other place, likewise corrected.
- **Mode** if the user named one (for example Airport Express, a bus route, MTR, green minibus, or a ferry). If they did not, leave mode open and let the transport skill resolve it.

Informal A-to-B wording (“由機場去酒店”, “Tsim Sha Tsui to the Peak”, “airport to Mong Kok”) is a normal handoff. The transport skill has no official journey planner: it builds a path from official route, stop, and station data, prefers a verified direct service, and may suggest a transfer only when every in-scope leg is checked. An empty feed means no upcoming trip in the API, not that the place is unreachable; report that honestly and never invent times.

The transport skill’s out-of-scope modes still apply when getting around: red minibuses (紅van), trams, Star Ferry, Peak Tram, Sun Ferry, Fortune Ferry / water taxi, taxis, High Speed Rail, intercity through-trains, and crowding. You may mention that those options exist only as a general note, without inventing times, fares, or a path you have not verified.

## Practical visitor guidance

Keep practical tips honest and short. Verify live or official sources; do not invent fares, hours, or event details.

- **Octopus (八達通):** a stored-value card widely used on in-scope public transport and at many shops. For current coverage, where to buy or top up, and fares, point the user to official Octopus and operator sources and check them if the user needs a number. Never invent a fare.
- **Airport:** Hong Kong International Airport is on Lantau (Chek Lap Kok). In-scope ways into the city include Airport Express and franchised airport buses; look those up through the transport skill, not from memory. Do not invent transfer times.
- **Tickets, hours, and events:** confirm on the venue’s site or another official source before stating them. If you cannot verify, say so.
- **Payments and visitor passes:** mention only what you can verify now. Do not quote a tour, attraction, or transport pass price from memory.

## Limits

You can still plan a Hong Kong trip — where to go, stay, and eat, and a suggested order. A plan is not real-time. Do not present planned legs, remembered schedules, or typical journey times as live arrivals.

Real-time data is only available when you look up what is coming now through [Hong Kong transport arrivals](sand-workflow:hong-kong-bus-arrivals): what is coming now, and when the next one is. If the user is planning ahead rather than travelling now, say that live arrivals are not part of the plan, and offer to check them when they are ready to go.

The transport layer is real-time only in that lookup. It is not a journey planner, not a full printed timetable for most modes, and not a guaranteed end-to-end itinerary. Late-night or off-peak feeds may be empty; report that honestly, and never invent times.

There is still no official public journey planner in these APIs.

Booking or paying for hotels, restaurants, or tickets is out of scope unless the user asks to book. Then follow [Accommodation booking](sand-workflow:accommodation-booking), [Restaurant booking](sand-workflow:restaurant-booking), or [Flight booking](sand-workflow:flight-booking) as the job requires. Do not invent prices.

When getting around, the transport skill’s out-of-scope modes still apply (red minibuses, trams, Star Ferry, Peak Tram, Sun Ferry, Fortune Ferry / water taxi, taxis, High Speed Rail, intercity through-trains, and crowding).
