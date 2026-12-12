# myfree.nyc

[myfree.nyc](https://myfree.nyc/) helps New Yorkers find free programs and check what they need to bring before they leave home.

## Three ways to start

- [Browse events](https://myfree.nyc/events/) for a specific date.
- [Explore the map](https://myfree.nyc/near-me/) to find places and events nearby.
- [Explore Culture Pass](https://myfree.nyc/culture-pass) for museum and cultural visits.

## How the directory stays current

A scheduled job collects event listings from the NYC Event Calendar and recurring Greenmarket schedules. The build checks the feed size for unexpected drops and resolves street addresses to coordinates. Next.js then generates static pages for Cloudflare Pages.

The map uses Leaflet and OpenStreetMap tiles. Resolving coordinates during the build saves each visitor from having to geocode the same addresses. The tradeoff is that changes appear after a refresh. Check the organizer’s listing before traveling.

This repository contains the [MIT-licensed case study](LICENSE). The production code is private.
