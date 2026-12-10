# Circle packing (v2.7.0+)

![A circle packing of power use now: a faint circle for the ground floor holding the oven, TV, lights and fridge, one for the first floor holding the office and smaller loads, and the heat pump on its own outside, each a circle sized by its power, "1,690.0 W in all" above and "No reading: Kettle (Unavailable)" below](images/style-circle-packing.png)

Parts of a total as circles, each sized by its share and grouped by floor, room or anything else. A circle's area is its value, so a circle twice the size of another is twice the value. Each group is a faint circle round its members, with the group's name beside it. It draws from the entities' current values, so no history is involved.

## Good for

Power use by floor and room, where a pie would have too many slices, or a [treemap](Style-Treemap) feels too boxy.

## Example

```yaml
type: custom:chartdeck-card
style: circle_packing
title: Power now
group_by: floor
entities:
  - sensor.oven_power
  - sensor.fridge_power
  - sensor.tv_power
  - sensor.office_power
  - sensor.bedroom_lamp_power
  - entity: sensor.ev_charger_power
    group: Outside
```

To use this style, set `style: circle_packing` (or pick **Circle packing** under **Parts of a total** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **No grouping:** every entity is a circle of its own, each in the next series colour.
- **Grouped:** each group takes the next series colour, and its circles share it, the smaller ones a little fainter.
- **Names and values inside the circles, where they fit.**
- **A total above the chart** ("5.5 kW in all") when the entities share a unit.

## Options

```yaml
group_by: [floor, area]   # any of floor, area, device, label (nested in that order)
labels: auto              # auto (default), all or none
```

- `group_by` and each entity's own `group` work as on the [treemap](Style-Treemap#options): Home Assistant's floors, areas, devices or labels, or your own text with a slash for two levels (`Ground floor / Kitchen`). An entity with no area (or floor, and so on) goes under **Other**.
- A group that holds only one other group is merged with it, and named "First / Office", so a lone room doesn't draw a circle inside a circle.
- `labels: auto` puts a name and value in circles that have room, and just the name in smaller ones. `all` also names the small circles, outside them on a short line. With many tiny circles these names can overlap. `none` leaves the circles bare; group names stay.
- `show: {name: false}` hides every name, groups' included, and the circles show their values where they fit. `show: {value: false}` hides the values and the total.
- Per entity, `color` sets its circle's colour.

Hovering or focusing a circle shows its name, value and share: "22 % of 5.5 kW" (or "22 % of the total" when the units differ).

In the editor: **Group by** and **Names and values** (**Inside, where they fit**, **All (small ones outside)** or **None**). Each entity has **Group** and **Circle colour**.

## Missing, zero and negative values

Entities with no reading (unavailable or not found) are listed under the chart, still tappable. Zero and negative values get no circle. With nothing above zero the card says "Nothing to show: no entity has a value above zero."

## Tapping

Circles are the entities' own elements, so `tap_action`, `hold_action` and `double_tap_action` work as on the other styles (more-info by default). Groups can't be tapped into, as they can on the treemap.

## Everything else

The circles grow from their centres when the card loads, and the names fade in. Animation is off when `animate: false` is set or the browser asks for reduced motion.

Layout: one chart for the whole card, 240 px tall. Every shared option is described on the [Options](Options) page.

Previous: [Diverging bars](Style-Diverging-Bars) · [All styles](Styles)
