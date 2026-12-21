# The Winners of Olympic History

## Exploring changes in Olympic Dominance through Animated and Static Visualizations

Author: Samuel Rodriguez

## 1. Question and Data
The Olympic Games bring together athletes from around the world to compete at the highest level of international sports. Throughout history, different countries have emerged as dominant competitors, while others have experienced declines in their medal performance. I was interested in exploring how these changes occurred over the history of the Olympics and whether an animated visualization could make these historical developments easier to understand than a traditional static visualization.

The main question that guided this project was: how has Olympic dominance changed throughout history, and can animation help viewers better understand the changing relationships between competing Olympic Delegations?

Rather than examining medal rankings alone, I wanted to view multiple aspects of Olympic performance, including total medals, gold medals, and the number of medal-winning athletes. Examining these variables together provides a broader perspective on how Olympic delegations have performed relative to one another.

The dataset used for this project was obtained from kaggle: 120 years of Olympic History: Athletes and Results. The original athlete dataset contained 217,116 rows and 15 columns, with information about Olympic athletes, their National Olympic Committees (NOCs), Olympic editions, sporting events, and medal results.

Because the original dataset contains individual athlete-event records, several data preparation steps were necessary before creating the visualizations. I used python and pandas in a Jupyter notebook to filter the dataset to Summer Olympic editions and identify medal-winning records.

One important challenge was that team events could contain multiple records representing the same medal result. For example, each athlete on a medal-winning basketball team may have an individual record even though the delegation receives only one medal for that event. To reduce this duplication, I removed repeated medal records using relevant event and delegation information.

Before removing duplicates, there was 34,088 medal-winning records. After removing duplicates, 16,074 records remained, resulting in the removal of 18,014 duplicate records.

The data was then aggregated by Olympic year and NOC. The resulting dataset contains seven columns:
- Year
- NOC
- Country
- Total_Medals
- Gold_Medals
- Medal_Athletes
- Rank

The final processed dataset contains 2,810 rows, representing 230 unique NOC's across 29 summer Olympic editions from 1896 to 2016. Validation checks confirmed that the processed dataset had no missing values.

The processed data was exported as a CSV file and used in both the animated D3 visualization and the static Altair visualizations, ensuring that the comparisons were based on the same underlying information.

## 2. The Insight
The animated visualization reveals how Olympic dominance shifts as individual delegations change their total medals, gold medals, and number of medal-winning athletes simultaneously, particularly during the competition between the United States and the Soviet Union from 1952 to 1988. In the processed dataset, the United States led with 76 total medals in 1952, while the Soviet Union became the leader in 1956 with 98 medals, illustrating a transition in Olympic dominance.

The competition between these two delegations represents one of the most noticeable patterns in the visualization. Rather than remaining dominant throughout the entire period. The United States faced increasing competition from the Soviet Union during the second half of the twentieth century.

Another important pattern is the emergence of China as a major Olympic competitor. By 2008, China had surpassed the United States in gold medals, even though the United States remained ahead in total medals. This demonstrates that Olympic dominance can be interpreted differently depending on the measurement being considered.

By 2016, the United States led with 121 total medals and 46 gold medals while China recorded 70 total medals and 26 gold medals. Great Britain also emerged as a major competitor, recording 67 total medals and 27 gold medals.

These examples demonstrate why examining multiple measures of performance is valuable. A delegation may improve its gold medal performance without necessarily becoming the overall total-medal leader.

The main strength of the animation is its ability to communicate these changes through the movement and resizing of individual bubbles relative to competing delegations.

## 3. Static vs Animated
To evaluate the effectiveness of animation, I developed two static visualizations using Altair and compared them with the animated bubble chart created using D3 in Observable

### Static visualization 1: Faceted Bubble Scatterplot
![alt text](images/faceted_chart.png)
The first static visualization uses small multiples to display each Olympic edition in a separate panel. Each panel uses the same visual encodings as the animated visualization: total medals on the horizontal axis, gold medals on the vertical axis, and bubble size representing the number of medal-winning athletes.

Consistent axis scales and country colors allow viewers to compare medal performance across different Olympic editions. Black outlines identify the total-medal leaders.

An advantage of this approach is that all Olympic editions are visible simultaneously. Viewers can compare distant years, such as 1952 and 2016, without waiting for an animation or remembering previously displayed values.

However, tracking an individual delegation across 29 panels requires a lot of visual effort. Viewers must repeatedly locate the same colored bubble and compare its position and size with previous panels. This becomes particularly difficult when several delegations are positioned close together.

### Static visualization 2: Medal Performance Line chart
![alt text](images/line_chart.png)
The second static visualization uses a multi-line chart to display changes in total medals over time. Each line represents one of 12 selected Olympic delegations, while individual points represent Olympic editions.

This visualization is particularly effective at displaying long-term trends, sudden changes, and periods of sustained dominance. For example, the competition between the United States and the Soviet Union is clearly visible through their respective lines.

The line chart is arguably more effective than the animation when identifying long-term trends or comparing medal totals across distant years. It provides a continuous historical overview without requiring interaction.

