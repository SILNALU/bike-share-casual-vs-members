# Bike share: how do casual riders and members differ?

A case study on how a bike share company could turn casual riders into annual members.

![Bar chart of casual rides by weekday. Sunday has 18,512 rides and Saturday 13,399, against 5,555 on Monday.](figures/by-weekday-1.png)

**Tools:** R, tidyverse, R Markdown

**Data:** [Divvy bike share trips in Chicago](https://divvy-tripdata.s3.amazonaws.com/index.html), January to March 2019 and 2020. 791,956 trips, 783,799 after cleaning. Cyclistic is a fictional company.

## What I found

- **Casual riders come out at the weekend:** 47% of their rides are on Saturday or Sunday, against 17% for members.
- **A typical casual ride lasts almost three times longer:** 23 minutes, against 8.5.
- **Members ride to a commuter timetable,** with peaks at 8 am and 5 pm.
- **Spring brings casual riders back:** their rides more than tripled from January to March in both years.
- **The busiest casual stations are by the lake.** The three busiest member stations are next to the main train stations.

![Line chart of weekday rides by hour. Members peak at 8 am and 5 pm. Casual riders build slowly to one peak at 5 pm.](figures/by-hour-1.png)

## What I would recommend

1. Offer a weekend membership. An annual pass built around commuting does not match how casual riders use the bikes.
2. Launch it in early spring, when casual riders start to come back.
3. Advertise at the five busiest casual stations, all by the lake or the museums.

## Limits

- The data covers January to March, so it says nothing about summer. A full year is the next step.
- It counts rides, not people, so I cannot say how many riders could become members.
- March 2020 includes the start of COVID-19 restrictions, so I read the two years apart.

## Files

- [`bike-share-analysis.md`](bike-share-analysis.md): full report, with code and charts
- `bike-share-analysis.Rmd`: source of the report
- `brand_theme.R`: chart colours and fonts

To run it, download the two files from Divvy, save them in `data/` and knit the `.Rmd`.

Capstone project of the Google Data Analytics certificate. I used Claude, an AI assistant, to help review and restructure this analysis.
