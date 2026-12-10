# Thin bar

![The thin style, drawn with three colour bands and a legend](images/style-thin.png)

The name and value sit above an 8 px track, so a long list takes little space. The target is a small tick across the track.

## Good for

Storage, compact lists.

## Example

```yaml
type: custom:chartdeck-card
style: thin
title: Disks
entities:
  - entity: sensor.nas_volume_1_used
    name: Volume 1
  - entity: sensor.nas_volume_2_used
    name: Volume 2
  - entity: sensor.backup_used
    name: Backup
severity:
  - from: 0
    color: green
  - from: 60
    color: amber
  - from: 85
    color: red
```

To use this style, set `style: thin` (or pick **Thin** in the editor's **Style** section).

## Options that matter here

- `show.name` and `show.value` switch the line above the track on and off; `show.icon` toggles the icon.
- `sort: descending` puts the fullest track first, which suits "what is nearly full" lists.
- `severity` with the "Usage (high is bad)" preset suits this style (see [Colour bands](Colour-Bands)).
- Negative ranges fill from zero, as in the [bar](Style-Bar).

### Time to full or empty (v2.7.0+)

`eta: true` adds a small line under each value saying when it will be full or empty at its current pace: "Full in 1 hr 38 min", "Empty at 20:05". See [`eta`](Options#eta-v270). In the editor it is **Time to full or empty**, in the **Style** section.

```yaml
eta: true
```

Layout: one row per entity. Every option is described on the [Options](Options) page.

Previous: [Bar](Style-Bar) · Next: [Segmented](Style-Segmented) · [All styles](Styles)
