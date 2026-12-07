# Report: Waste-to-Energy vs. Landfilling in the EU, 2005–2023

**Kevin Derderian**, INFO 4617 Web Data Science, Final Project

## Introduction

Last semester when I was abroad in Copenhagen Denmark, I took a waste management course. at the time I did not know much on the subject especially the extent of how seriously Denmark and the rest of Europe was taking this issue. Due to this course and the rest of my time abroad it inspired me to not only take an Environment Business minor track but also work at a startup in southern California working on early-stage Waste to Energy development.

Over the summer I worked at a startup called Waste Conversion Technology which was a small business working hard to get their vision of a greener America off the grown. The goal is to build and operate a waste conversion incineration plant in Los Angeles County. These new technologies have been implemented in other parts of the world such as Denmark, Sweden, Italy, Japan, and Saudi Arabia just to list a few. I chose to compare waste data throughout the EU because I wanted to build on a real-world example that I have experiences within the workplace and to demonstrate my web data skills learned throughout this semester. 

When a city or state decides what to do with its trash, the choice usually comes down to three options: bury it in a landfill, recycle or compost it, or burn it. Burning waste in a modern plant that captures the heat to make electricity or district heating is called waste-to-energy (WTE). Supporters say WTE keeps waste out of landfills, cuts methane emissions and produces local energy. Critics say incinerators need a steady supply of waste to pay for themselves, which can "lock in" burning and discourage recycling.

The European Union is a good place to test these claims. Over the last two decades EU rules have pushed member states to stop landfilling, but countries took very different paths. Some, like Denmark and Sweden, already burned half their waste in 2005. Others, like Lithuania and Estonia, built WTE capacity from almost nothing. Others still landfill most of their waste today.

This project asks:

> **Between 2005 and 2023, did EU countries that increased waste-to-energy incineration reduce landfilling, or did WTE grow at the expense of recycling?**

My earlier study of Copenhagen's waste system led me to expect that more WTE goes with less landfilling, so I treat that half of the question as a check. The open question is recycling. The answer matters to U.S. state officials and waste companies weighing whether to move from landfills toward WTE, and to anyone arguing about whether WTE helps or hurts recycling.

A second question came up during the analysis: some countries appeared to treat more waste than they generate. To explore this I added data on cross-border waste shipments and asked whether countries that burn a lot of waste also import it.

## Data

### Municipal waste by treatment (`env_wasmun`)

The main source is Eurostat's dataset *Municipal waste by waste management operations* (`env_wasmun`, DOI [10.2908/ENV_WASMUN](https://doi.org/10.2908/ENV_WASMUN)). Eurostat is the statistical office of the European Union, and this dataset is the EU's official record of how much municipal waste each country generates and how it is treated. The version I used was last updated on October 15, 2026.

I collected the data through Eurostat's public Statistics API (`https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/env_wasmun`), which returns JSON and needs no key. I requested the 27 EU member states for seven waste operations, in kilograms per person:

GEN stands for waste generated, DSP_L_OTH for landfill and other disposal, RCV_E for energy recovery (waste-to-energy, R1), DSP_I for incineration without energy recovery (D10), RCY for total recycling, RCY_M for material recycling, and RCY_C_D for recycling through composting and digestion.
The final table has 3,591 rows (27 countries × 7 operations × 19 years). Only 38 values (1.1%) are missing, mostly Ireland (2013 and 2015), Croatia (2005–2006), Denmark (2010) and the Netherlands' energy recovery for 2005–2007.

### Waste shipments (`env_wasship`)

The second source is Eurostat's *Transboundary shipments of notified waste* (`env_wasship`), from the same API. For each country I collected total imports and exports of waste, from all trading partners, hazardous and non-hazardous combined, in kilograms per person. This dataset starts in 2010, so the shipment table covers 2010–2024 (405 rows). It records only *notified* waste, mostly hazardous or mixed waste that legally requires paperwork to cross a border, not all municipal waste.

## Methods

### Collection

Before collecting anything I checked Eurostat's `robots.txt`. It returned status 200, `can_fetch` allowed the API address, and no crawl delay was set. Every request sent a User-Agent that identified me and my course, and I paused one second between requests. The Eurostat website was very lenient with data use because they want to encourage students like me to make studies to spread the word about their environmental cause.

I made one request per country and operation (189 requests for `env_wasmun`) and one per country and flow (54 requests for `env_wasship`). All 243 requests succeeded. I saved every raw response to a JSON file so the analysis never has to download the data again (Chapter 7).

### Parsing

