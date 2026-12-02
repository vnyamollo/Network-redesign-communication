# Transit-Network-redesign-communication - User- study

An interactive map of bus routes in the Worcester Regional Transit Authority (WRTA) study area, with a switch to view either the current network or a proposed network.

**Live map:** https://vnyamollo.github.io/Network-redesign-communication/

## Features

- Switch between the **current** and **proposed** networks at the top of the page.
- Browse or search the route list; select a route to highlight it and see its length, number of stops, service frequency, and hours of service.
- Zoom in to see stops, and/or click a stop to see the routes that serve it.
- Turn on **data layers** (schools, colleges, hospitals and clinics, parks, libraries, grocery stores) to see places near the routes.
- Add `#current` or `#proposed` to the link to choose which network opens first.

## Data

- Routes, stops and schedules: GTFS feeds for the current and proposed networks (proposed network is a synthetic degradation of current network for study purpose only).
- Points of interest: © OpenStreetMap contributors, fetched with OSMnx.
- Basemap: © OpenStreetMap contributors © CARTO.

## About

Developed for research on how transit network changes are communicated to the public. The page is a single self-contained HTML file.
