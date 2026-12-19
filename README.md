# E-bike sharing in Polignano a Mare · 2025

**English** · [Italiano](README.it.md)

**Where should a bike-sharing operator check availability first?** I would start at Lama Monachile before 2 pm on summer weekends. This simulation suggests where to run a pilot. Measuring actual shortages requires logging unsuccessful requests too.

| Simulated rides | Daily average | Average duration | Simulated gross revenue |
| ---: | ---: | ---: | ---: |
| 20,548 | 56.3 | 54.1 min | €237,840.22 |

[Notebook with results (Italian)](E_Bike_Sharing_2025.ipynb) · [Monthly data](monthly_2025.csv) · [Open in Colab](https://colab.research.google.com/github/Nico3009/e-bike-sharing-2025/blob/main/E_Bike_Sharing_2025.ipynb)

The locations are real. Rentals, stations and fares are hypothetical. Seasonality, departure times and area preferences are built into the simulation.

## Monthly rentals

![Monthly rentals](season.png)

August peaks at 3,406 departures, about 110 per day. June through August account for 43.5% of rides. A pilot could compare summer availability with September.

## Day of week

![Day of week](week.png)

Weekend days average 65.5 rides versus 52.6 on weekdays. Daily averages adjust for unequal day counts. The weekend uplift reflects a simulation assumption.

## Departure areas

![Departure areas](zones.png)

Lama Monachile and Centro storico account for 11,495 departures (55.9%). I would measure unmet requests there first. Departure shares alone cannot determine fleet allocation.

## Area and time

![Area and time](hours.png)

The busiest cell is Lama Monachile from 14:00 to 14:59, with 773 starts across the year. Check charged bikes and returns before 14:00. Annual counts cannot measure simultaneous use.

## Ride duration

![Ride duration](duration.png)

The median is 48 minutes. Longer rides lift the mean to 54.1 minutes. The median describes a typical trip, while the mean helps estimate total riding time.

## Gross revenue

![Gross revenue](revenue.png)

August generates €39,329.82 in gross revenue. Revenue averages €11.57 per ride across the year. Estimating margins requires staffing, charging, maintenance and rebalancing costs.

## Pilot design

Move charged bikes to Lama Monachile before 2 pm on selected summer weekends. Compare similar days with and without the move. Monitor the area supplying the bikes as well.

**Primary measure** — requests with no bike available divided by all requests in the same area and hour. With zero requests this rate is undefined. Record returns and the cost per additional ride. Completed rentals alone cannot measure unmet demand.

## Weather and seasonality

This archived chart comes from the original Kaggle run using 365 days of [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) data. Warmer days tend to show more rides (left). Dry days have a higher median (right). The generator uses the calendar and does not use weather. Seasonality can explain the association. Monthly tourism figures were excluded because they were unverified.

![Open-Meteo · 2025](weather.png)

## Reproduce the analysis

Run the cells in order in Jupyter or Colab. The notebook generates the data with seed 42, checks all 365 days and exports six charts and a monthly CSV. It keeps 185 repeated rows because there is no unique ride ID. The assumed fare is €4 + €0.14/min. Only the optional weather refresh needs internet access.

Tested environment · Python 3.13 · NumPy 2.3.2 · pandas 2.3.2 · Matplotlib 3.10.5

---

**Nicola Martiradonna** · Google Data Analytics · 2025
