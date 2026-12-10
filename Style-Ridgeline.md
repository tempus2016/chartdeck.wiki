# Ridgeline (v2.7.0+)

![Three ridgeline charts: a week of bedroom temperature, one ridge per day from Thursday at the top to the next Thursday at the bottom, the warmest day in red with a dashed median on each; a ridge for each of four rooms and the name of a missing one; and 14 days of grid power, compact, with tightly overlapping ridges](images/style-ridgeline.png)

How readings were spread, as a stack of overlapping ridges. Each ridge is a smoothed outline of how often each value came up: the higher the ridge over a value, the more of the time the sensor spent there. One entity gives a ridge per day (or week or month); several give a ridge each. It is a history chart, a close relative of the [violin](Style-Violin), and shares its period, calendar spans, previous and next buttons, statistics and grouping with the [line chart](Style-Line).

## Good for

How the bedroom's temperature sat each day of the week, whether one day ran warmer than the rest, or how several rooms' readings spread side by side.

## Example

```yaml
type: custom:chartdeck-card
style: ridgeline
title: Bedroom, last 7 days
period:
  last: 7
  unit: day
highlight: max
entities:
  - sensor.bedroom_temperature
```

To use this style, set `style: ridgeline` (or pick **Ridgeline** under **Distributions** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **One entity: a ridge per day. Several: a ridge per entity.**
- **Weighted by time**, as on the violin: a value counts for as long as it held, and a value held over midnight counts in both days. From statistics or grouped readings, each row or group counts once.
- **Each ridge is scaled to its own peak**, so you compare shapes, not how many readings each had.
- **Each peak reaches halfway into the row above**, with a dashed mark at each ridge's median.
- **Colours:** a ridge per entity takes the entity's colour. A ridge per day takes the first entity's colour, palest for the oldest at the top and full for the newest at the bottom.
- **Period:** the last 24 hours when `period` isn't set, as on the line chart. That gives only one or two days, so set a week or more for a ridge per day.

## Options

```yaml
split_by: day      # none (a ridge per entity), day, week or month
overlap: 0.5       # 0 to 1: how far each peak reaches into the row above (default 0.5)
median: true       # dashed mark at each ridge's median (default true)
highlight: none    # none (default), max or min
bandwidth: 0.3     # smoothing in the entity's unit; leave it out for automatic
tooltip: true      # values on hover or touch (default true)
compact: false
```

- `split_by` takes the same values as on the violin, so switching between the two keeps it. `day`, `week` and `month` draw the first entity only.
- Days are named by weekday ("Thu") for up to 7 days, then by weekday and date. Weeks are named by their first day, months by their short name, with the year when the months span two years.
- `highlight: max` draws the ridge with the highest median in the error colour (red), with its name in bold. `min` picks the lowest median. It needs at least two ridges with readings.
- `bandwidth` is the smoothing, as on the violin. Left out, it is worked out from the readings.
- The value axis along the bottom covers every ridge, tails included.
- When the rows are too tight for every name, only every second or third name is shown, counting up from the newest. The highlighted ridge always keeps its name.
- `compact: true` makes the rows tighter.
- Per entity, `color` sets its ridge's colour.

Hovering or touching a ridge shows its name, **Median**, **Lowest – highest**, and **Time covered** (or **Readings**, from statistics or grouped readings).

Tapping a ridge or its name runs the entity's `tap_action` (more-info by default).

In the editor: the period and source options, **One ridge per** (**Entity**, **Day (first entity)**, **Week (first entity)** or **Month (first entity)**), **Highlight** (**None**, **Highest median** or **Lowest median**), **Overlap**, **Smoothing (in the entity's unit, empty for automatic)**, **Mark the median**, the hover switch and **Compact**. Each entity has a **Colour**.

## Missing entities

An entity with no readings keeps its named row, with no ridge. With a ridge per day and no readings for the first entity, the chart says "No readings in this period."

## Everything else

A [`when`](Options#when-v220) and a per-entity [`transform`](Options#transform-v220) work as on the line chart. The period, calendar spans, source and grouping are the same as on the line chart. See [Line](Style-Line#period-and-source) for each one. The ridges fade in when the card loads, without motion when the browser asks for less.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Horizon](Style-Horizon) · Next: [Bump](Style-Bump) · [All styles](Styles)
