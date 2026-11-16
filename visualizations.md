# Visual Interpretations

A two-sentence reading of every chart in the project, grouped by phase. Figures are taken from `phase2.md`, `phase3.md` and `phase5.md`. All of them use the 500-record tourism dataset, which appears to be synthetic.

## Phase 2: Data understanding

### Distributions of numeric variables
![Distributions](outputs/phase2/fig_distributions.png)

Nearly every numeric variable is flat (skewness close to 0, excess kurtosis close to −1.2), meaning each one is spread evenly between a fixed minimum and maximum. Only the derived revenue, eco-revenue and carbon columns are right-skewed, which tells us few outliers should be expected and the data is probably synthetic.

### Correlation heatmap
![Correlation heatmap](outputs/phase2/fig_correlation_heatmap.png)

The variables are almost independent of each other, and the only correlations above |0.2| are between columns calculated from tourists and spending. This leaves little real relationship for later descriptive or predictive analysis to find.

### Coverage of categorical and time variables
![Categorical counts](outputs/phase2/fig_categorical_counts.png)

Records are spread fairly evenly across countries (14 for the UAE to 33 for Italy and China), purposes of visit (62 to 80), hotel ratings (73 to 91) and years (86 to 116). No category is too rare to analyse, but the thinner countries and cities are best compared at country level or with years combined.

## Phase 3: Data preprocessing

### Box plot outlier screen
![Box plots](outputs/phase3/fig_boxplots_outlier_screen.png)

Only 2 of the 17 numeric measures produced any outlier flags: eco-tourism revenue (21 records) and carbon footprint (3 records). Both are calculated by multiplying other columns, and multiplying is what stretches a right tail.

### Flagged totals vs per-unit measures
![Outliers per unit](outputs/phase3/fig_outliers_per_unit.png)

The flagged records stop being outliers once they are expressed per tourist or as a share. They are real combinations of two high values rather than errors, so they were kept and flagged instead of removed or capped.

### Effect of Min-Max scaling
![Scaling effect](outputs/phase3/fig_scaling_effect.png)

In original units, airport passenger traffic (up to about 1 million) stretches the axis so far that spending, hotel counts and occupancy shrink to flat lines. After Min-Max scaling, every predictor runs from 0 to 1, so no variable outweighs the others in a scale-sensitive model.

## Phase 5: Visualisation

### Figure 1: Average tourist arrivals by country
![Figure 1](outputs/phase5/fig1_arrivals_by_country.png)

Singapore (139,382), the UAE (136,960) and Egypt (135,807) have the highest mean arrivals per record, and France (105,060) has the lowest. Most countries sit within about 12% of the overall mean of 125,264, so the differences between destinations are small.

### Figure 2: Tourist arrivals by month
![Figure 2](outputs/phase5/fig2_monthly_pattern.png)

January has the highest mean (134,449) and August the lowest (115,872), but all twelve monthly means sit within a range equal to 15% of the overall mean. Records within a single month vary far more (about 80,000 to 170,000) than the months differ from each other, so there is no strong seasonality.

### Figure 3: Mean arrivals by year and UN region
![Figure 3](outputs/phase5/fig3_year_by_region.png)

The overall yearly mean stays between 120,036 (2022) and 129,925 (2021), with no clear growth or decline. Africa and Oceania swing more, but they have very few records a year, so those swings are mostly noise.

### Figure 4: Visitor value by purpose of visit
![Figure 4](outputs/phase5/fig4_value_by_purpose.png)

Per trip, Business travellers spend the most (USD 3,002) and Family Visit travellers the least (USD 2,623). Per night, Medical (USD 339) and Educational (USD 333) lead, which shows that which segment counts as most valuable depends on whether value is measured per trip or per night.

### Figure 5: Visitor volume vs value by country
![Figure 5](outputs/phase5/fig5_volume_vs_value.png)

Singapore, Egypt and China rank high on both arrivals and spend per tourist, while France ranks low on both, mainly because its visitors spend the least. Volume-led countries (South Africa, Spain) should grow revenue by raising spend per visitor, while value-led countries (Canada, UK, Australia) should grow it by attracting more visitors.

### Figure 6: Spend per tourist by purpose and region
![Figure 6](outputs/phase5/fig6_spend_heatmap.png)

Business travel to the Americas has the highest spend (USD 3,661) and Religious travel to the Americas the lowest (USD 2,173). Business travel to Europe (USD 2,228) is among the weakest cells even though Business leads overall, so segment value depends on the region it is in.

### Figure 7: Load vs occupancy capacity matrix
![Figure 7](outputs/phase5/fig7_capacity_matrix.png)

Tourists per hotel and hotel occupancy are almost unrelated (r = −0.06), so hotel capacity does not track demand; China, India, Spain and the UAE (high load, high occupancy) should review capacity before demand grows, while Egypt, Germany, Thailand and the US (low on both) should build demand before adding hotels.

### Figure 8: Occupancy bands by hotel rating
![Figure 8](outputs/phase5/fig8_occupancy_band_by_rating.png)

The share of records in the "Very High" occupancy band ranges from 18% (4-star) to 31% (5-star) with no pattern by star level, and unrated hotels look much like rated ones. A higher star rating or a premium upgrade should not be expected to fill rooms on its own.

### Interactive Tableau dashboard
`dashboard/DOM304_Tourism_Dashboard.twbx` ([Tableau Public](https://public.tableau.com/app/profile/soham.shah1897/viz/Phase5_DOM304_Tourism_Dashboard/Phase5_DASHBOARD))

The dashboard combines five KPI cards with a world map, a monthly trend, a spend-by-purpose chart and the capacity matrix, all driven by year, region, purpose and rating filters. A manager can use it to choose a market or segment and see in one place how much demand it brings, what it is worth and whether capacity matches it.
