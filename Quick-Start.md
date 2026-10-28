# Quick start

1. Edit a dashboard and choose **Add card**.
2. Search for **Chartdeck** and pick it.
3. Choose one or more entities.
4. Choose a style — classic bar is the default. Each one is shown on [Styles](Styles).
5. Adjust limits and colour bands if you want to, then **Save**.

Everything in the editor can also be written in YAML ("Show code editor"), and the two
always agree. The [Visual editor](Visual-Editor) page walks through each section, and every
option is listed on [Options](Options).

A first card in YAML:

```yaml
type: custom:chartdeck-card
style: ring
entities:
  - sensor.cpu_usage
severity:
  - from: 0
    color: green
  - from: 80
    color: red
```
