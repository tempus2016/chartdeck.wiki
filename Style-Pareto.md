# Pareto (v2.7.0+)

![A Pareto chart of standby power by device: seven columns from largest to smallest, the first ones in blue and the rest grey with an Other (5) column last, an amber running-total line with a dot on each column, a dashed line at 80 %, and "6 of 11 make up 86 % of 136.0 W" underneath](images/style-pareto.png)

The few that make up most of a total. Each entity is a column, largest first, with a line of the running total as a share of the whole. The fewest columns that together reach 80 % are coloured; the rest are grey. It draws from the entities' current values, so no history is involved.

## Good for

Standby power by device, energy by room, water by tap: finding the two or three that matter most.

## Example

```yaml
type: custom:chartdeck-card
style: pareto
title: Standby by device
max_bars: 7
entities:
  - sensor.tv_standby_power
  - sensor.network_power
  - sensor.desktop_power
  - sensor.fridge_power
  - sensor.chargers_power
  - sensor.printer_power
  - sensor.router_power
  - sensor.nas_power
```

To use this style, set `style: pareto` (or pick **Pareto** under **Comparisons** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **Largest first**, ties in the order they are listed.
- **Threshold 80 %:** a dashed line at 80 % on the right-hand scale. The fewest leading columns whose running total reaches it are in the theme's primary colour.
- **The running total** is an amber line with a dot on each column, read against the percent scale on the right. The values' scale is on the left.
- **A column per entity**, unless `max_bars` is set.
- **A summary under the chart:** "3 of 11 make up 81 % of 145 W".

## Options

```yaml
threshold: 80   # 0 to 99, decimals allowed (default 80); 0 hides the line
max_bars: 7     # most columns, Other included: 2 or more (default a column each)
tooltip: true   # values on hover, touch or focus (default true)
```

- `threshold: 0` hides the line and colours every column. The summary then gives just the total: "145 W in all".
- `max_bars` keeps the largest columns and folds the rest into one **Other** column, last. Other is never coloured. The summary counts only the named columns, so when they fall short it says so: "6 of 11 make up 68 % of 145 W".
- The total uses the first entity's unit and decimals. Each column shows its own entity's.
- Names sit under the columns. When the columns get narrow, the names tilt.

Hovering, touching or focusing a column shows its value, **Of the total** and **Running total**. Other lists up to five of its members with their values, then "and 4 more".

Tapping a column runs the entity's `tap_action` (more-info by default). Other has no tap action.

In the editor: **Highlight the largest that make up (%)**, **Most columns** and the hover switch.

## Missing, zero and negative values

Unavailable, missing and negative entities are left out, and named under the summary: "Left out (no value): Printer, Doorbell". A share of a total can't be negative. Zero stays, as an empty column. With nothing left the chart says "None of these has a value to compare."; when everything is zero, "Every value is zero."

## Everything else

The columns grow in and the line fades in when the card loads. Animation is off when `animate: false` is set or the browser asks for reduced motion.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Bump](Style-Bump) · Next: [Diverging bars](Style-Diverging-Bars) · [All styles](Styles)
