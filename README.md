# Australian Import and Export Trade Analysis | Tableau

What drives Australia's export growth? Are the products contributing most to growth consistent over time? And what might the future of Australia's meat exports look like by 2030?

This project explores Australian international trade between **2016 and 2025**, starting with the country's overall import and export patterns before narrowing down to **Food and live animals**, and finally focusing on **Meat**.

Using Excel and Tableau, I analysed trade values, year-on-year changes and percentage shares to identify major trends, turning points and changes in export composition. I also developed a 2030 meat export target and compared it with Tableau's forecast and an AI-generated forecast.

**Want to understand the analysis in more detail?** The full report explains the reasoning behind the visualisations, investigates possible causes of major turning points using external sources, and discusses the forecasting assumptions.

## Explore the interactive visualisations

- [Meat Subcategory Dashboard – Tableau Public](https://public.tableau.com/app/profile/veronica.low/viz/AustralianImportandExportTrade/Subcategorydashboard)
- [Australian Food and Meat Trends – Tableau Storyboard](https://public.tableau.com/app/profile/veronica.low/viz/AustraliasFoodandLiveAnimalsandMeatTrendsStoryboard/Storyboard)

## Australian trade overview
<img width="1917" height="1152" alt="image" src="https://github.com/user-attachments/assets/20a80fde-9ad4-435c-a706-13b3d74cf0ea" />

## Tools and techniques

| Tool | Application |
|---|---|
| Excel | Data preparation, year-on-year calculations, percentage shares and contribution-to-growth analysis |
| Tableau | Interactive dashboards, storyboards, trend analysis, heatmaps, treemaps and forecasting |
| Microsoft Copilot | AI-generated trend analysis and forecast comparison |

**Tableau techniques included:**
- Calculated fields for year-on-year percentage changes and percentage shares.
- Heatmaps to identify periods of significant change.
- Contribution-to-change charts to compare subcategory growth.
- Indexed line charts to compare growth across products.
- Interactive filters, KPI cards and custom tooltips.
- Forecasting and comparison of alternative 2030 scenarios.

## Lets connect:
[Go to my LinkedIn](https://www.linkedin.com/in/veronica-low-4a4b931bb/)

## Project overview

The analysis moves through three levels, funnelling into one focus product:

1. **Overall Australian trade:** How have Australia's imports and exports changed, and which product categories dominate trade?
2. **Food and live animals:** Which subcategories account for food export growth, and how has the composition changed?
3. **Meat exports:** How has meat performed against other food subcategories, and what could its exports look like by 2030?

### Why focus on Food and live animals, then Meat?

Food and live animals exports nearly doubled from **A$32.6 billion in 2016 to A$62.0 billion in 2025**. Within this category, Meat was the largest contributor to decade-long growth, adding approximately **A$16.1 billion**.

However, Cereals tell a different story. Between 2020 and 2022, they contributed approximately 81% of the increase in food exports over that shorter period. This made them an interesting comparison when investigating whether growth was sustained or temporary.

  ## Summary
- **Australian exports are concentrated in resources.** Crude materials and Mineral fuels accounted for 61.3% of total exports in 2025, while Machinery and transport equipment represented around 40% of imports.
- **Global events coincided with major trade movements.** Total exports fell by approximately 7% in 2020, while Mineral fuels exports increased by 98.9% in 2022 during the global energy price surge.
- **Meat led long-term food export growth.** It contributed A$16.1 billion, approximately 55% of the increase in food exports between 2016 and 2025.
- **Cereals drove a shorter-term surge.** They contributed approximately A$14.2 billion to food export growth between 2020 and 2022, before declining.
- **Meat exports increased by 145%.** Exports rose from A$11.1 billion to A$27.2 billion, leaving a trade surplus of approximately A$26 billion in 2025.


# What did the analysis reveal?

### 1. What drives Australia's overall trade performance?

**Year on Year Change**
<img width="1451" height="886" alt="image" src="https://github.com/user-attachments/assets/41da1b9d-2396-41c1-9abc-3ec76b7af228" />

**Export Composition**
<img width="1917" height="1150" alt="image" src="https://github.com/user-attachments/assets/2de12395-490b-45d8-956b-6780c653a35c" />

**Key findings:**
- Exports increased from A$258.5 billion in 2016 to A$523.1 billion in 2025, while imports rose by approximately 81% to A$460.9 billion.
- Both exports and imports declined in 2020, coinciding with COVID-19 disruptions.
- Mineral fuels exports surged by 98.9% in 2022, contributing to a peak in Australia's trade surplus of approximately A$177 billion.
- Crude materials and Mineral fuels together accounted for 61.3% of exports in 2025.

**Key takeaway:** Australia's overall trade performance is strongly influenced by resource commodities. Changes in one major category can also alter the percentage share of other categories, even when their actual trade values are increasing.

### 2. Which food subcategories contributed to export growth?

<img width="1440" height="883" alt="image" src="https://github.com/user-attachments/assets/f1b1b115-6737-4aee-9c75-1589e88aa1bb" />

**Key findings:**
- Meat exports increased from approximately A$11.1 billion to A$27.2 billion.
- Cereals increased from A$6.4 billion in 2020 to A$20.7 billion in 2022.
- Food imports grew from A$14 billion to A$24.5 billion, with growth spread across several subcategories rather than dominated by one product.

**Key takeaway:** Australia's food exports are more concentrated in a few major subcategories, particularly Meat and Cereals, whereas food imports are distributed across a wider range of products.


### 3. Does the biggest contributor to growth depend on the period examined?

<img width="1917" height="1155" alt="image" src="https://github.com/user-attachments/assets/6489664c-626a-486f-86f5-a44267e6b020" />

**Key findings:**
- Between 2016 and 2025, Meat contributed A$16.1 billion, approximately 55% of total food export growth.
- Cereals contributed A$14.2 billion between 2020 and 2022 alone, accounting for approximately 81% of the increase during that shorter period.
- Cereal exports subsequently declined, while Meat remained a major contributor to longer-term growth.

**Key takeaway:** The interpretation of export performance depends on the time period selected. Looking at several time windows helps distinguish sustained growth from temporary surges.

### 4. How has Australia's meat trade performed?

<img width="1442" height="1155" alt="image" src="https://github.com/user-attachments/assets/5516d92c-dc68-4bc2-bbc4-13f30dd01119" />

**Key findings:**
- Meat exports increased by approximately 145% between 2016 and 2025.
- Exports declined only once, in 2020, before recovering.
- Growth accelerated in 2024 (+19.8%) and 2025 (+27.7%).
- Meat ranked as the largest food export subcategory in 8 of the 10 years examined. Cereals overtook it in 2022 and 2023, even though Meat's own export value did not decline during this period.
- Meat imports remained comparatively small, resulting in a trade surplus of approximately A$26 billion in 2025.

**Key takeaway:** A product can lose its leading position without experiencing a fall in its own export value. Comparing both actual trade values and relative rankings provides a more complete picture.

### 5. How does Meat compare with Cereals and Dairy?

<img width="1916" height="1142" alt="image" src="https://github.com/user-attachments/assets/9377358e-ad2a-4a06-9fd1-f411247967f2" />

To compare growth across products with different starting values, export values were indexed to **2016 = 100**.

**2025 index:**
| Subcategory | Index |
|---|---:|
| Meat | 245 |
| Cereals | 213 |
| Dairy | 161 |

**Key findings:**
- Meat experienced the strongest overall growth by 2025.
- Cereals were the most volatile, with a substantial surge between 2020 and 2022 followed by a decline.
- Dairy briefly grew faster than Meat in 2022, but Meat moved ahead again from 2023 onwards.

**Key takeaway:** Meat demonstrated the strongest and more consistent long-term growth among the three products examined, while Cereals experienced greater fluctuations.

### 6. What could Australia's meat exports look like by 2030?

<img width="1442" height="878" alt="Screenshot 2026-10-22 181658" src="https://github.com/user-attachments/assets/fe6896cf-8e64-4a64-a0f2-09a224459cfe" />

After examining historical performance, I compared four approaches to estimating meat export values by 2030.

| Method | 2026 (A$B) | 2030 (A$B) |
|---|---:|---:|
| Linear trend line | 24.3 | 30.0 |
| Tableau forecast | 26.4 | 33.0 |
| My target (6% annual growth) | 28.9 | 36.4 |
| Copilot forecast (10.5% annual growth) | 30.1 | 44.8 |

**Key findings:**
- Tableau's additive trend forecast projects meat exports to reach A$33.0 billion by 2030.
- My target of A$36.4 billion assumes 6% annual growth, below the historical 10.5% CAGR.
- Copilot's forecast reaches A$44.8 billion by applying the historical 10.5% CAGR to future years.
- The recent strong growth in 2024 and 2025 contributed approximately 58% of the total increase in meat exports between 2016 and 2025.

**Key takeaway:** The 2030 target is a planning scenario rather than a prediction. The comparison highlights how forecasts can differ depending on whether they assume recent growth will continue, historical trends will persist, or a more cautious growth rate is appropriate.

## Conclusion

This project shows how Australia's overall trade patterns can look very different when examined at a more detailed product level.

While resource commodities dominate Australia's exports, Food and live animals experienced substantial growth over the decade. Within this category, Meat was the strongest contributor to long-term export growth, whereas Cereals played a much larger role in the temporary surge between 2020 and 2022.

The project also demonstrates the value of combining different analytical approaches. Excel supported the underlying calculations, Tableau helped communicate the trends through interactive dashboards and a structured storyboard, and AI provided an additional forecast to compare against independently developed scenarios.

For policymakers and industry stakeholders, these findings provide a starting point for monitoring trade performance, understanding changes in export composition and considering alternative growth scenarios.
