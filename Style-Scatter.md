# Scatter (v2.0.0+)

![A scatter chart of heat pump power against outside temperature, one dot per hour](images/style-scatter.png)

One sensor against another, as dots: outside temperature along the bottom and heating power up the side, say. It is a history chart like [Line](Style-Line), and shares its period, calendar spans, previous and next buttons, statistics, grouping, axes and compact layout.

## Good for

Seeing whether two things move together, and how: heating against outside temperature, solar output against cloud cover, humidity against temperature.

## Example

```yaml
type: custom:chartdeck-card
style: scatter
title: Heating against outside
group_by: hour
entities:
  - entity: sensor.outside_temperature
    name: Outside
  - entity: sensor.heat_pump_power
    name: Heat pump
```

To use this style, set `style: scatter` (or pick **Scatter** under **Distributions** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **The first entity goes along the bottom**, and every other entity is plotted up the side against it, one coloured series each. The first entity is marked **Across** in the header.
- **Readings are paired in time.** History records changes, not samples, so at every moment any of the sensors changed, each one's value is the last it reported. Moments when one of them was unavailable, or hadn't reported yet, are left out, and so is the reading the chart carries on to its right edge.
- **Period:** the last 24 hours when `period` isn't set, as on the line chart.

## Options

```yaml
against: entity   # entity (default): the first entity along the bottom; time: readings over time
dot_size: 6       # px, 2 to 30 (default 6)
jitter: 0         # px, 0 to 20: nudges each dot so ones on top of each other stay visible
x_min: 10         # fixed range along the bottom
x_max: 25
```

- **With grouping set** (`group_by: hour`, say), each group is one dot: that hour's average outside temperature against that hour's heating. This is the better way to compare a fast sensor with a slow one. `aggregate` chooses how each group is combined, as on the [line chart](Style-Line#grouping-readings-v130).
- `against: time` plots each entity's readings over time as dots, on the usual time axis. Then one entity is enough.
- `jitter` moves each dot a steady random amount, worked out from the reading's own time, so a dot stays put as new readings arrive.
- At most 800 dots are drawn per series; more are thinned evenly.
- Per entity, `color` sets the dot colour.

Hovering or touching the chart picks the nearest dot and shows its time and both readings.

In the editor: **Along the bottom**, **Dot size (px)**, **Jitter (px)**, **Lowest value across**, **Highest value across** and **Labels along the bottom**. Each entity has a **Dot colour**.

## Fit line and now ring (v2.4.0+)

![Three scatter charts of heat pump power against outside temperature, each with a straight fit line, a ring labelled Now, and "−0.21 kW per °C · R² 0.93" under the chart; the second adds the kitchen temperature as a second series with its own line](images/scatter-fit.png)

```yaml
fit: linear        # none (default) or linear
now_point: true    # a ring where the entities are now (default false)
```

- `fit: linear` draws a straight line of best fit (least squares) through each series' dots, in its colour. A row under the chart gives its slope and how well it fits: "−0.21 kW per °C · R² 0.93", with the series' name in front when there are several. When the entity along the bottom has no unit it reads "Slope −0.21 kW".
- The slope is shown to two significant figures, in the units shown on the axes.
- The line is fitted to every pair of readings, also when there are too many to draw them all, and never to the jittered positions. It only runs across the range of the readings it was fitted to.
- A series with fewer than two readings, or with every reading at the same place across, gets no line.
- `now_point: true` puts a ring labelled "Now" where the entities are now: the first entity's state across, each other entity's state up the side. It shows only on a span that reaches now, and not while either entity is unavailable.
- The slope and R² are also read out by screen readers.
- Both are for the scatter chart against an entity. With `against: time`, and on the [bubble](Style-Bubble) chart, they are ignored.

In the editor: **Fit line** (**None** or **Straight line (least squares)**) and **Ring where they are now**, in the Chart section. They are hidden while **Along the bottom** is **Time**.

## Missing entities

With fewer entities than the chart needs, it shows a message saying what to add. A missing or unavailable entity just has no dots.

## Everything else

The period, calendar spans, source, grouping, axes, gridlines and compact layout are the same as on the line chart. See [Line](Style-Line#period-and-source) for each one.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Histogram](Style-Histogram) · Next: [Bubble](Style-Bubble) · [All styles](Styles)
