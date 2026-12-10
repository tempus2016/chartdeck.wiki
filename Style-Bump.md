# Bump (v2.7.0+)

![Two bump charts: five appliances ranked by how much energy each used each day for a week, the lines crossing as they swap places, names at both ends and "Ranked by how much it went up each day, highest first" underneath; and four rooms ranked coolest first each hour](images/style-bump.png)

Who came first each period, and who moved up or down. Every entity is ranked by its value in each day (or hour, week or month), and its rank is a line from period to period, first at the top. Names sit at both ends, the right-hand ones with their latest rank. It is a history chart, with the [column chart](Style-Column)'s defaults.

## Good for

Which appliance used the most each day, the warmest or coolest room each hour, which solar string led each week.

## Example

```yaml
type: custom:chartdeck-card
style: bump
title: Biggest user per day
entities:
  - sensor.heat_pump_energy
  - sensor.oven_energy
  - sensor.ev_charger_energy
  - sensor.washer_energy
  - sensor.office_energy
```

To use this style, set `style: bump` (or pick **Bump (rank)** under **Comparisons** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **The last 7 days, ranked each day.** As on the column chart, `group_by: auto` picks the period size for the span, and `aggregate: auto` ranks meters by how much they rose and everything else by its average.
- **Highest first.**
- **Lines 3 px wide, with a dot at each period**, each in the entity's colour.
- **A caption under the chart** says how it ranks: "Ranked by the average each day, highest first".

## Options

```yaml
group_by: auto      # auto (default), hour, day, week or month
aggregate: auto     # auto (default), mean, sum, min, max, first, last or change
rank: highest       # highest (default) or lowest: which comes first
line_width: 3       # px
dots: true          # a dot at each period (default true)
tooltip: true       # values on hover or touch (default true)
compact: false
```

- `rank: lowest` puts the lowest value at the top: the coolest room, the cheapest hour.
- **Ties share a rank** (1, 2, 2, 4) and are drawn in the order they are listed.
- **A period with no value** gives that entity no rank there, and its line breaks. Empty periods at the start or end of the span are left out. A single period between two gaps still gets a dot, even with `dots: false`.
- Along the bottom: the time for hours; the weekday ("Thu") for up to 8 days, otherwise the date; a week's first day; a month's short name. Labels are thinned to fit.
- Dots are left off when the periods are closer than 16 px.
- Below 360 px of card width the left-hand names are hidden. The right-hand names read "2. Oven".
- `compact: true` makes the rows tighter and hides the caption.
- Per entity, `color`, `line_width` and `on_top` work as on the [line chart](Style-Line#per-entity-color-dash-and-on_top).

Hovering or touching the chart picks a period and lists its ranking, with each value. The line under the pointer is drawn on top and the others fade. Hovering or focusing a right-hand name does the same for that line, in the last period.

Tapping a line or a right-hand name runs that entity's `tap_action` (more-info by default).

In the editor: the period and source options, **Group readings by**, **Combine with**, **Ranks first** (**The highest** or **The lowest**), **Line width (px)**, **Dot at each period**, the hover switch and **Compact**. Each entity has **Line colour**, **Line width (px)** and **Draw above the other lines**.

## Missing entities

An entity with no readings in the span gets no rank and no row. With no readings at all the chart says "No readings in this period."

## Everything else

The period, calendar spans, previous and next buttons and source are the same as on the line chart. See [Line](Style-Line#period-and-source). The lines draw in from the left when the card loads, without motion when the browser asks for less.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Ridgeline](Style-Ridgeline) · Next: [Pareto](Style-Pareto) · [All styles](Styles)
