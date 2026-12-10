# Candlestick (v2.0.0+)

![A candlestick chart of two weeks of outside temperature, one candle per day, green where it rose and red where it fell, with solar as grey columns in a strip underneath](images/style-candlestick.png)

One candle per day (or hour, week or month): where a value opened, how high and low it went, and where it closed. A rise is green, a fall red. Made for energy prices, and just as useful for a tank, a battery or a temperature that should end the day where it began.

## Good for

Values whose movement within each period matters: electricity prices, battery state of charge, a water tank's level, a greenhouse temperature.

## Example

```yaml
type: custom:chartdeck-card
style: candlestick
title: Electricity price, two weeks
entities:
  - entity: sensor.electricity_price
    name: Price
  - entity: sensor.house_energy
    name: Used
```

To use this style, set `style: candlestick` (or pick **Candlestick** under **History charts** in the editor's **Style** section). The chart options are in the editor's **Chart** section.

## Sensible defaults

- **The last 14 days, one candle per day** (`period: {last: 14, unit: day}`, `group_by: day`).
- **Reads long-term statistics** (`source: statistics`), so months of candles load quickly.
- **Green when it rose, red when it fell** (`up_color: green`, `down_color: red`). A period that closed where it opened gets a thin flat body.
- **The first entity is the candles.** Every other entity is drawn in a strip along the bottom, each scaled to its own largest value, as columns.

## How a candle is worked out

- From history, open is the value held as the period began (carried in from before it), close the last value in it, and high and low every value that held in it.
- From statistics, open is the first row's value, close the last row's, and high and low the highest max and lowest min.
- A period with nothing recorded, or one that hasn't started yet, has no candle.

## Options

```yaml
group_by: day         # one candle per hour, day (default), week or month
up_color: green       # palette name or CSS colour
down_color: red
underneath: columns   # columns (default) or line, for the entities after the first
aggregate: mean       # how the entities underneath combine each period's readings
```

- `underneath: line` draws the other entities as lines instead of columns.
- `aggregate` (shown as **Entities underneath: combine readings with**) works as on the line chart. A meter's sum or change is how far its reading rose in the period, resets handled.
- Per entity, `color` sets its colour in the strip underneath.

Hovering or touching a candle shows its period ("Week of 3 Nov" for weeks) with **Open**, **High**, **Low** and **Close**, and the values of the entities underneath.

In the editor: **One candle per**, **Entities underneath: combine readings with**, **Colour when it rose**, **Colour when it fell** and **Draw the other entities underneath as**. Each entity has a **Colour**.

## OHLC bars (v2.7.0+)

![A chart of two weeks of electricity prices drawn as OHLC bars: for each period a vertical line from the low to the high, a tick to the left at the open and a tick to the right at the close, green where it rose and red where it fell](images/candlestick-ohlc.png)

```yaml
body: ohlc   # candle (default) or ohlc
```

- `body: ohlc` draws each period as a bar instead of a candle: a line from the low to the high, a tick to the left at the open, and a tick to the right at the close.
- The colours, hover readout, strip underneath and everything else are the same as with candles.
- A period that closed where it opened has both ticks at the same height.

In the editor: **Draw each period as** (**Candles** or **OHLC bars (open left, close right)**), after the period and grouping options and before the colours.

## Transforms, conditions and units (v2.2.0+)

- A per-entity [`transform`](Options#transform-v220) works on the candle's entity and on the entities underneath: candles of a daily running total, or of a meter's rate. The header then shows the total or the rate.
- A [`when`](Options#when-v220) hides readings of the candles and of the entities underneath before they are grouped.
- [Unit conversion](Options#unit-conversion-v220) applies to every series.
- [`legend_toggle`](Options#legend_toggle-v220) hides and shows the entities underneath; the candle's own entity can't be hidden.

## Everything else

The period, calendar spans, previous and next buttons, source, axes, gridlines and compact layout are the same as on the line chart. See [Line](Style-Line#period-and-source).

Layout: one chart for the whole card. Every shared option is described on the [Options](Options) page.

Previous: [Streamgraph](Style-Streamgraph) · Next: [Violin](Style-Violin) · [All styles](Styles)
