# Half circle with needle

![The needle style, drawn with three colour bands and a legend](images/style-needle.png)

A 180° scale coloured by the bands, with tick marks and a tapered needle that shows the value. Because the bands are drawn on the scale itself, this is the style that shows your colour bands best. A small triangle marks the target. The needle swings into place with a little overshoot.

## Good for

Power, speed.

## Example

```yaml
type: custom:chartdeck-card
style: needle
title: Power
entities:
  - entity: sensor.grid_power
    name: Grid
min: -3000
max: 6000
severity:
  - from: -3000
    color: green
  - from: 0
    color: blue
  - from: 4000
    color: red
```

To use this style, set `style: needle` (or pick **Needle** in the editor's **Style** section).

## Options that matter here

- `severity` draws the coloured scale; there is no separate arc fill.
- `min` and `max` set the two ends of the scale.
- `target` draws a triangle marker on the scale.
- `columns` sets how many gauges sit in a row; by default as many as fit the card's width.

### Angles, centre text and scale numbers (v2.0.0+)

`start_angle`, `end_angle`, `center` and `center_text` work on the needle as on the ring: see [Angles, centre text and scale numbers](Style-Ring#angles-centre-text-and-scale-numbers-v200). `tick_labels: true` writes round numbers along the scale from `min` to `max`, the ends always shown, outside the arc and past the target marker. In the editor it is **Numbers on the scale**, in the **Style** section.

```yaml
start_angle: -120
end_angle: 120
center: band
tick_labels: true
```

### Recent range behind the gauge (v2.2.0+)

`ghost: 24h` (or `7d`) draws a faint band behind the needle's scale from the lowest to the highest reading of that span, with a tick at the average: see [Recent range behind the gauge](Style-Ring#recent-range-behind-the-gauge-v220). In the editor it is **Recent range behind the gauge**, in the **Style** section.

```yaml
ghost: 24h
```

### Time to full or empty (v2.7.0+)

`eta: true` adds a small line under each value saying when it will be full or empty at its current pace: "Full in 1 hr 38 min", "Empty at 20:05". See [`eta`](Options#eta-v270). In the editor it is **Time to full or empty**, in the **Style** section.

```yaml
eta: true
```

Layout: tiles, as many per row as fit the card's width. Every option is described on the [Options](Options) page.

Previous: [Ring](Style-Ring) · Next: [Arc](Style-Arc) · [All styles](Styles)
