# Diverging bars (v2.7.0+)

![Two diverging bar charts: rooms against a set point of 18 °C, bars growing right in red for rooms above it, each labelled such as "+1.4 °C", "Set point" under the centre line and a dash for an unavailable room; and a pyramid of import power to the left and export and battery power to the right for each weekday, with a legend underneath](images/style-diverging-bars.png)

How far each entity is above or below a set point. A centre line runs down the chart, and each entity's bar grows right when it is above and left when it is below, labelled with the difference. A second layout, the pyramid, puts two sets of bars back to back. It draws from the entities' current values, so no history is involved.

## Good for

Rooms against the thermostat's set point, batteries against their usual level, import against export for each day (as a pyramid).

## Example

```yaml
type: custom:chartdeck-card
style: diverging_bars
title: Rooms against the set point
center: 18
center_name: Set point
entities:
  - sensor.living_room_temperature
  - sensor.kitchen_temperature
  - sensor.bedroom_temperature
  - sensor.bathroom_temperature
```

To use this style, set `style: diverging_bars` (or pick **Diverging bars** under **Comparisons** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **Centre 0.** The chart always includes the centre, so when every value is above it the line sits at the left edge.
- **Labels are the difference, with its sign:** "+1.4 °C", "−0.8 °C". A difference that rounds to zero has no sign.
- **Above is red, below is the theme's primary colour.**
- **Rows as listed**, top to bottom.

## Options

```yaml
center: sensor.set_point   # a number, or an entity id whose state is used (default 0)
center_name: Set point     # the caption under the centre line
sort_by: none              # none (default), value or difference
labels: difference         # difference (default), value or none
color_by: direction        # direction (default) or band
above_color: red           # palette name or CSS colour (default red)
below_color: primary       # palette name or CSS colour (default primary)
```

- `center` from an entity redraws when its state changes. When it has no number, the chart says "Set point has no reading, so there is no centre to compare with."
- `center_name` is the caption under the centre line. Left out, it is the centre entity's name, or nothing for a number.
- `sort_by: value` puts the highest value first. `difference` puts the one furthest from the centre first, above or below. Entities without a value go last.
- `labels: value` shows each entity's own value instead of the difference, and `none` shows nothing. `show: {value: false}` also hides them.
- `color_by: band` colours each bar by its [colour band](Colour-Bands) instead.

Hovering a row gives its name, value and difference: "Kitchen, 19.4 °C, +1.4 °C from Set point". Screen readers hear the same.

In the editor: **Layout**, **Order**, **Labels**, **Colour**, **Colour above**, **Colour below**, **Name under the centre line**, and **Centre** (**Default (0)**, **Number** or **Entity**).

## Pyramid

```yaml
type: custom:chartdeck-card
style: diverging_bars
title: Import and export
mode: pyramid
entities:
  - entity: sensor.import_monday
    group: Mon
    series: Import
  - entity: sensor.export_monday
    group: Mon
    series: Export
  - entity: sensor.import_tuesday
    group: Tue
    series: Import
  - entity: sensor.export_tuesday
    group: Tue
    series: Export
```

`mode: pyramid` grows bars out from the middle to both sides, with no centre value. Each entity has these options of its own:

```yaml
group: Mon       # the row it is in
side: left       # left or right; leave it out to alternate
series: Import   # a set of bars across rows: one colour, one legend entry
color: grey      # its own bar colour
```

- Entities with the same `group` share a row, in the order the groups first appear. Entities without one share a single unnamed row.
- Without a `side`, entities alternate left, right, left within their row. One with its own side doesn't take a turn. Several on one side stack outwards.
- A bar's size is the size of the value, so an export reported as a negative number draws the same as a positive one. Both sides share one scale.
- Bars with the same `series` share a colour. Otherwise the left side takes the first series colour and the right side the second. An entity's own `color` wins.
- The label at the end of each side is the side's total, or the entity's own value when it is alone there. `labels: none` hides them.
- `sort_by: value` puts the row with the largest total of both sides first.
- A legend under the chart names each series. `show: {legend: false}` hides it, and so does `color_by: band`.

In the editor, with **Layout** on **Two sides (pyramid)**: **Order** (**As listed** or **Largest row first**), **Labels** (**Value at the end of each side** or **Nothing**) and **Colour** (**By series or side** or **By colour band**). Each entity has **Row**, **Side** (**Alternate**, **Left** or **Right**), **Series** and **Bar colour**.

## Missing entities

An unavailable or missing entity keeps its row, with no bar and a dash at the centre line. It can still be tapped.

## Tapping

Each row is the entity's own element, so `tap_action`, `hold_action` and `double_tap_action` work as on the other styles (more-info by default).

## Everything else

The bars grow out from the centre when the card loads. Animation is off when `animate: false` is set or the browser asks for reduced motion.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Pareto](Style-Pareto) · Next: [Circle packing](Style-Circle-Packing) · [All styles](Styles)
