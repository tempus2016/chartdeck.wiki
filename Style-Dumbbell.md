# Dumbbell (v2.0.0+)

![A dumbbell chart of today's temperature range in four rooms: a low dot and a high dot joined by a bar, with a ring at the current reading](images/style-dumbbell.png)

Two or three values per entity as dots on a shared axis, joined by a bar: the lowest and highest reading of the day, a week ago against now, or the set point against the actual temperature.

## Good for

Ranges and gaps across several entities: how far each room swung today, or which rooms are furthest from their target.

## Example

```yaml
type: custom:chartdeck-card
style: dumbbell
title: Today's range
period:
  last: 24
  unit: hour
entities:
  - sensor.lounge_temperature
  - sensor.bedroom_temperature
  - sensor.garage_temperature
  - sensor.outside_temperature
```

To use this style, set `style: dumbbell` (or pick **Dumbbell** under **Comparisons** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **Compare:** the lowest and highest reading over the last 24 hours, from history, with the current value marked between them as a ring.
- **Direction:** rows across.
- **Colours:** low in the theme's info colour, high in its error colour.

## Options

```yaml
ends: range              # range (default), then or target
show_now: true           # range only: mark the current value
orientation: horizontal  # horizontal (default) or vertical
period:
  last: 24               # how far back (default 24)
  unit: hour             # hour (default), day, week or month
source: history          # history (default) or statistics
```

- `ends: range` reads the lowest and highest reading over the period. From statistics their min and max count. The range is stretched to take in the current value, which can be newer than the last stored reading.
- `ends: then` compares the reading at the start of the period with the current value, such as now against a week ago. With statistics, whose first row can start after the period does, the first reading stands in. The start of the period is drawn in grey.
- `ends: target` compares the entity's `target` (a number or an entity) with its current value, for set point against actual. It loads no history and draws straight away.
- `orientation: vertical` draws columns instead of rows.
- The dumbbell reads a rolling span only: calendar periods, previous and next buttons and grouping don't apply.
- The axis has round tick values. The unit is shown once, beside the legend, when every entity shares it, and narrow cards show every other tick label.

In the editor: **Compare**, **Direction**, the period and source (hidden for a target) and **Mark the current value** (range only).

## Missing values

Unavailable and missing entities keep their row, with their status text. Loading and failed history use the same messages as the line chart.

## Tapping

Every row is the entity's tap target, with a spoken description of its values.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Slope](Style-Slope) · Next: [Range area](Style-Range-Area) · [All styles](Styles)
