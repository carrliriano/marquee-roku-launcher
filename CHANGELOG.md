# Changelog

## v2.8
- Remember where you left off (registry-backed focus restore).
- Wrap-around navigation on all edges.
- Grid adapts to the user's actual app count; mockup grids are examples.
- 55″ TV profile as the design target (Comfort default, 5 px ring,
  60 px spotlight, 28 px labels, 26 px minimum).

## v2.7
- Polish: per-logo optical sizing, bottom band as one rectangle,
  spotlight type tags, real clock, unified 160 ms motion and dimming.

## v2.6
- Dark-theme standing rule: dark tiles + dark-background logo variants.
- Input glyphs redrawn in Roku's style.
- Settings/Backdrops tiles full-box, labels removed.

## v2.5
- Correction: dynamic glow via Poster `blendColor` (one shared glow
  image) — replaces the v2.4 baked-PNG method.
- Daylight glow deepening for light brand colours; install-day debug
  hardening (rollback zip, list syntax check).

## v2.4
- Dynamic focus glow matching the focused app's brand colour.
- Pluto TV replaces Hulu in the example grid.
- Matched per-type input icons; real Backdrops artwork; Roku-look
  Settings tile.

## v2.3
- Stale-input-label caveat fixed: fixed port labels + generic glyphs.

## v2.2
- System row: Settings and Backdrops access.

## v2.1
- Inputs row (HDMI/Live TV/AV via `tvinput.*` apps); Manage tile.

## v2.0
- Marquee chosen over the stock CleanYourRoku v1.1 layout: no Jellyfin
  rail, solid background, Comfort/Standard densities, Dark/Daylight
  profiles.
