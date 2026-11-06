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
| [Pie and donut](Style-Pie) (`pie`) | Where today's energy came from, disk space by folder | 1.4 |
| [Rings](Style-Rings) (`rings`) | Several batteries or goals in one dial | 1.4 |
| [Pictograph](Style-Pictograph) (`pictograph`) | Chores done, glasses of water, people at home | 1.4 |
| [Waffle](Style-Waffle) (`waffle`) | One share out of 100, or a split of one total | 1.4 |
| [Histogram](Style-Histogram) (`histogram`) | How long a room spent in each temperature range | 1.5 |
| [Scatter](Style-Scatter) (`scatter`) | One sensor against another: heating against outside temperature | 1.5 |
| [Bubble](Style-Bubble) (`bubble`) | A scatter sized by a third sensor: temperature, humidity and CO₂ | 1.5 |
| [Heatmap](Style-Heatmap) (`heatmap`) | Power by hour and weekday, or a year of days as a calendar | 1.5 |
| [Box plot](Style-Box-Plot) (`box`) | How readings spread, per entity or per day, week or month | 1.5 |

All the settings are on [Options](Options); the editor is walked through on
[Visual editor](Visual-Editor).

More history and analysis charts are on the [roadmap board](https://github.com/users/tempus2016/projects/5).
