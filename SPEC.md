# Marquee — design specification (v2.8)

A focus-first cinema-glass launcher skin for the CleanYourRoku sideloaded
Roku launcher. Design target: a **55″ Roku TV** viewed from a couch at
~2–2.3 m (6.5–7.5 ft).

## Principles

- Tiles are **content**; glass/frosting is reserved for chrome (clock pill)
  only. Tiles are opaque — glass tiles fail legibility on varied artwork.
- No recommendation rows, no ads, no hero/autoplay, no search/widgets.
- Nothing on screen smaller than 26 px. Type: off-white `#EBEBEB` on
  `#0B0B10`.

## Layout

- Solid `#0B0B10` background + a single gradient scrim. No photo backdrop.
- App grid inside Roku's 5% safe area, paginated:
  - **Comfort 3×3** (9/page) — the recommended default on a 55″ TV;
    tiles ≈430 px wide (≈27 cm on screen).
  - **Standard 4×3** (12/page) — tiles 336×189 px (≈21 cm).
  - The grid adapts to the user's **actual** app count: ≤9 Comfort,
    10–12 Standard, >12 paginated. Any grid shown in mockups is an example.
- Under the grid, one bottom band:
  - **Inputs row** — HDMI 1–3, Live TV, AV (only the inputs the TV lists).
  - **System tiles** — Backdrops and Settings, full height of the band.
  - **Manage tile** — last tile of the inputs row.

## Tiles & logos

- Tile face: opaque `#1A1A20`, logo centred at ~60% of tile width.
- **Dark-theme rule (standing):** every logo is the brand's
  dark-background variant — white/light wordmark, brand accents kept
  (YouTube white + red button, Prime white + blue arrow, Paramount+
  all-white, Plex white + gold chevron, Disney+ brightened teal, Pluto
  yellow on dark). Never a black wordmark on a dark tile; never a light
  tile face. Applies to every app added later.
- Logos are optically sized per logo (heavy wide marks ~0.91–0.95×,
  compact/thin marks ~1.05–1.12×) so all carry equal visual weight.
- In the real build, app artwork is the channel's own icon pulled from the
  TV (`/query/icon/<id>`), adjusted to the dark-theme rule where needed.

## Focus state

- Focused tile: scale 1.08×, 5 px white ring, **dynamic glow in the
  focused item's brand colour**; unfocused tiles dimmed (65% dark-room
  profile, 78% daylight profile). Motion: 160 ms ease-out, scale/opacity
  only — one motion language everywhere.
- Spotlight bar under the grid: focused name at 60 px, tinted to the brand
  colour, a small type tag (APP / INPUT / SYSTEM), "OK to open", and a
  page/zone indicator.
- **Glow implementation:** one shared white glow PNG behind the focused
  tile, tinted at runtime via the Poster node's `blendColor` field set to
  the focused app's colour. The colour is a third value in each app entry:
  `["Netflix", "12", "#E50914"]`. (Roku Poster nodes do support runtime
  tinting — an earlier draft of this spec wrongly claimed baked per-app
  glow PNGs were required.)
- Daylight profile: light brand colours are deepened for the glow
  (e.g. Pluto `#FFE600` → `#C9A400`) so they don't wash out.
- Clock/date in a glass pill, top right.

## Inputs

- On a Roku TV, inputs appear in `/query/apps` as apps with
  `type="tvin"` and IDs such as `tvinput.hdmi1`, `tvinput.hdmi2`,
  `tvinput.dtv` (Live TV), `tvinput.av1`. They go in the app list like
  any app; selecting one switches the TV to that input.
- **Fixed port labels:** tiles are labelled HDMI 1 / HDMI 2 / HDMI 3 /
  Live TV / AV with a generic glyph — never Roku's detected device name
  or icon. A port label can't go stale when a device is swapped; device
  detection itself is Roku OS-level (auto-naming, CEC auto-switch) and is
  unaffected. A launcher cannot read input names at runtime (no API;
  in-app ECP is barred by Roku), so a self-updating device label is not
  possible — the port label is the fix, not a workaround.
- Glyphs, one stroke family, Roku-style: HDMI = trapezoid connector,
  Live TV = TV with antenna, AV = red/white/yellow RCA rings.
- Inputs must be set up in TV Settings → TV inputs to appear.

## System tiles

- **Backdrops** — a real pre-installed Roku app; it appears in
  `/query/apps` with its own ID and opens directly. Tile artwork fills
  the whole box edge-to-edge; **no text label** (the spotlight names it).
- **Settings** — Roku Settings is a menu on Roku's own home screen, not
  an app; it has no launch ID and cannot be opened directly by any
  launcher. Its tile (full-box Roku purple `#662D91`, one large centred
  white gear, no label) exits the launcher to Roku Home, where Settings
  is the left-hand menu. The spotlight states this honestly.

## Manage (add / remove)

- A sideloaded launcher cannot rewrite its own list live — Roku gives
  apps no way to enumerate installed channels or edit themselves. The
  Manage tile is the front door; the two real routes are:
  1. **On the TV:** install via Streaming Store; uninstall via
     highlight → `*` Options → Remove channel. (Does not change the
     launcher list.)
  2. **In the launcher:** edit the app list (+ icon, + glow colour),
     re-zip, Delete → Upload → Install (~5 min). Removing here only
     hides the app from the launcher.
- Optional profile zips (everyday / kids / focus) swap via the same
  Delete → Upload → Install in ~1 minute. A profile curates; it does not
  lock anything and is not parental control.

## Behaviour

- **Remember where you left off:** on close, store the last focused tile
  in the registry (`roRegistrySection`); on open, restore focus to it,
  falling back to the first tile if it no longer exists.
- **Wrap-around navigation:** focus wraps on every edge — down from the
  bottom band returns to the top row, up from the top goes to the band,
  left/right wrap — including into and out of the Inputs/System band.
- Back from an opened app returns to the launcher.

## Platform limits (honest)

- **Home on the remote always opens Roku's own home.** No sideloaded app
  can change that. Mitigations: keep the launcher at the top of Roku's
  app list (Home → one click), an iPhone Shortcut that POSTs to
  `http://<ROKU_IP>:8060/launch/dev`, or voice ("open CleanYourRoku").
- One sideloaded app at a time; every list change is a rebuild +
  reinstall.
- Roku's own home screen cannot be re-skinned: themes change wallpaper
  only; the grid, tile artwork, and the right-side ad panel are fixed.
  Marquee's look exists only inside the launcher.
- Effect-node shaders (OS 16+) are an enhancement only, with PNG
  fallbacks; check `effect.supported` at runtime.

## Build checklist (summary)

1. Step 0 privacy settings on the TV; developer mode on; note the IP.
2. Download CleanYourRoku as a GitHub ZIP (not a clone).
3. List apps + inputs via `http://<ROKU_IP>:8060/query/apps`.
4. Edit the app list: name, ID, glow colour per entry; inputs by their
   `tvinput.*` IDs with fixed port labels.
5. Pull app icons via `/query/icon/<id>`; apply the dark-theme rule.
6. Zip with `manifest` at the top level; keep the previous working zip
   as a rollback; check the edited list for balanced quotes/brackets.
7. Delete → Upload → Install at `http://<ROKU_IP>` (user `rokudev`).
8. Move the launcher to the top of Roku's app list; verify from the
   couch (focus ring, glow, 26 px minimum) on the 55″ TV.
