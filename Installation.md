# Installation

## With HACS

Chartdeck is in the HACS default store, so there is no repository to add:

1. Open **HACS** and search for **Chartdeck**.
2. Choose **Download**.
3. Reload your browser (Ctrl/Cmd + Shift + R).

If you added Chartdeck as a custom repository before it joined the default store, you can
remove that entry under **⋮ → Custom repositories** — your installed card is unaffected.

HACS adds the dashboard resource for you.

## By hand

1. Download `chartdeck-card.js` from the [latest release](https://github.com/tempus2016/chartdeck/releases/latest).
2. Copy it to `<config>/www/`.
3. **Settings → Dashboards → ⋮ → Resources → Add resource**: URL `/local/chartdeck-card.js`,
   type **JavaScript module**.
4. Reload your browser.

## Requirements

Home Assistant 2025.1 or newer.

## Updating

Update through HACS, then hard-refresh the browser so the new version loads instead of a
cached one. The version that loaded is printed in the browser console (F12) as
`CHARTDECK x.y.z`.
