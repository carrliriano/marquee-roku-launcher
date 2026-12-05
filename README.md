# Marquee — a focus-first Roku launcher design

Marquee is a design for a clean, ad-free home screen for Roku TVs, built as a
theme/skin on top of the open-source
[CleanYourRoku](https://github.com/UXDreamer/CleanYourRoku) sideloaded
launcher. No recommendation rows, no ads — just your apps, your TV inputs,
and the two system things you actually need (Backdrops and a way out to
Settings).

This repository is the **design project**: the full specification, an
interactive mockup, and implementation notes for building Marquee into the
CleanYourRoku BrightScript/SceneGraph code. The launcher code itself lives
upstream — Marquee does not fork or redistribute it.

## See it

Open [`mockup/index.html`](mockup/index.html) in a browser: a working
mockup of the launcher (focus glow, inputs row, system tiles, Manage panel,
and a "Simulate close & reopen" demo of the remember-where-you-left-off
behaviour).

## Highlights

- **Focus-first grid** — large opaque tiles, one focused tile scaled up with
  a white ring and a **dynamic glow in the app's own brand colour**, its name
  in a spotlight bar underneath. Nothing smaller than 26 px; designed for a
  55″ TV at couch distance.
- **Dark-theme rule** — every tile is dark (`#1A1A20`) and every logo is the
  brand's dark-background variant (white/light wordmarks). No light tile
  faces, no black wordmarks on dark.
- **Inputs as tiles** — Roku TV inputs are apps (`tvinput.hdmi1`,
  `tvinput.dtv`, …), so HDMI / Live TV / AV sit in their own row with
  Roku-style glyphs and **fixed port labels** that can't go stale when you
  swap a device.
- **System row** — Backdrops (a real app, opens directly) and Settings
  (not an app on Roku — its tile honestly exits to Roku Home, where
  Settings lives).
- **Manage tile** — the front door for add/remove: install/uninstall on the
  TV, show/hide in the launcher via an edit-and-reinstall.
- **Remembers you** — reopens on the last tile you used; navigation wraps
  around every edge.

## Examples

![Marquee — dark room profile](examples/launcher-dark.png)
*Dark room profile — Standard 4×3 grid, Netflix focused with its red brand glow, Inputs and System bands below.*

![Marquee — Comfort density](examples/launcher-comfort.png)
*Comfort 3×3 — the recommended density on a 55″ TV.*

![Marquee — daylight profile](examples/launcher-daylight.png)
*Daylight profile — lifted background, unfocused tiles at 78%.*

## Read the spec

[`SPEC.md`](SPEC.md) is the complete design specification — layout,
densities, light modes, the dynamic-glow implementation (one shared glow
image tinted at runtime via Roku Poster's `blendColor`), input handling,
and the honest platform limits (the Home button always goes to Roku's own
home; a sideloaded launcher can't edit its own list live).

## Status

Design v2.8. The grid in the mockup is an example — the layout adapts to
your real app count (≤9 apps: Comfort 3×3; 10–12: Standard 4×3; more:
paginated).

## License

MIT — see [`LICENSE`](LICENSE). App logos in `mockup/logos/` are trademarks
of their respective owners and are included only to illustrate the design;
this project is not affiliated with or endorsed by Roku or any app
publisher.
