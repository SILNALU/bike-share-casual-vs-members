Bike share: how do casual riders and members differ?
================
Silvia Navio

- [The question](#the-question)
- [The data](#the-data)
- [Cleaning](#cleaning)
- [Finding 1: casual riders come out at the
  weekend](#finding-1-casual-riders-come-out-at-the-weekend)
- [Finding 2: a typical casual ride lasts almost three times
  longer](#finding-2-a-typical-casual-ride-lasts-almost-three-times-longer)
- [Finding 3: members ride to a commuter
  timetable](#finding-3-members-ride-to-a-commuter-timetable)
- [Finding 4: spring brings casual riders
  back](#finding-4-spring-brings-casual-riders-back)
- [Finding 5: the busiest casual stations are by the
  lake](#finding-5-the-busiest-casual-stations-are-by-the-lake)
- [What I would recommend](#what-i-would-recommend)
- [Limits](#limits)

## The question

Cyclistic is a fictional bike share company in Chicago. Its annual
members are worth more to the business than its casual riders, who buy
single rides or day passes. The marketing team wants to turn casual
riders into members.

**How do casual riders and members use the bikes differently?**

## The data

- **Source:** public trip data from Divvy, the bike share scheme in
  Chicago ([download
  page](https://divvy-tripdata.s3.amazonaws.com/index.html)).
- **Period:** January to March 2019 and January to March 2020.
- **Size:** 791,956 trips.
- **Not included:** anything that identifies a rider. The data counts
  rides, not people.

``` r
library(tidyverse)
source("brand_theme.R")

trips_2019 <- read_csv("data/Divvy_Trips_2019_Q1.csv", show_col_types = FALSE)
trips_2020 <- read_csv("data/Divvy_Trips_2020_Q1.csv", show_col_types = FALSE)
```

## Cleaning

The two files use different column names and different labels for rider
type. I match the 2019 file to the 2020 format before joining them.

``` r
trips_2019 <- trips_2019 %>%
  transmute(
    ride_id            = as.character(trip_id),
    started_at         = start_time,
    ended_at           = end_time,
    start_station_name = from_station_name,
    end_station_name   = to_station_name,
    rider              = recode(usertype, Subscriber = "Member", Customer = "Casual")
  )

trips_2020 <- trips_2020 %>%
  transmute(
    ride_id, started_at, ended_at, start_station_name, end_station_name,
    rider = recode(member_casual, member = "Member", casual = "Casual")
  )

all_trips <- bind_rows(trips_2019, trips_2020) %>%
  mutate(
    minutes = as.numeric(difftime(ended_at, started_at, units = "mins")),
    weekday = wday(started_at, label = TRUE, abbr = FALSE, week_start = 1),
    hour    = hour(started_at),
    month   = month(started_at, label = TRUE),
    year    = year(started_at)
  )
```

Then I remove the rides that do not describe a real trip.

``` r
trips <- all_trips %>%
  filter(
    !is.na(end_station_name),        # one ride with no end station
    start_station_name != "HQ QR",   # rides from the company's own test station
    minutes >= 1,                    # false starts and negative times
    minutes < 1440                   # a day or more: lost or not docked properly
  )

tibble(
  step  = c("All trips", "Duplicated ride IDs", "Removed", "Kept"),
  rides = c(nrow(all_trips), sum(duplicated(all_trips$ride_id)),
            nrow(all_trips) - nrow(trips), nrow(trips))
) %>%
  mutate(rides = scales::comma(rides)) %>%
  knitr::kable(align = "lr")
```

| step                |   rides |
|:--------------------|--------:|
| All trips           | 791,956 |
| Duplicated ride IDs |       0 |
| Removed             |   8,157 |
| Kept                | 783,799 |

## Finding 1: casual riders come out at the weekend

``` r
by_weekday <- trips %>% count(rider, weekday, name = "rides")

by_weekday %>%
  filter(rider == "Casual") %>%
  mutate(weekend = weekday %in% c("Saturday", "Sunday")) %>%
  ggplot(aes(weekday, rides, fill = weekend)) +
  geom_col(width = 0.8) +
  geom_text(aes(label = scales::comma(rides)), vjust = -0.7,
            family = text_font, fontface = "bold", size = 4.6, colour = ink) +
  scale_fill_manual(values = c(`TRUE` = olive, `FALSE` = sand)) +
  scale_y_continuous(expand = expansion(mult = c(0, 0.12)), breaks = NULL) +
  labs(
    title    = "Casual riders come out at the weekend",
    subtitle = "Casual rides by weekday, January to March 2019 and 2020",
    caption  = "Data: Divvy bike share trips in Chicago. Silvia Navio"
  ) +
  theme_brand(grid = "none") +
  theme(axis.line.x = element_line(colour = ink, linewidth = 0.5))
```

<img src="figures/by-weekday-1.png" alt="Bar chart of casual rides by weekday. Saturday and Sunday are far higher than any weekday, and Sunday is the busiest day."  />

``` r
trips %>%
  group_by(rider) %>%
  summarise(
    rides         = scales::comma(n()),
    share_of_all  = scales::percent(n() / nrow(trips), 0.1),
    weekend_share = scales::percent(mean(weekday %in% c("Saturday", "Sunday")), 0.1)
  ) %>%
  knitr::kable(align = "lrrr", col.names = c("Rider", "Rides", "Share of all rides", "Share at the weekend"))
```

| Rider  |   Rides | Share of all rides | Share at the weekend |
|:-------|--------:|-------------------:|---------------------:|
| Casual |  67,393 |               8.6% |                47.4% |
| Member | 716,406 |              91.4% |                16.6% |

Almost half of casual rides happen on two days of the week. Members do
the opposite: 83% of their rides are from Monday to Friday.

## Finding 2: a typical casual ride lasts almost three times longer

``` r
duration <- trips %>%
  group_by(rider) %>%
  summarise(median = median(minutes), mean = mean(minutes))

duration %>%
  ggplot(aes(median, fct_rev(rider), fill = rider)) +
  geom_col(width = 0.55) +
  geom_text(aes(label = paste(scales::number(median, 0.1), "min")), hjust = -0.2,
            family = text_font, fontface = "bold", size = 5.4, colour = ink) +
  scale_fill_manual(values = c(Casual = olive, Member = sand)) +
  scale_x_continuous(expand = expansion(mult = c(0, 0.18)), breaks = NULL) +
  labs(
    title    = "A typical casual ride lasts almost three times longer",
    subtitle = "Median ride length, January to March 2019 and 2020",
    caption  = "Data: Divvy bike share trips in Chicago. Silvia Navio"
  ) +
  theme_brand(grid = "none") +
  theme(axis.text.y = element_text(size = 14))
```

<img src="figures/duration-1.png" alt="Two horizontal bars. The median casual ride lasts 23.2 minutes and the median member ride lasts 8.5 minutes."  />

``` r
duration %>%
  mutate(across(c(median, mean), ~ scales::number(.x, 0.1))) %>%
  knitr::kable(align = "lrr", col.names = c("Rider", "Median minutes", "Mean minutes"))
```

| Rider  | Median minutes | Mean minutes |
|:-------|---------------:|-------------:|
| Casual |           23.2 |         38.5 |
| Member |            8.5 |         11.5 |

I use the median because a few very long rides pull the mean up. With
the mean, casual rides look 3.3 times longer. With the median, 2.7
times.

## Finding 3: members ride to a commuter timetable

Casual riders make far fewer trips, so I compare the share of each
group’s own rides. With raw counts, the casual line would sit flat at
the bottom of the chart.

``` r
by_hour <- trips %>%
  filter(!weekday %in% c("Saturday", "Sunday")) %>%
  count(rider, hour, name = "rides") %>%
  group_by(rider) %>%
  mutate(share = rides / sum(rides)) %>%
  ungroup()

line_labels <- tibble(
  rider = c("Member", "Casual"),
  hour  = c(8.4, 9.4),
  share = c(0.128, 0.070)
)

ggplot(by_hour, aes(hour, share, colour = rider)) +
  geom_line(linewidth = 1.3) +
  geom_text(data = line_labels, aes(label = rider), hjust = 0, colour = ink,
            family = text_font, fontface = "bold", size = 5) +
  scale_colour_manual(values = c(Casual = olive, Member = grey)) +
  scale_x_continuous(breaks = c(0, 4, 8, 12, 17, 20),
                     labels = c("12 am", "4 am", "8 am", "12 pm", "5 pm", "8 pm")) +
  scale_y_continuous(labels = scales::label_percent(1), limits = c(0, 0.155),
                     expand = expansion(mult = c(0, 0.02))) +
  labs(
    title    = "Members ride to a commuter timetable",
    subtitle = "Share of each group's weekday rides by starting hour",
    caption  = "Data: Divvy bike share trips in Chicago, Monday to Friday. Silvia Navio"
  ) +
  theme_brand()
```

<img src="figures/by-hour-1.png" alt="Line chart of weekday rides by hour as a share of each group's rides. Members peak at 8 am and 5 pm. Casual riders build slowly to one peak in the late afternoon."  />

## Finding 4: spring brings casual riders back

``` r
change <- trips %>%
  count(rider, year, month, name = "rides") %>%
  pivot_wider(names_from = month, values_from = rides) %>%
  mutate(change = Mar / Jan - 1, year = factor(year))

change %>%
  ggplot(aes(year, change, fill = rider)) +
  geom_col(width = 0.6) +
  geom_hline(yintercept = 0, colour = ink, linewidth = 0.5) +
  geom_text(aes(label = scales::percent(change, 1, style_positive = "plus", style_negative = "minus"),
                vjust = if_else(change > 0, -0.7, 1.6)),
            family = text_font, fontface = "bold", size = 5, colour = ink) +
  facet_wrap(~rider) +
  scale_fill_manual(values = c(Casual = olive, Member = sand)) +
  scale_y_continuous(expand = expansion(mult = c(0.14, 0.14)), breaks = NULL) +
  labs(
    title    = "Casual rides more than tripled from January to March",
    subtitle = "Change in monthly rides, January to March of each year",
    caption  = "Data: Divvy bike share trips in Chicago. Silvia Navio"
  ) +
  theme_brand(grid = "none")
```

<img src="figures/by-month-1.png" alt="Bar chart of the change in rides from January to March. Casual rides rose strongly in both years. Member rides rose in 2019 and fell in 2020."  />

``` r
change %>%
  mutate(across(Jan:Mar, scales::comma), change = scales::percent(change, 1, style_negative = "minus")) %>%
  knitr::kable(align = "lrrrrr", col.names = c("Rider", "Year", "January", "February", "March", "Change"))
```

| Rider  | Year | January | February |   March |        Change |
|:-------|-----:|--------:|---------:|--------:|--------------:|
| Casual | 2019 |   4,591 |    2,627 |  15,877 |          246% |
| Casual | 2020 |   7,678 |   12,205 |  24,415 |          218% |
| Member | 2019 |  98,601 |   93,522 | 149,659 |           52% |
| Member | 2020 | 134,875 |  125,393 | 114,356 | \<U+2212\>15% |

The two years need to be read apart. Member rides rose in 2019 and fell
in March 2020, when COVID-19 restrictions began in Chicago. Added
together, those two movements cancel out and members look steady, which
they were not.

## Finding 5: the busiest casual stations are by the lake

``` r
trips %>%
  count(rider, start_station_name, name = "rides") %>%
  group_by(rider) %>%
  slice_max(rides, n = 5) %>%
  ungroup() %>%
  mutate(station = fct_reorder(start_station_name, rides)) %>%
  ggplot(aes(rides, station, fill = rider)) +
  geom_col(width = 0.7) +
  geom_text(aes(label = scales::comma(rides)), hjust = -0.15,
            family = text_font, fontface = "bold", size = 4.3, colour = ink) +
  facet_wrap(~rider, scales = "free", ncol = 1) +
  scale_fill_manual(values = c(Casual = olive, Member = sand)) +
  scale_x_continuous(expand = expansion(mult = c(0, 0.15)), breaks = NULL) +
  labs(
    title    = "The busiest casual stations are by the lake",
    subtitle = "Five most used start stations. Each group has its own scale.",
    caption  = "Data: Divvy bike share trips in Chicago, January to March 2019 and 2020. Silvia Navio"
  ) +
  theme_brand(grid = "none")
```

<img src="figures/stations-1.png" alt="Two ranked bar charts with the five most used start stations for each group. Casual riders start near the lakefront and museums. Members start near Union Station and Ogilvie station."  />

The three busiest member stations are next to Union Station and Ogilvie,
two of the main commuter train stations. That fits the timetable in
finding 3.

The five casual stations add up to 14% of all casual rides, so they are
a good place to start, not the whole picture.

## What I would recommend

1.  **Offer a weekend membership.** Almost half of casual rides already
    happen on Saturday and Sunday. An annual pass built around commuting
    does not match how these riders use the bikes.
2.  **Launch it in early spring.** Casual rides more than tripled
    between January and March in both years.
3.  **Advertise at the lakefront stations.** The five busiest casual
    stations are all by the lake or the museums.

## Limits

- The data covers January to March only. It says nothing about summer,
  the busiest season for leisure.
- Rides are not people. One casual rider can appear many times, so I
  cannot say how many riders could become members.
- March 2020 includes the start of COVID-19 restrictions.
- There is no price data, so I cannot test whether a weekend membership
  would pay for itself.

**Next step:** repeat the analysis with a full year.
