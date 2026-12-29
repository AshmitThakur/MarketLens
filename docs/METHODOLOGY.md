# How the opportunity score works

## Business question

The score answers: **Which cities show the strongest evidence, in historical
store activity, for deeper expansion analysis?** It creates a shortlist; it does
not decide where a store should open.

## Why these four metrics?

- **Sales per store (40%)** measures sales activity in the current 365-day
  period without automatically rewarding cities simply because they already
  contain more stores.
- **Transactions per store (30%)** adds a current-period customer-visit signal.
  It complements unit sales because many units could be sold in relatively few
  transactions.
- **Comparable-store sales growth (20%)** shows recent direction while avoiding
  growth created only by adding stores.
- **Category breadth (10%)** rewards cities where current-period demand spans
  several meaningful product families, a simple signal of diversified demand.

A family counts when it contributes at least 1% of a city's unit sales during the
current 365-day period.

All activity metrics (`total_sales`, `sales_per_store`, `total_transactions`,
`transactions_per_store`, and `category_breadth`) use the current 365-day period.
For this dataset that is **2016-08-16 through 2017-08-15**, inclusive. This makes
the ranking reflect current expansion opportunity rather than cumulative history.

## Why percentile normalization?

The raw metrics have incompatible units and ranges: unit sales, transactions,
percent growth, and family counts. Adding them directly would let the largest
numeric scale dominate. Each metric is therefore ranked across cities and mapped
to 0–100. The lowest observed value receives 0, the highest 100, ties receive
their average rank, and an all-tied metric receives a neutral 50.

Percentiles describe relative position in this dataset. They do not mean that a
city is objectively “90% good.”

## How comparable-store growth works

The maximum sales date anchors two adjacent 365-day windows:

1. Current: the most recent date and preceding 364 days.
2. Previous: the 365 days immediately before the current window.
3. A store qualifies only if its total unit sales are greater than zero in both
   windows. This is the observable definition of an active store.
4. For each city, current and previous sales are summed only across qualifying
   stores, then growth is `(current / previous - 1) × 100`.

Aggregating comparable-store sales before calculating growth gives appropriately
more influence to stores with more activity and avoids averaging unstable rates
from tiny stores.

## Why exclude new stores from growth?

A new store has current-period sales but no true previous-period baseline. If its
sales were included, opening locations would look like organic growth in existing
operations. The comparable-store rule separates expansion of the store footprint
from growth at stores that operated in both periods.

## Why weighted scoring?

A weighted score makes the business priorities explicit and produces a usable
ranking while retaining each component for auditability. The defaults emphasize
established activity (70%), then direction (20%) and diversification (10%). All
four weights are parameters, must be non-negative, and must sum to 1.0.

## Limitations

- Unit sales do not measure revenue, profitability, basket value, or costs.
- Historical performance at existing stores may not transfer to a new location.
- The data has no population, demographics, real estate, competitors, logistics,
  local market size, or store-capacity information.
- A single recent year can be affected by temporary shocks or unusual promotions.
- Transactions are available at store-day level, not by product family.
- Percentile results depend on the cities present and compress absolute gaps.
- The 1% category threshold is simple but business-defined and may need sensitivity
  testing later.
- Promotions, holidays, store types, clusters, and seasonality are not controlled
  for.

For those reasons, the result is **decision support**: it prioritizes cities for
research. A real opening recommendation requires financial, customer, location,
competitive, operational, and risk analysis.

## Assumptions

- “Active store” in the general city metrics means a store appearing in the
  current 365-day slice of `train.csv`; for comparable growth it specifically
  means positive total sales in each of the two periods.
- The latest date in `train.csv` anchors the growth windows.
- If the dataset does not span both complete 365-day windows, comparable growth
  is left missing for every city rather than presenting partial history as annual
  growth.
- Sales, transactions, and category breadth use only the current 365-day period.
- Missing transaction records are **not treated as zero**. Transaction totals and
  per-store metrics use only observed transaction records, and coverage gaps are
  surfaced in the validation output.
- A city without enough comparable history receives missing growth and composite
  scores and sorts after fully scored cities.
- City plus state is the location key, preventing same-named cities in different
  states from being combined.