However, the line chart directly encodes only total medals. Although additional information is available through tooltips, changes in gold medals and the number of medal-winning athletes are not simultaneously visible through the primary visual encodings.

### Animated visualization
![alt text](<images/Screenshot 2026-12-21 023708.png>)
![alt text](<images/Screenshot 2026-12-21 023746.png>)
The animated visualization presents each Olympic edition sequentially within a single plotting area. As the animation progresses, bubbles move horizontally and vertically while changing size to represent changes in Olympic performance.

Unlike the faceted scatterplot, the animated visualization allows viewers to maintain their attention on the same delegation as it moves between Olympic editions. Viewers can observe changes in total medals, gold medals, and medal-winning athletes simultaneously while also observing the movement of competing delegations.

For example, during the competition between the United States and the Soviet Union, viewers can follow both bubbles as their relative positions change. The movement provides a visual representation of the changing competitive relationship.

Animation is not necessarily superior for identifying exact historical values or comparing distant Olympic editions. The static visualizations perform these tasks effectively. However, animation provides an advantage when the objective is to follow individual delegations through simultaneous changes in multiple variables.

This evaluation is based on a qualitative comparison of the visualizations rather than a formal user study.

## 4. Design Decisions
The animated visualization was implemented using D3.js within an observable notebook. The main visualization was constructed using SVG elements providing control over the positioning, appearance, and movement of individual bubbles.

The horizontal axis represents total medals, while the vertical axis represents gold medals. Bubble area represents the number of unique medal-winning athletes. This combination allows viewers to examine three measures of Olympic performance within a single visualization.

Distinct colors were assigned to 12 selected Olympic delegations, including the US, China, Great Britain, the Soviet Union, Germany, and other major competitors. Remaining delegations were displayed in gray to reduce visual clutter while preserving their presence in the visualization.

Black outlines were used to identify total-medal leaders. A dynamic headline displays the current leader and indicates when leadership changes. Historical annotations provide additional context for selected Olympic editions.

The National Olympic Committee code was used as the key in the D3 data join. Using the NOC as the key ensures object constancy because each bubble maintains its identity across Olympic editions. Delegations entering the visualization appear as new bubbles, while delegations without recorded medal-winning results in the next edition disappear.

Fixed axis scales were maintained throughout the animation. Changing the scales between editions could create misleading movement because a bubble might change position due to a changing scale rather than a change in medal performance.

The animation uses transitions lasting 900 milliseconds, with a 1,500-ms interval between Olympic editions. Linear easing was selected to provide consistent movement between recorded values.

Several interactive features were included to give viewers greater control. The play and pause button allows viewers to stop the animation, while the restart button returns the visualization to the beginning. A year slider allows viewers to navigate directly to specify Olympic editions.

A country dropdown allows viewers to highlight an individual delegation while reducing the opacity of other bubbles. This helps viewers focus on a particular country's historical performance without removing the surrounding competitive context.

Hover tooltips provide detailed information, including total medals, gold medals, medal-winning athletes, and rank. Color and size legends were also added to explain the visual encodings

## 5. Limitations
One limitation of the project is that medal totals were estimated from athlete-event records rather than obtained from an official historical medal table. Although duplicated medal records were removed, the aggregation method may not perfectly reproduce official medal counts.

Historical changes in National Olympic Committees also complicate comparisons. For example, the Soviet Union, Russia, East Germany, West Germany, and Unified Germany are represented as separate delegations. Combining these entities could create misleading historical comparisons.

Additionally, the number of Olympic events and participating countries has changed throughout history. Comparing absolute medal totals does not account for differences in the number of available medals. Hosting the Olympics and historical events such as boycotts may also influence medal performance.

The dataset includes the 1906 intercalated games, which are not currently recognized as an official Olympic editions. These records were retained for consistency with the original dataset.

Animation introduces additional limitations. The transitions between Olympic editions create intermediate positions and bubble sizes that do not represent actual recorded observations. These transitions should be interpreted as visual connections between historical results rather than continuous measurements.

The animation also assigns equal playback intervals to consecutive editions, even when the actual number of years between them differs. Consequently, the speed of bubble movement should not be interpreted as a precise annual rate of change.

Viewers may also miss important changes when several bubbles move simultaneously. Playback controls, country highlighting, and historical annotations help reduce this problem, but they do not eliminate it.

With more time, I would compare the processed medal totals against official Olympic records, introduce normalized measures such as the percentage of available medals won, and extend the dataset beyond 2016.

Overall, the project demonstrates that animated and static visualizations have complementary strengths. Static charts provide useful historical comparisons, while animation supports the visual tracking of individual delegations through changes in Olympic performance.

## 6. References
1. Kaggle: 120 years of Olympic history: Athletes and Results: https://www.kaggle.com/datasets/heesoo37/120-years-of-olympic-history-athletes-and-results

2. D3.js D3 documentation -- joining data: https://d3js.org/d3-selection/joining

3. The winners of Olympic History, Observable notebook : https://observablehq.com/@samu3/the-winners-of-olympic-history