Eurostat returns data in JSON-stat, a nested format where the numbers sit in a `value` dictionary keyed by position, and the meaning of each position is stored separately under `dimension`. I explored the structure one level at a time, printing `.keys()` at each level, as Chapter 4 teaches. Because each request fixed everything except the year, each position in `value` corresponds to one year. I used the time dimension's index to match values to years, built a list of dictionaries and converted it into a pandas DataFrame.

### Cleaning and data quality

Eurostat attaches quality flags to some values: estimated (`e`), provisional (`p`), imputed by Eurostat (`i`) and break in series (`b`). Between 2005 and 2023 my data hold 262 estimates, 95 breaks, 56 imputed values, 21 provisional values and 15 values that are both a break and an estimate. A break means a country changed how it measures that year. Breaks matter here because many countries changed how they count recycling around 2020 under new EU rules. In total, 19 of 27 countries have at least one break in landfill, energy recovery, incineration or recycling. I believe a break is a good thing meaning a country is making an improvement to their system. 

### Shares

Countries differ greatly in size and in how much waste they produce, so I converted each treatment into a **share of waste generated**: landfill, energy recovery, incineration without energy recovery and recycling, each divided by waste generated. As a check, the four shares add up to a median of 98.9% of waste generated, with half of all country-years between 93% and 100%. A few fall well below 100% (Slovenia in 2013–2014, about 60%) or above it (up to 116%), which suggests waste stored, reported elsewhere, or imported.

### Total incineration

While exploring the data I found that Germany's and the Netherlands' apparent WTE growth was mostly relabeling. Their existing incinerators were reclassified from "incineration without energy recovery" (D10) to "energy recovery" (R1) once they met the EU's energy-efficiency standard:

| Country | Incineration without energy | Energy recovery (WTE) |
|---|---|---|
| Germany, 2005 → 2023 | 29.6% → 1.1% | 0.9% → 29.2% |
| Netherlands, 2008 → 2023 | 41.2% → 1.1% | 8.8% → 39.6% |

Counting only energy recovery would make these two countries look like major new adopters. I therefore used **total incineration** (D10 + R1) as my main measure of burning.

### Comparisons

For each country I compared its first and last year with complete data: 2005 and 2023 for 24 countries, with Croatia starting in 2007, the Netherlands in 2008 and Latvia ending in 2022. I calculated the change in each share in percentage points. I then measured how the changes relate with Pearson correlations, using Spearman rank correlations as a check, since a single extreme country can drive a Pearson correlation in a sample of 27. Finally, I compared the seven countries that already burned 30% or more of their waste in 2005 with the other 20.

For shipments I calculated **net imports** (imports minus exports) per person and compared 2023 net imports with each country's 2023 incineration share.

## Findings

### Landfilling fell sharply across the EU

The median EU country's landfill share fell from **62.8% of waste generated in 2005 to 18.6% in 2023**, and from 277.5 to 98 kilograms per person, a cut of about 65%. Over the same period the median share of energy recovery rose from 0.9% to 18.4%, and recycling from 18.6% to 43.3%. On average, countries cut their landfill share by 26.7 percentage points and raised recycling by 17.7 points.

Progress is uneven. By 2023, 11 of the 26 countries with data were at or below the EU's 2035 target of landfilling no more than 10% of municipal waste: Austria, Belgium, Germany, Denmark, Estonia, Finland, Lithuania, Luxembourg, the Netherlands, Sweden and Slovenia. Nearly all of them burn a large share of their waste. At the other end, Greece (80.5%), Romania (75.7%), Malta (73.6%), Cyprus (61.4%) and Portugal (56.6%) still landfilled the most.

### Incineration replaced landfilling

![Scatter plots of change in incineration vs. change in landfill and recycling](figures/fig1_incineration_vs_landfill_recycling.png)

*Figure 1. Across the EU-27 from 2005 to 2023, countries that burned more of their waste cut landfilling the most (r = −0.74), but incineration growth had no clear relationship with recycling change (r = 0.09).*

Countries that expanded incineration cut landfilling the most. The correlation between the change in total incineration and the change in landfilling is **−0.74**. The clearest cases are the four countries that built WTE almost from scratch: Finland, Estonia, Ireland and Lithuania each added more than 40 points of incineration and cut landfilling by 46 to 83 points. Lithuania went from landfilling 91% of its waste to under 8%.

Using energy recovery alone instead of total incineration gives a weaker correlation (−0.57; Spearman −0.41), because relabeling in Germany and the Netherlands adds "WTE growth" that did not replace any landfilling. This confirms my expectation from Copenhagen.

### No sign that WTE crowded out recycling overall

