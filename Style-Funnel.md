# Funnel (v2.0.0+)

![A funnel of today's solar energy: produced, used at home, heating and hot water, charged the car, left for the battery, each stage with its share of the first](images/style-funnel.png)

Stages that narrow down, each a share of the one before: solar produced, then used in the house, then exported. The card's entities become stages, each as wide as its value against the largest one, with their names and values in a column beside the shape. It draws from the entities' current values, so no history is involved.

## Good for

A short chain of values where each is part of the last, and the drop from stage to stage is the story.

## Example

```yaml
type: custom:chartdeck-card
style: funnel
title: Solar today
entities:
  - entity: sensor.solar_energy_today
    name: Produced
  - entity: sensor.solar_self_used_today
    name: Used at home
  - entity: sensor.solar_to_car_today
    name: Charged the car
  - entity: sensor.solar_export_today
    name: Exported
```

To use this style, set `style: funnel` (or pick **Funnel** under **Parts of a total** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **Shape:** a funnel, first stage on top, each stage narrowing to the width of the next.
- **Percentages:** each stage's share of the first stage.
- **Colours:** one per entity, in the same order as the history charts, unless an entity has its own `color`.

## Options

```yaml
shape: funnel          # funnel (default) or pyramid
percent_of: first      # first (default), previous or none
color_by: series       # series (default) or bands
```

- `shape: pyramid` puts the first stage at the bottom, with the top one coming to a point.
- `percent_of: previous` shows each stage as a share of the stage before it; `none` leaves the percentages out. A percentage that would divide by nothing is left out.
- `color_by: bands` colours each stage by the [colour band](Colour-Bands) its value falls in. On light fills the percentage switches to dark text.
- Names and values beside the shape follow the **Show name** and **Show value** switches (`show.name`, `show.value`).
- Per entity, `color` sets the stage colour.

In the editor: **Shape**, **Percentages** and **Colour**.

## Missing, zero and negative values

An unavailable, missing, zero or negative stage is drawn as an empty dashed outline, with its state beside it.

## Tapping

Every stage is the entity's own element, so `tap_action`, `hold_action` and `double_tap_action` work as on the other styles (more-info by default).

## Everything else

Stages grow in from the centre when the card appears. Animation is off when `animate: false` is set or the browser asks for reduced motion.

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Box plot](Style-Box-Plot) · Next: [Waterfall](Style-Waterfall) · [All styles](Styles)
