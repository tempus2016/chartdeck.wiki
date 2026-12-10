# Three-quarter arc

![The arc style, drawn with three colour bands and a legend](images/style-arc.png)

A 270° arc with the value and unit in the middle, the icon above the value and the name below. Several fit in a row. Like the [ring](Style-Ring) it is drawn in the colour of the current band.

## Good for

Temperature, humidity, CO₂.

## Example

```yaml
type: custom:chartdeck-card
style: arc
title: Climate
entities:
  - entity: sensor.living_room_temperature
    name: Living room
    min: 10
    max: 30
  - entity: sensor.living_room_humidity
    name: Humidity
    min: 0
    max: 100
    unit: '%'
    severity:
      - from: 0
        color: amber
      - from: 40
        color: green
      - from: 60
        color: amber
```

To use this style, set `style: arc` (or pick **Arc** in the editor's **Style** section).

## Options that matter here

- Each entity can have its own `min`, `max` and `severity`, as in the example: temperature and humidity share a card but not a scale.
- `columns` sets how many arcs sit in a row; by default as many as fit the card's width.
- `decimals` controls the digits in the centre.
- `target` draws a small marker on the arc.

### Angles, centre text and scale numbers (v2.0.0+)

`start_angle`, `end_angle`, `center` and `center_text` work on the arc as on the ring: see [Angles, centre text and scale numbers](Style-Ring#angles-centre-text-and-scale-numbers-v200).

```yaml
start_angle: -90
end_angle: 90
center: name
```

### Recent range behind the gauge (v2.2.0+)

`ghost: 24h` (or `7d`) draws a faint band behind the arc from the lowest to the highest reading of that span, with a tick at the average: see [Recent range behind the gauge](Style-Ring#recent-range-behind-the-gauge-v220). In the editor it is **Recent range behind the gauge**, in the **Style** section.

```yaml
ghost: 24h
```

### Time to full or empty (v2.7.0+)

`eta: true` adds a small line under each value saying when it will be full or empty at its current pace: "Full in 1 hr 38 min", "Empty at 20:05". See [`eta`](Options#eta-v270). In the editor it is **Time to full or empty**, in the **Style** section.

```yaml
eta: true
```

Layout: tiles, as many per row as fit the card's width. Every option is described on the [Options](Options) page.

Previous: [Needle](Style-Needle) · Next: [Line](Style-Line) · [All styles](Styles)
