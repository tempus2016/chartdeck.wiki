# Area (v1.3.0+)

![An area chart of grid power, blue above zero for import and green below it for export](images/style-area.png)

A line chart filled underneath, so an amount reads at a glance: solar through the day, the house's power use, or grid import and export either side of zero. It is a history chart like [Line](Style-Line), and shares its period, calendar spans, previous and next buttons, grouping, statistics, axes, hover readout and compact layout.

## Good for

Power and energy, where the area under the line is the point: solar, consumption, import and export, or several sources stacked into a total.

## Example

```yaml
type: custom:chartdeck-card
style: area
title: Grid
period:
  calendar: day
entities:
  - entity: sensor.grid_power
    name: Grid
    negative_color: green
```

To use this style, set `style: area` (or pick **Area** under **History charts** in the editor's **Style** section). The chart options are in the editor's **Chart** section; the per-entity options are in each entity's options.

## The fill

The fill is a soft gradient, strongest at the top of the plot and fading towards the zero line. Below zero it fades the other way. An entity's `negative_color` (a palette name or any CSS colour) colours the part below zero, fill and outline both. That suits export in green under import in blue. Without it, the area keeps one colour on both sides.

An area whose readings come down near zero stands on zero, rather than on a rounded step below it. Readings far from zero, like a room at 18–22 °C, keep an axis fitted to them. `y_min` and `y_max` always win.

Readings are placed by time, so sensors that update irregularly are fine. A stretch where a sensor was unavailable leaves a gap in the fill and the outline.

## Stacking

```yaml
stack: normal   # none (default), normal or percent
```

- `none` draws each series from zero, overlapping.
- `normal` piles the series up, so the top edge is their total.
- `percent` scales every moment to 100 %, so each layer shows its share.

When stacked, the series are compared at every moment any of them changed (a value holds until its next reading). Positive values stack up from zero and negative ones down from it, so export never cancels import. The hover readout puts each dot on its own layer and adds a **Total** row; in percent mode it also shows each share.

## Lines and dots

- `curve`: `smooth` (the default), `straight` or `step`, on the card or per entity.
- `line_width`: the outline's width in px (2 by default), on the card or per entity.
- `dots: true` puts a dot at each reading.
- Per entity: `color`, `dash` and `on_top` work as on the [line chart](Style-Line#per-entity-color-dash-and-on_top).

## Energy dashboard and conditions (v2.2.0+)

- `source: energy` draws the Energy dashboard's flows over time without listing entities. As on the [column chart](Style-Column#energy-dashboard-v220), grid export and battery charging sit below the axis unless `energy_split: false`. See [`source: energy`](Options#source-energy-v220).
- A series with a [`when`](Options#when-v220) is shown only while its condition holds. `when_ghost` and `when_strip` work as on the [line chart](Style-Line#showing-a-series-only-while-something-holds-v220); the faint line of hidden readings is drawn on an unstacked chart only.

## Cost, table, summary, History and keyboard (vNEXT+)

- [`cost`](Options#cost-vnext) draws the running total of what the energy cost, in your Home Assistant currency.
- [`table_toggle`](Options#table_toggle-vnext) adds a Chart | Table switch; [`summary`](Options#summary-and-show_summary-vnext) describes the chart for screen readers; [`point_action`](Options#point_action-vnext) opens the History panel at a tapped reading; and [`keyboard_nav`](Options#keyboard_nav-vnext) reads the values from the keyboard. They work as on the [line chart](Style-Line#cost-table-summary-history-and-keyboard-vnext).

## Everything else

The period, calendar spans, grouping, source, axes, gridlines, hover and compact layout are the same as on the line chart. See [Line](Style-Line#period-and-source) for each one.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Line](Style-Line) · Next: [Column](Style-Column) · [All styles](Styles)
