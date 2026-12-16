<div align="center">

<img src=".github/assets/livemap-icon.svg" alt="Live Map" width="96">

# Live Map

**A live 3D map around any address:** weather, severe weather, traffic, events and live aircraft, all in one view.

[![Site](https://img.shields.io/badge/site-v0.1.0-5cc8ff?style=flat-square)](https://map.xianith.com)
[![Status](https://img.shields.io/badge/status-live%2C%20invite%20only-2ea043?style=flat-square)](https://map.xianith.com)
[![Vibe coded](https://img.shields.io/badge/built%20with-AI%20from%20my%20prompts-8957e5?style=flat-square)](https://xianith.com/#projects)
<br>
[![Open issues](https://img.shields.io/github/issues/Xianith/LiveMap?style=flat-square&label=open%20feedback)](../../issues)
[![Closed issues](https://img.shields.io/github/issues-closed/Xianith/LiveMap?style=flat-square&label=resolved)](../../issues?q=is%3Aissue+is%3Aclosed)

[map.xianith.com](https://map.xianith.com) · [Send feedback](../../issues/new/choose) · [Known issues](../../issues)

</div>

> [!NOTE]
> **This repository is for feedback only.** Live Map's source code lives in a private repository. The site needs a Discord sign-in from an invited account.

## What it is

Type in an address and Live Map builds a 3D view around it, with everything happening nearby layered on top.

- **Weather:** current conditions, forecasts, radar, wind, 3D rain clouds built from radar, and satellite imagery with real-sun lighting.
- **Severe weather:** National Weather Service warnings, Storm Prediction Center outlooks, storm cells, storm reports and hurricanes from the National Hurricane Center.
- **Aircraft:** live planes in 3D in their airline liveries, with route arcs, approach paths, photos, airport weather, no-fly zones, a military filter and emergency squawk alerts. Click a plane to follow it.
- **Traffic and ground:** traffic with animated cars, traffic cameras, Amtrak and Brightline trains, ships, tides and buoys.
- **Events:** concerts and games nearby from SeatGeek and Ticketmaster.
- **Sky:** rocket launches with a 3D ascent arc, the ISS and other satellites, aurora, sun and moon, golden and blue hour.
- **Earth:** earthquakes, wildfires, air quality, UV and nearby Wikipedia articles.
- **One search box** for places, addresses, airports, flights, events, warnings, storms and traffic.
- **Shareable links** to any address or point, which don't overwrite the viewer's own saved address.

## Current iteration

| Part | Version | What it is |
| --- | --- | --- |
| Site | **0.1.0** | 3D map front end and the data server behind it |

- **Started:** December 2026, growing out of an earlier single-page 3D map of Orlando.
- **Now:** live and under active work. Recent additions are the sky, ground and earth layers, 3D aircraft in airline liveries, and Discord sign-in.
- Every outside data source goes through one shared cache with per-provider rate limits and daily budgets, so more viewers don't mean more API calls.

## Built with

- **Languages:** JavaScript, HTML, CSS
- **Front end:** MapLibre GL 5 and deck.gl 9, no build step
- **Server:** Node.js with WebSockets for live updates
- **Data:** NWS, SPC, NHC, NOAA, RainViewer, Open-Meteo, adsb.lol and adsbdb, planespotters.net, aviationweather.gov, FAA TFRs, TomTom, FL511, SeatGeek, Ticketmaster, The Space Devs, CelesTrak, USGS, NIFC, NASA FIRMS and GIBS, OpenStreetMap Nominatim, Wikipedia
- **Sign-in:** Discord OAuth2

## How to send feedback

[Open an issue](../../issues/new/choose) and pick Suggestion, Bug report or Feedback.

> [!WARNING]
> Everything here is public. Please don't post your home address, API keys or anything else you wouldn't want others to read.
