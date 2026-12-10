**[Read the one-page summary of this project](PUBLIC-REPORT.md)**

## Main Findings (Narrative Analysis)

- Flock-Tagged ALPR cameras appear less.
- Red-Light Cameras are generally closer to Flock-Tagged Cameras.
- We found no distinct reduction in traffic violations since the implementation of surveillance cameras.
  <br>

### Finding One Analysis

**Part A** \
*Key Finding: "Flock-Tagged ALPR cameras appear less."*

This graph below shows us the geographic distribution of flock-tagged ALPR cameras, speed cameras, red-light cameras, and other ALPR cameras throughout Chicago. There are three main findings that we can take away from this:
1. Flock-tagged ALPR cameras seem to concentrated in the mid-upper right section of the graph.
2. Different camera types sometime overlap geograhpically.
3. Flock-tagged ALPR cameras appear less numerous.

Each red square on the graph represents a red-light camera. Each blue rectange represents a speed camera. Each black star represents a flock-tagged ALPR camera. And each grey circle represents cameras that are ALPR, but NOT attributed to flock. The count of each type of camera comes down to:
- Red-Light Camera: 603
- Speed Cameras: 236
- Flock-Tagged ALPR: 99
- Other ALPR Points: 688

<img width="713" height="989" alt="image" src="https://github.com/user-attachments/assets/28b4a836-2d8a-4d77-8d4d-f845de93416f" /> \

**Part B** \
*Key Finding: "Red-Light Cameras are generally closer to Flock-Tagged Cameras."*

The analysis on the graph below was done on data obtained from Part A. The boxplot anaylsis shows that Flock-tagged locations are generally closer to red-light cameras than speed cameras. The median distance to the nearest speed camera (left box) is approximately 739 meters, compared to 396.6 meters for red-light cameras (right box). This means Flock-tagged locations are typically about 342 meters closer to red-light cameras.

However, both boxplots show considerable variation in distance, meaning some Flock locations are much closer to traffic cameras than others. This makes sense, if you compare what we find here to the graph from Part A. From before, we know there are rougly three times as many red-light cameras as speed cameras (603 red-light cameras vs 236 speed cameras). And from what we can see in the graph of Part A, red squares (red-light cameras) are generally clusttered together and have much nearer proximity to black stars (flock-tagged ALPR) than the blue trianges (speed triangles). Hence, we get the result of red-light cameras generally appearing more closer to flock-tagged cameras.

<img width="790" height="490" alt="image" src="https://github.com/user-attachments/assets/a8ebee09-1e29-4f5e-86d5-1a0cbd799880" /> \

**Part C** \
*Key Finding: "Inconclusive. The graph results are likely misleading because of the big skew in the number of red-light cameras and speed cameras."*

The graph below uses the same data used in Part A and Part B. At first glance, the graph shows that areas located more than 500 meters from a Flock camera have a higher average number of speed camera violations per day, but fewer red-light camera violations per day. Namely
- There are around 29.6 speed violations per day within 500 meters of a flock cameras, and there are around 7.6 red-light violations within 500 meters of a flock camera.
- There are around 43.7 speed violations per day in locations where there is no presence of flock cameras within 500 meters, and there are around 5.9 red-light violations in locations where there is no presence of flock cameras within 500 meters.

This might seem that the presence of a flock camera DOES have any effect on the number of violations, as location that doesn't have a flock camera within a 500-meter range seem to have a higher violation rate than without. However, I would say this would be an incorrect conclusion to come to. Why? Because look at the the graphs and data in Part A and Part B again. From those, we know that flock cameras are grouped/concentrated in only certain locations (Part A, finding (1): "Flock-tagged ALPR cameras seem to concentrated in the mid-upper right section of the graph"). Hence, the 500-meter range calculation is skewed heavely in those select location, and thus we get a biased analysis through that skewed camera placements.

If, on the other hand, Flock cameras were spread out more evenly throughout the Chicago area, then we might have gotten a more accurate understanding of whether their presence has any effect on traffic violations. This would have allowed us to compare areas with and without Flock cameras more fairly, rather than having most of our data concentrated in a few specific locations.

Another issue is the unequal distribution of speed and red-light cameras (603 red-light cameras vs 236 speed cameras). As we saw in Parts A and B, these cameras are not distributed evenly throughout Chicago either. This means that some areas may naturally have more recorded violations simply because they have more traffic enforcement cameras monitoring them. Consequently, the difference in average violations per day might reflect the placement of speed and red-light cameras rather than the presence or absence of Flock cameras.

<img width="889" height="590" alt="image" src="https://github.com/user-attachments/assets/e0826680-7e3a-439b-92e2-aa2551627278" />


### Finding Two Analysis
*Key Finding: "We found no distinct reduction in traffic violations since the implementation of surveillance cameras."*

