# Horizon (v2.7.0+)

![Three horizon charts: room temperatures against 20 °C over a day, one thin row per room shaded red above and blue below, a gap in the Hall row and "No readings" for the Loft; grid, solar and battery power grouped by hour in four shades, compact; and two humidity rows in tall rows, amber above and teal below](images/style-horizon.png)

Many sensors' history in very little height. Each entity is one thin row. How far it is from a baseline is cut into bands of equal size, and the bands are folded down on top of each other, so a darker shade means further away. Above the baseline is one colour, below it another. It is a history chart like [Line](Style-Line), and shares its period, calendar spans, previous and next buttons, statistics and grouping.

## Good for

Room temperatures against the thermostat, power either side of zero, humidity against a comfortable level: many rows at once, where a line chart for each would fill a dashboard.

## Example

```yaml
type: custom:chartdeck-card
style: horizon
title: Rooms against the thermostat
baseline: climate.living_room
entities:
  - sensor.living_room_temperature
  - sensor.kitchen_temperature
  - sensor.bedroom_temperature
  - sensor.office_temperature
```

To use this style, set `style: horizon` (or pick **Horizon** under **History charts** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **Baseline 0, three shades each side.**
- **Above is red, below is the theme's primary colour.** The palest shade is the first band; each band past it is darker.
- **The value per shade** is the furthest reading from the baseline, split evenly into the shades and rounded up to two figures. A reading past the last shade fills it.
- **Rows 26 px tall** (20 px compact), names in a column on the left, time labels along the bottom, and a legend under the rows: "Above 20 °C · Below · 1.5 °C per shade".
- **Period:** the last 24 hours when `period` isn't set, as on the line chart.

## Options

```yaml
baseline: 20          # a number, or an entity id (default 0)
layers: 3             # shades each side, 2 to 4 (default 3)
step: 1.5             # value per shade; leave it out for automatic
row_height: 26        # px, 12 to 60
above_color: red      # palette name or CSS colour (default red)
below_color: primary  # palette name or CSS colour (default primary)
legend: true          # the key under the rows (default true)
x_axis: true          # time labels along the bottom (default true)
gridlines:
  vertical: false     # lines down at the time labels (default false)
tooltip: true         # values on hover or touch (default true)
compact: false
```

- `baseline` can be an entity. Its state is used, and the chart redraws when it changes. A thermostat (`climate.…`) has no number as its state, so its target temperature is read instead. A baseline entity that is missing or has no number counts as 0, and a warning is logged in the browser console.
- `step` fixes the size of each shade, so two cards, or two days, compare fairly. With it left out, the shades change size with the readings.
- The legend and the shades use the first entity's unit. A baseline you typed prints as written ("Above 20 °C"); one read from an entity prints with the first entity's decimals.
- Readings are joined with straight lines. With grouping set, each group's value holds flat for its length.
- `compact: true` makes the rows and labels smaller.

Hovering or touching the chart picks a time and shows, for each row, its value then and how far it was above (+) or below (−) the baseline.

Tapping a row or its name runs that entity's `tap_action` (more-info by default).

In the editor: **Baseline** (**Default (0)**, **Number** or **Entity**) at the top of the Chart section, then the period and source options, **Shades each side**, **Value per shade**, **Row height**, **Colour above**, **Colour below**, **Legend**, **Time labels**, **Lines down**, the hover switch and **Compact**.

## Missing entities

An entity that is unavailable or has no readings keeps its row, with "No readings" in it. With no readings at all the chart says "No readings in this period."

## Everything else

A [`when`](Options#when-v220) and a per-entity [`transform`](Options#transform-v220) work as on the line chart. The period, calendar spans, source and grouping are the same as on the line chart. See [Line](Style-Line#period-and-source) for each one. The rows wipe in from the left when the card loads, without motion when the browser asks for less.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Time in each state](Style-State-Duration) · Next: [Ridgeline](Style-Ridgeline) · [All styles](Styles)
