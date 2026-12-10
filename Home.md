# Chartdeck

Bars, gauges and charts, set up from the editor.

Chartdeck draws your Home Assistant sensors as bars, rings, gauges and history charts. Every option is in the visual editor, every style follows your theme, and nothing is
fetched from anywhere but your own Home Assistant.

![Bars, rings, a needle gauge and arcs drawn by Chartdeck](images/preview-v1.png)

A preview of the styles in 1.0.

## Start here

| I want to… | Read |
| --- | --- |
| Install it | [Installation](Installation) |
| Add my first card | [Quick start](Quick-Start) |
| See every style | [Styles](Styles) |
| Look up an option | [Options](Options) |
| Use the visual editor | [Visual editor](Visual-Editor) |
| Change the colours | [Colour bands](Colour-Bands) |
| Fix something that looks wrong | [Troubleshooting](Troubleshooting) |
| Know what is coming | [Roadmap board](https://github.com/users/tempus2016/projects/5) |

## Status

Version 1.0 brought the seven bar and gauge [styles](Styles), 1.2 the [line chart](Style-Line), and 1.3 the [area](Style-Area), [column](Style-Column) and [combined](Style-Combined) charts, with calendar periods and grouping for all history charts. 2.0 adds the rest of the roadmap: the parts-of-a-total charts ([pie and donut](Style-Pie), [rings](Style-Rings), [pictograph](Style-Pictograph), [waffle](Style-Waffle), [funnel](Style-Funnel), [waterfall](Style-Waterfall), [treemap](Style-Treemap), [sunburst and icicle](Style-Sunburst)), distributions ([histogram](Style-Histogram), [scatter](Style-Scatter), [bubble](Style-Bubble), [heatmap](Style-Heatmap), [box plot](Style-Box-Plot), [violin](Style-Violin), [beeswarm](Style-Beeswarm)), comparisons ([radar](Style-Radar), [polar area](Style-Polar-Area), [grouped bars](Style-Grouped-Bars), [bullet](Style-Bullet), [lollipop](Style-Lollipop), [slope](Style-Slope), [dumbbell](Style-Dumbbell)), more history charts ([range area](Style-Range-Area), [sparkline](Style-Sparkline), [streamgraph](Style-Streamgraph), [candlestick](Style-Candlestick), [state timeline](Style-Timeline), [climate](Style-Climate), [Sankey](Style-Sankey), [wind rose](Style-Wind-Rose), [24-hour clock](Style-Day-Clock), [trend](Style-Trend)), and zoom, annotations and more on the [line chart](Style-Line). 2.2 adds the [marimekko](Style-Marimekko), [chord](Style-Chord), [battery grid](Style-Battery), [spiral](Style-Spiral), [strip plot](Style-Strip-Plot) and [cycle plot](Style-Cycle-Plot) charts, a [badge](Badge) for the badge row, [forecasts](Style-Line#forecast-v220), [anomalies](Style-Line#anomalies-v220), [earlier spans](Style-Line#earlier-spans-behind-the-chart-v220) and a [now line](Style-Line#now-line-v220) on the line chart, [error bars](Style-Column#error-bars-v220) on columns, a [recent range](Style-Ring#recent-range-behind-the-gauge-v220) behind the gauges, and for the history charts [running totals and rates](Options#transform-v220), [unit conversion](Options#unit-conversion-v220), [conditional series](Options#when-v220), [series you can hide](Options#legend_toggle-v220), an [export menu](Options#export-v220) and the [Energy dashboard](Options#source-energy-v220) as a source. 2.4 adds the [duration curve](Style-Duration-Curve) and [time in each state](Style-State-Duration) charts, a [tile feature](Tile-Feature) for the tile card, a [goal](Style-Line#goal-v240), the [usual range](Style-Line#usual-range-for-the-time-of-day-v240) and [calendar events](Style-Line#calendar-events-v240) on the line chart, a [fit line](Style-Scatter#fit-line-and-now-ring-v240) on the scatter chart, and for the history charts [series worked out from a formula](Options#formula-and-vars-v240), [rolling windows](Options#rolling-window-transform-rolling-v240), [states as numbers](Options#state_map-v240), [what energy cost](Options#cost-v240), a [table view](Options#table_toggle-v240), [summaries for screen readers](Options#summary-and-show_summary-v240), [opening History at a point](Options#point_action-v240) and [reading the chart from the keyboard](Options#keyboard_nav-v240). v2.7.0 adds the [horizon](Style-Horizon), [ridgeline](Style-Ridgeline), [bump](Style-Bump), [Pareto](Style-Pareto), [diverging bars](Style-Diverging-Bars) and [circle packing](Style-Circle-Packing) charts, [joined dots](Style-Scatter#joining-the-dots-v270), [quadrants](Style-Scatter#quadrants-v270) and [hexagons](Style-Scatter#hexagons-for-many-readings-v270) on the scatter chart, a [half circle](Style-Pie#half-circle-v270) for the pie, [OHLC bars](Style-Candlestick#ohlc-bars-v270) on the candlestick, and [time to full or empty](Options#eta-v270) on the bars and gauges. The [roadmap board](https://github.com/users/tempus2016/projects/5) collects ideas for what comes next.
