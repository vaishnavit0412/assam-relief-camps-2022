# Who is counted in the relief camp?
**Gender and flood relief in Assam, 2022**

Is women's share among adults in relief camps the same as their share among all flood-affected adults?

![Women's share in relief camps and among affected adults, by district](chart.png)

## Findings
- Across Assam there was almost no gap: women were 46.7% of adults in camps and 46.9% of all affected adults.
- Districts differed. Women's share was higher in camps in 11 of 17 districts and lower in 6.
- Some gaps were steady. In Darrang, women's share was higher in camps on 94% of days.

## Method
1. Cleaned official daily flood data with pandas.
2. Joined the camp and affected-population tables by district and date, using SQL.
3. Compared women's share among adults in 17 districts with at least 10 days of data.

## Limits
- Official counts may miss people, and one person can be counted on many days.
- Children are not split by sex, so only adults are compared.
- The data covers only 2022.
- The results show where gaps exist, not why. They do not prove discrimination.

## Run it
Open the notebook in Google Colab and choose *Runtime > Run all*.

## Credit
Data: [CivicDataLab](https://github.com/CivicDataLab/IDS-DRR-Assam-Risk-Model), collected from Assam State Disaster Management Authority reports. I began from a guided starter notebook made with an AI assistant.
