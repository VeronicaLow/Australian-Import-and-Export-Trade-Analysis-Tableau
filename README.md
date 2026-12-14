# Australian-Import-and-Export-Trade-Analysis-Tableau
Tableau analysis of Australian Bureau of Statistics (ABS) international trade data by SITC category, 2016-2025, from 10 main product categories down to Food and live
animals and the Meat subcategory, finishing with a 2030 forecast and target. See the full report for more detailed interpretations and explanations of turning points using externally researched sources.

## Trade overview
<img width="1917" height="1152" alt="image" src="https://github.com/user-attachments/assets/20a80fde-9ad4-435c-a706-13b3d74cf0ea" />

### Tableau Public Interactive Version Links:
[Meat subcategory  dashboard](https://public.tableau.com/app/profile/veronica.low/viz/AustralianImportandExportTrade/Subcategorydashboard) · [Storyboard](https://public.tableau.com/app/profile/veronica.low/viz/AustraliasFoodandLiveAnimalsandMeatTrendsStoryboard/Storyboard) 

**Tools:** Excel (to calculate analytical and statistical patterns), Tableau (dashboards, storyboards, forecasting), Microsoft Copilot (forecast comparison)

## Lets connect:
[Go to my LinkedIn](https://www.linkedin.com/in/veronica-low-4a4b931bb/)

## About this project
This project starts from an overview of Australian import and export trade data, narrowing down to one product. I built
year-on-year change and percentage-share tables in Excel, loaded them into Tableau, and used them
to explain what changed, when, and what may have caused it. 

 This project was made for a briefing for public policy and government scenario. (for example, trade,
agriculture or regional development advisers).

## Why did I narrow down the analysis to Food and live animals category, and why Meat?
- **Food and live animals** exports almost doubled (A$32.6B to A$62.0B), and the sector is exposed
  to weather and global supply shocks, which makes the drivers worth explaining.
- **Meat** was the largest food export in 8 of 10 years and contributed the most growth over the
  decade (+A$16.1B, about 55% of the rise).
- **Cereals** make a useful contrast. They overtook meat in 2022-23, so the answer to "what drove
  growth?" depends on the period chosen.

  ## Summary
- **Exports are concentrated in resources.** Crude materials and Mineral fuels made up 61.3% of
  exports in 2025 (74% at the 2022 peak). Machinery and transport equipment is about 40% of imports.
- **Two global shocks stand out.** Total exports fell 7% (imports -4.5%) in 2020, and Mineral fuels
  exports rose 98.9% in 2022 during the energy price spike. The overall trade surplus peaked at
  about A$177B in 2022 and was A$62B in 2025.
- **Meat is the long-run driver of food exports, cereals the short-run one.** Meat added A$16.1B
  from 2016 to 2025; cereals added A$14.2B in just 2020-2022.
- **Meat exports grew 145% (A$11.1B to A$27.2B)** with one dip in 2020. About 58% of that growth
  came in 2024-25. Imports stayed small, leaving a surplus of about A$26B.
- **2030 outlook depends on assumptions.** Projections range from A$30.0B to A$44.8B (table below).

## What I did (summary)
1. **Excel:** built dollar-value, year-on-year change (`d(t)/d(t-1) - 1`; 2016 dropped) and
   percentage-share tables for 10 main categories and 67 subcategories.
2. **Tableau:** small multiples, 100% stacked areas, heatmaps, contribution-to-change bars, a Meat
   dashboard, a five-point storyboard and a forecast chart.
3. **Research:** outside sources (ABS, DAFF, MLA, DFAT) to explain turning points.
4. **AI comparison:** the same meat series analysed with Copilot.

## Key findings and recommendations

### 1. Overall trade
**Year on Year Change**
<img width="1451" height="886" alt="image" src="https://github.com/user-attachments/assets/41da1b9d-2396-41c1-9abc-3ec76b7af228" />

**Export Composition**
<img width="1917" height="1150" alt="image" src="https://github.com/user-attachments/assets/2de12395-490b-45d8-956b-6780c653a35c" />

**Finding:** Exports doubled from A$258.5B to A$523.1B and imports rose 81% to A$460.9B. Share
charts show that rapid growth in one category (Mineral fuels, 2022) reduced the share of others
without them shrinking.

**What it suggests:** Trade value is sensitive to commodity prices and global events, so
year-to-year movements often reflect prices more than volumes.

### 2. Food and live animals: subcategories
<img width="1440" height="883" alt="image" src="https://github.com/user-attachments/assets/f1b1b115-6737-4aee-9c75-1589e88aa1bb" />

**Finding:** Export growth came from meat and cereals. Import growth (A$14B to A$24.5B) was spread
across many subcategories.

**What it suggests:** Food exports depend on a few products at a time, while imports are more diversified.

### 3. What drove growth depends on the time window
<img width="1917" height="1155" alt="image" src="https://github.com/user-attachments/assets/6489664c-626a-486f-86f5-a44267e6b020" />

**Finding:** Over 2016-2025 meat contributed the most. Over 2020-2022 cereals contributed about 81%
of the rise in food exports, then fell back.

**Recommendation:** A policy team might judge export performance over several windows, so a
temporary surge is not mistaken for a long-term trend.

### 4. Meat dashboard
<img width="1442" height="1155" alt="image" src="https://github.com/user-attachments/assets/5516d92c-dc68-4bc2-bbc4-13f30dd01119" />

**Finding:** Meat exports fell only in 2020 (-10.7%), and grew 19.8% in 2024 and 27.7% in 2025.
Meat lost its top rank to cereals in 2022-23 even while its own exports rose.

**Recommendation:** Monitoring should track both value and rank, since a product can lose share
without losing value.


### 5. Meat vs cereals vs dairy
<img width="1916" height="1142" alt="image" src="https://github.com/user-attachments/assets/9377358e-ad2a-4a06-9fd1-f411247967f2" />

**Finding:** Indexed to 2016 = 100, meat reached 245 in 2025, cereals 213 and dairy 161. Cereals were
the most volatile.

**Recommendation:** Policy support for diverse export markets may reduce exposure to a single product's swings.

### 6. Forecast and target to 2030
<img width="1442" height="878" alt="Screenshot 2026-10-22 181658" src="https://github.com/user-attachments/assets/fe6896cf-8e64-4a64-a0f2-09a224459cfe" />

| Method | 2026 (A$B) | 2030 (A$B) | Change 2025-2030 |
|---|---|---|---|
| Linear trend line | 24.3 | 30.0 | +10% |
| Tableau forecast (additive trend) | 26.4 | 33.0 | +21% |
| My target (6% a year) | 28.9 | 36.4 | +34% |
| Copilot (10.5% a year) | 30.1 | 44.8 | +65% |

**Finding:** All methods expect growth but differ widely. The 10.5% rate is the 2016-2025 CAGR; my
6% target sits below it because 2024-25 growth may not continue.

**What it suggests:** The target is a planning assumption, not a prediction. Copilot extrapolated
the historical growth rate and gave no verifiable sources for its explanations.