The more important result is on the right side of Figure 1. Across the 27 countries, the change in incineration has **no clear relationship with the change in recycling** (r = 0.09; Spearman −0.03; for energy recovery alone r = 0.03). Recycling rose in 25 of 27 countries. It fell only in Sweden (−5.4 points) and Bulgaria (−1.5 points), and Belgium was flat (+0.2). The new WTE adopters also raised recycling: Lithuania by 47.5 points, Estonia by 15.4, Finland by 11.2 and Ireland by 10.8.

Landfilling and recycling are closely linked (r = −0.62): landfill fell most where recycling grew most. Together these results suggest that across the EU, incineration and recycling both grew at the expense of landfills, not at each other's expense.

### A possible plateau among heavy incinerators

The picture is less clear for countries that already burned a lot of waste in 2005:

| Group | Countries | Recycling 2005 → 2023 | Recycling change | Landfill change |
|---|---|---|---|---|
| High incineration at start (30%+) | BE, DE, DK, FR, LU, NL, SE | 46.2% → 52.2% | **+6.0** | −8.2 |
| Low incineration at start | the other 20 | 15.3% → 37.1% | **+21.8** | −33.1 |

Countries that were already heavy incinerators raised recycling by only 6 points, compared with 22 for the rest, and Sweden's recycling fell. This fits the lock-in concern. But these countries also started with three times as much recycling (46% vs. 15%) and almost no landfilling left to cut, so they had much less room to grow. This data cannot separate the two explanations.

### Big incinerators tend to import waste

The shipment data help explain why some countries treat more waste than they generate. In 2023 several of the biggest incinerators took in far more waste than they sent out:

| Country | Imports (kg/person) | Exports (kg/person) | Net imports | Incineration share 2023 |
|---|---|---|---|---|
| Sweden | 308.5 | 35.4 | **+273.2** | 58.7% |
| Netherlands | 319.3 | 238.7 | +80.7 | 40.6% |
| Denmark | 200.1 | 132.6 | +67.4 | 51.0% |
| Austria | 155.0 | 91.5 | +63.6 | 35.4% |
| Ireland | 11.6 | 214.2 | **−202.5** | 42.5% |

Sweden had the largest net imports of any EU country. This fits the idea that large incinerator fleets pull in waste from abroad. The relationship is not universal, though. Ireland burns 42.5% of its waste but was a large net exporter, and Belgium and Luxembourg were also net exporters. Cyprus (+156.7) and Latvia (+148.1) were large net importers despite burning almost no waste, so imports are not driven by incineration alone. [Add the correlation between 2023 incineration share and net imports from Chart 2 here.]

Luxembourg is an extreme outlier: with a very small population and heavy cross-border trade, its exports reached 3,526 kg per person in 2023. I left it out of the shipment charts so it would not hide the other countries, but kept it in the data.

## Limitations

- **Small sample.** With 27 countries, a few unusual cases can move a correlation. I used Spearman correlations as a check, and the main results kept their direction.
- **Correlation, not cause.** Countries that expanded incineration also faced EU landfill taxes, bans and recycling targets over the same period. This analysis shows which changes happened together, not what caused them.
- **Measurement changes.** 19 countries have at least one break in series, and some values are estimated or provisional. Part of a country's change, especially around 2020, may come from new counting rules rather than real change.
- **Reporting gaps.** In some country-years the four treatment shares add up to well below or above 100% (59.7%–116.3%), so some waste is stored, imported, exported or reported outside these categories.
- **First-vs-last comparison.** Comparing two years hides what happened in between, such as a sudden drop or a temporary rise.
- **Shipment data.** `env_wasship` covers only notified waste, not all municipal waste, and its operation codes cannot separate waste shipped for burning from waste shipped for recycling. Malta and Slovakia have no 2023 values.

## Conclusion

Between 2005 and 2023, EU countries that expanded incineration cut landfilling the most, and there is no sign that incineration growth came at the expense of recycling across the EU as a whole. Recycling rose in 25 of 27 countries, including every country that built new WTE capacity. The main caution comes from the countries that were already heavy incinerators in 2005: their recycling grew far more slowly, and Sweden's fell. Whether that is lock-in or simply a ceiling is the most important open question this project leaves.

For U.S. officials and waste companies, the EU experience suggests that WTE can replace landfilling without crowding out recycling, as long as recycling policy keeps pace. It also suggests two things to watch: once a large incinerator fleet exists, recycling gains may slow, and countries may start importing waste to keep their plants running.

Natural next steps are to look at each country year by year instead of only first and last years, to separate material recycling from composting, and to add policy data such as landfill taxes and bans to see whether policy explains both trends.

## Use of AI tools

I used Claude to help debug data-collection and analysis code from course Chapters. I ran all requests and analysis myself, checked every number against my notebooks. I also used AI to explain parts of code that confused me throughout the process aswell as difficult api storage. Aswell as help with writing this report in markdown format.
