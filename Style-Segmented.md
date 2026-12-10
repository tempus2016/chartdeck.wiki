# Segmented bar

![The segmented style, drawn with three colour bands and a legend](images/style-segmented.png)

Ten rounded cells, lit up to the value. The lit cells take the colour of the band the current value is in. The target is shown as an outline around the cell it falls in. The cell count is fixed at 10.

## Good for

Signal strength, fill levels.

## Example

```yaml
type: custom:chartdeck-card
style: segmented
title: Signal
entities:
  - entity: sensor.living_room_signal
    name: Living room
  - entity: sensor.bedroom_signal
    name: Bedroom
min: -100
max: -30
severity:
  - from: -100
    color: red
  - from: -80
    color: amber
  - from: -65
    color: green
```

To use this style, set `style: segmented` (or pick **Segmented** in the editor's **Style** section).

## Options that matter here

- The cell count is fixed at 10 in 1.0.
- `severity` sets the colour of the lit cells, according to the band the value is in.
- `target` outlines the cell the target falls in.
- `min` and `max` set the scale; either can be another entity.

### Time to full or empty (v2.7.0+)

`eta: true` adds a small line under each value saying when it will be full or empty at its current pace: "Full in 1 hr 38 min", "Empty at 20:05". See [`eta`](Options#eta-v270). In the editor it is **Time to full or empty**, in the **Style** section.

```yaml
eta: true
```

Layout: one row per entity. Every option is described on the [Options](Options) page.

Previous: [Thin](Style-Thin) · Next: [Tank](Style-Tank) · [All styles](Styles)
