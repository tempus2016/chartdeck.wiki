# Styles

Every style reads the same settings — entities, limits, colour bands, names, icons and tap
actions — so switching style is one change in the editor (or one `style:` line in YAML).

| Style | Good for | Status |
| --- | --- | --- |
| [Classic bar](Style-Bar) (`bar`) | Batteries, levels, anything 0–100 | 1.0 |
| [Thin bar](Style-Thin) (`thin`) | Storage, compact lists | 1.0 |
| [Segmented bar](Style-Segmented) (`segmented`) | Signal strength, fill levels | 1.0 |
| [Vertical / tank](Style-Tank) (`tank`) | Tanks, bins, water butts | 1.0 |
| [Ring](Style-Ring) (`ring`) | CPU, memory, disk | 1.0 |
| [Half circle with needle](Style-Needle) (`needle`) | Power, speed | 1.0 |
| [Three-quarter arc](Style-Arc) (`arc`) | Temperature, humidity, CO₂ | 1.0 |
| [Line chart](Style-Line) (`line`) | How a sensor changed over hours or days | 1.2 |
| [Area chart](Style-Area) (`area`) | Solar, power use, import and export either side of zero | 1.3 |
| [Column chart](Style-Column) (`column`) | Energy per day, rain per hour | 1.3 |
| [Combined chart](Style-Combined) (`combined`) | Columns, lines and areas together, with a second value axis | 1.3 |
| [Pie and donut](Style-Pie) (`pie`) | Where today's energy came from, disk space by folder | 2.0 |
| [Rings](Style-Rings) (`rings`) | Several batteries or goals in one dial | 2.0 |
| [Pictograph](Style-Pictograph) (`pictograph`) | Chores done, glasses of water, people at home | 2.0 |
| [Waffle](Style-Waffle) (`waffle`) | One share out of 100, or a split of one total | 2.0 |
| [Histogram](Style-Histogram) (`histogram`) | How long a room spent in each temperature range | 2.0 |
| [Scatter](Style-Scatter) (`scatter`) | One sensor against another: heating against outside temperature | 2.0 |
| [Bubble](Style-Bubble) (`bubble`) | A scatter sized by a third sensor: temperature, humidity and CO₂ | 2.0 |
| [Heatmap](Style-Heatmap) (`heatmap`) | Power by hour and weekday, or a year of days as a calendar | 2.0 |
| [Box plot](Style-Box-Plot) (`box`) | How readings spread, per entity or per day, week or month | 2.0 |
| [Funnel](Style-Funnel) (`funnel`) | Solar produced, used, exported: stages that narrow | 2.0 |
| [Waterfall](Style-Waterfall) (`waterfall`) | How a total is built up or worn down, step by step | 2.0 |
| [Treemap](Style-Treemap) (`treemap`) | Power use by floor and room, as nested boxes | 2.0 |
| [Sunburst and icicle](Style-Sunburst) (`sunburst`, `icicle`) | A hierarchy as rings or bars; tap a group to drill in | 2.0 |
| [Radar](Style-Radar) (`radar`) | Comparing profiles of several values | 2.0 |
| [Polar area](Style-Polar-Area) (`polar_area`) | Values as slice lengths around a circle | 2.0 |
| [Grouped and stacked bars](Style-Grouped-Bars) (`grouped_bars`) | Several values side by side, stacked or as 100 % | 2.0 |
| [Bullet](Style-Bullet) (`bullet`) | A value against its target and ranges | 2.0 |
| [Lollipop](Style-Lollipop) (`lollipop`) | Many values compared with little ink | 2.0 |
| [Slope](Style-Slope) (`slope`) | Each entity then and now | 2.0 |
| [Dumbbell](Style-Dumbbell) (`dumbbell`) | Lowest and highest, or then and now, per entity | 2.0 |
| [Range area](Style-Range-Area) (`range_area`) | Each period's lowest to highest, shaded | 2.0 |
| [Sparkline](Style-Sparkline) (`sparkline`) | A tiny trend beside each entity's name and value | 2.0 |
| [Streamgraph](Style-Streamgraph) (`streamgraph`) | How several entities share a total over time | 2.0 |
| [Candlestick](Style-Candlestick) (`candlestick`) | Open, high, low and close per period | 2.0 |
| [Violin and raincloud](Style-Violin) (`violin`) | How readings are spread, as a shape | 2.0 |
| [Beeswarm](Style-Beeswarm) (`beeswarm`) | Every reading, or every time something turned on | 2.0 |
| [State timeline](Style-Timeline) (`timeline`) | When each entity was on, off, home or heating | 2.0 |
| [Climate](Style-Climate) (`climate`) | A thermostat's temperature against its set point | 2.0 |
| [Sankey](Style-Sankey) (`sankey`) | How power flows between sources and loads | 2.0 |
| [Wind rose](Style-Wind-Rose) (`wind_rose`) | Where the wind comes from, and how hard | 2.0 |
| [24-hour clock](Style-Day-Clock) (`day_clock`) | When each entity was on, around the clock | 2.0 |
| [Trend](Style-Trend) (`trend`) | A compact tile: the value over its recent history | 2.0 |
| [Marimekko](Style-Marimekko) (`marimekko`) | A total split two ways: energy by room and by use | 2.2 |
| [Chord](Style-Chord) (`chord`) | Flows both ways between a few places, round a circle | 2.2 |
| [Battery grid](Style-Battery) (`battery`) | Every battery in the house, emptiest first | 2.2 |
| [Spiral](Style-Spiral) (`spiral`) | A daily or weekly routine, one turn per day or week | 2.2 |
| [Strip plot](Style-Strip-Plot) (`strip_plot`) | Every reading as a dot, with a line at the median | 2.2 |
| [Cycle plot](Style-Cycle-Plot) (`cycle_plot`) | The average day for each weekday, side by side | 2.2 |
| [Duration curve](Style-Duration-Curve) (`duration_curve`) | How long a sensor spent above each value, such as solar output | 2.4 |
| [Time in each state](Style-State-Duration) (`state_duration`) | How many hours a day each entity spent heating, on or away | 2.4 |
| [Horizon](Style-Horizon) (`horizon`) | Many sensors' history in little height, shaded by how far each is from a baseline | 2.7 |
| [Ridgeline](Style-Ridgeline) (`ridgeline`) | How readings were spread each day, or per sensor, as stacked ridges | 2.7 |
| [Bump](Style-Bump) (`bump`) | Who came first each day, and who moved up or down | 2.7 |
| [Pareto](Style-Pareto) (`pareto`) | The few that make up most of a total, largest first | 2.7 |
| [Diverging bars](Style-Diverging-Bars) (`diverging_bars`) | How far each entity is above or below a set point, or two sides back to back | 2.7 |
| [Circle packing](Style-Circle-Packing) (`circle_packing`) | Power use by floor and room, as circles sized by share | 2.7 |

All the settings are on [Options](Options); the editor is walked through on
[Visual editor](Visual-Editor).

For the badge row at the top of a Sections view there is also a [Chartdeck badge](Badge) (v2.2.0+): one entity as a value, sparkline, ring or thin bar.

Under a tile card there is a [Chartdeck tile feature](Tile-Feature) (v2.4.0+): a small sparkline, columns or a bar for the tile's entity, or another one.

Ideas for more charts are on the [roadmap board](https://github.com/users/tempus2016/projects/5).
