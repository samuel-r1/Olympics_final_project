The Winners of Olympic History:

team: Samuel Rodriguez

Main Insight:
Animation makes it easier to trace individual Olympic delegations as their total medals, gold medals, and number of medal-winning athletes change simultaneously relative to their competitors

Project Links:
Observable notebook : https://observablehq.com/@samu3/the-winners-of-olympic-history

video : https://youtu.be/alnRJXt4tnA

kaggle dataset: https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results

Dataset:
The project uses the kaggle dataset "120 years of Olympic History: Athletes and Results".

The original dataset had:
- 271,116 rows
- 15 columns
- individual athlete-event records

The processed Dataset:
- 2810 rows
- 7 columns
- 29 Olympic editions
- 230 unique National Olympic committees


The data was filtered to include Summer olympic records, and cleaned to remove duplicate medal records, and aggregated by Olympic year and national Olympic committee.

The processes dataset includes:
- Year
- NOC
- Country
- Total medals
- Gold medals
- Medal athletes
- Rank

Visualizations:
1. Animated Bubble Chart - D3 and observable:
The animtaed bubble chart displays changes in Olympic medal performance across Olympic editions:
- X-axis: Total medals
- Y-axis: Gold medals
- Bubble size: Number of uniqe medal-winning athletes
- Color: Olympic delegation
- Black outline: Total medal leader

Interactive features:
- play and pause buttons
- restart button
- Olympic year slider
- Country highlighting dropdown
- Hover tooltips
- Dynamic medal leadership information
- Color and bubble size legends

The animation uses D3 transitions and keyed data joins based on National Olympic committee codes to maintain object constancy.

2. Static Faceted Bubble Chart - Altair:
The faceted bubble chart displays Olympic editions in separate panels using consistent scales and visual encodings.

It allows viewers to compare historical Olympic editions simultaneously without waiting for an animation

3. Static medal perforamance line chart - Altair:
The line chart displays changes in total medals won by 12 selected Olympic delegations throughout Olympic history.

It highlights long-term trends, periods of dominance, emerging competitors, and sudden changes in medal performance.

Animation vs static Visualizations: 
The static visualizations are usefel for comparing distant Olympic editions and identifying long-term trends

However, tracknig individual delegations across numerous panels or overlapping lines can prove to be difficult.

The animated visualization allows viewers to follow individual delegations through continuous visual transitions while observing changes in multiple variables simultaneously.

Tech stack:
- Python
- pandas
- Numpy
- Altair
- JS
- D3.js
- Observable
- Html and SVG