According to [this fox exclusive](https://www.fox32chicago.com/news/chicago-police-flock-searches-audit-logs) audit logs showed that "CPD officers ran more than 23,000 searches through Flock from May through July 2026". Thus we examined traffic violations pre and post May 2026 for any evidence if Flock cameras made a difference. After analysing speed violations and red light cameras we came to the conclusion that the usage of Flock cameras had minimal impact on the frequency of violations.

Note that there is no official date for as to when Chicago law enforcment started using Flock cameras and their data to assist in law enforment. The dividing line was placed at May 2026 based on [the fox exclusive](https://www.fox32chicago.com/news/chicago-police-flock-searches-audit-logs). However, positioning our divide at the start of 2024 (when OPSA started to pay for access) we also see minimal impact on the frequency of violations.

![alt text](image-14.png)

# CS418-flock-group-1

Repository for use for flock group 1 in CS418

## Groups Members <br/>

- Mario Tinoco
- Haseeb Mohajir
- Joe Wu
- Neel Pastakia

# Data Acquisition<br/>

## Group's research questions(pulled from question memo)<br/>

- Does the presence of flock cameras in areas lower traffic violations?
- Do flock cameras actually help reduce crime?

## Primary Datasets that seem to address the question(s)<br/>

- chicago-city.json: Taken from class github, useful for mapping out data
- chicago-ward-incsome.csv: Taken from class github, useful for context on population
- Crimes\_-_2026_20260928.csv: Taken from the [Chicago Data Portal](https://data.cityofchicago.org/Public-Safety/Crimes-2026/f6bk-yv3r/about_data), csv containing all crime reports from 2001 to present

## Secondary Datasets expected to join or compare against the primary datasets<br/>

- camera.geojson: taken from [deflock.org](https://maps.deflock.org/?lat=39.8283&lng=-98.5795&zoom=4.00) containing locations of flock cameras
- red_light_100000.csv: Taken from [Chicago Data Portal](https://data.cityofchicago.org/Transportation/Red-Light-Camera-Violations/spqx-js37/about_data), csv containing Chicago's red-light camera violations from 2014 to present
- speed_violations_150000.csv: Taken from [Chicago Data Portal](https://data.cityofchicago.org/Transportation/Speed-Camera-Violations/hhkd-xvj4/about_data), csv contained Chicago's speed traffic violations from 2014 to present

## Report on the basic shape of the data<br/>

- camera.geojson: 140,678 rows and 14 columns. Each row is a unique flock camera in the US. Important columns will be osmID (i64), operator (str), longitude (f64), and latitude (f64)
- chicago-ward-income.csv: 50 rows and 10 columns: Each row is a different ward in chicago. Important columns will be ward (i64) and median_household_income_est (i64)
- Crimes\_-_2026_20260928.csv: 167,474 rows and 22 columns: Each row is a different reported crime. Important columns will be ID (i64), Date (str), and Location (str)
- red_light_100000.csv: 100,000 rows and 10 columns: Each row is a different reported violation. Important columns will be Address (str), Camera ID (int), Violation Date (str), and Location (str).
- speed_violations_150000.csv: 150,000 rows and 9 columns: Each row is a different reported violation. Important columns will be Address (str), Camera ID (int), Violation Date (str), Violations (int), and Location (str).

# Exploratory Analysis<br/>

## Revised Research Question(s)

- Does the presence of Flock cameras impact the amount of crimes, or more specifically, traffic violations, in Chicago?<br/>
- Does the local density of Flock cameras in specific Chicago police districts correspond to a drop in vehicle crimes?

## Dataset Basics<br/>

1. Regarding red-light and speed-cameras, and flock relations...
   - The exploration of the datasets is broken down in two phases.
   - Phase one analyzes the relation between red-light cameras and speed cameras.
   - Phase two anaylzes the relation between the red-light cameras and flock cameras, and speed cameras and flock cameras.

## Anomalies<br/>

Regarding red-light and speed-cameras, and flock relations...

- There is a sudden and abrupt rise in speed violations in the year of 2021. This is very strange because prior to this year, the number of speed violations on average was a lot lower, fluctucation between 20 to 50 mean violations per record. But, after the year of 2021, the number rose sharply from between 40 to 100 mean veiolations per record.

## Significant Findings<br/>

Regarding red-light and speed-cameras, and flock relations...

- Phase One Findings:
  - Speed-camera violations are higher and more variable month to month than red-light-camera violations. Speed-camera monthly means range from about 12 in February 2021 to 99 in July 2021; red-light-camera means are comparatively steadier, ranging from about 3.8 to 9.5.
- Phase Two Findings:
  - Red-light-camera sites within 500 m of a mapped Flock camera have a higher median site-level mean number of violations per exported record (about 5.14) than sites more than 2 km away (about 4.26). For speed cameras, the pattern is reversed: sites within 500 m have a lower median (about 24.37) than sites more than 2 km away (about 42.91). One thing to note is that these comparisons describe proximity patterns; they do not count violations recorded by Flock cameras or show that Flock cameras caused the differences.

## Data Documentation

See [DATASHEET.md](DATASHEET.md)
