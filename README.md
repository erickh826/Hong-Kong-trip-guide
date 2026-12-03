# Hong Kong trip guide

A reusable agent skill for planning and promoting a Hong Kong trip: finding attractions (景點), starting from the airport or a hotel, finding places to eat (搵食), and connecting those places. You can still plan an itinerary, but a plan is not real-time. Live arrivals are only available when looking up what is coming now, through the companion skill [hong-kong-bus-arrivals](https://github.com/erickh826/hong-kong-bus-arrivals).

Copy this skill as skill id `hong-kong-trip-guide`.

## Status

Trial / work in progress. This is not a finished public release.

## How to try it

Copy [`SKILL.md`](./SKILL.md) into the agent's skill library as skill id `hong-kong-trip-guide`: a folder named `hong-kong-trip-guide` that contains this `SKILL.md`.

For live Hong Kong arrivals (franchised buses, green minibus, MTR and Airport Express, Light Rail, or Hong Kong & Kowloon Ferry), also copy the transport skill from [hong-kong-bus-arrivals](https://github.com/erickh826/hong-kong-bus-arrivals).

No API key or connector is required for the transport lookups that skill performs.

## Limits

This skill can plan where to go, stay, and eat, and suggest an order. That plan is not real-time. Real-time arrivals exist only when you look up what is coming now with the transport skill. The transport APIs have no official journey planner.

## License

This repository is licensed under the [MIT License](./LICENSE). Copyright (c) 2026 erickh826.
