# Bike share: how do casual riders and members differ?

A case study on how a bike share company could turn casual riders into annual members.

![Bar chart of casual rides by weekday. Sunday has 18,512 rides and Saturday 13,399, against 5,558 on Monday.](bike-share-chart.png)

**Tools:** R, tidyverse, R Markdown

**Data:** Divvy bike share trips in Chicago, January to March 2019 and 2020. 791,956 trips, 783,803 after cleaning. Cyclistic is a fictional company.

## What I found

- Members take 91.4% of all rides.
- Casual rides last 3.3 times longer: 38.5 minutes on average, against 11.5.
- Casual riders peak on Sunday (18,512 rides, against 5,558 on Monday). Members peak on Tuesday.
- Casual riders start near the lakefront and museums. Members start near offices and stations.

## What I would recommend

1. Offer a weekend membership aimed at leisure riders.
2. Launch it in early spring. Casual rides more than tripled between January and March.
3. Advertise at the lakefront stations where casual rides start.

## Limits

The data only covers the first quarter of each year, so it says nothing about summer. A full year is the next step.

## Files

- `Cyclistic_analysis.Rmd`: code and notes
- `Cyclistic_analysis.html`: full report

Capstone project of the Google Data Analytics certificate.
