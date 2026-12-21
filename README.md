# Should We Expand in Bristol? An Airbnb Market Analysis

An explanatory data analysis pipeline on real Airbnb data for Bristol, England. It answers eight business questions for a short-term rental company that is deciding whether, where and how to expand.

I built this project for the AI and Applications module of my MSc in Data Science, AI & Digital Business at GISMA University of Applied Sciences, Germany.

View the full report with interactive charts: https://anandborkaraero20-cpu.github.io/bristol-airbnb-eda/bristol_airbnb_eda.html

(GitHub's own notebook preview cannot show Plotly charts, so the HTML version above is the best way to read it.)

## The business questions

1. Is the Bristol market growing?
2. When does demand peak across the year?
3. How does price vary across the city?
4. Which neighbourhoods offer the best balance of demand and price?
5. How much of a premium does an entire home command?
6. What attributes actually drive price?
7. Does superhost status pay off?
8. How concentrated is the competition among large hosts?

## Data

- Source: Inside Airbnb, Bristol snapshot scraped on 26 September 2025, https://insideairbnb.com/get-the-data/ (licence CC BY 4.0)
- Three files: `listings.csv` (2,845 listings, 79 columns), `calendar.csv` (about 1.04 million rows) and `reviews.csv` (154,429 reviews)
- The data files are not included in this repo because they contain host and reviewer details. Download them from Inside Airbnb and put them next to the notebook to re-run it.

## What I did

- Privacy first: removed 11 personal and identifier columns before any analysis, and measured host concentration without using any host ID.
- Cleaning: converted price from text ("$40.00") to numbers, removed missing prices and the top 1% of outliers (2,845 to 2,183 listings), and converted dates and the superhost flag.
- Feature engineering: turned the million-row calendar into one occupancy rate per listing, counted each listing's review history and built monthly periods.
- Master table: joined listings, calendar and reviews on `listing_id`.
- Visuals: eight different chart types, one per question, with no chart type repeated: bar, combined bar and line, interactive map, bubble chart, violin plot, correlation heatmap, dumbbell chart and Lorenz curve. All follow decluttering and Gestalt principles.

## Key findings

- The market has grown for a decade, dipped in 2020 and reached its all-time high in 2024.
- Demand is seasonal, with about a 30 percentage point swing in occupancy between late summer and late winter.
- Entire homes dominate supply (2,032 of 2,845 listings) and earn about double a private room (median 116 vs 45 pounds a night).
- Capacity (guests, bedrooms) drives price. Review ratings barely affect it.
- Superhosts win on occupancy and reviews, not on price.
- A small share of hosts controls a large share of listings, so this is a professional, commercial market.

## Recommendations for the client

1. Enter and grow in Bristol, as the trend supports it.
2. Build the portfolio around entire homes.
3. Target high-occupancy, mid-price neighbourhoods rather than only the most expensive ones.
4. Price on capacity first, with a premium tier for central and harbourside listings.
5. Use seasonal pricing: premium in summer, promotions in winter.
6. Help owners reach superhost status and turn the extra demand into revenue.

## Limitations

- The calendar's price field was empty in this snapshot, so demand is measured through availability, which also includes days hosts blocked themselves.
- 2025 is a partial year because the snapshot was taken in September.
- One city on one date, and the analysis shows correlation, not cause.

## How to run

```bash
git clone https://github.com/anandborkaraero20-cpu/bristol-airbnb-eda.git
cd bristol-airbnb-eda
pip install -r requirements.txt
# download listings.csv, calendar.csv and reviews.csv for Bristol from Inside Airbnb into this folder
jupyter notebook bristol_airbnb_eda.ipynb
```

## Files

- `bristol_airbnb_eda.ipynb`: the notebook with outputs
- `bristol_airbnb_eda.html`: the same report with interactive charts
- `requirements.txt`: Python packages

## References

- Few, S. (2012) *Show Me the Numbers*. 2nd edn. Burlingame: Analytics Press.
- Inside Airbnb (2025) *Get the Data: Bristol, England, United Kingdom*. https://insideairbnb.com/get-the-data/
- McKinney, W. (2010) 'Data structures for statistical computing in Python', *Proc. 9th Python in Science Conference*, pp. 56-61.

## Author

Anand Surendra Borkar, [GitHub](https://github.com/anandborkaraero20-cpu), [LinkedIn](https://www.linkedin.com/in/anand-surendra-borkar-19567472)
